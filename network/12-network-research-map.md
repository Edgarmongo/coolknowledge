# 12 · 网络要重点研究哪些内容

> 一句话：网络研究回答的是「**数据如何在不信任、不可靠、共享的物理链路上，可靠、高效、公平地送达**」。它和 OS 是同一套思维：分层抽象 + 资源复用与拥塞控制 + 隔离与安全 + 可测量可验证。区别在于 OS 管一台机器，网络管**跨信任域、跨管理域**的协作。
>
> 如果只抓三件事：**传输层（TCP/QUIC 与拥塞控制）、数据中心/AI 网络（RDMA 与集合通信）、可编程与可观测（eBPF/P4/INT）**。
>
> 🧮 想先看「网络里到底有哪些算法」？见本文 [0.6 附：算法全景](12-network-research-map.md)（路由/拥塞/重传/集合通信/加密/转发六类）。

> 📚 **本专题已展开成 9 份深挖子笔记**（按「协议栈自底向上」排序：先立分层地基，再底层基础在前、上层应用在后；往下钻一层，讲「为什么 + 怎么算 + 怎么验证 + 可跑实验」）：
> - [12.0 网络分层模型总纲](12.0-network-layering-model.md)：OSI 七层 vs TCP/IP 五层 + 四协议关系（地基前置）
> - [12.0.1 网络命令手册](12.0.1-network-command-manual.md)：五层命令详细用法（参数 + 输出 + 场景，Linux/Windows 双列）
> - [12.1 物理与硬件](12.1-physical-hardware.md)：BDP、MTU/分片、交换芯片、DPU/SmartNIC、光网络
> - [12.2 互连与路由](12.2-interconnect-routing.md)：IP/CIDR、ARP、BGP/OSPF、NAT、任播
> - [12.3 传输层深挖](12.3-transport-deepdive.md)：TCP 状态机、CUBIC vs BBR、队头阻塞、QUIC
> - [12.4 HTTP 协议族](12.4-http-protocol-family.md)：HTTP/1.1→2→3、gRPC、WebSocket/SSE、TLS 1.3
> - [12.5 DNS 与 CDN](12.5-dns-cdn.md)：DNS 解析链路、DoH/DoT、CDN 边缘调度
> - [12.6 应用层工程落地](12.6-app-layer-networking.md)：连接池、超时重试幂等、gRPC 长连接治理
> - [12.7 AI 数据中心网络](12.7-ai-datacenter-network.md)：RDMA/RoCEv2、PFC/ECN/DCQCN、NCCL 集合通信
> - [12.8 可编程与观测](12.8-programmability-observability.md)：eBPF/XDP、P4、INT、故障定位路径

## 💎 价值优先级导读（先读这段，再决定深挖哪块）

> 用「时间轴上的衰减速度」给全篇知识点打分：越靠近「不变的底层」越抗 AI 迭代、价值越大。判断标准见 [README 时效性判断标准](../README.md)。四档从高到低：

**🔴 P0 · 思维范式（锚点，学一次用十年，最该内化）**
- **闭环反馈范式**：发挑战 → 收反馈 → 调行为。拥塞控制、重传、集合通信、AQM 全是这一招；也同构于 Agent 工具重试、限流、负载均衡、PID 控制。**可迁移 5+ 处**。
- **「可达性验证」通用手法**：SYN Cookie / QUIC 路径验证 / K8s 探针 / 验证码是同一招（`00` 元原则「可达性验证」的实证）。
- **分层抽象 + 端到端原则**：和 OS 同源，任何新协议都能用它秒判「在哪一层、谁负责可靠」。

**🟢 P1 · 底层机制（数十年稳定，深挖到底）**
- 拥塞控制的**假设与权衡**（AIMD / CUBIC / BBR：基于丢包 vs 基于模型）
- TCP 状态机 + 队头阻塞 + QUIC 为什么消除它（协议已定型）
- RDMA / RoCEv2 + 集合通信（AllReduce Ring/Tree）+「最慢一环拖垮整体」← **转型 AI Infra 的关键跳板**
- BDP（带宽 × RTT）作为管道容量 ← roofline 的网络版

