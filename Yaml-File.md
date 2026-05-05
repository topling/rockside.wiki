### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/Yaml-File)

# 概述
Yaml 通常被认为是 json 的一个超集，相比 json，Yaml 更适合做配置文件。Easy Migrate 的配置文件也使用同样的 JSON/YAML 格式（参见 [Easy Migrate 配置查找的命名空间解析](Easy-Migrate-Without-Code-Change)）。

# Yaml in ToplingDB
```c++
class SidePluginRepo {
 public:
  // ...
  Status ImportAutoFile(const Slice& fname); // 根据后缀名自动调用 Json(.json,.js) 或 Yaml(.yaml,.yml)
  Status ImportJsonFile(const Slice& fname);
  Status ImportYamlFile(const Slice& fname);
  // ...
};
```
[YAML 入门教程](https://www.runoob.com/w3cnote/yaml-intro.html)

[阮一峰 的 Yaml 教程](http://www.ruanyifeng.com/blog/2016/07/yaml.html)
