# Agent 与 AI Native 知识库

本目录沉淀与 Agent 开发、AI Native 相关的概念笔记，与 `E:\aitools\mycodes\agents` 中的代码互为配套。

> 笔记按**价值优先级（P0 → P3）→ 专题 → 子专题**三层组织，共 11 个专题、83 篇笔记。文件名保留原有编号（00~45），价值序号（`P0-1` 等）为排序依据，方便一眼看出「时间该投在哪」。

## 价值优先级导读（先看这张表）

> 排序依据就是文末「时效性判断标准」里的三问 + 复利 + 实操检验法。核心一句话：**越靠近「不变的底层」价值越大、越抗 AI 迭代；越靠近「具体版本/产品/模型」越易过时。**

| 档位 | 含义 | 代表笔记 | 怎么投入 |
|---|---|---|---|
| **P0 思维范式** | 贯穿所有专题的元原则、母题、底层抽象——AI 在其**之上**生长，换任何「下一代」都成立 | 00 元原则、10 OS 母题、12 网络母题、26 分布式母题、45 云原生母题、10.0 计算机组成、10.9 CUDA、10.11 roofline | 深挖到底、反复内化 |
| **P1 底层机制** | 数十年稳定的物理/协议/数学硬约束 | 10.1~10.6 OS 六子系统、12.0/12.3 网络分层与传输、分布式六问题（27）、安全原理（35）、JVM 底层三篇（19/20/21） | 深挖，理解「为什么」 |
| **P2 工程方法论** | 框架/产品会演进，但思路可迁移到下一代 | 分布式各方案（21~38、41）、连接池治理（12.6）、声明式/GitOps（45）、可观测（45.5）、微服务范式 | 抓思路 + 记典型实现 |
| **P3 快照/工具** | 具体版本号、产品名、模型榜单、课程快照、命令参数 | Spring/JDK 版本坐标（15/17/18）、HF 榜单（19）、AIGC 快照（43）、课程分析（20）、命令手册（12.0.1）、前沿规格 | 当「字典」查，定期核对 |

> **一个关键提醒（关于「Java 后端技术栈」）**：别被这个专题的 🔴 标签误导——**你真正的 Java 内功（并发、一致性、幂等、超时重试、负载均衡、事务、缓存）在 `distributed/` 和 `os/` 里，已经排在 P1/P2 高位**；`java/` 专题装的是「版本坐标、许可证、参数」这些快照。Java 本身没有贬值，值钱的是你用它练出的**分布式工程判断力**——而这恰恰是 AI 基础设施最缺、最贵的能力。

---

## 专题总览（按价值排序）

> **时效性标签**：🟢 长期（底层原理，十年尺度稳定）／ 🟡 中期（框架/协议会演进，但思路可迁移）／ 🔴 易过时（具体版本、产品、模型快照，需定期核对）。

| 专题 | 目录 | 一句话 | 子专题数 | 时效性 |
|---|---|---|---|---|
| 跨专题元原则 | 根目录 | 七条贯穿所有专题的底层思维（全库锚点） | 1 | 🟢 长期 |
| 操作系统 | `os/` | 六大子系统 + 前沿方向，含 AI 底层（CUDA/PyTorch） | 13 | 🟢 长期（骨架）／🟡（PyTorch/vLLM 写法） |
| 网络 | `network/` | 六层版图 + 数据中心/AI 网络 + 可观测 | 11 | 🟢 长期（协议）／🟡（具体排障工具） |
| 分布式系统 | `distributed/` | 分布式六问题 + 各子主题方案 | 20 | 🟢 长期（理论）／🟡（具体选型） |
| 安全 | `security/` | 认证授权/加密 + 数据脱敏 | 2 | 🟢 长期（原理）／🟡（框架实现） |
| 云原生与云计算 | `cloud-native/` | 概念辨析 + 2026 前沿（GPU 调度/推理栈/Agent 运行时） | 8 | 🟢 长期（范式）／🔴（快照） |
| 容器与编排 | `container/` | K8s 生态 + Docker + Go + Linux 运维 | 5 | 🟡 中期 |
| AI 与 Agent | `ai/` | 从 AI Native 概念到写出生产级 Agent | 8 | 🟡 中期 |
| Java 后端技术栈 | `java/` | JVM 底层（内存模型/对象布局/并发/JMM/字节码/类加载/GC 算法/GC 收集器）+ 版本演进 + 数据库/Spring/JDK/容器基线（真正的分布式内功在 `distributed/`、`os/`） | 11 | 🟢 长期（JVM 底层原理）／🟡 中期（选型方法论）／🔴（版本坐标） |
| AI 工程 | `ai-engineering/` | Python 栈/HF 模型/AIGC/LLM 应用落地 | 5 | 🔴 易过时（快照）／🟡（方法论） |