**🟡 P2 · 工程方法论（抓思路 + 典型实现，实现会变）**
- 超时 / 重试 / 幂等 / 退避 / 重试预算 ← **Java 6 年经验的直接复用点**
- 连接池治理（TIME_WAIT 堆积、gRPC 长连接被断）
- 可观测的「定位路径」（哪一跳、哪一层）、SDN/P4/eBPF 的「为什么」

**🔴 P3 · 前沿快照 + 具体工具（当字典查，别死记）**
- 400/800G、CPO、Wi-Fi 7、5G/6G、TSN、DPU/SmartNIC 具体规格
- tcpdump / iperf3 / bpftrace / ss 具体参数；HTTP/gRPC/QUIC 版本细节

> **一句话**：P0 反复内化、P1 深挖到底、P2 抓思路、P3 当字典。你已站在 P0 门口——「闭环反馈」和「可达性验证」这两条范式贯穿全篇，是这份笔记真正的护城河。

---

## 0. 全景：六层 + 横切

| 层 | 核心问题 | 关键内容 |
|---|---|---|
| 应用与传输协议 | 程序之间怎么对话 | HTTP/1.1→2→3、gRPC、WebSocket/SSE、CDN、DNS、TLS 1.3 / 后量子 |
| 端到端传输 | 不可靠的 IP 上怎么做可靠且快 | TCP 状态机、拥塞控制（CUBIC/BBR）、流控、重传与 RTO、SACK；QUIC 多路复用、0-RTT、连接迁移 |
| 互连与路由 | 包怎么找到路 | IP/CIDR、ARP、BGP/OSPF/IS-IS、MPLS/SRv6、IPv6、NAT/CGNAT、任播、流量工程 |
| **数据中心网络** | 成千上万台机器怎么组网 | Spine-Leaf/Clos、ECMP、RDMA（InfiniBand/RoCEv2）、PFC/ECN/DCQCN、集合通信 NCCL、在网计算 |
| 物理与硬件 | 比特怎么传、谁在转发 | 400/800G 以太网、光模块/光交换、Wi-Fi 7、5G/6G、TSN、交换芯片与 Buffer、SmartNIC/DPU |
| **可编程与观测** | 网络自身怎么被编程和测量 | SDN、P4、eBPF/XDP、DPDK、INT 带内遥测、NetFlow/sFlow、抓包、perf |

前三个是经典教材主线；后三个（数据中心网络、可编程、观测）是 2015 年后的研究与工程增量，也是和 AI 基础设施衔接最紧的部分。

### 0.5 附：应用层概念关系全景（DNS/CDN/TLS/gRPC/WS-SSE 怎么协作）

**一句话**：这些概念不是「同类并列」，而是「三层职责 + 一个横切」——DNS/CDN 管「找到 + 加速」，TLS/后量子管「加密」（横切），HTTP/gRPC/WebSocket/SSE 管「怎么对话」。它们按「找机器 → 加密 → 对话」的顺序协作。

**图解：一次访问背后的协作**：

```
第 1 步 · 找到服务器（名字 → 地址）
  DNS（把域名解析成 IP）  →  CDN（内容缓存在边缘，就近分发）
       └─ 协作：DNS 智能调度返回「离用户最近的 CDN 节点 IP」

第 2 步 · 加密通道（安全底座，横切所有）
  TLS 1.3（现在怎么加密：1-RTT、前向保密）
       → 后量子 TLS（未来还安全吗：量子计算机解不开的算法）

第 3 步 · 怎么对话（应用层，四种方式）
  HTTP/1.1→2→3   gRPC          WebSocket / SSE
  请求-响应       服务间RPC框架   长连接/服务端推送
  网页/接口基础   跑在HTTP/2上    双向 / 单向流
```

**关系类型总结表（锁死）**：

