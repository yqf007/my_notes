**ZQ Calibration:**  
&emsp; - 初始化阶段会自动执行一次，但是校准值并没有立刻被锁存更新到电路  
&emsp; - 两种模式： **Background Calibration**(ddr自动校准各种阻抗) or **Command-Based Calibration**（host主动发起）

**1.Background Calibration：**    
&emsp;&emsp; SDRAM 实时自动校准，但是新的校准码只是实时的更新在寄存器中，还是需要host发ZQCAL Latch，校准码才会生效到实际电路中：  
			校准结束，如果产生新的校准码（和上一次锁存的值不一样）MR4 OP[5] 会置位 （应该是收到ZQCAL Latch命令后清0）  
			host两种可选操作:    
				&emsp;&emsp; 1. host检测MR4 OP[5]，看到更新则发送ZQCAL Latch command  
				&emsp;&emsp; 2. host直接周期性发ZQCAL Latch command，不用检测MR4 OP[5]

**2.Command-Based Calibration:**
				Host Controller 发送ZQCal Start 让DRAM开始进行ZQ Cal,等待tZQCAL4/8/16(根据die的数量选择)   
			然后发ZQCal Latch命令    

> **小结**： 校准只是得到新的参数，还需要ZQCal Latch命令进行锁存