---

## 目录（按价值优先级排序）

### P0 · 思维范式（全库锚点，最抗 AI 迭代）

- [P0-1 跨专题通用原则索引](00-cross-cutting-principles.md) — **七条元原则**（可达性验证 / 身份与地址解耦 / 渐进增强可回退 / 幂等闸门 / 超时重试幂等退避 / 分片副本 / 技术框架 = OS + 网络上的封装）；学新概念先问「这是哪条老原则的又一个实例」

**操作系统（`os/`）**
- [P0-2 操作系统主要深入研究哪些](os/10-os-research-map.md) — 六大子系统 + 五个横切议题 + 内核形态 + 前沿方向；**已展开 13 份子笔记 10.0~10.11**
- [P0-3 计算机组成结构](os/10.0-computer-architecture.md) — 五大部件 + 三流 + 存储程序思想 + 取指—执行循环，OS 的物理地基
- [P0-4 CUDA 必掌握技术点全景](os/10.9-cuda-core.md) — GPU 并行模型/线程索引公式/内存层次/kernel 核函数，Java 转 AI 的底层并行模型
- [P0-5 大模型 × CUDA：三堵墙](os/10.11-llm-cuda-roofline.md) — roofline（prefill 拼算力 / decode 拼带宽）+ 训练与 KV cache 显存账本，把 10.7/10.8/10.9 接起来

**网络（`network/`）**
- [P0-6 网络要重点研究哪些内容](network/12-network-research-map.md) — 六层版图 + 五个横切议题 + 数据中心/AI 网络；**已展开 10 份子笔记 12.0~12.8**
- [P0-7 网络分层模型总纲](network/12.0-network-layering-model.md) — OSI 七层 vs TCP/IP 五层 + 分层抽象 + 端到端原则 + 封装解封装

**分布式（`distributed/`）**
- [P0-8 分布式架构与微服务架构详解（母题）](distributed/26-distributed-microservices.md) — 分布式六问题 + CAP/BASE/共识三理论 + 微服务九特征 + 演进路径
- [P0-9 分布式系统核心问题速查总表](distributed/27-distributed-quick-reference.md) — 六问题一张表 + 三大共同原则，21-26 的总纲索引页

**云原生（`cloud-native/`）**
- [P0-10 云原生与云计算：概念辨析 + 2026 方向](cloud-native/45-cloud-native-map.md) — 云计算「租机器」vs 云原生「按云的脾气写程序」+ 声明式 vs 命令式核心心智 + 转向 AI 基础设施

### P1 · 底层机制（数十年稳定，深挖到底）

**操作系统（`os/`）**
- [P1-1 进程、线程与调度](os/10.1-process-thread-scheduler.md) — 上下文切换 + CFS vruntime + NUMA + 尾延迟 + 线程池/虚拟线程
- [P1-2 虚拟内存与内存管理](os/10.2-virtual-memory.md) — 页表/TLB/缺页 + 写时复制 + JVM 堆 vs 进程内存 + mmap
- [P1-3 隔离与安全](os/10.3-isolation-security.md) — namespace/cgroup/seccomp/沙箱/TEE + Agent 沙箱权限模型
- [P1-4 存储与 I/O](os/10.4-storage-io.md) — 页缓存/fsync 崩溃一致 + 零拷贝 + epoll/io_uring + Java NIO
- [P1-5 I/O 系统技术点深挖](os/10.4-io-system-deep-dive.md) — I/O 五层流水线 + 五种 I/O 模型 + VFS
- [P1-6 中间件到 Linux 底层归位](os/10.5-middleware-to-linux.md) — Java/Redis/MySQL/Netty/Kafka 剥到三个 Linux 机制
- [P1-7 网络栈深挖](os/10.6-network-stack-deep-dive.md) — socket/fd/协议栈/网卡/内存六者从属链

