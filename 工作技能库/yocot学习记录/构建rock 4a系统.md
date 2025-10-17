#yocto 

第一个系统是例程模拟器，首先构建了
core-image-sato

第二个是例程加上ros2
core-image-minimal

第三个是imx6ull的最小系统
core-image-minimal

第四个是imx6ull 最小系统加上ros2
core-image-minimal
但是失败了,后续发现问题是ros2依赖python3.10以上，但是python3.9之后官方就不再支持32位系统了，所以python3.13在交叉编译的时候直接就失败了，原因就是主机直接将native的include给了宿主机，报错和架构没关系，而是处理器位数，python将64位系统的要求写死在了源码里。所以imx6ull这种32位处理器就不可能跑起来新版的ros2.

第五个是rk3399的最小系统加ros2.
硬件rock pi 4A
我将具体描述一下过程，以此为模板，后续更方便通过yocto构建系统。

首先移植BSP层，rock chip有自己的BSP层，如果处理器没有厂商的meta-bsp。
别碰了它了，快跑！！！

rk3399的板子bsp层是 meta-rockchip

其需要依赖，如下：
meta-openembedded-core
meta-arm

去openembedded下载就好了

然后将新加入的layer切换成poky对应的分支,并且创建自己的分支，我的是walnascar
类似下面的操作：
```
git checkout -b walnascar origin/walnascar
```

其次，更改bblayers.conf，告诉bitbake，构建系统需要加入新下载的层,我的配置如下：

```
BBLAYERS ?= " \

/home/psz/alientek/yocto/poky/meta \

/home/psz/alientek/yocto/poky/meta-poky \

/home/psz/alientek/yocto/poky/meta-yocto-bsp \

/home/psz/alientek/yocto/poky/meta-openembedded/meta-oe \

/home/psz/alientek/yocto/poky/meta-openembedded/meta-multimedia\

/home/psz/alientek/yocto/poky/meta-openembedded/meta-networking \

/home/psz/alientek/yocto/poky/meta-openembedded/meta-python \

/home/psz/alientek/yocto/poky/meta-rockchip \

/home/psz/alientek/yocto/poky/meta-arm/meta-arm \

  

/home/psz/alientek/yocto/poky/meta-ros/meta-ros-common \

/home/psz/alientek/yocto/poky/meta-ros/meta-ros2 \

/home/psz/alientek/yocto/poky/meta-ros/meta-ros2-humble \

"

```


然后更改local.conf，主要告诉bitbake，在layer构建完成后，将哪些成果加入系统

比如，meta-ros构建完了，不将软件包安装进rootfs，我不是白编译了吗

```
# SSH 和调试

EXTRA_IMAGE_FEATURES += "ssh-server-openssh "

  

# IMAGE_INSTALL += "python3 ros2-core ros2-rclpy"

IMAGE_INSTALL:append = " ros-core"

IMAGE_INSTALL:append = " python3"

IMAGE_INSTALL:append = " python3-dev"

```

然后BSP是一个比较特殊的层，不需要通过IMAGE_INSTALL:append 方式告诉bitbake，要安装进系统。而是通过MACHINE告诉bitbake，这个系统构建起来跑在哪个硬件上，每个硬件有自己独特的名字，所以这就告诉了bitbake，哪个bsp要加入系统。如下：

```
MACHINE ??= "rock-pi-4a"

```

我需要提示一下，这个"rock-pi-4a"是什么意思，是meta-rockchip/config/machine下的.conf文件，machine下有很多个.config文件，对应不同的rockchip的芯片和板子，我正好就是rock-pi 4a,所以就选择了。


# 关于发行版  DISTRO

顺便提一句DISTRO宏，在local.conf文件里，这个主要是表明用哪个发行版来构建系统，

- **发行版（Distro）** 在 Yocto 中本质是一个 **配置集合**，用来定义构建出来的系统特性，包括：
    
    1. **编译器选项**（CFLAGS, LDFLAGS）
        
    2. **包管理策略**（rpm, deb, ipk）
        
    3. **默认工具链和库版本**
        
    4. **安全策略、日志策略**
        
    5. **系统服务默认启用情况**


所以总体来说，这就是一个大的配置集合，类似于系统整体的风格，特别是包管理策略我感觉很重要。如果不使用poky，就需要使用其发行版，或者自己构建新的发行版，我暂时还没有兴趣，
暂缓～～～