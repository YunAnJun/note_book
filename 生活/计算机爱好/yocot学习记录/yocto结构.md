
#yocto
yocto以poky项目作为模板，在此基础上增删配置，定制化自己的项目。

poky/build/conf/bblayer.conf是核心文件，描述了项目包含的所有layer。

poky/build/conf/local.config也是核心文件，描述了项目的一些设置参数比如：
|配置项|说明|
|---|---|
|`MACHINE`|指定目标硬件板子（例如 qemux86-64 或 imx6ull-evk）|
|`DISTRO`|指定发行版（例如 poky）|
|`PACKAGE_CLASSES`|指定打包格式（rpm/deb/ipk）|
|`IMAGE_INSTALL`|默认安装的软件包列表|
|`DL_DIR`|下载源代码的缓存目录|
|`SSTATE_DIR`|共享 sstate 缓存目录|
|`TMPDIR`|构建输出目录|
|`BB_NUMBER_THREADS` / `PARALLEL_MAKE`|构建并行线程数|
|`EXTRA_IMAGE_FEATURES`|镜像额外功能（ssh-server、debug-tweaks 等）|
```
MACHINE ?= "qemux86-64"
DISTRO ?= "poky"
PACKAGE_CLASSES ?= "package_rpm"
EXTRA_IMAGE_FEATURES ?= "debug-tweaks"
BB_NUMBER_THREADS ?= "8"
PARALLEL_MAKE ?= "-j 8"
DL_DIR ?= "/home/user/poky-downloads"
SSTATE_DIR ?= "/home/user/poky-sstate-cache"
```

而yocto就是要根据local.config的参数，去构建layer的内容。

每个layer在物理上就是一个目录，目录名以meta开头，结构为：
```
poky/
├── meta
│   ├── conf/layer.conf
│   └── recipes-core/
├── meta-poky
│   ├── conf/layer.conf
│   └── recipes-graphics/
├── meta-yocto-bsp
│   ├── conf/layer.conf
│   └── recipes-bsp/
```

##  layer.conf 的作用

- 每个 layer 的 `conf/layer.conf` 文件是 **该 layer 的核心配置**，包含：
    
    - `BBPATH`、`BBFILES`（配方路径）
        
    - `LAYERDEPENDS`（依赖其他 layer）
        
    - 优先级 `BBFILE_PRIORITY`
        
- BitBake 根据 layer.conf 知道 **这个 layer 提供哪些配方和功能**


layer是配方的容器，而配方(recipes)就是yocto系统最小的构建执行单元，可以说就是最基本的脚本执行文件，配方的内容决定了谁去做什么工作，需要什么成果。


