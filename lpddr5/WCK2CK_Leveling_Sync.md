# WCK2CK Leveling  
Host对WCK和CK之间的相位进行调节（补偿）：
  1. SDRAM对比WCK和CK两个信号的上升沿，将相位检测结果（早了还是晚了）反馈给host  
  2. host找到一组margin较大的参数（delay code）调节wck_t/c
     
Host要配置SDRAM进入WCK2CK Leveling mode：
&emsp;MR18-OP[6]写1 进入, 写0 则退出WCK2CK Leveling mode

# WCK2CK Sync  （spec7.2.1）
**CK域和WCK域之间要同步工作：**  
&emsp;&emsp;比如CK域解析出READ命令，WCK域就要输出数据, 如果没能同步，会导致数据输出的实际靠前/靠后  
（在SDRAM内部,WCK会被分频，用于数据处理相关电路模块(**WCK域**)，**CK域**电路模块负责命令解析)    

Host 让SDRAM内部做一次WCK和CK的同步，场景一般为：  
- WCK2CK Leveling之后
- WCK频率更改
- WCK停止后重新toggle
- CK:WCK 比例改变  



