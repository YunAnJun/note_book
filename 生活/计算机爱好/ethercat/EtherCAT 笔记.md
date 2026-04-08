


## 1. 基础概念

### 1.1 状态机

EtherCAT 从站状态机：

INIT → PRE-OP → SAFE-OP → OP

- **INIT**：初始化状态
    
- **PRE-OP**：可配置，从站 PDO/SDO 配置
    
- **SAFE-OP**：数据 I/O 安全检查
    
- **OP**：操作状态，周期 PDO 通信
    

---

### 1.2 SDO (Service Data Object)

- 用于访问从站对象字典（Object Dictionary）
    
- 主站通过 SDO 读取/写入从站参数
    
- 可用于配置 PDO Mapping、Firmware 升级（FoE）等
    

### 1.3 PDO (Process Data Object)

- 用于实时数据交换（I/O 数据）
    
- 分为输入 PDO / 输出 PDO
    
- 类似“控制总线 + 数据总线”，直接传递周期数据
    
- 通过 Datagram 在周期帧中传输
    

---

### 1.4 Mailbox

- 用于从站向主站传递非周期性或较大消息（CoE、FoE、SDO）
    
- **从站不能独立生成帧**
    
- 依赖主站周期帧预留的 Mailbox Datagram 段
    
- 主站解析 Mailbox 数据
    

---

## 2. 主从通信机制

### 2.1 周期帧 (Cyclic Frame)

- **由主站发出**，包含：
    
    - 输出 PDO Datagram
        
    - 输入 PDO Datagram
        
    - 可选 Mailbox Datagram
        
- **从站操作**：
    
    - 修改属于自己的 Datagram
        
    - 更新 WKC
        
    - 不生成新帧
        
- **帧回流**：
    
    - 帧完整返回主站
        
    - WKC 累加用于检查每个 Datagram 是否被处理
        

---

### 2.2 Datagram

- 每个 Datagram 对应一个从站的数据操作（PDO 或 Mailbox）
    
- 结构：
    

|字段|长度|说明|
|---|---|---|
|Command|1B|LRW/APRD/APWR/FoE/CoE 等|
|Address / Index|1~2B|从站地址或对象索引|
|Length|2B|数据长度|
|Data|N B|实际 PDO / Mailbox|
|Working Counter (WKC)|2B|从站处理计数|
|Next Datagram Offset|2B|0 = 最后一个|

- **转发规则**：
    
    - Datagram 不属于从站 → 透传，不修改
        
    - Datagram 属于从站 → 修改数据，WKC+1
        
    - 帧始终完整流向下一从站或回到主站
        

---

### 2.3 WKC (Working Counter)

- 用于判断 Datagram 是否被目标从站成功处理
    
- **累加规则**：
    
    - 从站处理自己的 Datagram → WKC+1
        
    - 非目标从站 → WKC 不变
        
- 主站收到帧后：
    
    - WKC == 期望值 → 所有从站 Datagram 成功
        
    - WKC < 期望值 → 网络或从站异常
        

---

## 3. Mailbox 上报机制

- 从站“主动发送” Mailbox = 写入主站周期帧预留的 Mailbox Datagram
    
- 必须依赖周期帧，如果周期帧中没有 Mailbox Datagram → 无法上报
    
- 可选：
    
    - 固定长度 Mailbox
        
    - 可变长度 Mailbox
        
- WKC 累加记录 Mailbox Datagram 是否被处理
    

---

## 4. 星型拓扑与交换机

- 主站仍然发送单条周期帧
    
- EtherCAT 交换机（Junction）：
    
    - **Cut-Through 转发** → 收到帧头就开始转发
        
    - 不缓存帧，不生成新帧
        
- 每条分支从站修改自己的 Datagram
    
- 帧回到主站，WKC 已累加所有从站修改情况
    
- 实时性仍然高（延迟几微秒到十几微秒）
    

---

## 5. Mailbox 的可选性

- 不需要上报时，主站周期帧可以 **不预留 Mailbox Datagram**
    
- 简单 I/O（例如 LED、开关） → 只包含 PDO Datagram
    
- 复杂控制或需要上报 → 必须预留 Mailbox Datagram
    

---

## 6. EtherCAT 帧完整结构

```
Ethernet Header:  
+-------------------------------+  
| Dest MAC | Src MAC | EtherType |  
+-------------------------------+  
  
EtherCAT Frame:  
+-------------------------------+  
| EtherCAT Header               |  
| Datagram 1 (PDO/Mailbox/WKC) |  
| Datagram 2 (PDO/Mailbox/WKC) |  
| ...                           |  
+-------------------------------+  
| FCS (CRC 4B)                  |  
+-------------------------------+
```

- 主站发出 → 从站按 Datagram 修改 → 帧回流主站
    
- 每个 Datagram 对应一段从站操作，可能包含 PDO 或 Mailbox
    

---

## 7. 总结

1. **Datagram** = 单个从站操作单元，可包含 PDO / Mailbox
    
2. **周期帧** = 主站发出的完整帧，包含多个 Datagram
    
3. **WKC** = 记录 Datagram 是否被处理
    
4. **Mailbox Datagram** = 可选，从站上报数据依赖此空间
    
5. **星型拓扑** = 帧通过 Cut-Through 交换机，保持高实时性
    
6. **简单 I/O** 可以省掉 Mailbox Datagram