# 一文读懂外部高速线缆：DAC、ACC、AEC与AOC

[博客主页 / Home](../../README.md) · [文章索引 / Index](../../ARTICLES.md) · [高速互连 / Category](../README.md)

> 高速互连技术专题｜High-Speed Interconnect  
> 图解原理 · 应用选型 · 测试开发

![系列封面](assets/00-cover.png)

当我们讨论 AI 数据中心时，往往会关注 GPU 的算力。但假如数千台服务器之间传输数据的链路不够快、不够稳定，再强的计算能力也可能无法充分发挥。

高速线缆就是设备之间的“数据高速公路”。今天从四种常见方案入手，看看它们如何传输数据、为什么不能无限延长，以及测试工程师需要关注什么。

## 01 外部高速线缆连接的是什么？

![机柜间互连概念示意](assets/01-topology.png)

图1｜数据中心互连的概念示意，不代表固定网络拓扑。

在 AI 集群、云计算和高性能计算场景中，服务器网卡与交换机、不同交换机之间需要快速交换数据。外部高速线缆是将设备外部高速端口连接起来的线缆组件。

QSFP-DD、OSFP 等是常见的可插拔接口形态；DAC、ACC、AEC、AOC 描述的则是传输介质和信号处理方案。两者不属于同一个分类维度。即使外形相似，也不能只凭接口判断设备能否兼容。还要检查速率、通道配置、协议、管理接口和主机支持情况。[1][5]

## 02 四种方案的核心区别

![四类线缆的信号路径](assets/02-four-paths.png)

图2｜典型单方向信号路径，实际芯片布局与双向通道因产品而异。

| 缩写 | 英文全称 | 中文理解 | 高速通道 |
|---|---|---|---|
| DAC | Direct Attach Copper | 无源直连铜缆 | 电信号直接经过铜缆 |
| ACC | Active Copper Cable | 有源铜缆 | 典型线性调理＋铜缆 |
| AEC | Active Electrical Cable | 有源电缆 | 典型重定时＋铜缆 |
| AOC | Active Optical Cable | 有源光缆 | 电光转换＋光纤 |

本文采用 Amphenol 公开产品资料中的常见区分：DAC 为无源，ACC 指以 Redriver/线性调理为代表的有源铜缆，AEC 指以 Retimer 为代表的有源电缆。[2] 厂商命名并非完全一致；选型时应以具体产品数据手册为准。

## 03 DAC：直接把数据送过去

![DAC 原理](assets/03-dac.png)

图3｜无源铜缆传输示意；波形仅用于表达概念，为二电平示意，不是 PAM4 的实际波形。

DAC 通常由两端接口组件和屏蔽双轴铜缆（Twinax）构成。高速数据通道没有主动信号调理器件，因此结构相对简单，成本、功耗和处理延迟通常较低。

但铜缆不是理想导线。频率升高、线缆变长、连接器出现阻抗不连续时，信号可能发生衰减、反射和串扰，接收端识别数据的难度随之增加。

注意：无源指高速传输通道没有依赖主动调理，并不表示整个组件一定零功耗；部分线缆仍包含识别或管理电路。

**应用场景：** 同一机柜内的短距离连接，且链路损耗满足设备要求。

类比：两个人直接对话，距离越远，声音越难听清。

## 04 ACC：给铜缆增加信号调理

![ACC 原理](assets/04-acc.png)

图4｜典型线性 ACC 方案，实际调理器件位置可能不同。

为了改善铜缆链路的传输质量，可以在端头加入线性信号调理器件，例如 Redriver。

Redriver 使用均衡等手段补偿频率相关损耗，改善信号的幅度和形状。它通常不执行完整的 CDR（时钟数据恢复），因此不同于能重新建立信号时序的 Retimer。[6]

线性 ACC 的优势在于保持较低处理延迟，同时改善部分链路的传输裕量。它并不能消除任意噪声、反射或错误比特，也不是简单地把所有信号一并放大。

**应用场景：** 无源铜缆链路裕量不足，希望保持铜缆与低延迟特性的连接。

类比：给声音加入均衡补偿，让远处的人更容易听清，而不是重新朗读一遍。

## 05 AEC：恢复数据与时序，再发送

![AEC 原理](assets/05-aec.png)

图5｜典型 Retimer 信号处理示意，不表示输出一定无误码。

AEC 同样可以采用铜缆作为传输介质。典型方案在端头集成 Retimer，以均衡、时钟数据恢复和判决等处理改善输出信号，然后重新发送。[2][3][6]

