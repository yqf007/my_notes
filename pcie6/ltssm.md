<img src="https://github.com/yqf007/note_picture/blob/main/pcie/pcie6_ltssm.png" width="500" height="600" alt=“pcie6_ltssm”>

- [Hot Reset](#hot-reset) 
- [Recovery](recovery)
  - [Recovery.RcvrCfg](#recovery-rcvrcfg)  
      - [Recovery.RcvrCfg->Configuration](#recovery.rcvrcfg->configuration)
- [Configuration](#configuration)
  - [con.linkwidth.start](#con-linkwidth-start)
  - [con.linkwidth.accept](#con-linkwidth-accept)
  - [con.lanenumber.wait](#con-lanenumber-wait)
  - [con.lanenumber.accept](#con-lanenumber-accept)
  - [con.complete](#con-complete)
  - [con.idle](#con-idle)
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
<img src="https://github.com/yqf007/note_picture/blob/main/pcie/ltssm_config.png" width="400" height="500">

<a id="con-linkwidth-start"></a>
## con.Linkwidth.Start
**DSP：**  
&emsp;发TS1, Lane numbers 是PAD， Link numbers是非PAD值  
==> [con.Linkwidth.Accept](#con-linkwidth-accept)的条件：  
1. 收到TS1 lane,link numbers都是PAD之后，  
2. 收到2个连续TS1，Lane number是PAD，Link numbers和发出去的一样

**USP：**  
&emsp;发TS1, Lane numbers,Link numbers 都是PAD; 收到Link numbers为非PAD的TS1后，将自己发的TS1中Link numbers也设置为相同非PAD值  
==> [con.Linkwidth.Accept](#con-linkwidth-accept)的条件:收到Link numbers非PAD值的TS1，且在当前状态待够1ms

<a id="con-linkwidth-accept"></a>
## con.Linkwidth.Accept
**DSP:**
&emsp;发TS1，同一个Link, Link numbers相同，Lane number按实际分配进行编号（从0开始），然后直接跳con.Lanenum.Wait
> **DSP比USP要先进con.Lanenum.Wait**

**USP:**
&emsp;发TS1，Link numbers非PAD值，Lane numbers为PAD；根据收到的TS1，对自己发送的TS1中Lane numbers进行设置（与收到的TS1中值相同），然后跳con.Lanenum.Wait


<a id="con-lanenum-wait"></a>
## con.Lanenum.Wait
**DSP:** 发TS1和 **con.Linkwidth.Accept**状态下发的TS1一样（link number,lane number）
> DSP从con.Linkwidth.Accept进con.Lanenum.Wait时，USP还在con.Linkwidth.Accept，所有也可能USP此时发的TS1，Lane numbers还是PAD
=> con.Lanenum.Accept的条件（满足其中一个）：
1. 收到连续2个TS1，其中lane number 值和一开始进入此状态下的值不同
2. all lane收到连续2个TS1，link number和lane number和发送出去的TS1中的值相同
  
**USP:** 继续发TS1，lane ,link number都是非PAD值
=> con.Lanenum.Accept的条件（满足其中一个）：
1. 收到连续2个TS1，其中lane number 值和一开始进入此状态下的值不同
2. any lane 收到2个连续TS2

<a id="con-lanenum-accept"></a>
## con.lanenum.accept
**DSP:** 继续发TS1，lane link number都是非PAD  
=> con.complete的条件:all lane收到连续两个TS1，其中link, lane number都和发出去的TS1相同  

**DSP:** 继续发TS1，lane link number都是非PAD  
=> con.complete的条件:all lane收到连续两个TS2，lane,link number都和发出去的TS1中值相同

> con.lanenum.accept下如果DSP/USP要**重新分配lane number**，则会再跳到con.Lanenum.Wait

<a id="con-complete"></a>
## con.complete
刚进入con.complete,port可以改变自己支持的最大速率,后续就不能改了  
**DSP,USP** 都发TS2,收到对方的TS2后跳con.idle

<a id="con-idle"></a>
## con.idle  



<a id="polling"></a>
# Polling

<a id="l0"></a>
# L0

    
