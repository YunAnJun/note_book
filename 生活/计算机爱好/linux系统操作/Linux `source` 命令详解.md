**---
title: "Linux `source` 命令详解"
author: "作者"
date: "2025-08-18"
---

`source` 是 Linux shell 的内置命令，用于 **在当前 shell 环境中执行一个脚本**，而不是开一个新的子 shell 去执行。

语法：

```

source <脚本路径>
# 或者简写为
. <脚本路径>
**

```

sudo apt update
sudo apt install ros-humble-turtlesim
ros2 run turtlesim turtle_teleop_key