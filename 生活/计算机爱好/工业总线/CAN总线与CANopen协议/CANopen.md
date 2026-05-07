#CANopen

**CANopen** 是一种运行在 **CAN 总线之上的标准化工业通信协议**。  
它的目标是：**让不同厂商的设备在 CAN 上可以互相兼容通信**。

可以把它理解成：

CAN        = 通信公路  
CANopen    = 交通规则  
设备       = 车辆

它主要用于：

- 机器人
- 伺服驱动
- 工业自动化
- 医疗设备
- AGV
- CNC

---

# 一、CANopen是谁制定的

CANopen 由工业组织 **CAN in Automation（CiA）** 制定。

核心规范：

- **CiA 301** —— CANopen通信规范
- **CiA 402** —— 伺服驱动规范
- **CiA 401** —— I/O模块

所以很多工业伺服电机都会说：

支持 CiA402

意思就是 **标准化电机控制接口**。

---

# 二、CANopen解决了什么问题

普通 CAN 只有：

ID + DATA

但 **没有定义数据含义**。

例如：

ID 0x201  
DATA 01 02 03 04

别人根本不知道：

- 是速度？
- 电流？
- 位置？

于是 CANopen 统一规定：

### 1 设备地址

叫 **Node ID**

1 ~ 127

例如：

Node 1  电机  
Node 2  传感器  
Node 3  IO模块

---

### 2 对象字典

这是 CANopen **最核心概念**。

设备内部数据被组织成：

Index + SubIndex

类似：

0x2000 设备参数  
0x6040 控制字  
0x6041 状态字  
0x6064 实际位置

例如：

0x6064:00  = 当前电机位置

这就类似 **Modbus寄存器**。

---

# 三、CANopen通信方式

CANopen有四种通信机制。

---

# 1 NMT（网络管理）

Network Management。

用于 **控制设备状态**。

设备状态机：

Initialization  
↓  
Pre-operational  
↓  
Operational  
↓  
Stopped

典型流程：

主站启动网络  
↓  
设备进入Operational  
↓  
开始工作

NMT报文：

ID = 0x000  
DATA = [command][node]

例如：

01 01

表示：

启动 Node 1

---

# 2 PDO（过程数据）

PDO 是 **实时数据通信**。

特点：

无确认  
无请求  
实时广播

例如：

电机位置  
电机速度  
传感器数据

PDO分两种：

### TPDO

Transmit PDO

设备发送。

例如：

电机 → 上位机

---

### RPDO

Receive PDO

设备接收。

例如：

上位机 → 电机

---

PDO特点：

最多 8 bytes  
实时  
延迟低

适合：

实时控制

---

# 3 SDO（服务数据）

SDO用于 **读写参数**。

类似：

Modbus读寄存器

典型操作：

读取对象字典  
写参数  
配置设备

通信方式：

请求 → 响应

结构：

Client  
Server

例如：

读取 0x6064

---

# 4 SYNC（同步）

SYNC用于 **多设备同步**。

例如：

多个电机同时执行

SYNC帧：

ID = 0x080

发送后：

所有设备同时执行PDO。

常见于：

机器人  
多轴系统

---

# 四、CANopen报文ID规则

CANopen大量利用 **CAN ID 编码信息**。

例如：

|功能|CAN ID|
|---|---|
|NMT|0x000|
|SYNC|0x080|
|TPDO1|0x180 + NodeID|
|RPDO1|0x200 + NodeID|
|SDO request|0x600 + NodeID|
|SDO response|0x580 + NodeID|
|Heartbeat|0x700 + NodeID|

例如：

NodeID = 1

TPDO1 = 0x181  
RPDO1 = 0x201  
SDO request = 0x601  
SDO response = 0x581

---

# 五、对象字典示例

电机常见对象：

|Index|名称|
|---|---|
|0x6040|Control Word|
|0x6041|Status Word|
|0x6060|Operation Mode|
|0x6064|Position|
|0x606C|Velocity|

例如：

0x6040 = 控制字

位定义：

bit0 使能  
bit1 运行  
bit2 停止

---

# 六、典型伺服控制流程（CiA402）

例如控制电机：

### 1 启动

发送：

ControlWord = 0x0006

---

### 2 使能

ControlWord = 0x000F

---

### 3 设定模式

0x6060 = 1

模式：

|模式|说明|
|---|---|
|1|位置模式|
|3|速度模式|
|8|CSP模式|

---

### 4 发送目标位置

0x607A = 目标位置

---

# 七、为什么机器人喜欢 CANopen

原因很现实。

### 1 实时性

PDO广播：

延迟很低

---

### 2 多节点

CAN天然支持：

几十个设备

---

### 3 标准化

不同厂商电机：

都支持 CiA402

---

### 4 同步控制

SYNC可以：

多个电机同时运动

机器人非常需要。

---

# 八、CANopen vs Modbus

|特性|CANopen|Modbus|
|---|---|---|
|实时性|高|低|
|同步控制|支持|不支持|
|多主|支持|不支持|
|数据长度|8B|256B|
|机器人|常用|很少|

所以：

机器人 → CANopen  
PLC设备 → Modbus

---

# 九、工程上一个非常关键的事实

很多机器人电机 **表面上说 CAN**。

实际上：

CAN + 私有协议

例如：

- MIT motor
- ODrive
- DJI电机

都 **不是 CANopen**。

只是：

自定义CAN协议