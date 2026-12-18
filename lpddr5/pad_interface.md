
 **CK_t, CK_c:** <br> &emsp;&emsp; Command clock，是一对差分时钟，只用于CA[6:0] 的采样
 
 **CS:** <br>&emsp;&emsp; 片选，指定那个芯片接收和响应命令，单边沿采样（CK_t的上升沿，也即CK_c的下降沿）
 
 **CA[6:0]:** <br>&emsp;&emsp; command / address 总线，双边沿采样(CK_t上升沿（对应CK_c下降沿）和CK_c的上升沿（对应CK_t下降沿）)
 
 **DQ[15:0]:** <br>&emsp;&emsp; 数据输入/输出总线，一般看作2个byte , 双边沿采样(WCK_t上升沿和WCK_c上升沿)
 
 **WCK[1:0]_t/c:**<br>&emsp;&emsp; Write Clock，差分信号，2对(WCK_t/c是差分对)，每个byte一对，CTRL发给DRAM，用于DQ[15:0]写方向同步
 
 **RDQS[1:0]_t/c:** <br>&emsp;&emsp; Read Data Strobe，差分信号,   2对，每个byte一对，读数据用，DRAM发给CTRL
					       (DRAM产生RDQS的时钟源是WCK，所以读操作过程WCK也要toggle)
						   
**DMI[1:0]:** <br>&emsp;&emsp; Data Mask Inversion，每个位对应DQ的一个byte （用于Data Mask, Data Bus Inversion, ECC）

**ZQ:** <br>&emsp;&emsp; 串一个参考电阻，用于内部电路校准

**RESET_n:** <br>&emsp;&emsp; 异步硬件复位信号，低电平有效  

**VDDQ:** <br>&emsp;&emsp; I/O供电,影响Pad接口信号的摆幅，0.5v,DVFSQ功能时可降低为0.3v  
**VDD1:** <br>&emsp;&emsp; 内部高压电路供电，1.8v  
**VDD2H:** <br>&emsp;&emsp;高速模式下的core电源，1.05v  
**VDD2L:** <br>&emsp;&emsp; 低速，低功耗模式电源（DVFSC/Enhanced DVFSC 功能用的电源）0.9v  