**网络（`network/`）**
- [P1-8 传输层深挖：TCP、拥塞控制与 QUIC](network/12.3-transport-deepdive.md) — 三次握手 + CUBIC vs BBR + QUIC 为什么快；BDP 与超时重试的底层根源
- [P1-9 互连与路由](network/12.2-interconnect-routing.md) — IP/CIDR + ARP + OSPF/BGP + NAT + VPC
- [P1-10 AI 数据中心网络](network/12.7-ai-datacenter-network.md) — RDMA + 无损以太网 + 集合通信；为什么训练被一条慢链路拖垮

**安全（`security/`）**
- [P1-11 安全框架技术清单](security/35-security-framework.md) — 认证/授权/加密/防护/审计/合规 + OAuth2·JWT·RBAC·ABAC + OWASP Top10

**Java 后端技术栈（`java/`）**
- [P1-12 JVM 内存模型与对象布局](java/19-jvm-memory-object-layout.md) — 运行时数据区 + 堆/栈/方法区 + 对象头/OOP-Klass 二分 + Mark Word 锁升级 + 逃逸分析，Java 的物理地基
- [P1-13 Java 内存模型（JMM）与并发底层](java/20-jmm-concurrency.md) — 可见性/原子性/有序性 + volatile + happens-before + synchronized/CAS/AQS 三层地基
- [P1-14 字节码、类加载与垃圾回收](java/21-jvm-bytecode-classload-gc.md) — 字节码结构 + 双亲委派 + 可达性分析 + 分代/标记算法
- [P1-15 HotSpot 垃圾收集器详解](java/22-garbage-collectors.md) — 七大收集器（Serial→ZGC 演进链）+ 三色标记 + SATB + Region/RSet/CSet + 选型决策树
- [P1-16 JVM 垃圾收集算法详解](java/23-gc-algorithms.md) — 标记-清除/复制/整理四种算法的执行过程 + 碎片与分配指针 + 弱分代假设 + Eden/Survivor 布局 + Card Table + TLAB

### P2 · 工程方法论（抓思路 + 记典型实现）

**分布式（`distributed/`）**
- [P2-1 分布式事务](distributed/24-distributed-transaction.md) — 五类方案 + Seata/Temporal 骨架 + 选型决策树
- [P2-2 分布式锁](distributed/22-distributed-lock.md) — 三大类 + Redis/ZK/乐观锁四套可抄代码
- [P2-3 幂等防重、防刷](distributed/41-idempotency-anti-fraud.md) — 幂等五方案 + MQ 消费幂等 + 防刷分层防线
- [P2-4 分布式缓存](distributed/23-distributed-cache.md) — 穿透/击穿/雪崩 + Cache-Aside 一致性 + AI 语义缓存
- [P2-5 分布式限流](distributed/25-distributed-ratelimit.md) — 三种算法 + 令牌桶 Lua 可抄代码 + 限流·熔断·降级
- [P2-6 高并发与负载均衡](distributed/38-high-concurrency-loadbalancing.md) — 四层分流 + 六大算法 + 一致性Hash + 三板斧
- [P2-7 分布式消息中间件](distributed/21-mq-catalog.md) — 四大派系 + 逐家对比 + Spring Kafka/Stream 接法
- [P2-8 分布式工作流](distributed/36-distributed-workflow.md) — 四能力 + Temporal/Flowable/LangGraph 选型 + Saga + 幂等陷阱
- [P2-9 Temporal 与 Airflow](distributed/37-temporal-airflow.md) — 事件溯源/持久化执行 vs DAG 调度 + Java SDK
- [P2-10 分库分表](distributed/32-sharding-database-table.md) — 分片键 + 四块硬骨头 + 双写迁移 + ShardingSphere
- [P2-11 分布式存储选型](distributed/33-distributed-storage.md) — 块/文件/对象三流派 + 副本vs纠删码 + Ceph/MinIO 选型
- [P2-12 分布式 ID 生成](distributed/28-distributed-id.md) — UUID/号段/雪花对比 + 时钟回拨坑
- [P2-13 分布式任务调度](distributed/29-distributed-scheduler.md) — XXL-JOB/Temporal/K8s CronJob 对比 + 分片路由
- [P2-14 分布式链路追踪与可观测](distributed/30-distributed-observability.md) — 三大支柱 + SkyWalking/Jaeger/OTel + RED/USE
- [P2-15 分布式配置中心](distributed/31-distributed-config.md) — Nacos/Apollo/etcd 对比 + 灰度回滚
- [P2-16 FastDFS 文件存储](distributed/34-fastdfs.md) — 三大角色 + file_id 索引 + 现状与选型

