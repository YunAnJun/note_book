#telink开发

使用如下函数进行DMA发送
```
void uart_send_dma(unsigned char* Addr)
```

有一个需要关注的点是，addr的前四个数据是发送长度，所以发送是从第五个数据开始发送的。