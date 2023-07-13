### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/Topling-Partner)

# Topling Partner

## 1. 获取 topling 私有仓库的访问权限
联系 [topling](https://topling.cn) 工作人员（contact (at) topling.cn），将您的 github 账号告知我方，我们把您添加到我们的 github 仓库，从而使您拥有访问 topling github **私有仓库**的访问权限。

您需要在您的 github 账号中添加公钥（\~/.ssh/id_rsa.pub），这样您就可以免密码直接 clone topling github 的**私有仓库**。

[ToplingDB](https://github.com/topling/toplingdb) 在 Makefile 中会自动 clone topling github 的私有仓库（用的是 git@ 协议，所以只要拥有访问权限，在自己的 github 账号中添加公钥是最方便的方法）。

## 2. 获取 & 编译 ToplingDB
大部分私有仓库通过 ToplingDB 的 Makefile 自动 clone，所以需要相应的访问权限，如果没有权限，自动 clone 会失败，该模块就被忽略，ToplingDB 仍会成功编译，只是编译产物(librocksdb.so)中不会包含相应组件。———这也是 SidePlugin 体系的一个独特优势。

参考 [ToplingDB db_bench 的编译、运行方法](https://github.com/topling/toplingdb#run-db_bench)。

## 3. 对 Partner 开放的私有仓库

github 仓库 | wiki 文档
------------|---------------
[topling-rocks](https://github.com/rockeet/topling-rocks)|[ToplingZipTable](ToplingZipTable)

目前 topling-rocks 是唯一尚未开源的仓库，其中仅包含 ToplingZipTableBuilder，ToplingZipTableReader [已经开源](https://github.com/topling/topling-zip_table_reader)。从而开源社区版可以读取 ToplingZipTable 的 SST，但不能创建 ToplingZipTable 的 SST。

ToplingZipTable 一般配置在 DispatcherTable 中，所以当 ToplingZipTableFactory 因为缺少 ToplingZipTableBuilder 而无法创建 SST 时，DispatcherTable 会退而求其次，使用 default TableFactory。