**网络（`network/`）**
- [P2-17 应用层工程落地：连接池、超时重试、幂等](network/12.6-app-layer-networking.md) — 把 Agent 当成一个分布式系统来治理
- [P2-18 HTTP 协议族](network/12.4-http-protocol-family.md) — HTTP/1.1→2→3 + gRPC + WebSocket/SSE + TLS 1.3
- [P2-19 可编程与观测](network/12.8-programmability-observability.md) — eBPF/XDP + P4 + INT + 抓包定位
- [P2-20 DNS 与 CDN](network/12.5-dns-cdn.md) — 解析链路 + DoH/DoT + 边缘调度

**云原生（`cloud-native/`）**
- [P2-21 DRA：GPU 从「数卡」到「按属性申请」](cloud-native/45.1-dra-gpu-scheduling.md) — 四个核心对象 + 「承诺跟踪器 vs 强制器」分界
- [P2-22 LLM 推理效率栈：KV 缓存复用](cloud-native/45.2-llm-d-inference.md) — 前缀缓存 + 会话感知路由 + 「粘性 vs 均衡」
- [P2-23 Agent 运行时：状态与计算分离](cloud-native/45.3-agent-runtime.md) — Actor/Worker 模型 + 沙箱隔离 + 两条路线
- [P2-24 eBPF：内核级执行与安全面](cloud-native/45.4-ebpf-kernel-security.md) — Cilium/Tetragon + BPF 程序签名
- [P2-25 可观测第四信号 + AI 可观测性](cloud-native/45.5-observability-fourth-signal.md) — Profiles + AI 指标族
- [P2-26 WebAssembly 组件模型](cloud-native/45.6-wasm-component-model.md) — WASI 0.3 async + 边缘/沙箱/插件
- [P2-27 GitOps 工作流](cloud-native/45.7-gitops-workflow.md) — 一条链路 + 三个场景（自愈/灾备/多环境）

**AI 与 Agent（`ai/`）**
- [P2-28 如何让 AI 写出生产级代码](ai/08-ai-production-code.md) — 五项供给 + 四道闸门 + 小步循环 + 反模式
- [P2-29 6 年 Java 工程师转「操控 AI」](ai/07-java-to-ai-orchestrator.md) — 能力迁移映射 + 12 周路线 + 四个坑
- [P2-30 智能体的核心组成部分](ai/04-agent-core-components.md) — 上下文最重要 + 四大部件
- [P2-31 如何编写一个简单 Agent](ai/02-build-simple-agent.md) — while 循环 + tool_calls + max_steps 兜底

**容器与编排（`container/`）**
- [P2-32 Kubernetes 生态技术栈全景](container/11-kubernetes-ecosystem-stack.md) — 核心机制 + 七层地图 + Java 视角
- [P2-33 Docker 在 K8s 生态中的位置](container/11.1-docker-in-kubernetes.md) — dockershim 移除时间线 + 镜像链路分工

**Java 后端技术栈（`java/`）**
- [P2-34 Python ↔ Java AI 技术栈对照表](java/16-python-java-ai-stack-map.md) — 按角色对照 + 接缝 + 边界（跨栈迁移性极强，转型直接有用）
- [P2-35 软件常用数据库清单](java/09-database-catalog.md) — 9 个家族 + 选型速查（选型方法论是长期的，非纯快照）
- [P2-36 JDK 7→21 版本演进历程](java/24-jdk-version-evolution.md) — 三次范式革命（函数式/模块化/并发）+ 逐版本解决了什么 + LTS 选型与升级避坑

### P3 · 快照 / 具体工具（当「字典」查，定期核对）

**AI 与 Agent（`ai/`）**
- [P3-1 AI Native（AI 原生）](ai/01-ai-native.md) — 模型驱动的产品设计 + 六块知识地图
- [P3-2 AI 驱动全新计算生态系统](ai/03-ai-computing-ecosystem.md) — 计算栈围绕 AI 重新分层
- [P3-3 《2026 奇点临界》文档分析](ai/05-2026-singularity-pdf-analysis.md) — 26 页演示稿拆解
- [P3-4 上述文档 12 条来源事实核查](ai/06-2026-singularity-source-factcheck.md) — 9 条一致 / 1 条口径不符 / 2 条非外部来源

