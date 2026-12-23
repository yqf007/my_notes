<img src="https://github.com/yqf007/note_picture/blob/main/pcie/pcie6_ltssm.png" width="500" height="600" alt=“pcie6_ltssm”>

# Hot Reset  
清除链路所有协商信息，然后跳到**RX Detect**，目的是让PHY进行一次不掉电 的link级别的复位  
> 基本都是Downstream Port发起，通过TS1中的Hot Reset bit通知Upstream port
