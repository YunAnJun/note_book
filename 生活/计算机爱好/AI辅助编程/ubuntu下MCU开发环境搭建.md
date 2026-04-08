#AI辅助编程 

现在cursor最兼容的就是linux了，基本可以无感连接。
一方面linux是gcc的原生环境，另一方面cursor可以ssh无感连接linux，非常契合我现在的虚拟机开发方式。
以下是我的选择：
操作系统： ubuntu 24.02
编辑器： vscode
编译器： arm-none-eabi-gcc
构建工具： cmake
调试工具： openocd cortex-debug

安装arm-none-eabi-gcc
安装vscode
安装cubemx
安装cortex-debug，cmake tool， c/c++，arm assembly四个插件


stm32芯片中，使用cubemx可以直接生成cmake格式的工程，vscode打开之后就会自动识别了。