**AI 工程（`ai-engineering/`）**
- [P3-5 LLM 应用工程：Java 后端的押注路径](ai-engineering/44-llm-app-engineering.md) — 押耐用不押热点 + Spring AI + pgvector
- [P3-6 Python AI 生态技术栈](ai-engineering/14-python-ai-stack.md) — 七层全景 + 2026 推荐栈
- [P3-7 Hugging Face 大模型分类全景（2026-12 快照）](ai-engineering/19-huggingface-models-taxonomy.md) — 任务/模态 + 家族 + 许可
- [P3-8 AIGC 技术栈调研（2026-12 快照）](ai-engineering/43-aigc-stack.md) — 四层全景 + 文图视频音频 3D
- [P3-9 《1-IO精讲》课程分析](ai-engineering/20-io-course-analysis.md) — 13 章/68 集结构地图 + 80/20 路线

**Java 后端技术栈（`java/`）**
- [P3-10 Spring 生态重点技术栈](java/15-spring-ecosystem-stack.md) — 七层地图（分层思维可迁移）+ 2026 版本坐标（快照）
- [P3-11 Oracle JDK 与 OpenJDK](java/17-oracle-jdk-vs-openjdk.md) — 同源 + NFTC/OTN 许可 + 发行版选型
- [P3-12 JDK 25 容器与启动参数基线](java/18-jdk25-container-runtime-baseline.md) — 内存 75% 基线 + 可抄 Dockerfile

**容器与编排（`container/`）**
- [P3-13 Go 语言和 Kubernetes 是什么关系](container/13-go-and-kubernetes.md) — K8s 由 Go 写成 + Java 转 Go 速成
- [P3-14 Linux 生态版本清单](container/39-linux-versions.md) — Debian/RedHat 血统 + 重点版本
- [P3-15 服务器发行版选型 + 初始化](container/40-linux-server-init.md) — SSH 加固/防火墙/systemd/上线自检

**安全（`security/`）**
- [P3-16 数据脱敏方案](security/42-data-masking.md) — 全链路脱敏 + 日志/接口/AI 各层

**操作系统（`os/`）**
- [P3-17 PyTorch 必学技术点全景](os/10.7-pytorch-core.md) — Tensor/autograd/nn.Module + 建模清单
- [P3-18 vLLM 必掌握技术点全景](os/10.8-vllm-core.md) — PagedAttention/Continuous Batching + 部署清单
- [P3-19 Triton 必掌握技术点全景](os/10.10-triton-core.md) — 用 Python 写 GPU kernel 的编译器

**网络（`network/`）**
- [P3-20 网络命令手册（Linux/Windows 双列）](network/12.0.1-network-command-manual.md) — 常用参数 + 输出解读 + 排障场景
- [P3-21 物理与硬件](network/12.1-physical-hardware.md) — BDP + MTU/分片 + 交换芯片 + DPU/SmartNIC

---

## 阅读顺序建议（按价值：先锚点 → 再底层 → 后应用）

1. **先读 P0 锚点**：00（七条元原则，全库思维底座）
2. 读 10（OS 母题，建立系统观）→ 10.0（计算机组成，物理地基）
3. 读 12（网络母题）+ 12.0（分层模型）→ 26/27（分布式母题 + 速查）
4. 读 45（云原生母题，含「声明式 vs 命令式」核心心智）
5. **再读 P1 底层机制**：10.1~10.6（OS 六子系统）→ 12.3（传输层）+ 12.2（路由）+ 12.7（AI 网络）→ 35（安全原理）→ 19/20/21（JVM 底层：内存/并发/字节码/GC）
6. 读 10.9（CUDA）+ 10.11（roofline 三堵墙）—— AI 底层的关键跳板
7. **然后读 P2 工程方法论**：21~38、41（分布式各方案）→ 12.6（连接池治理）→ 45.1~45.7（云原生六大方向）
8. 做 Agent 读 04 → 02 → 08（生产级）+ 07（Java 转型路线）
9. **最后读 P3 快照**：15/17/18（Java 版本坐标）→ 19/43（模型榜单/AIGC 快照）→ 09/14/16（工具清单）

---

## 时效性判断标准

给每条知识打分，只问一句：**「如果明天出来一个全新的框架/模型/工具，这条知识还有用吗？」** 有用 → 深挖；没用 → 只记到「能查得到」的程度。

