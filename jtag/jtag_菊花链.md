# 多个JTAG TAP串联(菊花链结构)：  

- 所有JTAG的TCK, TMS, RST 是并联在一起的  
- TDI,TDO是逐级串接的：  
<img src="https://github.com/yqf007/note_picture/blob/main/jtag/jtag_serial.png" width="500" height="300" alt="jtag菊花链">

			(TDI永远是针对IR，TDO是将IR输出 还是 输出DR由Tap状态机决定)  
      
1. 多个JTAG的IR 是串接在一起的   IR0 - IR1- IR2  
    a). 每次操作发指令，要在SHIFT-IR状态下把所有IR bit都填满，即，预先要准备所有IR(IR0 - IR1- IR2 )的数据  
    b). 目标IR填正常指令操作码，其他IR填BYPASS指令操作码  
		
2. 多个JTAG的DR串接在一起 DR0 - DR1 - DR2  
		&emsp;如果某个DR对应的JTAG被Bypass（IR是BYPASS操作码）,则此DR参与移位时只占1bit，**这一点和IR不一样**

> **不管是否存在多个TAP串联，只要对IR寄存器进行移位写入，TDO就会把IR的旧数据进行移位输出**
