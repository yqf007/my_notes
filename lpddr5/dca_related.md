# DCA:  
**Duty Cycle Adjuster**, SDRAM内用于调整WCK占空比的模块, WCK有2根线(差分对),所以有2个DCA模块（DCAL,DCAU）  
&emsp;&emsp;**DCAL:** DCA for Lower Byte，通过配置MR30 OP[3:0]实现  
&emsp;&emsp;**DCAU:** DCA for Upper Byte，通过配置MR30 OP[7:4]调节  
<img src="https://github.com/yqf007/note_picture/blob/main/ddr/wck_dqs_relationship.png" width="600" height="400">  
RDQS_c/t源头是WCK_c/t， 即，调节WCK也会影响RDQS差分信号：  
&emsp;&emsp;**WCK_t的调整** &emsp;影响到RDQS_t, 在上升沿采集DQ/DMI总线的even data  bit
&emsp;&emsp;**WCK_c的调整** &emsp;影响到RDQS_c，在上升沿采集DQ/DMI总线的odd data  bit

# RDCA(Read DCA)
RDCA 只针对Read路径上的WCK调节，也分RDCAL和RDCAU  
> 1. 可选的功能
> 2. Read WCK的源头还是WCK，所以必须放在源头[WCK DCA](#dca)之后