| 标签 | 含义 | 典型例子 | 怎么投入 |
|---|---|---|---|
| 🟢 长期 | 物理/数学/协议/抽象层面，十年尺度稳定，AI 在其**之上**生长而非推翻 | 元原则（00）、计算机组成与 CUDA 并行模型、TCP/IP 与虚拟内存、CAP/共识/幂等、加密原理 | 深挖到底、反复内化 |
| 🟡 中期 | 框架/协议/产品形态会演进，但背后的思路可迁移到下一代 | 微服务与容器编排范式、分布式方案套路、vLLM/PyTorch 的「为什么」、可观测方法论 | 理解思路 + 抓典型实现 |
| 🔴 易过时 | 具体版本号、产品名、模型/榜单快照、具体 API 写法 | Spring/JDK 版本坐标（15/17/18）、HF 模型榜单（19）、AIGC 快照（43） | 当「入场券」用，定期核对 |

**速记**：越靠近「不变的底层」越抗 AI 迭代，价值越大；越靠近「具体版本/产品/模型」越易过时。这是第 7 条元原则「抓底层不变、驾驭上层多变」的实操版。

### 怎么判断一条知识该不该深挖

「还有用吗」是结果性的自问，要真正回答它，需要一套可执行的判据。**三个问题 + 一条复利线 + 一个实操检验法**：

**① 三问（各有可操作判据）**

| 问题 | 判据（可执行） | 通过 → | 不通过 → |
|---|---|---|---|
| 它是「原理」还是「配方」？ | 把工具/版本/API 名全遮掉，还能讲清吗？ | 🟢 长期 | 🔴 易过时 |
| 是不是「物理/数学/协议的硬约束」？ | 背后有没有一条「人类 + AI 都绕不过」的底线？ | 🟢 长期 | 继续看下一问 |
| 能不能「迁移到下一个新东西」？ | 在库里能否找到 ≥2 处它是「同一原则的另一个实例」？ | 🟢 长期 | 🟡 中期 / 🔴 |

- 原理 = 为什么成立（不变）；配方 = 具体怎么做（会变）。例：TCP 拥塞控制为何要「慢启动 + 加性增」是原理，某框架第 3 版的配置项写法是配方。
- 硬约束 = 受物理规律/数学定理/已定型协议限制，AI 也改不了。例：roofline 三堵墙、CAP 定理、光速延迟下限。
- 迁移性 = 一条知识能反复套用、换场景仍成立。例：「身份与地址解耦」在 DNS、虚拟内存、分布式 ID、Agent 寻址里都是同一原则。

**② 复利线：它是「消费」还是「投资」？**

- **消费型知识**（易过时）：用完即弃，版本一更新就要重学，价值随时间**衰减**。典型：某框架 3.0 的新特性怎么用。
- **投资型知识**（长期）：学了之后让你**以后学新东西更快**，价值随时间**复利**。典型：分布式系统为什么要有共识算法——懂了它，未来任何新框架都能在几分钟内归类成「raft 变体 / saga 变体」。

**判断口诀**：问自己「学了它，我是多背了一条，还是多了一把能开十把锁的钥匙？」前者是消费，后者是投资。

**③ 实操检验法：拿「下一代」来测**

把知识里的具体名词换成「下一代」，看它还成不成立：

- 「roofline 三堵墙」→ 换任何 GPU 都成立 ✅ 🟢
- 「PagedAttention 省显存」→ 换下一代推理框架，思想仍成立 ✅ 🟡
- 「Spring Boot 3.x 的某配置项」→ 换 4.x 就废了 ❌ 🔴

**一句话收束**：用「它在时间轴上的衰减速度」来评判——不衰减的深挖、缓慢衰减的抓思路、快速衰减的只记到能查到。这正对应第 7 条元原则「技术框架 = OS + 网络上的封装」：任何新东西出现，都能用它快速判断「这是 OS 层、网络层、还是又一个上层封装」，从而决定投入多少精力。

---

## 配套代码

- `E:\aitools\mycodes\agents\agent.py`：Agent **v2** —— 真实模型 + 结构化输出 + 每步日志 + 超时重试 + eval 断言
  - 离线 `--demo` 模式可直接跑通；`--eval` 跑离线断言集（当前 5/5 通过）
  - `task_worker.py`：多 worker 抢任务示例（SQLite 状态机 CAS + 心跳续约 + 幂等结果写入 + 失联回收）
- 运行方式见 02 号笔记；v2 对应 07 号路线图「阶段一 · W1–2」交付物
