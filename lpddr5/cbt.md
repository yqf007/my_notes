# LPDDR5 CBT

**CBT主要训练：**
- VREF(CA), 指CA的裁决电平，默认电平适配低频，需要经过train来适配高频场景
- CA/CS相对于CK的时序，即CA,CS的采用相位

**LPDDR5支持2个CBT Mode:**
- Mode1:host在CA上发training pattern,SDRAM采集后通过DQ再发回给host
- Mode2:相比mode1 可以通过DQ/DMI 在CBT过程中动态修改SDRAM的VREFF(CA)

**CBT Mode1相关:**  
| | |
|---:|:---|
|&emsp;&emsp;**MR13 OP[6]**|CBT Mode 是选择哪一种CBT 交互协议(mode1,还是mode2)
|&emsp;&emsp;**MR16 OP[5:4]**| CBT 字段是选择当前CBT使用哪一组FSP档位的参数对Command Bus进行Training 
|&emsp;&emsp;**MR16 OP[3:2]**| FSP-OP 字段是非训练模式时，选择的FSP参数档位（从CBT退出后，实际的FSP会变为MR16 OP[3:2]表示的档位）

## **CBT Mode1, 进入和退出流程:**  
	1. MR13 OP[6] 写0，选择CBT Mode1 (只是选了CBT 用Mode1, 还没进入CBT Mode)  
	2. MR16 OP[5:4] 选择某个FSP（选择在某个FSP下进行CBT），DQ[7]信号线要一直拉低  
	3. DQ[7] 拉高：SDRAM用WCK采集到DQ[7]拉高后，将FSP切换到 第 2) 步MR16 OP[5:4]设置的档位，正式进入CBT Mode  
    4. 等待tCAENT之后，SDRAM就可以接收CA总线（只用CA[6:0]）上的CA training pattern 了（即，Host发送training pattern)  
   	5. SDRAM把收到的CA Training Pattern进行采用并通过DQ总线(只用DQ[6:0)再输出给Host
											 (由Host通过采集DQ上的数据判断SDRAM是否正常接收数据)  
   	6. 退出CBT mode: 将DQ[7]拉低，等待指定时间后将MR16 OP[5:4] 清0，SDRAM会自动将FSP切回MR16 OP[3:2]指定的档位    
	
**CBT Mode1:** 是让SDRAM 采集CA training pattern 然后再通过DQ[6:0]发回给Host
             这个过程Host可以不断调节自己的参数，找个一组margin最大的值，算是controller对自己的phy进行train  

## **CBT Mode2, 进入和退出流程:**  
1. MR13 OP[6] 写1，选择CBT Mode2
2. MR16 OP[5:4] 选择某个FSP
3. DQ[7] 拉高：SDRAM用WCK采集到DQ[7]拉高后，将FSP切换到 第 2) 步MR16 OP[5:4]设置的档位，正式进入CBT Mode
   
   &emsp;&emsp;进入CBT Mode2后，DMI[0]用来表示DQ[6:0]的传输方向:
   
| DMI[0]电平 | DQ[6:0]方向 |
|---:|:---|
DMI[0]拉高 | DQ[6:0]用于host给SDRAM发数据
DMI[0]拉低 | DQ[6:0]SDRAM给Host发数据  


   &emsp;&emsp;Host发给SDRAM的VREF(CA)档位通过DQ[6:0]发送,并把DMI[0]拉高,SDRAM通过WCK采样到DMI[0]拉高后，采样DQ[6:0]，并更新电路的VREF(CA)  
4. Host把DMI[0]拉低，并开始通过CA[6:0]发送CA Training pattern,SDRAM通过DQ[6:0]把收到的pattern打回给Host，Host判断当前CA时序是否正常  
5. Host通过把DQ[7]拉低让SDRAM退出CBT,等待指定时间后将MR16 OP[5:4] 清0，SDRAM会自动将FSP切回MR16 OP[3:2]指定的档位


   
