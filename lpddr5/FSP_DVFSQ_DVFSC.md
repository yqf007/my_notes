# FSP
**Frequency Set Point** , 是指某个性能档位对应的一组参数配置（时序相关，驱动强度，…）  
- MR16 OP[3:2]用来配置正常工作场景下的FSP-OP, 值0/1/2分别对应spec里面的FSP-OP[0/1/2],spec Table-25 有说明  
（CBT下通过MR OP[5:4]配置CBT场景下的FSP-OP，CBT退出后电路仍然恢复为MR16 OP[3:2]指定的参数档位）  

- MR16 OP[1:0]用来控制FSP-OP[0/1/2]是否可被配置，即，控制MR16 OP[3:2]  


> 1.上电默认FSP-OP 值为FSP-OP[0] ,即，默认值是0，上电默认的参数只用于低速场景  
> 2. 必须先通过FSP-WR字段(MR16 OP[1:0])配置，开启FSP-OP其他档位（FSP-OP[1],FSP-OP[2]]）的读写使能，才能在train阶段配置FSP-OP

# DVFSQ 
**Dynamic Voltage and Frequency Scaling VDDQ:**  
&emsp;动态调节（低速率调低电压，高速率调高电压）VDDQ(给I/O供电，可以选择0.5/0.3v)的电压，降低I/O功耗

# DVFSC
**Dynamic Voltage and Frequency Scaling Core**
&emsp;动态调节VDD2，Core供电使用VDD2L（非低功耗模式使用VDDH 1.05供电） 0.9v ，降低功耗

# Enhanced DVFSC
&emsp;相对DVFSC，允许更高工作频率
