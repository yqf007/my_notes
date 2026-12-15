# LPDDR5 CBT

CBT主要训练：
- VREF(CA), 指CA的裁决电平，默认电平适配低频，需要经过train来适配高频场景
- CA/CS相对于CK的时序，即CA,CS的采用相位

LPDDR5支持2个CBT Mode:
  -Mode1:host在CA上发training pattern,SDRAM采集后通过DQ再发回给host
  -Mode2:相比mode1 可以通过DQ/DMI 在CBT过程中动态修改SDRAM的VREFF(CA)
