#telink开发 

不得不区分一下telink的spp服务，其有着巨大的误导性，需要警惕。

# 标准SPP服务的特性

1. SPP是经典蓝牙的标准服务。
2. SPP就像是两个设备串口之间使用一根串口线连接起来了，所以是纯粹的透传。

# Telink的spp服务特性

1. telink的spp是基于BLE蓝牙实现的，依赖于gatt和att，所以它肯定不是标准的SPP特性
2. telink的spp服务是将串口作为hci接口，将telink的soc作为control来控制，而是不是一个完整的蓝牙设备角色（但是）