| 概念对 | 关系类型 | 一句话 |
|---|---|---|
| DNS ↔ CDN | 协作（指路 + 就近） | DNS 把你指向最近的 CDN |
| TLS 1.3 → 后量子 | 演进升级 | 同一安全底座的下一代 |
| gRPC → HTTP/2 | 依赖（框架 → 底座） | gRPC 站在 HTTP/2 上 |
| WebSocket → HTTP | 升级（握手后切换） | 从 HTTP Upgrade 出来 |
| SSE → HTTP | 一种用法 | SSE 就是长响应的 HTTP |
| 应用层 → TLS | 依赖（对话 → 加密） | HTTP/gRPC/WS/SSE 都跑在 TLS 上 |

**归位四问（看到任何网络名词，先问这 4 句）**：

1. 它管「找地址」吗 → DNS/CDN 这一挂（定位与加速）。
2. 它管「加密」吗 → TLS/后量子这一挂（安全横切）。
3. 它管「应用对话」吗 → HTTP/gRPC/WS/SSE 这一挂（应用层）。
4. 它和 HTTP 什么关系 → 「地基」（HTTP 自己）/「框架站上面」（gRPC）/「升级出来」（WS）/「一种用法」（SSE）。

**关键辨析（最容易混）**：gRPC 和 WebSocket/SSE 都不是「替代 HTTP」，而是「站在 HTTP 肩膀上」的不同用法——gRPC 是框架依赖 HTTP/2 的多路复用+二进制帧；WebSocket 从 HTTP Upgrade 出来变成独立长连接；SSE 就是普通 HTTP 的长响应流。这也是「HTTP 语义不变、底座可变」的体现。

**落到 Java 主线**：这是一条完整请求链路——DNS 解析（可能就近 CDN）→ TLS 1.3 加密 → 静态走 CDN、动态走 HTTP/gRPC、实时推送走 WS/SSE。「找到、加密、对话」三个关注点分离，各自独立演进互不牵制（DNS 能独立换、TLS 能独立升后量子、HTTP 能独立 1.1→3），正是「分层协作」这条元原则的价值。

### 0.6 附：本专题涉及的算法全景（按类别）

网络里「算法」分两大类：**纯算法**（经典图论/数据结构，套到网络场景）和**控制算法**（为解决问题设计的反馈闭环，和 PID 控制器同族）。后者才是网络「智能化」的地方，也是 AI Infra 最吃算法的部分。

**① 路由/寻路类**

| 算法 | 用于 | 位置 |
|---|---|---|
| Dijkstra 最短路径 | OSPF 算全网最短路径，求最优 | 1.2 / 12.2 §3 |
| 路径向量（Path Vector） | BGP 按 AS 路径 + 策略选路 | 1.2 / 12.2 §3 |
| Bellman-Ford（距离向量） | 老式 RIP（距离向量思想） | 隐含 |
| 任播选路 | 同一 IP 多节点，选最短 AS 路径就近 | 1.2 / 12.2 §5 |
| ECMP 等价多路径 | 五元组哈希分流到多条等价路径 | 1.4 |

**② 拥塞控制类**

| 算法 | 核心思想 | 位置 |
|---|---|---|
| 慢启动 / 拥塞避免 / 快恢复（AIMD） | 指数增窗 → 线性增窗 → 丢包砍窗 | 1.3 |
| CUBIC | 丢包驱动，Linux 默认，三次函数调窗口 | 1.3 / 12.3 |
| BBR | 基于带宽时延积建模，弱网/长肥管道好 | 1.3 / 12.3 |
| DCQCN | 基于 ECN，配合 RoCEv2 的数据中心拥塞控制 | 1.3 / 1.4 |
| RED / ECN | 主动队列管理：随机早期丢弃 / 显式拥塞通知 | 12.1 §3.1 |

**③ 重传与可靠传输类**

