<img src="https://github.com/yqf007/note_picture/blob/main/jtag/arc_jtag_reg.png" width="500" height="300">
ARC CPU JTAG寄存器有一个IR 其他都是DR：  

- JTAG Tap	SHIFT-IR状态下，IR通道 操作的寄存器是INSTRUCTION REGISTER
- JTAG Tap	SHIFT-DR状态下，DR通道 操作的寄存器取决于INSTRUCTION REGISTER的内容  
>&emsp;&emsp;&emsp; 比如（ARC CPU JTAG）：如果上一步IR寄存器的值是0x8，则DR通道操作的是JTAG STATUS REGISTER
