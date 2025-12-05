#linux操作系统配置 

## Ubuntu 配置静态 IP 教程

本教程适用于 **Ubuntu 18.04 及以上** 系统（使用 netplan 管理网络）。  

---

## 1️⃣ 查看当前网卡信息

使用以下命令查看网络接口及 IP 信息：

```
ip addr
```

示例输出：

```
2: enp67s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether d4:5d:64:55:9f:45 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.103/24 brd 192.168.1.255 scope global noprefixroute enp67s0
```
注意网卡名称，例如 enp67s0。

## 2️⃣ 编辑 netplan 配置文件
查看 netplan 配置文件：
```
ls /etc/netplan/
```
通常文件名为 01-netcfg.yaml 或类似名字。

打开编辑：
```
sudo nano /etc/netplan/01-netcfg.yaml
```

修改或添加静态 IP 配置，例如：

IP：192.168.1.200
子网掩码：24（即 255.255.255.0）
网关：192.168.1.1
DNS：8.8.8.8, 8.8.4.4

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp67s0:
      dhcp4: no
      addresses: [192.168.1.200/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```
⚠️ 注意缩进必须是空格，不能用 Tab。

## 3️⃣ 应用配置

```
sudo netplan apply
```
如果没有报错，说明配置已经生效。

## 4️⃣ 验证 IP 配置
查看 IP 是否生效：

```
ip addr show enp67s0
```

测试网络连通性：

```
ping 8.8.8.8
```

## 5️⃣ 小提示
确保所分配的 IP 不会与网络中其他设备冲突。

如果你使用的是 Ubuntu 16.04 或更早版本，需要编辑 /etc/network/interfaces 来设置静态 IP。

对于虚拟机，网卡名可能是 ens33、enp0s3 等，请对应修改配置文件中的网卡名称。