| 算法/机制 | 作用 | 位置 |
|---|---|---|
| RTO 超时重传 | 基于 RTT 估计算超时，超时重传 | 1.3 |
| 快速重传 | 3 个重复 ACK 提前重传，不等超时 | 1.3 |
| SACK 选择性确认 | 只重传丢的段 | 1.3 |
| 滑动窗口 / 流量控制 | 接收方通告窗口，控制发送速率 | 1.3 |
| 队头阻塞消除（QUIC 流级） | 流级多路复用替代 TCP 字节流有序 | 1.3 |

**④ 集合通信类（AI 训练核心）**

| 算法 | 作用 | 位置 |
|---|---|---|
| AllReduce（Ring / Tree） | 环状/树形做全局规约（梯度求和） | 1.4 |
| AllGather | 收集所有节点数据 | 1.4 |
| 包喷洒（packet spraying） | 流量均匀分散，避免大流撞同一条链路 | 1.4 |

**⑤ 加密与安全类**

| 算法 | 作用 | 位置 |
|---|---|---|
| TLS 1.3 密钥交换 | 1-RTT 握手、前向保密 | 1.5 / 12.4 |
| 后量子密钥交换（Kyber 等） | 抗量子计算破解 | 1.5 / 12.4 |
| SYN Cookie | 防 SYN 泛洪的「可达性验证」 | §2 第 4 条 |

**⑥ 转发/查表类**

| 算法 | 作用 | 位置 |
|---|---|---|
| 最长前缀匹配（LPM） | 路由表选「前缀最长」条目转发 | 隐含 |
| 五元组哈希 | ECMP 分流、负载均衡 | 1.4 |

**关键洞察**：第②③④类都是「反馈控制」——发挑战、收反馈、调行为（拥塞控制=发数据看丢包调窗口；重传=发段看 ACK 决定重发；集合通信=同步等最慢一环）。作为 Java 工程师转型，重点建立的是这几类的「闭环反馈」直觉，它们才是网络和 AI Infra 的算法核心。

## 1. 各层要点

### 1.1 物理与链路层 🔴
- 关键概念：带宽、时延、抖动、丢包、**带宽时延积 BDP（管道容量 = 带宽 × RTT）**、排队与 bufferbloat、MTU 与分片。
- 交换与转发：存储转发 vs 直通、输入/输出排队、Head-of-Line 阻塞、Buffer 大小与丢包（buffer 机制 / bufferbloat 恶性循环 / 限流·拥塞控制·AQM 三种减负 / ECN vs RED，详见 [12.1 第 3.1 附节](12.1-physical-hardware.md)）。
- 研究/工程热点：800G 以太网、共封装光学（CPO）、可重配置光交换、TSN 确定性时延、Wi-Fi 7 多链路、5G/6G 切片；DPU/SmartNIC 卸载（OVS、存储、加密）。

### 1.2 路由与互连 🟢
- IP 寻址与子网（CIDR）、ARP、ICMP；NAT/CGNAT 的现实：为什么 P2P 要打洞、为什么 IPv6 推进慢。
- 路由协议：OSPF（链路状态、区域内）、BGP（路径向量、策略路由、自治系统间）；**BGP 的安全问题**（路由劫持/泄露，RPKI 防护）。
- 流量工程与新型路由：MPLS、Segment Routing（SRv6）、任播 Anycast、ECMP 多路径。
- 云网络：VPC、overlay（VXLAN/Geneve）、SDN 控制器、云骨干与跨区域互联（如 Google B4/Andromeda 类系统思路）。

