### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/SidePlugin-Seamless-Integration)

# SidePlugin 无缝集成
当年 TerarkDB 通过 Hack DB::Open（检测特定环境变量）来使用 TerarkZipTable，对于用户来讲，不需要修改任何代码，只需要链接 TerarkDB 的动态库，在启动脚本中设置相应的环境变量即可。这个方法虽然粗暴，但是能解决问题。

现在，SidePlugin 提供了非常强大的功能，但是需要用户修改代码，虽然只需要修改 DB Open/Close 的代码，但是总归还是要改代码。

如果用户就是一行代码都不想改，那怎么办？

办法总比困难多，我们可以照搬 Hack DB::Open 这样的方式，检测环境变量……

现在，我们实现了这个机制：环境变量 **`TOPLINGDB_EASY_MIGRATE_CONF`**。用户只需要在启动脚本中设置该环境变量指向一个 JSON/YAML 配置文件，无需修改任何应用程序代码，原有的 `DB::Open()` 调用就能自动获得 ToplingDB 的性能改进。

配置文件中 DBOptions/CFOptions 的格式与完整 SidePluginRepo 完全相同，并且支持基于 db 路径的命名空间解析，允许不同路径的 DB 实例匹配不同的配置。详见：[Easy Migrate 配置查找的命名空间解析](Easy-Migrate-Without-Code-Change)