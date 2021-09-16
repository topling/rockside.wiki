# ToplingDB 网页展示

## 1. 概述

在 [[Configuration File]] 中，我们通过 `http` 对象来配置 ToplingDB 的内嵌 WebService，该 WebService 对外展示 ToplingDB 的各种信息。

所有的页面都可以通过 url 传入参数，其中，最终的参数是 `html`，`html=1` 表示展示为 html 页面，`html=0` 表示展示为 `json`。

所有 **顶级对象/namespace** 都会展示该 namespace 中的所有对象，可以跟随 html 链接查看具体对象。总的入口链接形如 `http://site:8081/db?html=1`

**顶级对象/namespace** 都有两个名字，一个是**基类名**；另一个是**对象成员名**——一般是该对象在 DBOptions/CFOptions 中的字段名。

## 2. db/dbname
该页面 url 形如：`http://site:8081/db/dbname?html=1`，是该 db 所有信息的总入口。

展示名为 dbname 的 db 信息，例如 CFOptions, DBOptions, CFProps, 版本、编译选项等信息。

可以通过该 url 发起手动 compact，方法是在 url 上增加参数 `compact=cfname`，就会对 cfname 发起一个全量的手动 compact。
> 通过 url 执行 compact 默认是禁止的，需要在 conf 文件中启用才可以：<br/>
> 将 permissions.web_compact 设为 true

## 3. CFProps cfname properties ${dbname/cfname}
该页面 url 形如：`http://site:8081/props/dbname/cfname?html=1`

一般通过点击 `http://site:8081/db/dbname?html=1` 页面上的 的 `CFProps` 链接进入。

该 url 有几个特有的参数：

参数名 | 类型 | 涵义
-------|------|-------------------------------------
sst    | int  | 0: 不显示 sst（默认）<br/>1: 以文本显示 sst<br/>2: 最详细的 sst，正在 compact 的 sst 会高亮
noint  | bool | 是否显示 int 指标，默认显示
nozero | bool | 是否显示 int 值为 0 的指标，默认显示

## 4. TableFactory / table\_factory
显示所有 TableFactory，其中比较重要的是 DispatchTable 的展示，我们按 level 展示 DispatchTable 不同 Level 的 Compact 状态。

在使用分布式 Compact 时，来自各 CompactWorker 的信息会被汇总展示，就好像这些 Compact 是在本地执行的一样。

该页面 url 支持 nozero 参数。


## 5. CompactionExecutorFactory / compaction\_executor\_factory

如果定义了分布式 Compact，将会展示，uri 参数 `cols`，如果定义了该参数，就会将所有 CompactionWorker/stat 表格形式展示在该页面，cols 表示该表格有多少列。

`dcompact_worker` 也会通过 Web 展示运行状态：`http://worker.node:8081/stat?html=1`，该页面有两个额外参数：

参数名 | 类型 | 涵义
-------|------|-------------------------------------
version|int| 默认为 0，设为 1 会同时显示 worker 的 git 版本号、编译选项等信息
verbose|int| 默认为 0，展示的详细程度
