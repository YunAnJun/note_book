#windows基础知识   #

windows系统默认无法删除EFI分区，但是很多时候我们是需要删除EFI分区的，所以我们需要通过一些技巧来删除EFI分区。

1. 首先win+R打开运行框。
2. 输入diskpart，之后会弹出来命令行窗口。
3. 输入list disk，查看挂载的所有磁盘，并且找到需要删除EFI分区所在的磁盘
4. 输入select disk N，N为对应磁盘序列号
5. 输入list partition，查看该磁盘下的所有的分区，并找到对应的EFI分区。
6. 输入select partition N，N为对应的EFI分区序列号。
7. 输入delete part override。

通过这些步骤就删除了对应的EFI分区。

这篇笔记为[知乎回答](https://zhuanlan.zhihu.com/p/464660009) 的总结

