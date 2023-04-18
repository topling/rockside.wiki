### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/ToplingFastTable)

# 简介
### 应优先使用 [SingleFastTable](SingleFastTable)，ToplingFastTable 已是 deprecated！

ToplingFastTable 使用 CSPPTrie 存储索引和数据，不执行任何压缩，目的是提供最高的读写性能，主要将它通过 DispatchTable 配置在 LSM 的较上层，相应的 Flush/Compact 在 DB 结点上执行。

# 配置
ToplingFastTable 是通过 SidePlugin 进行配置的，在(yaml)配置文件中，举例如下：
```yaml
  fast: ToplingFastTable # 简单配置的 简化版配置语法
  fast2: # 完整版配置语法
    class: ToplingFastTable
    params: # 即便用完整版配置语法，params 也可以省略
```
完整配置可参考 [lcompact_enterprise.yaml](https://github.com/topling/rockside/blob/master/sample-conf/lcompact_enterprise.yaml#L77-L81)