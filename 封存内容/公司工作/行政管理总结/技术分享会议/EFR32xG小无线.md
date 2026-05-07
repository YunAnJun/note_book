#技术交流

小无线简介
470~915MHZ的无线通信方式

支持多协议
long rang profile


模板推荐
bluetooth rail dmp of freertos

核心文件
rail_config.c
rail_config.h

railconfig.json

sub_g 由于是私有协议，可以很灵活的设置起始频点以及信道数，信道间隔。
我们推荐100KHZ的信道间隔。实际测试135KHZ以上


470MHZ  510MHZ
135kHZ    

470MHZ ~ 490 MHZ

490MHZ ~ 510 MHZ

信道一般固定不变，只会选择固定的信道。


fifo_hold,

fifo_release





