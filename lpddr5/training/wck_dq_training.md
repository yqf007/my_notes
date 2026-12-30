**un-matched WCK-DQ path:**   
1. SDRAM内部，wck和dq总线的时延没有刻意做成一样的，需要增加各种电路模块和面积，功耗
2. 需要经过train,让wck对齐到dq的眼图中心  
3. 相关命令是WFF,RFF，具体流程在4.2.10.1