CDR 是 Clock and Data Recovery 的缩写，负责从接收的数据流中恢复时钟相关信息。Retimer 可以有效处理一定范围内的时序抖动，但输入信号如果已经发生错误判决，重新发送并不保证纠正错误。FEC（前向纠错）是否存在、位置及能力需另看协议和产品架构。

与线性 ACC 相比，典型 Retimer 方案往往增加处理复杂度、功耗和延迟，但可以改善某些长铜缆或高损耗场景的链路裕量。不能仅凭 AEC 名称推断它一定比任何 ACC 更长。

**应用场景：** 高速铜缆链路，需要重新建立时序或更强信号处理能力。

类比：中继站先听取信息，再按照新的节奏复述；如果听错内容，也可能把错误复述出去。

### Redriver 和 Retimer 到底有什么不同？

| 问题 | Redriver（典型 ACC） | Retimer（典型 AEC） |
|---|---|---|
| 是否进行信号均衡 | 是 | 通常是 |
| 是否恢复时钟并重定时 | 通常不做完整 CDR | 是 |
| 对时序抖动的处理 | 有限，主要改善信号形状 | 可重新建立输出时序 |
| 处理复杂度 | 通常较低 | 通常较高 |

## 06 AOC：把电信号转换成光信号

![AOC 原理](assets/06-aoc.png)

图6｜单方向电光转换示意。

AOC 的两端通常集成有源光电组件。发送端将来自主机的电信号转换为光信号，经光纤传输；接收端再将光信号转换为电信号。

光纤传输段不受通常的电磁耦合干扰，适合较长距离连接。端头依然含有电路和光电器件，需要供电，也必须考虑温升、兼容性和可靠性。

AOC 通常是一体化组件，区别于可独立更换的光模块与光纤跳线。具体是否采用重定时以及如何调制，取决于产品设计。

**应用场景：** 跨机柜、较长距离的设备互连。对更长距离或灵活维护需求，可另外评估可插拔光模块＋独立光纤方案。

## 07 四种线缆应该怎么选？

![厂商规格实例](assets/07-product-examples.png)

图7｜公开规格案例，不是每一类产品的统一距离上限。

| 类型 | 公开产品实例 | 标称带宽 / 技术 | 距离示例 |
|---|---|---|---|
| DAC | NVIDIA LinkX | 800G 相关 100G-PAM4 产品组 | 直连 0.5–2 m；分支最长 3 m [1] |
| ACC | NVIDIA LinkX 线性 ACC | 100G-PAM4 产品组 | 3、4、5 m [1] |
| AEC | Credo HiWire SPAN OSFP–OSFP-RHS | 800G | 4–7 m [3] |
| AOC | Amphenol QSFP-DD AOC | 400G | 并行多模光纤最长 100 m [4] |

**特别注意：** 这组数据仅用于说明厂商已有的不同技术方案。AOC 示例为 400G，其他产品涉及 100G-PAM4 / 800G，不能据此进行等速率综合性能排名。距离、功耗、价格和误码要求均须按具体 SKU、速率、主机和工况核对。

选型可按以下顺序判断：

1. 设备是否支持目标速率、协议和端口类型？
2. 实际布线距离是多少？弯曲半径、重量与走线空间是否足够？
3. 无源 DAC 能否满足链路损耗要求？
4. 若不能，比较线性 ACC、重定时 AEC 和 AOC 的链路预算、功耗、散热与价格。
5. 最后验证主机兼容性、误码表现和可靠性，而非只比较长度。

## 08 为什么速率越高，测试越重要？

以 800G 为例，一种实现方式是 8 条标称 100G 的通道共同承担数据传输。PAM4 使用四个幅度等级表示信息，每个符号可携带 2 bit；实际线路速率、符号率和有效数据速率还需要考虑协议及编码开销。

高速通道的频率相关损耗、反射、串扰和抖动会压缩信号裕量。信号完整性（SI，Signal Integrity）研究的是：数据通过 PCB、连接器和线缆后，能否在规定条件下被接收端可靠识别。

因此，通电成功或低速通信成功，并不证明高速数据传输合格。

## 09 测试开发工程师需要关注什么？

![高速线缆测试分层](assets/08-test.png)

图8｜通用测试分类；实际项目须依据 DUT 规范、测试限制和仪器能力制定方案。

