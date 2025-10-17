#yocto 

在构建imx6ull 系统的过程中，需要在官方的layer上定制自己的layer，与AI交流之后，知道了如下的层叠加关系。

## Yocto 的 Layer 覆盖机制

Yocto 里有 **配方 (recipe)** 和 **layer (元层)** 的概念。所谓“覆盖”，主要是指当多个 layer 都提供了对同一个配方或配置的修改时，BitBake 如何决定最终结果。

---

### 1. 覆盖的几种方式

#### (1) **`.bbappend` 文件叠加**

- `.bbappend` 文件会“附加”到原始 `.bb` 配方上。
    
- 原始 `.bb` 配方必须存在，否则 `.bbappend` 会被忽略。
    
- 同一个配方可以有多个 `.bbappend`，它们会按照 **layer 优先级** 顺序依次应用。
    
- 常见用途：增加 `SRC_URI`、修改 `do_compile:append()`、改配置项。
    

#### (2) **同名配方替换**

- 如果两个 layer 里都有一个完全相同名字的配方（比如 `u-boot-fslc_2025.01.bb`），那么 **优先级高的 layer** 会覆盖掉优先级低的。
    
- 优先级由 `layer.conf` 里的 `BBFILE_PRIORITY` 定义。
    
    - 默认：后加的 layer 会比前加的优先级高。
        
    - 可以手动设：
        
        `BBFILE_PRIORITY_meta-yun-an-bsp = "9" BBFILE_PRIORITY_meta-freescale = "8"`
        
- 这种方式相当于完全替换原配方。
    

#### (3) **conf/ 配置覆盖**

- 在 `layer.conf` 里，可以覆盖/追加全局变量，比如 `MACHINEOVERRIDES`、`DISTRO_FEATURES` 等。
    
- 高优先级 layer 的配置会覆盖低优先级的。
    

---

### 2. 优先级和顺序

- **搜索顺序**：BitBake 会从所有启用的 layer 中扫描 `.bb` 和 `.bbappend` 文件。
    
- **优先级规则**：
    
    1. `.bbappend` → 原始 `.bb` 配方必须存在。
        
    2. 多个 `.bbappend` 会按 `layer 优先级` 顺序应用。
        
    3. 如果有多个同名 `.bb` 配方 → 只会取优先级最高的那个。
        

---

### 3. 覆盖示例

假设：

- `meta-freescale` 提供 `u-boot-fslc_2025.01.bb`
    
- `meta-yun-an-bsp` 提供 `u-boot-fslc_2025.01.bbappend`
    

编译时流程是：

1. BitBake 先解析 `u-boot-fslc_2025.01.bb`
    
2. 然后加载 `u-boot-fslc_2025.01.bbappend`（因为名字匹配）
    
3. 如果还有别的 `.bbappend`，继续按优先级叠加
    
4. 最终生成合并后的配方执行
    

---

### 4. 验证覆盖

几个常用命令：

`# 查看某个配方最终叠加了哪些 append bitbake-layers show-appends u-boot-fslc  # 查看某个包是由哪个配方生成的 bitbake-layers show-recipes u-boot-fslc  # 显示所有 layer 的优先级 bitbake-layers show-layers`

---

✅ **一句话总结：**  
Yocto 的覆盖机制依赖 **layer 优先级**，通过 `.bbappend` 来叠加修改，通过同名 `.bb` 来完全替换，最终谁生效取决于 `BBFILE_PRIORITY`。
### 推荐路径习惯

虽然路径不强制，但 __官方推荐在 recipes-_ 目录下保持相似的分层结构_*，这样方便管理。

比如你自建的 layer：

`meta-yun-an-bsp/  └── recipes-bsp/      └── u-boot/          └── u-boot-fslc_2025.01.bbappend`

虽然放到 `recipes-core/` 里也能生效，但别人一看就懵。保持和原始配方大致相似的分类目录是最佳实践。

- **layer 优先级**决定了谁覆盖谁（`layer.conf` 里的 `BBFILE_PRIORITY`）。
    
- **bbappend 文件名**必须和原配方匹配：`<pn>_<pv>.bbappend` 或者 `<pn>_.bbappend`。

