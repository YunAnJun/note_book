#yocto 
## 1️⃣ 配方的概念

- **配方（recipe）** 是 Yocto/BitBake 构建系统中的核心单元。
    
- 它定义了 **如何从源码构建一个包（package）**，包括：
    
    - 从哪里获取源码
        
    - 如何配置和编译
        
    - 安装到目标文件系统的位置
        
    - 依赖哪些其他包
        

换句话说，**配方就是告诉 BitBake“如何把源代码变成一个可用软件包”**。

---

## 2️⃣ 配方文件类型

- **`.bb`** → 主配方文件
    
    - 例如 `busybox_1.35.0.bb`
        
    - 描述一个软件包的构建规则
        
- **`.bbappend`** → 配方扩展文件
    
    - 用于在自定义 layer 中修改或扩展已有配方
        
    - 例如在 `meta-myboard/recipes-core/busybox/busybox_%.bbappend`
        

> 每个配方文件名通常包含 `<软件名>_<版本>.bb`，用 `%` 也可以做通配。

---

## 3️⃣ 配方的核心内容

一个配方通常包含以下内容：

|项目|说明|
|---|---|
|`DESCRIPTION`|软件简介|
|`HOMEPAGE`|官方网站|
|`LICENSE`|许可协议|
|`SRC_URI`|源码获取地址（Git、tarball 等）|
|`DEPENDS`|构建时依赖的其他配方|
|`RDEPENDS_<image>`|运行时依赖包（镜像使用）|
|`S`|源码解压目录|
|`do_configure`, `do_compile`, `do_install`|构建步骤（task），可自定义|
|`FILES_*`|指定安装到目标文件系统的文件路径|
|`BB_NO_NETWORK`|禁止下载网络资源（可选）|
|`SRC_URI[sha256sum]`|校验源码完整性|

---

## 4️⃣ 配方的构建流程（BitBake Task）

1. **do_fetch** → 下载源码
    
2. **do_unpack** → 解压源码
    
3. **do_patch** → 应用 patch
    
4. **do_configure** → 配置编译参数
    
5. **do_compile** → 编译源码
    
6. **do_install** → 安装到临时目录
    
7. **do_package** → 打包成目标格式（ipk/rpm/deb）
    
8. **do_package_write_ipk/rpm/deb** → 写入输出包
    

> 每个 task 都可以被覆盖或扩展。

---

## 5️⃣ 配方与 layer 的关系

- 每个 layer 下有很多配方，通常按功能分类存放在 `recipes-*` 文件夹：
    

`meta-myboard/ ├── recipes-core/ │   └── busybox_1.35.0.bb ├── recipes-bsp/ │   └── u-boot_2021.04.bb └── recipes-kernel/     └── linux-yocto_5.15.bb`

- layer 决定配方的来源和优先级
    
- 配方决定包的构建方式和依赖关系
    

---

## 6️⃣ 总结

- **配方 = 软件包的构建说明**
    
- 配方描述 **源码获取、依赖、编译和安装规则**
    
- `.bb` 是主配方，`.bbappend` 用于扩展
    
- 配方和 layer 紧密结合，layer 管理配方的组织和优先级



配方（recipe）本质上是 **BitBake 的脚本/配置语言文件**，介于 **配置文件和脚本语言之间**，不是传统意义上的 shell 脚本，但可以在其中嵌入 shell 命令。

- **文件扩展名**：`.bb`（主配方）、`.bbappend`（扩展配方）
    
- **语言类型**：BitBake 专用语法，类似 Python 风格 + Shell 命令
    
- **特点**：
    
    - 用变量和函数描述构建流程
        
    - 可以定义 task（do_fetch、do_compile、do_install 等）
        
    - 可以调用 shell 命令完成实际操作