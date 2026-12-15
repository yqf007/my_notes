<img width="1876" height="1027" alt="image" src="https://github.com/user-attachments/assets/222d8e43-8b56-4e34-856a-563e69493690" />

Command 时序图上的 **DES**表示Deselect的意思，没被选中，对应就是CS是拉低状态，DRAM不去解析Command总线；
                                  **NOP** 表示发送了一个NOP命令，对应CS拉高，但是并不让DRAM做什么事务的场景

**Ta:** RESET_n 建议拉低，power supply 按spec供给，Ta->Tb称Power Ramp，上电后，电路会自动进行ZQ校准，只是校准值还没实际适配

**Tb:** RESET_n必须维持拉低，各个pin电压要符合spec,Tb->Tc 称为Reset

**Tc:** 称为Initialization，RESET要跳变到高电平（当Reset阶段持续tINIT1时间后，Reset_n拉高，进Tc阶段），CK开始toggle

**Td:** Tc后经过tINIT3，进入Td, CK持续toggle，经过tINIT4后，CS被toggle一次，进入Te

**Te:** 等待tINIT5时间，发MRR / MRW commands，进行MR的读写，进Tf(第一个command发出来)

**Tf:** 第一个command发出来就到Tf阶段，主要就是MRR/MRW commands 对DRAM的访问

**Tg:** MR操作结束后，ZQ Latch command发出来就进Tg阶段，经过tZQLAT时间结束Tg阶段（此时发ZQ Latch command是让Ta阶段ZQ校准值生效，即，锁定）

**Th:** 开始对command bus(CA VREF,CS,CA)进行train：校准VREF，将CS/CA 和 CK对齐

**Tk:** WCK2CK leveling: 通过MR命令操作MR18-OP[6]

**Tm:** DQ train （DQ VREF，WCK, DQ）, 对齐DQ和WCK, 通过发送training commands 实现

**Tn:** 初始化结束，可以正常进行通信
