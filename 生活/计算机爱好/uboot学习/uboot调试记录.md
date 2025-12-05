#uboot

nxp imx6ull系列的uboot在2024版本中已经变成了通过uboot的dtb初始化了，而不再是写死在uboot代码里。

FEC1和FEC2依靠设备树初始化，

而phy依然还要依靠对应的厂商驱动来完成，即需要在menuconfig里开启对应的设备驱动。

我遇到的问题：

我大概概括一下，我也不知道对不对。
FEC1的初始化过了，但是FEC0无法初始化phy，大概率就是MDIO的问题，MDIO挂载在FEC1上，导致FEC0无法访问。

然后设置FEC1的MAC地址时，需要使用
```
setenv eth1addr
```
而不是
```
setenv ethaddr
```

这样就把问题解决了。