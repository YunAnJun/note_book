#yocto 

首先是找一个厂商最接近的demo跑起来，环境安装完成

其次使用devtool 将uboot，kerenl之类的复制到workspace，并且重定向bitbake的源到workspace路径。
这样的话，修改源码就可以在workspace下，并且不会随着bitbake clean而删除。

然后开发完成之后，可以将workspace下的修改直接dev finish成patch和bbappend合并在自己的bsp layer下。最后自己的bsp layer 和官方demo layer一起构成了yocto工程。

在完成系统构建编译，生成镜像文件之后，
yocto还支持一键生成该系统的sdk，宿主机安装sdk之后就可以直接开发在yocto系统上运行的软件了，一步到位，太体贴了，呜呜呜。