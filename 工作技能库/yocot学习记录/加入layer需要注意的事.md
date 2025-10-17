#yocto 

layer 首先需要自己下载开源repo，然后checkout对应的branch。

之后通过bitbake-layers add-layer加入layer到bblayer.conf中，告诉bitbake，该构建系统中有这个layer。

但是！！！
但是！！！
但是！！！

虽然layer已经加入了bitbake构建中，bitbake会解析layer，并查找layer下的recipes并且逐个执行，但是recipes的结果是一个个安装包，那么如何把recipes的结果放入rootfs呢？
需要在local.config中加入如下代码：
```
IMAGE_INSTALL += "ros-core"

```

现在我还不理解ros-core是什么意思，需要安装ros-core吗？
还是ros-core代表了其他意思呢？不知道
总之根据实践，加入这句话，meta-ros将会加入构建的rootfs中


## 答案

ros-core 是一个软件包。它是 ROS（Robot Operating System）的基础核心包，包含运行 ROS 系统所需的最小组件，如通信库、工具和基本功能，通常用于轻量级安装或嵌入式系统。

所以meta-ros中安装的ros