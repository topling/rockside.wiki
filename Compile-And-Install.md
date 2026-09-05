## [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/Compile-And-Install)
# 编译并安装 ToplingDB
Makefile 会获取组件源码；默认启用 ToplingZipTable Builder 和 CSPP MemTable，缺少相应私有源码时还可下载预编译试用对象。开源 Reader 可读取 ToplingZipTable SST，创建此格式的 SST 则需要 Builder。源码访问、试用对象及禁用开关的关系见 [Topling Partner](Topling-Partner)。
> 联系 `contact at topling.cn` 获取企业版 ToplingDB

## 1. 安装依赖
```bash
sudo yum config-manager --set-enabled powertools # 有些 linux 发行版不需要此行
sudo yum -y install epel-release centos-release-scl
sudo yum -y install git libaio-devel gcc-c++ gflags-devel zlib-devel bzip2-devel libcurl-devel liburing-devel
#sudo apt-get update -y && sudo apt-get install -y gcc-12 libjemalloc-dev libaio-dev libgflags-dev zlib1g-dev libbz2-dev libcurl4-gnutls-dev liburing-dev libsnappy-dev libbz2-dev liblz4-dev libzstd-dev which python3 cmake libncurses5-dev pkg-config bison libudev-dev git libssl-dev
```
可以直接下载我们预编译好的 [动态库 tar 包](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-shared-community-gcc12.1-haswell-rhel8.tar.gz) 或 [静态库 tar 包](https://topling-tools.oss-cn-qingdao.aliyuncs.com/toplingdb/toplingdb-static-community-gcc12.1-haswell-rhel8.tar.gz)，或者按照以下流程自行编译。

## 2. clone git
```bash
git clone https://github.com/topling/toplingdb.git
cd toplingdb
git submodule update --init --recursive
```

## 3. 动态库 编译、安装
```bash
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make DEBUG_LEVEL=0 UPDATE_REPO=0 install-dev-shared
```
默认安装路径是 `/usr/local`，如果要安装到别处，需指定 `PREFIX=somepath`，例如：
```bash
sudo make install-dev-shared DEBUG_LEVEL=0 UPDATE_REPO=0 PREFIX=/opt
```

### 3.1. 特别说明
用户程序应首选动态链接到 ToplingDB，参考 [101](101)。

上述 `install-dev-shared` 安装动态库、开发头文件、pkg-config 文件、Web 资源与配置模板；`install-shared` 只安装动态库及其版本链接。两者都不安装 [dcompact_worker](https://github.com/topling/topling-dcompact/blob/main/README-zh_CN.md)。如需安装 worker，另外运行：

```bash
sudo make install-dcompact DEBUG_LEVEL=0 UPDATE_REPO=0 PREFIX=/opt
```

该目标将 `dcompact_worker.exe` 安装到 `/opt/bin`。构建和安装须使用相同的组件开关与 `DEBUG_LEVEL`；`UPDATE_REPO=0` 阻止已有组件仓库自动 pull，但缺失的组件仍可能触发 clone 或下载。

当前源码构建将 Topling core 的对象文件直接合入 `librocksdb`，不需要单独加载 `libterark-*.so`。如果安装到 `/opt`，且 `/opt/lib` 尚未配置到动态链接器的搜索路径，可设置：

```bash
export LD_LIBRARY_PATH="/opt/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

旧版本或预编译发行包应按对应版本的依赖与目录布局配置，不能套用当前源码构建的依赖说明。

### 3.2. DEBUG_LEVEL
DEBUG_LEVEL=? | 编译版本 | library 名称 | 链接
--------------|--------:|--------------|---------
DEBUG_LEVEL=0 | release | librocksdb   | -lrocksdb
DEBUG_LEVEL=1 | 带优化的 debug | librocksdb_debug_1 | -lrocksdb_debug_1
DEBUG_LEVEL=2 | debug | librocksdb_debug | -lrocksdb_debug

## 4. 静态库 编译、安装
```bash
make -j`nproc` DEBUG_LEVEL=0 static_lib
sudo make DEBUG_LEVEL=0 UPDATE_REPO=0 install-dev-static
```

不推荐静态链接到 ToplingDB，参考 [101](101)，如果必须使用静态链接，需特别注意以下事项：

### 4.1. 用户程序必须使用 --whole-archive
用户程序静态连接 ToplingDB 时，需要在前后增加 `-Wl,--whole-archive` 和 `--no-whole-archive`，因为 ToplingDB 的插件机制为了隔离用户代码对插件代码的直接依赖，通过 C++ 的全局对象构造来注册插件，注册插件的这些代码静态链接时会被链接器自动删除，所以需要通过 `-Wl,--whole-archive` 来强制链接器不要删除这些代码，但同时也会导致链接器保留了真正无用的代码。

### 4.2. dcompact_worker 仍然是动态链接的
静态库 编译、安装 时 无 dcompact_worker，因为 dcompact_worker 依赖 ToplingDB 动态库，并且要通过 LD_PRELOAD 加载用户定义的 CompactionFilter 等插件，这些用户自定义的插件也依赖 ToplingDB 动态库。

所以，即便程序是静态链接到 ToplingDB 的，要使用分布式 Compact，该程序相应的 CompactionFilter 等插件也必须编译成动态库，通过 LD_PRELOAD 加载到 dcompact_worker