### 1.3 传输层 🟢
- **TCP**：三次握手、四次挥手、TIME_WAIT、滑动窗口、超时重传 RTO、快速重传、SACK、流量控制 vs 拥塞控制。
- **拥塞控制**：慢启动/拥塞避免/快恢复；CUBIC（丢包驱动，Linux 默认）；BBR（基于带宽时延积建模，弱网/长肥管道表现好，但有公平性与队列问题，已演进到 BBRv2/v3）；数据中心里的 DCQCN（基于 ECN，配合 RoCEv2）。
- **队头阻塞（HOL）**：TCP 字节流的有序性导致单包丢失阻塞整条连接。
- **QUIC**：跑在 UDP 上的用户态传输，内嵌 TLS 1.3；流级多路复用消除 TCP HOL、0-RTT 恢复、连接 ID 支持连接迁移；HTTP/3 的底座。代价：UDP 在部分网络被限速/拦截、CPU 开销更高（内核旁路/GSO 优化）。
- **与后端工程的连接**：超时、重试、幂等是网络问题在应用层的投影。超时设太短误杀，太长拖垮线程池；重试必须配**指数退避 + 抖动 + 重试预算 + 幂等键**，否则一次抖动会被重试放大成雪崩。这也和 07/08 的「写操作要有闸门」一致。

### 1.4 数据中心与 AI 网络（与你最相关，当前最热）🟢
为什么不能直接套用传统企业网：
- **同步集合通信**：AI 训练一轮里所有 GPU 要做 AllReduce/AllGather，整体速度由**最慢的那条链路**决定，所以对丢包、拥塞、PFC 风暴、ECMP 哈希冲突极度敏感。
- 关键概念：
  - 拓扑：Clos / Fat-tree / Spine-Leaf；面向大模型训练的 Rail-optimized 拓扑（同一 rail 内做集合通信）。
  - RDMA：绕过内核的远程直接内存访问；三种路线 **InfiniBand、RoCEv2（以太网上跑 RDMA）、iWARP**。
  - 无损以太网：**PFC（优先级流控）+ ECN + DCQCN**；PFC 的副作用是可能死锁/风暴，所以也有「无损不是真无损，而是精细化拥塞管理」的说法。
  - 负载均衡：传统 ECMP 按五元组哈希，大流会撞同一条链路 → 流级调度、包喷洒（packet spraying）等方案。
  - 集合通信：NCCL（NVIDIA）、NVLink/PCIe 拓扑、AllReduce 的 Ring/Tree 算法。
  - 调度联动：K8s 里的拓扑感知调度（同一 NVLink 域/同一 leaf 下）、GPU 与网络联合编排。
  - 指标：训练步时、通信占比、MFU（模型浮点利用率）、慢节点（straggler）定位。

### 1.5 应用与传输协议 🟡
- 演进：HTTP/1.1 keep-alive → HTTP/2（二进制分帧、多路复用，仍受 TCP HOL 影响）→ **HTTP/3（QUIC）**；gRPC = HTTP/2 + Protobuf + 流式；长连接选 WebSocket / SSE。
- 基础设施：DNS（递归解析、TTL 与缓存、DoH/DoT）、CDN 与边缘节点、反向代理与 L7 网关（Nginx/Envoy）、L4 vs L7 负载均衡、连接池与 keep-alive 复用。
- 安全：TLS 1.3（1-RTT 握手、0-RTT 的风险是重放）、证书链与 mTLS、后量子混合密钥交换迁移。
- 工程坑：连接池未复用导致 TIME_WAIT 堆积；HTTP/2 单连接多路复用下的队头与流控；gRPC 长连接在 LB 空闲超时下被断开；DNS 缓存与 TTL 导致的切流延迟。

### 1.6 可编程与观测（横切重点）🟡
- **SDN**：控制面与转发面分离，集中式控制器下发策略（云网络 VPC 的底座）。
- **P4 与可编程数据面**：用 P4 语言描述交换芯片的解析-匹配-动作流水线，实现自定义协议、在网计算、精确遥测。
- **eBPF/XDP**：内核内可编程，无需改内核即可做丢包拦截、负载均衡（Cilium）、tracing；`bpftrace`/`bpftool` 看 TCP 重传、丢包、socket 延迟。
- **遥测**：INT（带内网络遥测）逐跳记录队列与转发时延，做微秒级定位；NetFlow/sFlow 流级统计；Netlink、ethtool 看网卡计数。
- **测量工具**：tcpdump/Wireshark、`ss`、`iperf3`、`ping`/`mtr`/`traceroute`、perf。

