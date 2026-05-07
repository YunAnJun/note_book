
由于deep sleep模式是需要每次都重启的，所以有一个RAM 保存一些不丢失的信息。
但是由于这种模式用的少，被坑了不少次。
特地记录一下_attribute_data_retention_的特性。

首先的疑问是，_attribute_data_retention_  修饰的变量在芯片上电时会不会初始化呢？
如果正常上电初始化了，那么休眠唤醒时会不会初始化呢？

因为可以保存休眠唤醒时的数据，那么休眠唤醒肯定不能初始化。
而正常上电会不会初始化？如果初始化时的状态一致，那么正常上电应该也不会初始化。

进行实践测试：
```
_attribute_data_retention_ uint8_t low_battery_flag = 123;
void test()
{
	printf("the flag is %d\r\r", low_battery_flag);
	low_battery_flag = 1;
}
```

```
the flag is 123
the flag is 1
the flag is 1
the flag is 1
the flag is 1
```

当设备运行时软件重启
```
the flag is 1
the flag is 1
the flag is 123
the flag is 1
the flag is 1
```

结论，正常上电时会正常初始化，而睡眠唤醒不会初始化，软件复位会正常初始化



当变量没有进行初始赋值呢？上电的值是什么，软件复位会不会覆盖保存数据呢？

```
_attribute_data_retention_ uint8_t low_battery_flag;
void test()
{
	printf("the flag is %d\r\r", low_battery_flag);
	low_battery_flag++;
}
```


```
the flag is 0
the flag is 1
the flag is 2
the flag is 3
the flag is 4
the flag is 0
the flag is 1
the flag is 2
the flag is 3
the flag is 4
```

结论，正常上电时会赋值为0，而睡眠唤醒不会初始化，软件复位会初始化为0.



当复位或者上电时，所有的变量都会被清零，统一成原始状态。而deep_sleep启动时，数据会保留。