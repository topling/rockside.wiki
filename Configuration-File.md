# ToplingDB 配置系统
## 概要
ToplingDB 配置系统采用 json/yaml 格式定义配置项，将 ToplingDB/RocksDB 的所有元对象均纳入次配置系统。总体而言，ToplingDB 配置系统实现了以下目标：
1. ToplingDB/RocksDB 的所有配置需求
2. 无缝插件化：用户代码无需修改，即可插入第三方模块（例如 ToplingZipTable）
3. 可视化：通过 [Http Web Service](WebView.md) 展示引擎内部状态（相关文档）
4. 简化多语言 Binding （只需要 bind conf 对象即可）

## 入门介绍
ToplingDB/RocksDB 的根配置对象是 DBOptions 和 ColumnFamilyOptions，额外的 Options 对象是 DBOptions 和 ColumnFamilyOptions(简称 CFOptions) 的结合体（从后两者继承而来）。

DBOptions 和 CFOptions 中包含二级配置对象，有些二级对象还进一步包含三级配置对象。所有这些对象，都定义为 json 中以其基类名命名的一级 json 对象的子对象，另外，json 中还有另外几个特殊的一级 json 对象（http,setenv,databases,open）。可以在 json 对象中引用其它 json 对象，这些引用将转化成 C++ 对象间的引用关系。
### json 配置示例
```json
  {
    "http": {
      "document_root": "/path/to/dbname",
      "listening_ports": "8081"
    },
    "setenv": {
      "DictZipBlobStore_zipThreads": 8,
      "StrSimpleEnvNameNotOverwrite": "StringValue",
      "IntSimpleEnvNameNotOverwrite": 16384,
      "OverwriteThisEnv": { "overwrite": true,
        "value": "overwrite is default to false, can be manually set to true"
      }
    },
    "permissions": {
      "web_compact": true
    },
    "Cache": {
      "lru-cache-4G": {
        "class": "LRUCache",
        "params": {
          "capacity": "4G", "num_shard_bits": -1,
          "strict_capacity_limit": false, "high_pri_pool_ratio": 0.5,
          "use_adaptive_mutex": false,
          "metadata_charge_policy": "kFullChargeCacheMetadata"
        }
      }
    },
    "WriteBufferManager" : {
      "wbm": {
        "class": "Default",
        "params": {
          "//comment": "share mem budget with cache object ${lru-cache-4G}",
          "buffer_size": "2048M", "cache": "${lru-cache-4G}"
        }
      }
    },
    "Statistics": { "stat": "default" },
    "TableFactory": {
      "topling_fast": {
        "class": "ToplingFastTable",
        "params": {
          "indexType": "MainPatricia",
          "keyPrefixLen": 0
        }
      },
      "topling_zip": {
        "class": "ToplingZipTable",
        "params": {
          "localTempDir": "/dev/shm/terark-tmp",
          "sampleRatio": 0.01,
          "entropyAlgo": "kNoEntropy"
        }
      },
      "dispatch" : {
        "class": "DispatcherTable",
        "params": {
          "default": "topling_fast",
          "readers": {
            "ToplingFastTable": "topling_fast",
            "ToplingZipTable": "topling_zip"
          },
          "level_writers": [
            "topling_fast", "topling_fast", "topling_fast",
            "topling_zip", "topling_zip", "topling_zip", "topling_zip"
          ]
        }
      }
    },
    "CFOptions": {
      "default": {
          "max_write_buffer_number": 4, "write_buffer_size": "128M",
          "target_file_size_base": "16M", "target_file_size_multiplier": 2,
          "table_factory": "dispatch",
          "compression_per_level": [
              "kNoCompression", "kNoCompression", "kNoCompression",
              "kZlibCompression", "kZlibCompression",
              "kZlibCompression", "kZlibCompression"
          ],
         "ttl": 0
      }
    },
    "databases": {
      "db1": {
        "method": "DB::Open",
        "params": {
          "options": {
            "write_buffer_manager": "${wbm}",
            "create_if_missing": true, "table_factory": "dispatch"
          }
        }
      },
      "db_mcf": {
        "method": "DB::Open",
        "params": {
          "db_options": {
            "create_if_missing": true,
            "create_missing_column_families": true,
            "write_buffer_manager": "${wbm}",
            "allow_mmap_reads": true
          },
          "column_families": {
            "default": "$default",
            "custom_cf" : {
              "max_write_buffer_number": 4,
              "target_file_size_base": "16M",
              "target_file_size_multiplier": 2,
              "table_factory": "dispatch",
              "ttl": 0
            }
          },
          "path": "'dbname' passed to Open. If not defined, use 'db_mcf' here"
        }
      }
    },
    "open": "db_mcf"
  }
```
### 特殊对象
#### http
在这个示例中，第一个 json 子对象是：
```json
  "http": {
     "document_root": "/", "listening_ports": "8081"
  }
```
这个 http 对象定义了用作 Web 展示的 Http Web Server 配置。完整的 http 参数请参考：[CivetWeb UserManual](https://github.com/civetweb/civetweb/blob/master/docs/UserManual.md)。
#### setenv
```json
   "setenv": {
     "DictZipBlobStore_zipThreads" : 8
   }
```
setenv 的每个子对象定义一个环境变量。
#### permissions
permissions 的每个子对象定义一个权限。
#### databases
可以在 databases 之下定义多个 database 对象，database 对象分为两大类：
1. 只包含默认 ColumnFamily 的 DB
2. 包含多个 ColumnFamily 的 DB （`DB_MultiCF`）

这两类 database 通过其是否包含子对象`column_families`来区分。哪怕一个 database 实际上只有一个 ColumnFamily，但它将该 ColumnFamily 定义在子对象 `column_families` 中，那它也是 `DB_MultiCF`。

database 对象通过 method 指定的函数打开，C++ 代码中 method 是重载的，在 json 中 method 也是重载的，相同的 method，对 DB 和 `DB_MultiCF` 分别重载。
#### open
虽然我们可以在 json 中定义多个 database，但很多时候，我们只会打开其中的一个 database，当使用无 database 名字的 OpenDB api 时，这个 open 对象用来指定打开哪个 database。当用户使用了带 db 名字的 OpenDB api 时，这个 open 对象就被忽略。
### 一般对象
json 的一级对象中，除以上 4 种特殊对象，其它都是一般对象，每个一级的一般对象的名字是 ToplingDB/RocksDB 中此类对象的基类的类名。例如示例中的 "Cache", "Statistics", "TableFactory"，这些一级对象本身相当于一个容器，其中每个子对象定义了真正的 C++ 对象。这样的每个“容器”相当于一个 namespace，不同 namespace 下可以有同名的对象。

json 对象对应的 C++ 对象包含类名和参数，分别通过 "class" 和 "params" 来表达。细心的用户可以发现，对象名为 "stat" 的 json 是字符串 "default"，这是为了简化，对于无参的 class，可以直接使用其类名的字符串来定义（此处"default" 是 stat 的注册类名，对应的 C++ 类是 StatisticsImpl），当然，这种对象也可以用一个包含 "class" 和 "params" 的完整正规的 json 对象来定义。

DBOptions 和 CFOptions 是比较特殊的一般对象，因为其 "class" 是确定的，所以免去了 "class" 和 "params"，直接将 "params" 中的成员提升到外层。
### 对象引用
在 C++ 对象中，一个对象引用另一个对象通过指针来实现，在 json 中，通过对象名来实现，对象引用的正式的完全的写法是 "${varname}"，简化写法可以是 "$varname" 或 "varname"，其中，"varname"可能会导致歧义，因为一个 json 字符串也可能表达的是 `"class_name"`。我们的处理方式是：先看该字符串是否是一个已定义的对象，如果是，就按照"varname"处理，否则按照 `"class_name"` 处理。
#### 内嵌对象
除了定义命名的对象，然后按名字引用对象，我们也可以定义内嵌对象，例如示例中的：
```json
  "custom_cf" : {
      "max_write_buffer_number": 4,
      "target_file_size_base": "16M",
      "target_file_size_multiplier": 2,
      "table_factory": "dispatch",
      "ttl": 0
  }
```
`"custom_cf"` 可以定义为一个 CFOptions 对的的引用，但是在这里，把它定义为一个内嵌对象更加方便简洁。
#### CFOptions::ttl
CFOptions 中没有 ttl 成员，但我们在 json 中为它定义了 ttl，这是因为，database 的 "method" 除了可以指定为 "DB::Open"，还可以指定为其它很多函数：
```c++
  "DB::OpenForReadOnly" // 等效于在 params 中定义 read_only: true
  "DBWithTTL::Open" // 需要 CFOptions::ttl
  "TransactionDB::Open"
  "OptimisticTransactionDB::Open"
  "BlobDB::Open"
```
用户还可以扩展定义自己的 Open 例如：MyCustomDB::Open。
### DispatcherTable
```json
  "dispatch" : {
    "class": "DispatherTable",
    "params": {
      "default": "topling_fast",
      "readers": {
        "ToplingFastTable": "topling_fast",
        "ToplingZipTable": "topling_zip"
      },
      "level_writers": [
        "topling_fast", "topling_fast", "topling_fast",
        "topling_zip", "topling_zip", "topling_zip", "topling_zip"
      ]
    }
  }
```
顾名思义，DispatherTable 用来进行实际的 Table(SST) 分发及调度，对用户来讲，最关键的是 `level_writers`：在相应的 level 上使用相应的 Table。

default 用来定义当 level < 0 时（level 是 TableBuilderOptions 的成员），或者 `level_writer` 创建 builder 失败时，作为 fallback。

readers 用来定义 `class_name` 到 varname 的映射，因为在内部实现中，加载 Table 是通过 `DispatherTable::NewTableReader` 实现的，作为 dispather，自然需要知道加载的 Table 具体是哪种 Table，这是通过 TableMagicNumber 来区分的，是编译期静态确定的，但是 TableFactory 是运行时创建的，并且每个具体的 TableFactory class 可以有多个(params 不同的) object，所以，我们需要在这里指定相应的 TableFactory class 使用哪个 TableFactory object 来加载。

在这个 DispatherTable 定义中，L0\~L2 使用 topling_fast，L3\~L6 使用 topling_zip。

### 兼容缺陷
```c++
在 Key Range 不重叠时，RocksDB 允许将 SST 文件从上层 Trivially Move 到下层，但是有个前提，这个上层和下层的压缩算法必须
完全相同。这在 RocksDB 中，是通过 `CFOptions.compression_per_level` 数组来判断的，我们在 DispatchTable 中进行的派发，
它这里是看不到的！所以，为了兼容它这个设计上的缺陷，我们需要恰当地设置 `CFOptions.compression_per_level`，来愚弄
RocksDB 的 Trivial Move ，让它按照我们的期望工作。

在这个 json 示例中，我们将 L0~L2 设为 kNoCompression, 余下的设为 kZlibCompression，层与层之间的“**区别**”与
DispatchTable 保持一致。

按照正统的解决方案，我们应该是通过修复 RocksDB 这个缺陷，来彻底解决问题，但是，一方面，这会破坏当前已经使用了
`CFOptions.compression_per_level` 的代码，另一方面，RocksDB 是我们的上游，我们要定期 Merge 上游代码，这种修改
会加大我们 Merge 代码的成本。
```
> 目前，CFOptions.compression_per_level 这个问题，我们已经通过修改代码解决了，不再需要“兼容缺陷”了<br/>
> 通过巧妙的设计，我们修复这个问题引入的代码改动非常小

以此为例，在类似的工程实践中，对于某个不太严重的缺陷，如果代码修改量太大，我们应该“兼容缺陷”。当然，如果可以用较小
的修改该解决问题那最好不过了。

### 几个实际的 json 配置
1. [etcd_dcompaction.json](https://github.com/rockeet/topling-rocks/blob/master/etcd_dcompact.json)
2. [lcompact_sample.json](https://github.com/rockeet/topling-rocks/blob/master/lcompact_sample.json)
3. [topling-pika.json](https://github.com/rockeet/pika/blob/topling-spec/conf/topling-pika.json) 这个是最真实的用例
## 完全参考手册
TODO:


