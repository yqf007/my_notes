**Training场景：** Write Link ECC使能时(写数据启用ECC)

特点：RDQS_t pin在 **写操作** 时用于发送校验信息（Parity），**读操作时仍然作为时钟功能**
Training对象: WCK,DQ,RDQS_t，MR26 OP[6]表示当前SDRAM是否支持WCK-RDQS_t Training模式
