#MK8000

由于测过好几次的拉距，但是最近我要拉距时又出现了协议的问题，这个确实烦到我了，所以我决定总结一下拉距的协议。

poll帧格式
```
    uint8_t frameCtrl[2];                   //  frame control bytes 00-01

    uint8_t seqNum;                         //  sequence_number 02

    uint8_t panID[2];                       //  PAN ID 03-04

    uint8_t destAddr[ADDR_BYTE_SIZE_S];     //  05-06

    uint8_t sourceAddr[ADDR_BYTE_SIZE_S];   //  07-08
    
    uint8_t fCode;                          // msgdata+0

    uint8_t rNum;

    uint32_t rangnum;
    
```


resp帧格式
```

    uint8_t frameCtrl[2];                   //  frame control bytes 00-01

    uint8_t seqNum;                         //  sequence_number 02

    uint8_t panID[2];                       //  PAN ID 03-04

    uint8_t destAddr[ADDR_BYTE_SIZE_S];     //  05-06

    uint8_t sourceAddr[ADDR_BYTE_SIZE_S];   //  07-08
    
    uint8_t fCode;                          // msgdata+0

    uint8_t rNum;

    uint32_t rangnum;
    
    uint8_t fCode;                      // msgdata+0

    uint8_t slotCorr_us     [4];

    uint8_t rNum;

    uint8_t x_cm            [2];        // X coordinate of Tag wrt Node in centimeters [0..65535cm]

    uint8_t y_cm            [2];        // Y coordinate of Tag wrt Node in centimeters [0..65535cm]

    uint8_t clkOffset_pphm  [2];        // part per (hundreds of millions) = (100*ppm)

```

final帧格式
```


```