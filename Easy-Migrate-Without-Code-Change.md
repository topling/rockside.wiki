# ToplingDB Easy Migrate 配置查找的命名空间解析

## 一、背景：ToplingDB 的两种使用方式

### 1.1 全功能 SidePluginRepo

ToplingDB 从 RocksDB fork 而来。为了降低开发成本、避免生态分裂、与 RocksDB 社区共同繁荣，ToplingDB 尽可能最小化对 RocksDB 代码的修改。为此 ToplingDB 设计了"旁路插件化"（Side Plugin）体系，通过 Factory/Product 类的动态注入机制引入第三方实现，将新增代码放在 RocksDB 原有代码之外。其设计动机和架构思路在 [Wiki: Motivation To Solution](https://github.com/topling/rockside/wiki/Motivation-To-Solution) 中有详细阐述。

一个典型的配置文件（如 [mytopling.json](https://github.com/topling/rockside/blob/main/sample-conf/mytopling.json)）包含了数十个模块的定义：

- **插件注册**：通过 `PluginFactory<Product>` 模板类和 `ROCKSDB_FACTORY_REG` 宏注册自定义 Comparator、TableFactory、MemTableRepFactory、MergeOperator、CompactionFilter 等，详见 [Wiki: AnyPlugin](https://github.com/topling/rockside/wiki/AnyPlugin) 和 [Wiki: CompactionFilterFactory-As-SidePlugin](https://github.com/topling/rockside/wiki/CompactionFilterFactory-As-SidePlugin)
- **高级存储引擎**：[CSPP MemTable](https://github.com/topling/rockside/wiki/ToplingCSPPMemTab)（Crash Safe Parallel Patricia Trie，写并发性能超过 SkipList 30 倍）、[ToplingZipTable](https://github.com/topling/rockside/wiki/ToplingZipTable)（CO-Index + PA-Zip 实现内存高压缩）、[SingleFastTable](https://github.com/topling/rockside/wiki/SingleFastTable)（零压缩、最高性能）、[DispatcherTable](https://github.com/topling/rockside/wiki#25-dispatchertable)（LSM 各层可配置不同的 TableFactory）
- **分布式 Compact**：通过 DcompactEtcd 将 compaction 卸载到远程 workers，详见 [Wiki: Distributed Compaction](https://github.com/topling/rockside/wiki/Distributed-Compaction)
- **进程内嵌 WebView**：内置 HTTP 服务器，提供可观测性 Dashboard，详见 [Wiki: WebView](https://github.com/topling/rockside/wiki/WebView)
- **Prometheus 监控**：Statistics 模块支持 Prometheus 指标暴露，可接入 Grafana Dashboard，详见 [Wiki: Grafana 展示](https://github.com/topling/rockside/wiki/grafana%E5%B1%95%E7%A4%BAtoplingdb%E8%BF%90%E8%A1%8C%E6%8C%87%E6%A0%87-%E6%89%8B%E5%8A%A8%E9%85%8D%E7%BD%AE)
- **在线热更新**：通过 WebView 的 `/db/strings` 接口可以直接更新 DBOptions/CFOptions，[Dyna MemTable](https://github.com/topling/rockside/wiki/Online-Change-Options) 可在 SkipList 和 CSPP 之间动态切换，无需重启进程
- **配置模板**：通过 `${var}` 引用和 `${template}` 继承，复用配置片段，详见 [Wiki: Template Object](https://github.com/topling/rockside/wiki/Template-Object)

这是 ToplingDB 功能最完整的使用方式，需要编写一个结构完整的配置文件，理解 SidePluginRepo 的插件注册机制，了解 ToplingDB 特有组件的参数含义。对于已经使用 RocksDB 的用户来说，有一定的迁移成本。从零开始的完整教程可以参考 [Wiki: 101 - 从零开始使用 ToplingDB](https://github.com/topling/rockside/wiki/101)。

### 1.2 Easy Migrate 路径

为了降低迁移成本，ToplingDB 引入了环境变量 **`TOPLINGDB_EASY_MIGRATE_CONF`**。

用户只需设置这个环境变量指向一个 JSON 文件，然后**不需要修改任何应用程序代码**，原有的 `DB::Open()` 调用就能自动获得 ToplingDB 的性能改进——CSPP MemTable、ToplingZipTable、DispatcherTable 等核心优化。

```bash
export TOPLINGDB_EASY_MIGRATE_CONF=/path/to/easy_conf.json
```

这个 easy conf 文件的格式与全功能 SidePluginRepo 配置文件完全相同，只设环境变量即可生效，对应用程序透明。

### 1.3 两种方式的权衡

| 维度 | Easy Migrate (TOPLINGDB_EASY_MIGRATE_CONF) | 全功能 SidePluginRepo |
|------|--------------------------------------------|----------------------|
| **迁移成本** | 较低，只设一个环境变量 | 需要修改 Open/Close 代码，见 [Wiki: 101](https://github.com/topling/rockside/wiki/101) |
| **性能收益** | 核心性能改进 | 全部性能改进（含分布式 Compact 等） |
| **WebView 可观测性** | 无 | [进程内嵌 HTTP Dashboard](https://github.com/topling/rockside/wiki/WebView) |
| **Prometheus 监控** | 无 | [完整的统计指标暴露](https://github.com/topling/rockside/wiki/grafana%E5%B1%95%E7%A4%BAtoplingdb%E8%BF%90%E8%A1%8C%E6%8C%87%E6%A0%87-%E6%89%8B%E5%8A%A8%E9%85%8D%E7%BD%AE)，可接入 Grafana |
| **在线热更新** | 无 | [支持运行时动态调整配置](https://github.com/topling/rockside/wiki/Online-Change-Options) |
| **分布式 Compact** | 无 | [支持 compaction 卸载到 workers](https://github.com/topling/rockside/wiki/Distributed-Compaction) |
| **适用场景** | 简单迁移，快速验证 | 生产环境的全部功能需求 |

**Easy Migrate 是起点，不是终点。** 用户可以先走 Easy Migrate 路径快速获得性能提升，在运维中逐步过渡到全功能 SidePluginRepo。对于复杂的已有 Open DB 代码（如 flink 的 rocksdb state backend），[Wiki: Migrate Complex Open DB Code](https://github.com/topling/rockside/wiki/Migrate-Complex-Open-DB-Code) 提供了通过 `SidePluginRepo::Put`/`Get` 接口注入现有对象、再通过 `ImportAutoFile` 增量覆盖配置的平滑迁移方案。

---

## 二、Easy Migrate 的配置

Easy Migrate 的配置文件与全功能 SidePluginRepo 是完全相同的格式。事实上，同一个配置文件既可以作为 Easy Migrate 的配置通过环境变量加载，也可以在完整 SidePluginRepo 中通过 API 加载——两者的文件格式没有任何区别，区别仅在于加载后用户代码能触达的功能集不同。

配置中的 DBOptions/CFOptions 部分同样可以引用配置文件中定义的其他组件（如插件），格式参考 [`sample-conf/`](https://github.com/topling/rockside/tree/main/sample-conf) 目录中的 `db_bench_*.yaml` 文件（支持 JSON/YAML 双格式，详见 [Wiki: Yaml File](https://github.com/topling/rockside/wiki/Yaml-File)）。

示例：

```json
{
  "DBOptions": {
    "default": {
      "max_background_compactions": 32,
      "max_subcompactions": 1,
      "max_background_flushes": 2,
      "db_write_buffer_size": "2560M",
      "max_total_wal_size": "5G",
      "allow_mmap_reads": false,
      "manual_wal_flush": true,
      "two_write_queues": true
    }
  },
  "CFOptions": {
    "default": {
      "num_levels": 7,
      "write_buffer_size": "2560M",
      "max_write_buffer_number": 4,
      "target_file_size_base": "32M",
      "level_compaction_dynamic_level_bytes": true,
      "disable_auto_compactions": true
    }
  }
}
```

在这个配置文件中，`"default"` 是一个 key，对应着"配置名"——即要查找的配置的名称。如果用户只需要一份全局配置而不关心多实例区分，最简单的配置就是 DBOptions 和 CFOptions 各一个 `default`——仅此而已。例如 Sui 区块链项目中 ToplingDB 的配置，就只有 [DBOptions/CFOptions 各一个 `default`](https://github.com/rockeet/sui/blob/use-toplingdb/crates/typed-store/config/topling_sui.yaml)，没有任何额外的命名空间层级。

但这里有一个根本问题：

**当一台机器上运行多个不同的 DB 实例时，如何让它们使用不同的配置？**

答案就在命名空间解析机制中。

---

## 三、命名空间解析解决的问题

### 3.1 问题场景

假设同一台机器上运行着三个 DB 实例：

```
/data/order/prod/orders/db
/data/order/prod/items/db
/data/analytics/prod/metrics/db
```

它们有不同的工作负载：

- `orders/db`：写量大，需要更快的 MemTable 和更多的后台线程
- `items/db`：读多写少，需要更快的 SST
- `metrics/db`：批量导入，对写入延迟不敏感

在传统的 RocksDB 中，如果要区分配置，需要在应用层做判断，根据不同的 dbpath 构造不同的 `DBOptions`。而在 Easy Migrate 下，配置文件是全局的，所有 DB 实例从同一个 Repo 中查找配置。

这就需要一种机制，让不同路径的 DB 实例能从同一个配置文件中找到属于自己的那份配置。

这里有一个极强的约束：用户代码不做任何修改。这意味着 Easy Migrate 无法从应用程序获取数据库的角色、用途、优先级等任何额外语义信息——唯一能拿到的，就是 `DB::Open()` 调用中天然携带的 db 路径和 ColumnFamily 名称。但反过来看，db 路径本身就是一个天然携带丰富信息的逻辑结构：从根目录开始，机器名、集群标识、业务线、环境（prod/staging）、实例名，层层嵌套，每一层都是一个天然的配置维度。问题转化为：如何用仅有的 db 路径这一条信息，表达出所有这些层级的配置意图。

### 3.2 核心思路：路径即命名空间

答案就是把数据库路径看作编程语言中的命名空间。

在 C++ 中，全限定名是从最外层到最内层的：

```cpp
::com::company::project::func   // 全限定名，最左边 :: 是全局作用域
```

当需要从最精确到最不精确地匹配时，逐级去掉最左边的分量：

```
::com::company::project::func   最精确（对应绝对路径 / 开头）
com::company::project::func     去掉全局作用域 ::
company::project::func          去掉 com
project::func                   去掉 company
func                            只剩函数名，最不精确
```

这和路径的匹配如出一辙：路径 `/data/order/prod/orders/db` 从左侧逐级剥离，得到 `data/order/prod/orders/db`、`order/prod/orders/db`、`prod/orders/db`、`orders/db`、`db`，逐级向外退却。

将路径的每一段映射为一个命名空间层级。例如 `/data/order/prod/orders/db` 中，`data` 是最外层，`order` 和 `prod` 是嵌套的中间层，`orders/db` 是最内层的"实体名"。

配置查找就从最精确的 `/data/order/prod/orders/db` 开始，逐级向外退却，直到找到匹配的配置。

### 3.3 具体的查找规则

给定一个路径，查找过程是**从左侧逐级剥离路径分量**——每次去掉一个最左边的分量（包括根目录 `/`）。

对于 `/data/order/prod/orders/db`：

```
/data/order/prod/orders/db   第 1 步：全路径（最精确）
data/order/prod/orders/db    第 2 步：去掉根目录 /
order/prod/orders/db         第 3 步：去掉 data
prod/orders/db               第 4 步：去掉 order
orders/db                    第 5 步：去掉 prod
db                           第 6 步：只剩 basename
"default"                    第 7 步：以上都不匹配时的最终兜底
```

为什么是从左侧剥，而不是从右侧（像 `parent_path()` 那样）？

**因为左侧是外层命名空间，右侧是内层（实体）。** 在命名空间解析中，全限定名 `::com::company::project::Table` 的最左边 `::` 是全局作用域，对应绝对路径的 `/`；`Table` 是实体。从全限定名退到全局范围，是逐级去掉最左边的分量。如果从右边剥，第一步就去掉了实体名 `Table`，后面拿的路径前缀去当配置 key 就没有意义了。

---

## 四、配置的完备性

### 4.1 任意层级均可配置

路径有多少层，命名空间就有多少级。配置可以在任意一个层级上定义。查找总是从最精确的开始，一旦命中就停止。

假设定义了这些配置：

```json
{
  "CFOptions": {
    "orders/db": {
      "write_buffer_size": "2560M",
      "max_write_buffer_number": 4
    },
    "prod/orders/db": {
      "max_background_compactions": 8
    }
  }
}
```

追踪 `/data/order/prod/orders/db` 的 DBOptions 查找：

```
第 1 步：/data/order/prod/orders/db    ×
第 2 步：data/order/prod/orders/db     ×
第 3 步：order/prod/orders/db          ×    （repo 中无此 key）
第 4 步：prod/orders/db                ✓   命中 max_background_compactions=8
```

查找在此停止。`orders/db` 级别的 `write_buffer_size` 不会被匹配到，因为查找在 `prod/orders/db` 就已经停下了。

### 4.2 Shadow 机制

Shadow 是指内部（更精确的）命名空间的配置阻断外部（较不精确的）配置传播的能力。

假设有一个全局配置定义在 `orders/db` 级别：

```json
{
  "CFOptions": {
    "orders/db": {
      "write_buffer_size": "256M",
      "max_write_buffer_number": 4
    }
  }
}
```

现在有一个路径为 `/data/sensitive/audit/orders` 的实例，审计要求完全禁用后台 compaction。只需在更精确的位置定义配置：

```json
{
  "CFOptions": {
    "orders/db": {
      "write_buffer_size": "256M",
      "max_write_buffer_number": 4
    },
    "sensitive/audit/orders": {
      "disable_auto_compactions": true
    }
  }
}
```

查找 `/data/sensitive/audit/orders` 的配置：

```
/data/sensitive/audit/orders    ×
sensitive/audit/orders          ✓ 命中 disable_auto_compactions=true
```

`orders/db` 级别的配置根本不会被看到。这就是 shadow——内部作用域 shadow 了外部作用域。

### 4.3 完备性定理

对于任意一个 DB 路径，其命名空间解析的查找空间覆盖了所有精度的配置表达。以 `/data/order/prod/orders/db` 为例，路径被分解为根 `/` 和 5 个分量，查找逐级退却：

```
步骤  配置 key
──────────────────────────────
  1   /data/order/prod/orders/db    ← 全路径（最精确）
  2   data/order/prod/orders/db     ← 去掉根目录 /
  3   order/prod/orders/db          ← 去掉 data
  4   prod/orders/db                ← 去掉 order
  5   orders/db                     ← 去掉 prod
  6   db                            ← 只剩 basename（最不精确）
  7   "default"                     ← 最终兜底
```

每一级都可以独立配置。ColumnFamily 在此基础上增加了 CF 名称维度，通过 `prefix:cf_name` → `prefix:default`（仅当 cf_name 不是 "default" 时）的两级回退，实现了从最精确（特定路径 + 特定 CF）到最通用（裸 "default"）的完整覆盖。

这意味着：**任何精度级别的配置需求，都可以在这个框架中表达。**

---

## 五、ColumnFamily 的查找

ColumnFamily 的配置查找比 DBOptions 多一个维度：CF 的名称。

对某个 CF 名为 `mycf` 的 ColumnFamily，查找分两级，每级内部先走路径前缀、再尝试裸名（不带路径前缀）：

**第一级：带 CF 名的配置**

依次尝试所有路径前缀加上 `:mycf` 后缀，最后尝试裸 `mycf`：

```
/data/order/prod/orders/db:mycf
data/order/prod/orders/db:mycf
order/prod/orders/db:mycf
prod/orders/db:mycf
orders/db:mycf
db:mycf
mycf                              ← 裸名兜底
```

**第二级：default 配置**

如果第一级无一命中，且 `mycf ≠ "default"`，则用同样的方式查找 `default`：

```
/data/order/prod/orders/db:default
data/order/prod/orders/db:default
order/prod/orders/db:default
prod/orders/db:default
orders/db:default
db:default
default                           ← 裸名兜底
```

当 CF 名字本身就是 "default" 时，第一级已经覆盖了所有情况，不需要进入第二级。

这样设计允许非常精细的控制粒度——可以为一个特定路径下的特定 CF 定制参数，也可以让所有 CF 共享同一份 default 配置。

ColumnFamily 的动态创建和删除在完整 SidePluginRepo 中也有完善的支持，详见 [Wiki: Dynamic Create Drop ColumnFamily](https://github.com/topling/rockside/wiki/Dynamic-Create-Drop-ColumnFamily)。

---

## 六、"default" 的特殊处理

### 6.1 一个小陷阱

"default" 这个名字一个有意思的问题：它既是兜底配置的名字，又可能是一个真实的 DB 路径名或 ColumnFamily 名。比如一个实例的 dbpath 可能就是 `/data/prod/default`，或者 DB 的默认 ColumnFamily（名字就是"default"）。

此时，"default" 已经在命名空间遍历中被当作合法名称尝试过了。如果再重复一次兜底查找，就是纯粹的浪费——尽管结果等效，但这种重复意味着命名的语义被不必要地模糊了。

### 6.2 如何避免

解决思路是对 DB 端和 CF 端分别做一次判断：如果路径最后一段或 CF 名已经是 "default"，就跳过后续的兜底 fallback，不再重复查找。

这样，无论用户的命名是什么，查找链都只走必要的路径，没有冗余步骤。

### 6.3 启示

任何回退机制中，sentinel 值都可能与输入值空间有交集。设计时需要考虑这个交集。"default" 的双重身份提醒我们：**fallback sentinel 也是一个合法的输入值，去重不是优化，而是正确性的一部分。**

---

## 七、使用场景详解

### 7.1 基础场景：所有实例共享同一配置

如果尚在试验阶段或所有实例负载相似，只需定义 "default"：

```json
{
  "DBOptions": {
    "default": {
      "max_background_compactions": 8,
      "db_write_buffer_size": "2560M"
    }
  },
  "CFOptions": {
    "default": {
      "write_buffer_size": "2560M",
      "max_write_buffer_number": 4
    }
  }
}
```

所有 DB 实例都匹配到 "default"，所有 CF 都匹配到 "default"。这是迁移代价较低的方式：用户只需要写一份配置，设一个环境变量，重启即可。

### 7.2 按实例名区分

当需要为不同的表定制配置时，在 basename 级别定义：

```json
{
  "CFOptions": {
    "default": {
      "write_buffer_size": "256M",
      "max_write_buffer_number": 4
    },
    "orders/db": {
      "write_buffer_size": "5120M",
      "max_write_buffer_number": 6
    },
    "items/db": {
      "target_file_size_base": "64M"
    }
  }
}
```

- `/data/any/prefix/orders/db` → 匹配 `orders/db`，获得更大的 MemTable 和更多 flush 并发
- `/data/any/prefix/items/db` → 匹配 `items/db`，获得更大的 SST 文件
- 其他所有实例 → 匹配 `default`，使用标准的 256M MemTable

### 7.3 按路径前缀分组

对于更复杂的部署，可以在中间层级共享配置，实现集群/业务线级别的差异化。假设 DB 路径按业务线组织：

```
/data/order/db/orders/db
/data/order/db/items/db
/data/analytics/db/metrics/db
```

在 `order/db` 这个中间层级定义配置，该业务线下所有实例都能命中：

```json
{
  "CFOptions": {
    "order/db/orders/db": {
      "max_background_compactions": 16,
      "level_compaction_dynamic_level_bytes": false
    },
    "order/db/items/db": {
      "max_background_compactions": 4
    },
    "analytics/db/metrics/db": {
      "disable_auto_compactions": true,
      "level_compaction_dynamic_level_bytes": false
    }
  }
}
```

- `/data/order/db/orders/db` 的查找链中会命中 `order/db/orders/db`
- `/data/order/db/items/db` 的查找链中会命中 `order/db/items/db`
- `/data/analytics/db/metrics/db` 的查找链中会命中 `analytics/db/metrics/db`

这样不同业务线的实例使用不同的配置，配置集中管理，修改一个 JSON 文件即可影响所有对应的实例。

### 7.4 Sentinel 隔离

某审计实例要求完全禁用后台 compaction，且不使用任何继承来的配置：

```json
{
  "CFOptions": {
    "compliance/audit/db": {
      "disable_auto_compactions": true,
      "level_compaction_dynamic_level_bytes": true
    }
  }
}
```

这个实例会在第一步 `/data/compliance/audit/db` 没匹配到，但在第二步 `compliance/audit/db` 匹配到配置，后续所有更外层的配置都不会被看到。这就实现了完全的配置隔离。

### 7.5 显式排除

有些时候，用户希望某个 DB 或 CF 完全不受 Easy Migrate 配置的影响——应用程序中已经通过代码设置了期望的参数，不希望被配置文件覆盖。

利用命名空间解析"命中即停止"的规则，在适当的层级定义一个空对象 `{}`即可：

```json
{
  "DBOptions": {
    "special/db": {},
    "default": {
      "max_background_compactions": 8
    }
  },
  "CFOptions": {
    "special/db:mycf": {},
    "default": {
      "write_buffer_size": "256M"
    }
  }
}
```

对于路径为 `/data/special/db` 的实例，查找链走到 `special/db` 即命中，空对象不覆盖任何参数，DB 完全使用应用程序代码中设置的原始值。该 DB 下的 CF `mycf` 同理——`special/db:mycf` 命中空对象，不会 fallback 到外层 `default` 中定义的配置。

这本质上是 Sentinel 隔离的一个特例——用空对象充当"阻断器"，在不引入新参数的前提下完成隔离。

---

## 八、局限性与迁移路径

### 8.1 Easy Migrate 的局限性

Easy Migrate 路径下用户代码没有修改，仍然只是调用 `DB::Open()`，因此无法触达那些需要额外 API 调用的功能：

**无 WebView 可观测性**

完整 [SidePluginRepo 内置了 WebView](https://github.com/topling/rockside/wiki/WebView)，通过浏览器可以直接查看：

- 每个 CF 的实时状态（SST 文件数、pending compaction 字节数等）
- 各个插件的配置细节
- 各 Level Compact 状态的[可视化图标](https://github.com/topling/rockside/wiki/Compaction-Icons)展示
- 统计信息的实时图表
- 通过 [HTTP 命令](https://github.com/topling/rockside/wiki/Http-Command-Manual-Compaction)发起手动 Compact/Flush

WebView 的启动需要在用户代码中显式配置，Easy Migrate 路径下无法额外调用这些 API。

**无 Prometheus 监控指标**

完整的 SidePluginRepo 可以暴露 Prometheus 格式的指标，[接入 Grafana Dashboard](https://github.com/topling/rockside/wiki/grafana%E5%B1%95%E7%A4%BAtoplingdb%E8%BF%90%E8%A1%8C%E6%8C%87%E6%A0%87-%E6%89%8B%E5%8A%A8%E9%85%8D%E7%BD%AE)，可以监控每个 Level 的 SST 大小、Compaction 吞吐量、Write Stall 次数等数百个指标。这同样需要修改代码来配置和启用。

**无在线热更新**

完整 SidePluginRepo 的 [WebView 支持在线修改配置](https://github.com/topling/rockside/wiki/Online-Change-Options)，通过 `/db/strings` 接口 POST 新的 DBOptions/CFOptions 参数，不需要重启进程。这意味着可以在不影响服务的情况下调整 block cache 大小、更改 compaction 策略、调整压缩参数。Easy Migrate 路径下，由于没有 WebView 服务，每次配置变更都需要重启。

**无分布式 Compact**

ToplingDB 的[分布式 Compact](https://github.com/topling/rockside/wiki/Distributed-Compaction)（Dcompact）将 compaction 卸载到专用的 worker 节点上运行，可以降低本机的 CPU 和 IO 负载。分布式 Compact 的启用需要在用户代码中对 DcompactEtcd 进行配置，Easy Migrate 路径下无法额外调用这些 API。

**无自定义插件**

完整 SidePluginRepo 允许通过 [AnyPlugin 机制](https://github.com/topling/rockside/wiki/AnyPlugin)注册自定义的 TableFactory、MemTableRepFactory、Comparator、MergeOperator、[CompactionFilterFactory](https://github.com/topling/rockside/wiki/CompactionFilterFactory-As-SidePlugin) 等。Easy Migrate 路径下用户代码没有修改，无法调用插件注册 API。

### 8.2 为什么还要使用 Easy Migrate？

既然 Easy Migrate 无法直接触达这些高级功能，为什么还要设计这条路径？

**答案是：迁移成本。**
- Easy Migrate 只需要一个环境变量 + 一个 JSON 文件
- 配置文件与全功能 SidePluginRepo 格式完全相同
- 通过环境变量注入，对应用程序代码透明
- 对已经使用 RocksDB 的用户，改动很小

完整的 ToplingDB 使用流程（编译、安装、配置 SidePluginRepo）可以参考 [Wiki: 101](https://github.com/topling/rockside/wiki/101) 和 [Wiki: Compile And Install](https://github.com/topling/rockside/wiki/Compile-And-Install)。用户只需修改少量代码，就能触达全部功能。

这就像编程语言中的"默认参数"——你可以先写一个简单的函数调用，跑通之后再逐步添加更多特性。

### 8.3 渐进式迁移建议

**第一阶段：Easy Migrate 快速验证**

```bash
export TOPLINGDB_EASY_MIGRATE_CONF=./easy_conf.json
```

验证 ToplingDB 在已有工作负载下的性能表现。此时已经获得了 CSPP MemTable、ToplingZipTable 等核心性能改进。

**第二阶段：引入可观测性**

改用 API 方式加载配置文件（而非环境变量），从而触达完整的 SidePluginRepo 功能，加入 HTTP 服务器和 Statistics 配置。通过 [WebView](https://github.com/topling/rockside/wiki/WebView) 和 [Prometheus 指标](https://github.com/topling/rockside/wiki/grafana%E5%B1%95%E7%A4%BAtoplingdb%E8%BF%90%E8%A1%8C%E6%8C%87%E6%A0%87-%E6%89%8B%E5%8A%A8%E9%85%8D%E7%BD%AE)来理解系统的实际行为，找到瓶颈。

**第三阶段：启用在线热更新**

利用 SidePluginRepo 的[动态配置能力](https://github.com/topling/rockside/wiki/Online-Change-Options)，在不重启的情况下微调参数。针对不同业务线的差异化需求，通过命名空间解析自然隔离。

**第四阶段：引入分布式 Compact**

对于 compaction 成为瓶颈的场景，配置 [Dcompact](https://github.com/topling/rockside/wiki/Distributed-Compaction) 将 compaction 卸载到 worker 集群。这一步通常在规模较大的场景下才有必要。

每个阶段都可以独立交付价值，用户可以根据自身需要决定停在哪个阶段。这就是 Easy Migrate 的设计哲学——**让第一步更简单，但为后续的演进保留空间**。

---

## 九、命名空间解析的启发

回到命名空间解析这个机制本身，它在设计上的几个要点值得总结。这一机制的整体架构背景和设计动机，在 [Wiki: Motivation To Solution](https://github.com/topling/rockside/wiki/Motivation-To-Solution) 中有更详细的阐述。

回过头看，这个设计的核心规则只有一条：把 DB 路径当命名空间，逐级剥掉最左边的分量去匹配配置，命中即停止。规则本身极其简单，但它自然涌现出第七章描述的全部场景——全局默认（"default"）、实例级定制（basename）、分组共享（中间前缀）、完全隔离（精确命中）、显式排除（空对象阻断），以及 CF 级别的细粒度控制。没有引入优先级数字，没有继承声明语法，没有额外的匹配规则。用户需要做的一切，就是按照路径的层级直觉去组织配置文件。好的设计往往如此：**一条简单规则，覆盖所有场景，用户无需学习额外的概念就能精确预测系统行为。**

具体来说，这个设计体现了几个要点：

**确定性大于智能性。** 查找链是线性的、确定的。一旦命中就停止，不合并、不继承、不推测。这让用户可以精确预测系统的行为。

**完备性来自结构。** 路径本身就是层级结构，利用这种自然结构就得到了完备的配置表达能力。不需要额外引入复杂的匹配规则。

**Shadow 是副作用。** Shadow 能力不是故意设计的特性，而是"最精确优先"规则的必然结果。好的架构设计往往如此：简单规则推出强大能力。

**边界值需要特别关注。** "default" 的双重身份是审查了多轮才发现的。任何回退机制中的 sentinel 值都是潜在的陷阱，因为它天然地和输入空间有交集。
