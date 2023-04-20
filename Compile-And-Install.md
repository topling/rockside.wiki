## 安装依赖
```bash
sudo yum config-manager --set-enabled powertools # 有些 linux 发行版不需要此行
sudo yum install -y liburing-devel git gcc-c++ gflags-devel libcurl-devel \
    libaio-devel cmake nfs-utils openssl-devel ncurses-devel libtirpc-devel \
    rpcgen bison libudev-devel
```

## clone git
```bash
git clone https://github.com/topling/toplingdb.git --depth 1
cd toplingdb
git submodule update --init --recursive
ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts # silent git
```

## 动态库 编译、安装
```bash
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make install-shared PREFIX=/opt
```
动态库 编译、安装 时 会将 dcompact_worker.exe 安装到 /opt/bin 下

## 静态库 编译、安装
```bash
make -j`nproc` DEBUG_LEVEL=0 shared_lib
sudo make install-static PREFIX=/opt
```
静态库 编译、安装 时 无 dcompact_worker.exe，因为 dcompact_worker 依赖 ToplingDB 动态库，并且要通过 LD_PRELOAD 加载用户定义的 CompactionFilter 等插件，这些用户自定义的插件也依赖 ToplingDB 动态库。

所以，即便程序是静态链接到 ToplingDB 的，要使用分布式 Compact，该程序相应的 CompactionFilter 等插件也必须编译成动态库，通过 LD_PRELOAD 加载到 dcompact_worker