| 测试项目 | 工具或方法 | 想回答的问题 |
|---|---|---|
| 基础电气 | 线序、导通、短路检查 | 连接是否正确？ |
| 有源模块 FCT | 程控电源、DMM、MCU/管理接口 | 供电、电流、温度读数、配置及状态是否符合要求？ |
| TDR | 时域反射测量 | 通道有哪些阻抗不连续？ |
| S 参数 | VNA 等频域表征 | 插入损耗、反射及串扰如何？ |
| 眼图 | 高速示波器等 | 幅度及时间裕量是否满足相应测试规范？ |
| BER | BERT / PRBS | 规定条件下错误比特比例是多少？ |

TDR 与 S 参数需要适当的夹具、参考平面、校准及必要的去嵌入处理。[7] 对有源产品不应机械照搬无源铜缆的整链路 S 参数判定方法；应按规格选择测点与验证方法。BER 也要明确测试码型、速率、时间与 FEC 测量点。

从自动化测试开发的角度，可以把测试程序分为设备通信层、仪器驱动层、测试流程层、限值判定层和数据追溯层。MCU 可以管理低速控制与辅助测量；普通 MCU 或 DMM 并不能替代高速 BERT、VNA 或示波器。

对于量产测试，还要在节拍、覆盖率、误判风险、仪器校准与可重复性之间建立平衡。FCT 通过不等于 SI 或 BER 验证通过，研发验证与量产筛检也不是同一个概念。

## 10 最后用四句话记住它们

- **DAC：** 电信号经无源铜缆直接传输。
- **ACC：** 典型线性有源调理，补偿部分信号损耗。
- **AEC：** 典型 Retimer 重定时，恢复信息并重新发送。
- **AOC：** 电信号与光信号转换，经光纤传输。

真正的工程选型不是找“最好”的线缆，而是在满足链路要求的前提下，平衡距离、成本、功耗、延迟、可维护性与可靠性。

高速线缆不只是一根线，也是理解高速电路、信号完整性和自动化测试的一扇门。

下一篇：**高速差分信号与阻抗控制：原理与工程实践。**

---

## 参考资料

以下为公开厂商技术文档与规范入口，核查日期：2026-12-29。图示全部重新绘制，未使用厂商照片、图表截图或内部资料。

1. NVIDIA, [LinkX User Guide for 400Gbps 100G-PAM4 OSFP & QSFP112-based Cables and Transceivers](https://docs.nvidia.com/linkx-user-guide-for-400gbps-100g-pam4-osfp-qsfp112-based-cables-and-transceivers.pdf)，重点见第11、40页。
2. Amphenol, [Active Electrical Cables](https://www.amphenol-cs.com/cables/active-electrical-cables.html)，DAC/ACC/AEC 分类。
3. Credo, [800G SPAN: OSFP to OSFP-RHS](https://credosemi.com/products/zeroflapaec/800g-span-osfp-to-osfp-rhs/)；[800G HiWire ZeroFlap AEC 发布说明（2024-10-10）](https://credosemi.com/news/credo-introduces-800g-hiwire-zeroflap-aecs-to-support-ai-backend-networks/)。
4. Amphenol, [QSFP DD 400G Active Optical Cable 数据手册](https://cdn.amphenol-cs.com/media/wysiwyg/files/documentation/datasheet/opticalinterconnect/aop_qsfp_dd_400g_aoc.pdf)。
5. [QSFP-DD MSA](https://www.qsfp-dd.com/)；[OSFP MSA](https://osfpmsa.org/)（接口规范入口）。
6. Texas Instruments, [Optimal Implementation of 25G–28G Ethernet Retimers versus Redrivers, Rev. B](https://www.ti.com/lit/an/snla335b/snla335b.pdf)，第1节。用于解释功能差异，不用于推断 800G 产品性能。
7. Keysight, [TDR/TDT Sources of Measurement Error](https://helpfiles.keysight.com/scopes/FlexDCA-UG/Content/Topics/TDR-TDT-Mode/Reference/e_tdr_error.htm)；[T and S Parameters](https://helpfiles.keysight.com/scopes/FlexDCA-UG/Content/Topics/TDR-TDT-Mode/Parameters/a_ST_parameters.htm)。

> 声明：本文为公开资料整理与原创技术分析文章，所有结构图、波形与测试框架均为概念示意，不属于实际拆解、仿真结果或仪器实测；不代表特定公司内部设备、产品设计、客户数据或个人项目业绩。