## 2. 五个横切议题（用这把尺子看任何网络研究）🔴

1. **性能**：吞吐、时延（P50/P99 长尾）、抖动、带宽时延积、Little 定律（排队数 = 到达率 × 等待时间）。
2. **公平与隔离**：多租户 QoS、拥塞崩溃、噪声邻居、PFC 风暴波及全局。
3. **可靠性与正确性**：端到端原则（智能放端上，网络尽量简单）、故障模型（丢包、乱序、重复、分区、拜占庭）、与分布式共识/事务的关系。
4. **安全与信任边界**：零信任、mTLS、网络分段、DDoS、DNS 劫持、BGP 劫持、TLS 与后量子。贯穿其中的一个**通用防伪造手法是「可达性验证」**——发个随机挑战，回得上才信（QUIC 路径验证的 PATH_CHALLENGE/RESPONSE、TCP SYN Cookie、K8s 探针、验证码都是同一招，见 12.3 第 4.4.1 节）。
5. **可观测与验证**：主动/被动/混合测量；控制面配置验证（Batfish 类）；可复现实验网（Mininet、Containerlab、ns-3）。

## 3. 前沿方向（2018–2026 时间窗）🔴

1. **AI 数据中心网络**：400/800G、RoCEv2 vs InfiniBand、共封装光学、光交换、动态流调度、拓扑感知调度——目前最缺人也最热。
2. **RDMA 与内核旁路 / DPU 卸载**：网络、存储、虚拟化下沉到 SmartNIC。
3. **可编程数据面与在网计算**：P4、eBPF/XDP、交换芯片内做聚合（SHARP 类）。
4. **QUIC / HTTP/3 普及**：MASQUE、WebTransport、多路径 QUIC、传输层可编程。
5. **网络遥测与 AIOps**：INT、流级遥测、意图驱动网络（Intent-based Networking）、用模型做故障定位/配置生成（LLM for NetOps）。
6. **确定性网络与新型无线**：TSN、5G/6G 切片、低轨卫星互联网、空天地一体化。
7. **零信任 / SASE / 后量子**：ZTNA、SASE 融合、TLS 后量子迁移。
8. **面向 Agent / LLM 服务的网络**：推理集群里 Prefill 与 Decode 分离带来的 KV Cache 传输与推理网络、跨集群互联、Agent 工具调用（gRPC/MCP）长连接治理与超时链路。
9. **网络形式化验证与自动配置合成**。

## 4. 和你的路线（Java → AI 操控者）怎么结合

| 你的定位 | 必须吃透 | 加分项 |
|---|---|---|
| 应用层 / Agent 工程师 | HTTP/2-3、QUIC、TLS 1.3、gRPC、DNS、NAT/代理/LB、连接池、超时/重试/幂等、抓包与重传定位 | 拥塞控制直觉、K8s Service/Ingress/Envoy 数据面 |
| AI 平台 / Infra | 以上 + RDMA/RoCEv2、PFC/ECN/DCQCN、NCCL 集合通信、拓扑感知调度、Cilium/eBPF、DPU | 光网络/交换芯片、在网计算 |
| Java 6 年可直接迁移 | Netty/NIO/Reactor、Tomcat 线程模型、Spring Cloud Gateway、JVM 层 TCP 监控 | 熟悉「超时-重试-熔断」治理，天然对接 Agent 的工具超时与幂等 |

一条研究线索：线上故障里真正属于「模型答得不好」的只是一部分，**超时、重连、DNS 缓存、连接池耗尽、gRPC 长连接被中间设备静默断开**同样常见。把 Agent 当成一个分布式系统来治理，网络层直觉就是护城河的一部分。

## 5. 怎么学

