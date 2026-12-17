<img src="https://github.com/yqf007/note_picture/blob/main/jtag/jtag_tap_state.png" width="500" height="500" alt="jtag_tap_state">
TAP Controller负责控制内部JTAG相关电路, 按状态机通过IR,DR通道，操作内部寄存器  

- IR通道操作的就是IR寄存器
- DR通道操作的具体是哪个数据寄存器（有一堆不同用途的数据寄存器）依据的是IR的值 所以都是先操作IR，再操作DR  
TMS引脚的跳变用来控制TAP Controller状态机的跳转,图中状态跳转箭头上面的数字（0 / 1），就是当前TCK上升沿对应TMS信号的电平值

> 例如： TEST-LOGIC-RESET状态下，如果在TCK上升沿看到TMS为1，就保持当前状态不变，如果在TCK上升沿看到TMS为0，就跳到RUN-TEST/IDLE状态，在此状态下再根据TMS的值选择下一步

**Test-Logic-Reset:** 整个状态机的复位  
**Run-Test/Idle:**     测试操作空闲状态图  
**Select-DR-Scan:** 选择数据寄存器扫描路径  
**Select-IR-Scan:** 选择指令寄存器扫描路径  

**IR寄存器**和**DR寄存器：**   
- **IR（instruction Register）：** 指令寄存器，用来选择当前JTAG的操作功能，host对IR永远是写  
- **DR（Data Register）:** 是一个统称，数据寄存器有很多，这里DR理解为通道合适些，实际操作哪个数据寄存器取决于IR的值  
> JTAG所有操作，都是先写IR，再操作DR，因为IR确定了，DR通道对应哪个数据寄存器怎么用才能跟着确定
