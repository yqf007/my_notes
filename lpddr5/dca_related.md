# DCA:  
**Duty Cycle Adjuster**, SDRAM内用于调整WCK占空比的模块, WCK有2根线(差分对),所以有2个DCA模块（DCAL,DCAU）  
&emsp;&emsp;**DCAL:** DCA for Lower Byte，通过配置MR30 OP[3:0]实现  
&emsp;&emsp;**DCAU:** DCA for Upper Byte，通过配置MR30 OP[7:4]调节  
<img src="https://github.com/yqf007/note_picture/blob/main/ddr/wck_dqs_relationship.png" width="600" height="400">  
RDQS_c/t源头是WCK_c/t， 即，调节WCK也会影响RDQS差分信号：  
&emsp;&emsp;**WCK_t的调整** &emsp;影响到RDQS_t, 在上升沿采集DQ/DMI总线的even data  bit
&emsp;&emsp;**WCK_c的调整** &emsp;影响到RDQS_c，在上升沿采集DQ/DMI总线的odd data  bit

# RDCA(Read DCA)
RDCA 只针对Read路径上的WCK_t/c调节，也分RDCAL（MR69 OP[3:0]）和RDCAU （MR69 OP[7:4]）
> 1. 可选的功能,MR24 OP[4] 指示是否支持RDCA （1则支持，0则不支持）
> 2. Read WCK的源头还是WCK，所以必须放在源头WCK DCA(指的是文本第一个标题的内容)之后使用RDCA
> 3. RDCA调节Read WCK_t/c 对RDQS和DQ 数据采集的影响和源头WCK DCA一样，见上图

# DCM（Duty Cycle Monitor）  
监控SDRAM内部WCK占空失真情况  
DCML0,DCML1对应Lower Byte
DCMU0,DCMU1对应Upper Byte

DCM通过**MR26 OP[0]** 控制，写1发起，写0终止。
> DCM发起前 要先进行一次WCK2CK Sync - Fast Sync
> DCM期间WCK要一直toggle
