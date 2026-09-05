### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/Topling-Partner)

# Topling Partner

## 1. 获取私有组件源码的访问权限

企业版及私有组件源码访问，请联系 [Topling](https://topling.cn)（contact (at) topling.cn），并提供您的 GitHub 账号，由 Topling 确认相应仓库的访问权限。

通过 SSH URL 访问已获授权的仓库时，需要在 GitHub 账号中配置 SSH 公钥。当前 Makefile 默认通过 `git@github.com:rockeet/topling-rocks` 获取 `topling-rocks`，通过 HTTPS 获取 `cspp-memtable`；访问方式并非全部都是 SSH。

## 2. 获取与编译 ToplingDB

参考 [编译与安装](Compile-And-Install) 和 [ToplingDB 快速开始](https://github.com/topling/toplingdb#quick-start)。

当前构建默认启用 `WITH_TOPLING_ROCKS=1` 和 `WITH_CSPP_MEMTABLE=1`。没有相应私有源码时，Makefile 还提供下载预编译试用对象的路径：

- ToplingZipTable Builder：`top_zip_table_builder.o`。
- CSPP MemTable：`cspp_memtable.o`。

因此，没有私库访问权限不等于构建中一定没有这些组件；也不能将社区版与企业版的区别概括为“仅不能创建 ToplingZipTable SST”。试用对象需要能够下载，并与当前构建配置匹配。

如需明确禁用这两种组件，在构建和安装命令中都传入：

```bash
WITH_TOPLING_ROCKS=0 WITH_CSPP_MEMTABLE=0
```

这两个变量是 `make` 参数，不是独立命令。关闭 Topling Rocks 时必须同时关闭 CSPP MemTable；反过来，可以保留 Topling Rocks 而单独关闭 CSPP MemTable。

## 3. 相关组件

| 仓库 | 作用 |
|---|---|
| [topling-rocks](https://github.com/rockeet/topling-rocks) | 私有的 [ToplingZipTable](ToplingZipTable) Builder 实现 |
| [cspp-memtable](https://github.com/topling/cspp-memtable) | 私有的 [CSPP MemTable](ToplingCSPPMemTab) 实现 |
| [topling-zip_table_reader](https://github.com/topling/topling-zip_table_reader) | 开源的 ToplingZipTable Reader |

ToplingZipTable Reader 可以读取已有的 ToplingZipTable SST；创建此格式的 SST 需要链接 Builder 实现（私有源码构建或预编译试用对象）。

ToplingZipTable 通常配置在 DispatcherTable 中。未链接 Builder 时，ToplingZipTableFactory 的 `NewTableBuilder` 返回空指针；DispatcherTable 会改用配置中的 `default` TableFactory。该默认工厂必须具备创建 SST 的能力。

以上构建行为对应 ToplingDB 的 [Makefile](https://github.com/topling/toplingdb/blob/memtable_as_log_index/Makefile)；源码访问和企业版使用事宜仍请联系 Topling。