**教材 / 资源**
- Kurose & Ross《计算机网络：自顶向下方法》——入门首选，从应用往下讲。
- Peterson & Davie《Computer Networks: A Systems Approach》（有免费在线版）——偏系统设计。
- Stevens《TCP/IP 详解 卷 1》——查手册式精读 TCP 状态机与拥塞控制章节。
- RFC 9293（TCP）、RFC 9000/9001/9002（QUIC 与 TLS 集成）、RFC 8446（TLS 1.3）。
- Stanford CS144《Introduction to Computer Networking》（带 TCP 实验，强烈推荐）；CMU 15-441。

**会议与期刊**
- 网络：SIGCOMM、NSDI、CoNEXT、INFOCOM、HotNets、SOSR（SDN 专题）、IMC/PAM（测量）、TON。
- 交叉：USENIX Security / CCS / S&P（网络安全）、OSDI/SOSP/ATC（系统侧的 RDMA、数据中心网络论文常发这里）。

**动手项目（由浅入深）**
1. Wireshark 抓一次 HTTPS 请求，看懂 TCP 三次握手、TLS 1.3 握手、四次挥手；tcpdump 观察一次人为丢包后的重传。
2. 用 Java/Python 写 socket echo → 多线程 → NIO → Netty，感受连接与线程的关系。
3. 完成 CS144 的 TCP 实验（实现可靠字节流）。
4. 用 aioquic 或 curl --http3 对比 QUIC 与 TCP 在弱网/高丢包下的差异。
5. 用 Mininet 或 Containerlab 搭小拓扑，配 BGP/OSPF，注入丢包和延迟看收敛。
6. 在 K8s（kind）里用 Cilium 的 eBPF 数据面，结合 `bpftrace` 观察丢包与重传，定位一次 "服务不通" 到底是 DNS、网络策略还是探针。
7. 有机会用 nccl-tests 看 AllReduce 带宽与拓扑的关系。

## 6. 十个自检问题

1. 输入 URL 到页面出现，DNS、ARP、TCP、TLS、HTTP 分别发生了什么？
2. RTT、窗口大小、带宽时延积三者关系？窗口太小时瓶颈在哪？
3. TCP 为什么有队头阻塞？QUIC 怎么消除，它的代价是什么？
4. CUBIC 与 BBR 各自基于什么假设？谁在弱网表现更好、风险是什么？
5. TLS 1.3 为什么能 1-RTT？0-RTT 的安全风险是什么？
6. 一次下游抖动为什么会被重试放大成雪崩？如何设计退避、幂等与重试预算？
7. L4 与 L7 负载均衡的区别？长连接场景下各自怎么工作？
8. 为什么 AllReduce 训练会被最慢的一条链路拖垮？怎么定位慢节点？
9. PFC 为什么会造成死锁或风暴？RoCEv2 为什么需要无损网络？
10. 如何证明丢包发生在哪一跳？只靠应用日志为什么不够？

## 相关笔记

- **本专题深挖子笔记**（自底向上）：[12.0 分层模型总纲](12.0-network-layering-model.md) · [12.1 物理与硬件](12.1-physical-hardware.md) · [12.2 互连与路由](12.2-interconnect-routing.md) · [12.3 传输层](12.3-transport-deepdive.md) · [12.4 HTTP 协议族](12.4-http-protocol-family.md) · [12.5 DNS 与 CDN](12.5-dns-cdn.md) · [12.6 应用层工程落地](12.6-app-layer-networking.md) · [12.7 AI 数据中心网络](12.7-ai-datacenter-network.md) · [12.8 可编程与观测](12.8-programmability-observability.md)
- [10-os-research-map.md](../os/10-os-research-map.md)：namespace、cgroup、内核协议栈与 eBPF 的 OS 底层
- [10.6-network-stack-deep-dive.md](../os/10.6-network-stack-deep-dive.md)：socket/fd/内核/协议栈/网卡/内存六者关系（OS 视角的网络栈深挖）
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：CNI（Cilium/Calico）、Service/Ingress、K8s 网络
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：超时、重试、幂等与工具治理
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：写操作闸门与校验
