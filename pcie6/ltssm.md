<img src="https://github.com/yqf007/note_picture/blob/main/pcie/pcie6_ltssm.png" width="500" height="600" alt=“pcie6_ltssm”>

- [Hot Reset](#hot-reset) 
- [Recovery](recovery)
  - [Recovery.RcvrCfg](#recovery-rcvrcfg)  
      - [Recovery.RcvrCfg->Configuration](#recovery.rcvrcfg->configuration)
- [Configuration](#configuration)
- [Polling](#polling)
- [L0](#l0)

<a id="hot-reset"></a>
# Hot Reset  
清除链路所有协商信息，然后跳到**RX Detect**，目的是让PHY进行一次不掉电 的link级别的复位  
> 基本都是Downstream Port发起，通过TS1中的Hot Reset bit通知Upstream port

<a id="recovery"></a>
# Recovery

<a id="recovery-rcvrcfg"></a>
## Recovery.RcvrCfg
**Non-Flit Mode：** 发**TS2**，link,lane numbers上最近一次离开Configuration状态时的值一样  
**Flit Mode:** 发**TS2**,如果打算去**Configuration**下切位宽，则Link numbers设置为PAD，否则为实际值

<a id="recovery.rcvrcfg->configuration"></a>
### Recovery.RcvrCfg->Configuration（一般是为了切位宽）的条件
  1. 如果是**Non-Flit Mode：**, 收到连续8个TS1，其中Link,lane numbers和自己对应Lane发出去（TS2）的值不一样  
且，下面两个条件满足一个:  
  &emsp;a).收到的TS1中， speed_change bit为0  
  &emsp;b).当前速率为2.5GT/s,且收到的TS1中 或者发出去的TS2中，data rate identifiers不超过2.5GT/s 

 2. **如果是Flit Mode:**

    1. 收到的连续8个TS1/TS2满足下面条件之一：
       
       &emsp;&emsp;a). 在收到一个TS2之后，收到8个连续的TS1  
       &emsp;&emsp;b). 收到的连续8个TS2 或者发出去的TS2中，Link number是PAD
       
    3. 收到TS1 or TS2 后过了1msec
    4. 收到1个TS2后发够16个TS2
    5. 收到的TS1/TS2中，speed_change bit是0
> 在.RcvrCfg子状态下收到TS1，说明对方已经跳到[Configuration](#configuration)状态了

<a id="configuration"></a>
# Configuration

<a id="polling"></a>
# Polling

<a id="l0"></a>
# L0

    
