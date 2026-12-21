# DCA:  
Duty Cycle Adjustment, SDRAM内用于调整WCK占空比的模块, WCK有2根线(差分对),所以有2个DCA模块（DCAL,DCAU）  
&emsp;&emsp;**DCAL:** DCA for Lower Byte，通过配置MR30 OP[3:0]实现  
&emsp;&emsp;**DCAU:** DCA for Upper Byte，通过配置MR30 OP[7:4]调节  

