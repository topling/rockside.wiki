### [[English version]](https://github.com/topling/sideplugin-wiki-en/wiki/Crash-Safe-Parallel-Patricia)

# 参考旧有的 [Dynamic Patricia Trie](https://github.com/topling/PureOld-TerarkDB/wiki/Dynamic-Patricia-Trie) (CSPP 的旧称)
因为 Dynamic Patricia Trie 从一开始就有 Crash Safe + Parallel 的秉性，所以后来我将其改名为 **C**rash **S**afe **P**arallel **P**atricia(Trie)

ToplingDB 如何利用 CSPP 实现进程崩溃后的 MemTable 恢复，请参考 [Crash-Safe Recovery](Crash-Safe-Recovery)。

CSPP 为并发读取建立的结构不变量为什么也能用于进程崩溃恢复，请参考 [读侧无等待与 Crash-Safe 的同构性](Wait-Free-Reads-and-Crash-Safe)。

# 并发写很难，但更难的是整个系统
撰写文档 [Dynamic Patricia Trie](https://github.com/topling/PureOld-TerarkDB/wiki/Dynamic-Patricia-Trie) (CSPP 的旧称) 时，其尚未有 **并发写** 的能力，只有 **单写 + 并发读** 的能力。

在 2019 年初时，我才为其实现 **并发写** 的能力，后来，又陆陆续续做了很多优化。

现在（2021-11-21），在 32核64线程（两颗至强 E5-2682-v4）下，CSPPMemTab 本身的并发写性能（不考虑 Value 长度的情况下）轻轻松松超过 RocksDB SkipList **30 倍**。然而最终整体性能还是被写流程的其它环节严重地拖了后腿，所以，ToplingDB Roadmap 中有个计划是**重写整个 Write 流程**，这将是一个非常巨大的飞跃。
