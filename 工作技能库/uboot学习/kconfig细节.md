
被坑了好久，真是无语死了

```
CONFIG_TARGET_MX6ULL_14X14_EVK=y
```
就是将
```
config TARGET_MX6ULL_14X14_EVK
	bool "Support mx6ull_14x14_evk"
	depends on MX6ULL
	select BOARD_LATE_INIT
	select DM
	select DM_THERMAL
	select IOMUX_LPSR
	imply CMD_DM

```
这个配置选中，也就是打开了
```
if TARGET_MX6ULL_14X14_EVK

config SYS_BOARD
	string
	default "mx6ullevk"
	prompt "System Board"

config SYS_VENDOR
	string
	default "freescale"
	prompt "Vendor"

config SYS_CONFIG_NAME
	string
	default "mx6ullevk"
	prompt "Config Name"

config IMX_CONFIG
	string
	default "board/freescale/mx6ullevk/imximage.cfg"
	prompt "IMX Config File"

endif


```