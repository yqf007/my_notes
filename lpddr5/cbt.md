# LPDDR5 CBT

CBT主要训练：
- VREF(CA), 指CA的裁决电平，默认电平适配低频，需要经过train来适配高频场景
- CA/CS相对于CK的时序，即CA,CS的采用相位

LPDDR5支持2个CBT Mode:
- Mode1:host在CA上发training pattern,SDRAM采集后通过DQ再发回给host
- Mode2:相比mode1 可以通过DQ/DMI 在CBT过程中动态修改SDRAM的VREFF(CA)

CBT Mode1相关:  
| 字段 | 位范围 | 说明 |
|---|---:|---|
&emsp;&emsp;|**MR13 OP[6]**|CBT Mode 是选择哪一种CBT 交互协议(mode1,还是mode2)|  
&emsp;&emsp;|**MR16 OP[5:4]**| CBT 字段是选择当前CBT使用哪一组FSP档位的参数对Command Bus进行Training| 
&emsp;&emsp;|**MR16 OP[3:2]**| FSP-OP 字段是非训练模式时，选择的FSP参数档位（从CBT退出后，实际的FSP会变为MR16 OP[3:2]表示的档位）| 

