# ToplingDB: Crash-Safe 与 RangeDel

[English version](https://github.com/topling/sideplugin-wiki-en/wiki/Range-Delete)

## 背景

[ToplingDB](Easy-Migrate-Without-Code-Change) 的 [crash-safe 恢复](Crash-Safe-Recovery)，靠的是 memtable 内部的 mempool 直接转 SST。[CSPP MemTable](CSPP-MemTable) 与 [OffsetSkipList](Wait-Free-Reads-and-Crash-Safe) 都支持。能不能走 crash-safe 恢复，取决于一个整块判断：整块 memtable 都能走 [ConvertToSST](CSPP-MemTable#二memtable-直接转化成-sst)。

Range Delete 不能跟着转：一条 tombstone，就让整块 memtable 失去 ConvertToSST 的资格。问题就在这里。

## 一、外面一张表，里面两张表

先看 memtable 内部。

MemTable 对外是一个视图：一次 Add、一次 Get、一个迭代器，调用者只看见一张表。可它内部包了两个 MemTableRep：table_ 装 point key，range_del_table_ 装 Range Delete，各用各的实现。这是 RocksDB 留下来的结构：外面是单表，里面是两张表。point key 进一张表，Range Delete 进另一张表。

两张表的待遇从来不对等。point key 表由用户配置的 memtable factory 造，可以是 CSPP，可以是 OffsetSkipList；Range Delete 表由 MemTable 自己补一张普通 SkipList。Range Delete 不常用，ToplingDB 的 CSPP 与 OffsetSkipList 此前只优化了常用的主 rep，这一张一直保持原样。

错位就在这里。外部看到的是一个 memtable，资格判断也按整块 memtable 做。可决定资格的，却是内部那张没人优化的表。那张 SkipList 能存 tombstone，却有两件事做不到：它不能当 WAL 的索引，也不能转成 SST。所以它只要非空，ConvertToSST 就不能走，整块 memtable 只能退回 BuildTable。

![图 1：原来，两张表、两种内存](image/range-delete/fig1-before.png)

图 1：原来，两张表、两种内存。

这不是慢一点的问题，是路线问题。资格判断要求同时满足两个条件：

```
SupportConvertToSST() = support_convert_to_sst_ && is_range_del_table_empty_
```

一条 tombstone，就把整块 memtable 从快路上踢下去。同理，crash-safe 恢复也覆盖不了 DeleteRange，文档只好明写“DeleteRange is not covered”。

病根不在那两个条件，在所有权。Range Delete 本来是一种普通的键，有 user key、有 seqno、有 value，可它写进了 memtable，却没有写进 memtable 的 mempool。下游一处一处打补丁，补不出一个主人来。

## 二、谁拥有池子，谁拥有数据

根子上的办法只有一个：谁拥有池子，谁就拥有池子里的数据。这不是修修补补，是在 crash-safe 目标约束下，必须这么干。由 rep 自己提供 range del 表。

MemTableRep 上加一个虚函数：CreateRangeDelMemTableRep()，默认返回空。返回空，MemTable 就照旧退回普通 SkipList——原来不实现这条契约的 rep，行为一字不变。这是旧路，也是兼容性的保证。

支持这条契约的 rep，各自用自己的池子：

- CSPP 在自己的 [trie](Crash-Safe-Parallel-Patricia) 里再开一个根，Range Delete 与 point key 同处一个 mempool，根的编号写进 crash-safe 头；
- OffsetSkipList 在同一个 mempool 里再拉一条链表，头指针写进池子的头，计数单独记。

返回给 MemTable 的对象是一个 proxy。插入转给主 rep 的 range del 插入，Contains 转给主 rep 的对应根或链，GetIterator 转给主 rep 的对应迭代器，ApproximateNumEntries 报主 rep 的 range del 计数。ApproximateMemoryUsage 报零——内存本来就在主 rep 的池子里，一笔账不能记两遍。MarkReadOnly、MarkFlushed 这类生命周期通知只发给主 rep，proxy 不参与。

![图 2：现在，一个池子、一个文件](image/range-delete/fig2-after.png)

图 2：现在，一个池子、一个文件。

纲举目张。memtable 的 Range Delete 从此是 rep 的普通内容：它能当 log index，能被 ConvertToSST 写进文件，能随池子一起被恢复。flush 侧随之只改一处资格判断：ConvertToSST 的资格只剩 support_convert_to_sst_ 一项，不再要求 range del 表为空。

表回了池子，只解决了资格。它写进去是什么形态、落盘的边界与账、崩了怎么恢复、事务怎么重放，仍要在同一条路上逐段走通。这四段不是四件新冒出来的事，是同一个决定的四个侧面。先看写入。

## 三、hint 归谁，value 存什么

第二个 rep 对象一直都在，写入路径上第一件要划清的事，就是 hint。

hint 是写者从主 rep 借来的一块缓冲：Add 时借出，FinishHint 时归还。归还的对象只有一个，就是主 rep。可 Range Delete 有自己的 rep 对象——从前是旁挂的 SkipList，现在是主 rep 上的 proxy。无论哪一个，都是第二个对象。Add 按“谁插入就传给谁”的老写法，把写者借来的同一块 hint 也交给了它。那时，同一块 hint 槽，两个 rep 各按自己的类型读写。SkipList 放的是 Splice，主 rep 放的是自己的 token；双方都把对方的指针当成自己的。主 rep 是 CSPP 或 OffsetSkipList 时，hint 里装着主 rep 的 token，再交给 Range Delete 的 SkipList，就是 SIGSEGV。

毛病不在 hint 本身，在归属没划清。hint 里放的是 point key 写者的 token。Range Delete 不是主 rep 的 point key 插入，没有资格借，也不该还。做法只有一条：hint 只交给主 rep，Range Delete 一律走无 hint 的插入。串行路径，`table == table_` 才带 hint；并发路径，`table != table_` 就改走无 hint 的插入。两处写的是同一条规则。这条规则用 24 种组合验证：两种 rep，三种 value 形态（内存中的 value、short 与 plain 两种 WAL 引用），`token_use_idle` 两种取值，串行与并发两条插入路径，共 24 种组合。每批写入都把 Put、DeleteRange、Put 交错排开。

hint 解决的是“谁借”，value 解决的是“存什么”。旧代码给 Range Delete 留了一行特判：value 被强制换回真实字节。原因很直白：那张 SkipList 只能存内存中的 value。现在 range del 表住在主 rep 的池子里，和 point key 接受同一种 value 形态。这一行必须删掉。在 [log-index 模式](CSPP-MemTable#三memtable_as_log_index) 下，tombstone 的 end key 也是一个 WAL 引用，不是常驻内存的字节。

value 成了引用，落盘时就要把引用还原成字节。写入这一段落定，接着看落盘。

## 四、落盘的两样：边界与账

ConvertToSST 要把 memtable 的 mempool 变成文件。两样东西先定下来：边界与账。边界决定文件覆盖哪些键，账决定文件怎么被读端和 compaction 使用。

### 1. 边界：end key 排他，visible 以 pubseq 为界

第一件事是把 WAL 引用映射成字节。flush 时，这些映射在写入时已经建好；恢复时映射要重建，留到下一节。映射到位，才读得出 end key、算得出文件边界。边界看 end key：它是排他的 user key，转成内部键时带最大序号。只有 visible tombstone 参与边界——visible 以 pubseq（publish sequence）为界。

### 2. 口径：visible 求准，物理认误差

字节还原的路定了，计数的口径也要定。这笔账不是实现细节，是设计决策。原则只有一条：尽可能便宜，尽力保住关键信息。pubseq 遮蔽让物理计数大于 visible 计数，这个差认了。落到两类条目上，是两种算法。

**（1）Range Delete 求准。** 它条目少，flush 用插入时记下的计数，恢复时沿根或链按 pubseq 数一遍，都便宜。flush 时 memtable 的内容全部可见，插入计数就是文件里的可见计数；恢复的池子可能停在 pubseq，才要沿根或链数。给的就是 visible tombstone 的准确计数：被 pubseq 挡住的本就不在可见范围内，不数它。

**（2）point key 认误差。** pubseq 是恢复信任的发布边界；seqno 大于它的条目，恢复时不可见。可 stats 是在插入时加一的：写者把条目挂进池子，随后给自己的 stats 加一，加的时候不问 pubseq。崩溃若停在发布边界之前，条目可能已经进了池子，stats 也可能已经加过，pubseq 却没有覆盖它。恢复看到的就是这样一本账：池子里的条目多于 visible 的条目；stats 的总数也可能多出其中已记账的条目。

多出的是哪几笔，stats 上分不出来。它只有按写者、按 WAL 的计数，没有逐条的 seqno；pubseq 还可能切在一个 WAL 中间，按 WAL 也减不干净。要知道哪一笔越过了 pubseq，只能回池子逐条看。point key 多，逐条看等于把整个池子扫一遍，恢复的主路径不该为一次计数付这个价。Range Delete 的条目少，沿根或链走一遍，迭代器按 pubseq 过滤，代价可忽略——这个计数不走 stats。于是同一个池子里，两个数的口径不同：num_range_deletions 是 visible 的准确计数，num_entries 是物理计数。

![图 3：同一个池子，两本账](image/range-delete/fig3-accounts.png)

图 3：同一个池子，两本账。

**（3）误差可接受，只在崩溃路径支付。** stats 可以不准。这不是数据损坏，是可接受的误差，是设计决策。物理计数答的是“写进池子多少条”，visible 计数答的是“现在看得见多少条”。正常运行，flush 时 memtable 的内容全部可见，两个数相等；只有崩溃恢复，pubseq 之外的在途条目才会让物理计数大于 visible 计数。可见性由 pubseq 决定，不由 stats 决定：多记的条目不会因此可见，该可见的条目也不会因此消失。stats 不是数据本身；统计错了，数据还是数据。这笔误差只落在物理计数上；Range Delete 另有按 visible 数准的 num_range_deletions，不受影响。

这笔误差只在崩溃这条路上支付，几乎无感知：它不随池子大小增长，只以崩溃瞬间尚未发布的写入为界。要抹平它，stats 就得细到能按 pubseq 切开；否则恢复时只能把整个池子扫一遍。前者给每一次写加一笔细账，后者拖慢每一次恢复。接受这笔误差，换来的是常态下的巨大收益：写路径上的计数始终是 TLS 自增，不碰共享原子；恢复时 stats 只是沿链加总，不必为 point key 扫池子。池子越大、写者越多，收益越大。

**（4）其余字段照物理口径。** 谁拿 num_entries 去和可见条目对账，会对不上；对不上不是账错了，是问错了。stats 里的 num_deletions（point delete 的计数）、num_user_keys、raw_key_size、raw_value_size 等也是物理量；恢复转换时只把 Range Delete 的 visible 计数并进 TableProperties 的 num_deletions，不去修正其余字段。

### 3. 记账：stats 跟着写者，文件账在转换处翻译

写入时要记的流水账，不能只放在 MemTable 的原子变量里。原因有两层。其一，崩溃之后，MemTable 对象没了，只剩池子文件。账必须记在池子里，才能跟着池子一起恢复。其二，写入是多线程并发的。一把共享计数器，所有写者抢同一条 cache line，每插一条就弹一次。计数不该成为开销。

于是每个 FileMmap 写者 TLS 在池子里占一块固定的 stats。写者只改自己那一块，计数全是普通自增，不碰共享原子变量。写者有多少、何时来，事先不知道。块不做定长数组，每块自带 next，首次使用时用 CAS 挂进池子头的一条链。FileMmap 的块不回收；写者退出，它那一笔仍留在池子里。flush 时写者 token 还在，沿 token 把各 WAL 的计数与字节加总，写进池子头。恢复时 token 已随进程消失，只能沿这条链把整本账加回来：num_entries、字节数、各 WAL 的计数等，一次到手。链就是给恢复留的索引。

精确的 user key 计数也记在这块 stats 上。只有新键才加一：CSPP 在主根上插入新键时加，OffsetSkipList 在非 range del 链上插入新键时加。重复版本走 duplicate 路径，不加；Range Delete 走 range del 根或 range del 链，也不加。flush 时沿 token、恢复时沿链，把总数写进池子头，不靠 TableProperties。这个精确，是池子里的精确：pubseq 之外的新键也算进去；它服务的是索引与内存布局，不是可见视图。

计数之后是记账。写进文件的第一笔账，是 TableProperties。这条 flush 路径不再绕道 BuildTable，这些字段就得由 memtable 自己填。上游的字段名有一处错位：MemTable 的 num_deletes 不含 Range Delete，TableProperties 的 num_deletions 含；照名字抄，账就少一笔。flush 侧翻译一次：

```
num_range_deletions = memtable->num_range_deletes()
num_deletions       = memtable->num_deletes() + memtable->num_range_deletes()
```

名字为什么错位，放在文末吐槽节；这里只要把数填对。

恢复路径的账同样如此：转换前，先把 visible tombstone 的计数并进 num_deletions；point delete 的部分来自 stats，仍是物理计数。转出来的文件里，tombstone 与 point key 同处一个池、同一个文件。TableProperties 里有计数，池子的头里有根或链头。

内存的账同样只有一本。proxy 报零，主 rep 报整个池子。ShouldFlushNow 只在 range del 表非空时才去问它的内存占用，空表不碰，proxy 的零也不重复计。一个池子，一本账，这是能对上的前提。

崩溃也要照顾这条链。WAL 槽位发布之前，先把这条 entry 记进写者自己的 stats 槽；恢复信任每个已发布的槽位都带着自己的统计。顺序反了，恢复出来的 WAL 账就少一笔。崩溃打断一次在途插入，num_entries 也可能差一条。

![图 4：TLS stats 与 WAL 槽位](image/range-delete/fig4-stats.png)

图 4：TLS stats 与 WAL 槽位。

文件写出来了，还要经得起一次崩溃。

## 五、崩溃之后，池子还在

crash-safe 恢复的实质是：进程崩溃后，把留在文件里的 mempool 直接转成 SST，只重放 WAL 的尾巴。Range Delete 住进了池子，转换时自然随池子一起落盘。恢复时先沿 stats 链把各写者的计数加总——这一步不按 pubseq 过滤，得到的是物理账；再从池子头取回根或链头，沿它数一遍 visible tombstone，得到 Range Delete 的准确计数。计数大于零时，把池子头记录的每个 WAL 重新映射进来，解出 WAL 引用的 end key。其后的转换与 flush 同一步，计数与边界写进文件元数据。

![图 5：崩溃恢复流程](image/range-delete/fig5-recovery.png)

图 5：崩溃恢复流程。

此后这个文件被当作 SST 打开。Range Delete 的计数（num_range_deletions）从 TableProperties 取，根或链头从文件头取，两边必须“同在或同无”。这个计数大于零，才去取 rep 的迭代器；迭代器非空，才构造 FragmentedRangeTombstoneList。没有 tombstone 的文件，不做这笔无用功。若这个计数把 pubseq 之外的 tombstone 也算进来，就会大于零而可见 tombstone 为零，读端白取一次迭代器；Range Delete 少，数准的价钱低，没有理由留这个不准。文档里那句“DeleteRange is not covered”随之更新为“DeleteRange is covered”：旧话属于 BuildTable 时代，时代变了，话不能不变。

文件这一程走通了，还剩一程：write batch 怎么变成 memtable。

## 六、重放缺一条 DeleteRange

prepared transaction 崩溃后要重建：把 write batch 通过事务接口重放一遍，再提交。可事务接口没有 DeleteRange。默认实现直接返回 DeleteRangeCF not implemented；重放到这条记录就中止，Range Delete 前面的 point key 进了重放 batch，后面的没走到，这条记录本身也不在。上层把这个错误传回去，恢复失败。而提交，恰恰是从这份重放喂给 memtable 的。

补法不是给事务接口加方法，是在重放包装的那个 batch 上直接写 DeleteRange。其他回调（PutCF、DeleteCF）调用 txn_ 的 Put、Delete，记录的还是这个 batch；DeleteRange 没有对应方法，就直接写这个 batch。补完，prepared transaction 里持有 Range Delete 的场景，才真正走完“准备—崩溃—恢复—提交”的全程。

路通到底了，可通不等于对。

## 七、组合按轴铺开

这类设计最容易翻车的地方，不在主路径，在组合。任何一条组合轴上少走一个分支，都会在线上变成偶发故障——丢 Range Delete、计数不对、边界不对，甚至崩溃。所以验证按轴铺开，而不是按例子铺开。

转换侧先钉边界。只有一条 tombstone 的 memtable：文件要带上它，被它盖住的行也在文件里，读端要据此建出 tombstone 列表，把这批行藏住；pubseq 之外的 tombstone：既不计数，也不许撑大文件边界；只有 tombstone、没有 point key 的 memtable：文件边界就是 tombstone 自己的边界。重叠与重复的 tombstone 也在其中——同一 user key 的两个条目，计数、属性、遮蔽关系都要对。

OffsetSkipList 那一路还多一条：它现在走转换，不走 BuildTable。转出来的文件必须以池子自己的头开始。头只能有一个，若在池子前面另写一个，文件里就会出现第二个 magic，文件也比池子长出一个头。这条由测试直接比对文件头。

长 end key 的起止各是 66 字节：两字节前缀，加 64 字节主体。覆盖 CSPP 与 OffsetSkipList、plain 与 short 两种 WAL 引用格式，共四种配置。子进程写完直接 `_exit`；父进程重开时必须发生持久化 memtable 的转换，end key 是排他的，计数为一，重开之后仍然正确。

该准的计数，也在这里收口。同样的 user key、第二个版本、一个 delete、一条 Range Delete，走两种 rep、两种转换方式、atomic flush 开与关，共八种组合，再从转换后的文件头里读回精确 user key 计数——计数不是口头承诺，是从文件里读出来的。

## 八、支持到哪里为止

验证走的是画得出的组合；组合之外还有边界。三件事必须说清楚，免得把“支持”读成“全能”。

**1. 崩溃。** crash-safe 覆盖的是进程崩溃，不是掉电；落盘语义没有因为这次设计挪动一分。

**2. 契约有边界。** 接口只负责让 Range Delete 住进池子，不替 rep 保证持久化。一个新的 rep 要实现 range del 表，仍得自己把根或链头写进池子头、把计数带进文件属性、把 WAL 引用解码成 end key；这条契约写在测试里，不写在默认实现里：默认实现只是返回空。

**3. 旧路是兼容。** 旧路继续存在，不是技术债，是兼容性：不实现这条契约的 rep，不该被强迫接受；接受了却做不到持久化、计数、解码这三件事的，更不该硬上。

## 结语

一个数据结构该不该上快路，应该由池子决定，不该由写入类型决定。Range Delete 从“外来户”变成池子的普通成员之后，存储与转换不再为它单开一条路径；写入的 hint、重放的 DeleteRange，是接口边界上剩下的两处特殊处理。能不能走 crash-safe 转换，只有一个分支：rep 不接受契约时，退回原来的路。

扫帚不到，灰尘照例不会自己跑掉。例外要在根上消除，不能在下游一处一处地擦。

## 吐槽：上游的账

这不是设计，是旧账。同一个 memtable 里，num_entries 含 Range Delete，num_deletes 不含；到了文件里，按上游口径，num_deletions 含 Range Delete（ToplingZipTable 例外，只记 num_range_deletions），num_entries 的最终值也含。名字与口径的错位，主要在 deletion 这一对上：memtable 的 num_deletes 只数 point delete，文件里的 num_deletions 连 Range Delete 一起数；flush 照名字抄，就少一笔。中途还有一层：TableProperties 的 num_entries 在个别 builder 里先只数 point key，到 Finish 才把 num_range_deletions 加回来——SimpleTopTable 就是这样；最终口径一样，中途的值不一样。

这是上游 RocksDB 留下的历史账。这几个旧字段的名字和口径，不是为 Range Delete 设计的；后来补上 Range Delete，只能在旧账上打补丁。它不造成数据错误：这些数不参与定位 key，读路径不靠 num_entries 找数据；但名字不一致会制造混乱，抄错一处，统计和 compaction 的估算就偏。num_range_deletions 例外，它管着 tombstone 列表建不建，必须准。

为了兼容，ToplingDB 不改上游的字段名，也不改最终口径；只在 flush 与恢复的边界上翻译一次。名不改，数在边界上校正——将错就错，错的是名，不是数。

## 相关文档

- [MemTable Crash-Safe Recovery](Crash-Safe-Recovery)
- [LSM 之 SST 与 WAL 共享存储空间](CSPP-MemTable#三memtable_as_log_index)
- [ToplingDB CSPP MemTable 设计精要](CSPP-MemTable)
- [读侧无等待与 Crash-Safe 的同构性](Wait-Free-Reads-and-Crash-Safe)
- [ToplingDB CSPP Trie 设计解析](Crash-Safe-Parallel-Patricia)
- [ToplingDB 省略 L0 Flush](https://github.com/topling/toplingdb/wiki/Omit-L0-Flush)
- [零代码修改从 RocksDB 迁移到 ToplingDB](Easy-Migrate-Without-Code-Change)
- [ToplingDB 源码](https://github.com/topling/toplingdb)
