# READ DQ CALIBRATION：
  1. Host发MRW写 MR33（Default 5A）,MR34（3C）,MR20,MR31（55）,MR32（55）, （可skip，全部使用默认值）
  2. host 发 READ DQ CALIBRATION(RDC) 这个命令给SDRAM
  3. SDRAM在DQ[15:0]和DMI[1:0]的每一根线上输出 MR33 + MR34的内容
> READ DQ CALIBRATION流程主要是Host调节自己的Read方向时序，需要SDRAM配合一直给Host发数据就行
