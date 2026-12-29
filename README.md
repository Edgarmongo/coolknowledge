# Agent 与 AI Native 知识库

本目录沉淀与 Agent 开发、AI Native 相关的概念笔记，与 `E:\aitools\mycodes\agents` 中的代码互为配套。

> 笔记按**专题 → 子专题**两层组织，共 11 个专题。文件名仍保留原有编号（00~45），方便与旧链接、历史提交对应。

## 专题总览

> **时效性标签**：🟢 长期（底层原理，十年尺度稳定）／ 🟡 中期（框架/协议会演进，但思路可迁移）／ 🔴 易过时（具体版本、产品、模型快照，需定期核对）。判断标准见文末「时效性判断标准」。

| 专题 | 目录 | 一句话 | 子专题数 | 时效性 |
|---|---|---|---|---|
| 跨专题元原则 | 根目录 | 七条贯穿所有专题的底层思维 | 1 | 🟢 长期 |
| AI 与 Agent | `ai/` | 从 AI Native 概念到写出生产级 Agent | 8 | 🟡 中期 |
| 操作系统 | `os/` | 六大子系统 + 前沿方向，含 AI 底层（CUDA/PyTorch） | 13 | 🟢 长期（骨架）／🟡（PyTorch/vLLM 写法） |
| 网络 | `network/` | 六层版图 + 数据中心/AI 网络 + 可观测 | 11 | 🟢 长期（协议）／🟡（具体排障工具） |
| 容器与编排 | `container/` | K8s 生态 + Docker + Go + Linux 运维 | 5 | 🟡 中期 |
| 云原生与云计算 | `cloud-native/` | 概念辨析 + 2026 前沿（GPU 调度/推理栈/Agent 运行时） | 8 | 🟢 长期（范式）／🔴（快照） |
| Java 后端技术栈 | `java/` | 数据库/Spring/JDK/容器基线 | 5 | 🔴 易过时（版本坐标）／🟡（原理） |
| 分布式系统 | `distributed/` | 分布式六问题 + 各子主题方案 | 20 | 🟢 长期（理论）／🟡（具体选型） |
| 安全 | `security/` | 认证授权/加密 + 数据脱敏 | 2 | 🟢 长期（原理）／🟡（框架实现） |
| AI 工程 | `ai-engineering/` | Python 栈/HF 模型/AIGC/LLM 应用落地 | 5 | 🔴 易过时（快照）／🟡（方法论） |

---

## 目录

### 跨专题元原则

- [00-cross-cutting-principles.md](00-cross-cutting-principles.md) — **跨专题通用原则索引**：七条元原则（可达性验证 / 身份与地址解耦 / 渐进增强可回退 / 幂等闸门 / 超时重试幂等退避 / 分片副本 / 技术框架 = OS + 网络上的封装）+ 各自出现的笔记与场景；学新概念先问「这是哪条老原则的又一个实例」

### AI 与 Agent（`ai/`）

- [01-ai-native.md](ai/01-ai-native.md) — **AI Native（AI 原生）**：从模型驱动的产品设计到六块知识地图：产品、模型、上下文、工具、评测、治理
- [02-build-simple-agent.md](ai/02-build-simple-agent.md) — **如何编写一个简单 Agent**：一个 while 循环 + 工具 schema + tool_calls 分支 + max_steps 兜底
- [03-ai-computing-ecosystem.md](ai/03-ai-computing-ecosystem.md) — **AI 驱动全新计算生态系统**：整个计算栈围绕 AI 重新分层：模型是新的 OS 层，上下文是新的石油，Agent 是新的 App
- [04-agent-core-components.md](ai/04-agent-core-components.md) — **智能体的核心组成部分**：上下文最重要；四大部件：模型、工具、记忆、循环与评测
- [05-2026-singularity-pdf-analysis.md](ai/05-2026-singularity-pdf-analysis.md) — **《2026 奇点临界》文档分析**：26 页演示稿拆解：四条指数、递归飞轮、三重约束、2027–2047 社会推演，以及优点与扣分点
- [06-2026-singularity-source-factcheck.md](ai/06-2026-singularity-source-factcheck.md) — **上述文档 12 条来源逐条事实核查**：9 条一致 / 1 条口径不符（Science 年度头奖）/ 2 条非外部来源；附修改清单
- [07-java-to-ai-orchestrator.md](ai/07-java-to-ai-orchestrator.md) — **6 年 Java 工程师转"操控 AI 做事"的工程师**：能力迁移映射（Java→AI 工程）+ 要补的 5 项能力 + 12 周 4 阶段路线 + 作品集与四个坑
- [08-ai-production-code.md](ai/08-ai-production-code.md) — **如何让 AI 写出生产级代码**：五项供给（约定文件/邻居代码/规格/工具链/边界）+ 四道闸门（机器/测试/安全/人审）+ 小步循环 + 六个反模式

### 操作系统（`os/`）

- [10-os-research-map.md](os/10-os-research-map.md) — **操作系统主要深入研究哪些**：六大子系统 + 五个横切议题 + 内核形态 + 前沿方向 + 教材/会议/动手项目；**已展开 13 份子笔记 10.0~10.11**
  - [10.0-computer-architecture.md](os/10.0-computer-architecture.md) — **计算机组成结构（OS 物理地基）**：五大部件 + 三流 + 存储程序思想 + 取指—执行循环 + 与六子系统对应
  - [10.1-process-thread-scheduler.md](os/10.1-process-thread-scheduler.md) — **进程线程与调度深挖**：上下文切换切了什么 + CFS vruntime + NUMA + 尾延迟 + 线程池/虚拟线程映射
  - [10.2-virtual-memory.md](os/10.2-virtual-memory.md) — **虚拟内存与内存管理深挖**：页表/TLB/缺页 + 写时复制 + JVM 堆 vs 进程内存 + 容器 OOM + mmap
  - [10.3-isolation-security.md](os/10.3-isolation-security.md) — **隔离与安全深挖**：namespace/cgroup/seccomp/沙箱/TEE + Agent 沙箱权限模型
  - [10.4-storage-io.md](os/10.4-storage-io.md) — **存储与 I/O 深挖**：页缓存/fsync 崩溃一致 + 零拷贝 sendfile/mmap + epoll/io_uring + Java NIO
  - [10.4-io-system-deep-dive.md](os/10.4-io-system-deep-dive.md) — **I/O 系统技术点深挖**：I/O 五层流水线（接口层 / VFS / 页缓存 / 块层 / 驱动+DMA）+ 五种 I/O 模型 + VFS，区别于 10.4 的存储视角
  - [10.5-middleware-to-linux.md](os/10.5-middleware-to-linux.md) — **中间件到 Linux 底层归位**：Java/Redis/MySQL/Netty/Kafka/Tomcat 剥到三个 Linux 机制：epoll（网络）、页缓存+零拷贝+fsync（存储）、线程+futex+上下文切换（并发）
  - [10.6-network-stack-deep-dive.md](os/10.6-network-stack-deep-dive.md) — **网络栈深挖**：socket/fd 是门把手、协议栈/网卡是流水线、sk_buff/ring buffer/socket 缓冲区是贯穿的中转站——六者从属链
  - [10.7-pytorch-core.md](os/10.7-pytorch-core.md) — **PyTorch 必学技术点全景**：Tensor/autograd/nn.Module/训练循环/工程化 + 必学优先级，Java 转 AI 的建模清单
  - [10.8-vllm-core.md](os/10.8-vllm-core.md) — **vLLM 必掌握技术点全景**：PagedAttention/Continuous Batching/量化/分布式/服务化 + 必掌握优先级，Java 转 AI 的推理部署清单
  - [10.9-cuda-core.md](os/10.9-cuda-core.md) — **CUDA 必掌握技术点全景**：GPU 并行模型/线程索引公式/内存层次/最小例子 + 必掌握优先级，Java 转 AI 的底层并行模型
  - [10.10-triton-core.md](os/10.10-triton-core.md) — **Triton 必掌握技术点全景**：用 Python 写 GPU kernel 的编译器 + 块级编程抽象 + 「手动挡 vs 自动挡」对照，PyTorch 2.0 底层后端
  - [10.11-llm-cuda-roofline.md](os/10.11-llm-cuda-roofline.md) — **大模型 × CUDA：算力、带宽、容量三堵墙**：一行 PyTorch 到 GPU kernel 的三层调用链 + roofline（prefill 拼算力 / decode 拼带宽 / 屋脊点）+ 训练与 KV cache 显存账本，把 10.7/10.8/10.9 接起来

### 网络（`network/`）

- [12-network-research-map.md](network/12-network-research-map.md) — **网络要重点研究哪些内容**：六层版图 + 五个横切议题 + 数据中心/AI 网络 + 前沿方向 + 教材/会议/动手项目 + 十个自检问题；**已展开 10 份深挖子笔记 12.0~12.8 + 命令手册 12.0.1**
  - [12.0-network-layering-model.md](network/12.0-network-layering-model.md) — **网络分层模型总纲**：OSI 七层 vs TCP/IP 五层 + 四协议关系 + 逐层职责 + 封装解封装 + Java 排查顺序
  - [12.0.1-network-command-manual.md](network/12.0.1-network-command-manual.md) — **网络命令手册（Linux / Windows 双列）**：按五层组织：常用参数 + 输出关键字段解读 + 高频排障场景对照
  - [12.1-physical-hardware.md](network/12.1-physical-hardware.md) — **物理与硬件深挖**：BDP + MTU/分片 + 交换芯片 + DPU/SmartNIC + 光网络
  - [12.2-interconnect-routing.md](network/12.2-interconnect-routing.md) — **互连与路由深挖**：IP/CIDR + ARP + OSPF/BGP + NAT + 任播 + VPC 落地
  - [12.3-transport-deepdive.md](network/12.3-transport-deepdive.md) — **传输层深挖：TCP、拥塞控制与 QUIC**：三次握手 + 窗口 + CUBIC vs BBR + QUIC 为什么快；BDP 与超时重试的底层根源
  - [12.4-http-protocol-family.md](network/12.4-http-protocol-family.md) — **HTTP 协议族深挖**：HTTP/1.1→2→3 演进 + gRPC + WebSocket/SSE + TLS 1.3 + Java 落点
  - [12.5-dns-cdn.md](network/12.5-dns-cdn.md) — **DNS 与 CDN 深挖**：解析链路 + DoH/DoT + CDN 边缘调度 + 高频故障排查
  - [12.6-app-layer-networking.md](network/12.6-app-layer-networking.md) — **应用层工程落地深挖**：连接池 / 超时重试 / 幂等 / gRPC 长连接治理；把 Agent 当成一个分布式系统来治理
  - [12.7-ai-datacenter-network.md](network/12.7-ai-datacenter-network.md) — **AI 数据中心网络深挖**：RDMA + 无损以太网 + 集合通信；为什么大模型训练会被一条慢链路拖垮
  - [12.8-programmability-observability.md](network/12.8-programmability-observability.md) — **可编程与观测深挖**：eBPF/XDP + P4 + INT + 抓包与重传定位：「不通 / 慢」到底卡在哪一跳、哪一层

### 容器与编排（`container/`）

- [11-kubernetes-ecosystem-stack.md](container/11-kubernetes-ecosystem-stack.md) — **Kubernetes 生态技术栈全景**：核心机制与四个扩展点 + 七层地图 + 网络/存储/可观测/交付/AI 负载 + Java 视角 + 学习路径与坑
  - [11.1-docker-in-kubernetes.md](container/11.1-docker-in-kubernetes.md) — **Docker 在 K8s 生态中的位置**：Docker 与 K8s 的真实关系 + dockershim 移除时间线 + 镜像链路分工 + 实践建议 + 追问链
- [13-go-and-kubernetes.md](container/13-go-and-kubernetes.md) — **Go 语言和 Kubernetes 是什么关系**：K8s 由 Go 写成 + 生态默认语言 + 互相成就 + 边界在 API 不在语言 + Java 转 Go 速成
- [39-linux-versions.md](container/39-linux-versions.md) — **Linux 生态版本清单与重点学习版本**：Debian/RedHat 两大血统 + 服务器发行版清单 + 内核 LTS vs 主线 + 重点标注(Ubuntu/Rocky/Alpine/openEuler)
- [40-linux-server-init.md](container/40-linux-server-init.md) — **服务器发行版选型 + 初始化实操清单**：SSH加固/防火墙/自动更新/systemd托管/日志轮转 + Ubuntu vs Alpine 部署差异 + 上线自检

### 云原生与云计算（`cloud-native/`）

- [45-cloud-native-map.md](cloud-native/45-cloud-native-map.md) — **云原生与云计算：概念辨析 + 2026 值得研究的方向**：云计算「租机器」vs 云原生「按云的脾气写程序」的载体/用法分离 + 云原生六支柱 + 已从「应用平台」转向「AI 基础设施」+ 六大方向（GPU 调度 DRA / LLM 推理效率栈 / Agent 运行时 / eBPF / 可观测第四信号 / Wasm）+ Java 转型优先级
  - [45.1-dra-gpu-scheduling.md](cloud-native/45.1-dra-gpu-scheduling.md) — **DRA：GPU 从「数卡」到「按属性申请」**：四个核心对象（ResourceSlice/Claim/ClaimTemplate/Class）+ v1.31→v1.36 演进 + 「承诺跟踪器 vs 强制器」分界（DRA 管调度、HAMi-core 管运行时）
  - [45.2-llm-d-inference.md](cloud-native/45.2-llm-d-inference.md) — **LLM 推理效率栈：KV 缓存复用是灵魂**：前缀缓存约 10 倍成本差 + 会话感知路由 + 「粘性 vs 均衡」的 Sticky-Until-Saturated 权衡
  - [45.3-agent-runtime.md](cloud-native/45.3-agent-runtime.md) — **Agent 运行时：状态与计算分离**：Actor/Worker 模型（虚拟内存快照 + 线程池复用）+ gVisor/Kata 安全隔离 + Agent Substrate vs Agent Sandbox 两条路线
  - [45.4-ebpf-kernel-security.md](cloud-native/45.4-ebpf-kernel-security.md) — **eBPF：内核级执行与安全面**：Cilium/Tetragon 分工 + BPF 程序签名（Linux 6.18「间接签名」装载器）
  - [45.5-observability-fourth-signal.md](cloud-native/45.5-observability-fourth-signal.md) — **可观测第四信号 + AI 可观测性**：Profiles 第四信号（答「哪个函数在跑」）+ AI 指标族（客户端级已定 vs 服务端基础设施仍在提案）
  - [45.6-wasm-component-model.md](cloud-native/45.6-wasm-component-model.md) — **WebAssembly 组件模型 / 边缘函数**：WASI 0.3 原生 async + 边缘/沙箱/插件三场景 + 能力安全（容器补充而非替代）
  - [45.7-gitops-workflow.md](cloud-native/45.7-gitops-workflow.md) — **GitOps 工作流**：一条链路（CI 出镜像 → infra 走 PR → 控制器收敛）+ 三个场景（自愈/灾备/多环境），§0.3 声明式的交付环节实战

### Java 后端技术栈（`java/`）

- [09-database-catalog.md](java/09-database-catalog.md) — **软件常用数据库清单**：9 个家族（关系/KV/文档/宽列/时序/搜索/图/向量/OLAP）+ 选型速查 + Java 视角
- [15-spring-ecosystem-stack.md](java/15-spring-ecosystem-stack.md) — **Spring 生态重点技术栈（按 spring.io 盘点）**：七层地图 + 当前版本表 + Boot 4 / Security 7 / Spring AI 2.x / Spring Cloud 2026 + 2026 默认推荐组合 + Java 学习优先级
- [16-python-java-ai-stack-map.md](java/16-python-java-ai-stack-map.md) — **Python ↔ Java（Spring）AI 技术栈对照表**：按角色对照（工程底座 / Web 与集成 / AI 与 Agent）+ 跨语言接缝 + 不可替代边界 + 两套最小落地组合
- [17-oracle-jdk-vs-openjdk.md](java/17-oracle-jdk-vs-openjdk.md) — **Oracle JDK 与 OpenJDK 技术栈梳理**：同源关系 + 共享技术栈 + 2026-12 版本坐标 + NFTC/OTN 许可时间线 + 发行版选型 + 常见误区
- [18-jdk25-container-runtime-baseline.md](java/18-jdk25-container-runtime-baseline.md) — **JDK 25 容器与启动参数基线**：内存地图与 75% 基线 + MaxRAMPercentage/CPU/GC/退出参数 + jlink 裁剪 + Actuator 探针对应 + 8 个误区 + 可抄 Dockerfile 与 YAML

### 分布式系统（`distributed/`）

- [26-distributed-microservices.md](distributed/26-distributed-microservices.md) — **分布式架构与微服务架构详解（母题）**：分布式六问题 + CAP/BASE/共识三理论 + 微服务九特征 + vs SOA + 八大挑战 + 六层技术栈全景 + 演进路径 + AI 落点
- [27-distributed-quick-reference.md](distributed/27-distributed-quick-reference.md) — **分布式系统核心问题速查总表**：六问题一张表（消息/锁/缓存/事务/限流/架构）+ 三大共同原则 + AI/Agent 一键对照 + 21-26 总索引
- [21-mq-catalog.md](distributed/21-mq-catalog.md) — **分布式消息中间件清单与选型**：四大派系 + 逐家协议/持久化/顺序/事务对比表 + Java SDK 落点 + Spring Cloud Stream/Kafka 接法 + AI/Agent 落地
- [22-distributed-lock.md](distributed/22-distributed-lock.md) — **分布式锁的方案与正确实现**：三大类对比 + Redis 加解锁/Redisson/ZK/乐观锁四套可抄代码 + 失效场景与兜底 + AI/Agent 落点
- [23-distributed-cache.md](distributed/23-distributed-cache.md) — **分布式缓存技术栈与方案**：四层技术栈 + 穿透/击穿/雪崩代码级方案 + Cache-Aside/延时双删/Canal 一致性 + Spring Cache/Redisson 接法 + AI 语义缓存
- [24-distributed-transaction.md](distributed/24-distributed-transaction.md) — **分布式事务技术栈与方案**：五类方案（2PC/TCC/SAGA/事务消息/最大努力通知）+ Seata AT·RocketMQ·本地消息表·Temporal 代码骨架 + 选型决策树 + AI 长任务落点
- [25-distributed-ratelimit.md](distributed/25-distributed-ratelimit.md) — **分布式限流技术栈与方案**：三种算法 + 固定/滑动/令牌桶/漏桶 Redis Lua 可抄代码 + Guava/Sentinel/Redisson/网关四接法 + 限流·熔断·降级 + AI/LLM 限流
- [28-distributed-id.md](distributed/28-distributed-id.md) — **分布式 ID 生成方案**：UUID/自增/号段/Redis INCR/雪花/Leaf 对比 + 雪花可抄代码 + 时钟回拨坑 + 选型
- [29-distributed-scheduler.md](distributed/29-distributed-scheduler.md) — **分布式任务调度方案**：XXL-JOB/Elastic-Job/Quartz/@Scheduled+锁/K8s CronJob/Temporal 对比 + 分片路由 + 选型
- [30-distributed-observability.md](distributed/30-distributed-observability.md) — **分布式链路追踪与可观测性**：三大支柱 + trace/span 概念 + SkyWalking/Jaeger/OTel 对比 + RED/USE + Agent 可观测
- [31-distributed-config.md](distributed/31-distributed-config.md) — **分布式配置中心**：Nacos/Apollo/Spring Cloud Config/Consul/etcd/K8s 对比 + Nacos 接入 + 灰度回滚 + 敏感信息加密
- [32-sharding-database-table.md](distributed/32-sharding-database-table.md) — **分库分表技术方案**：三分概念 + 分片键命门 + 四块硬骨头(全局ID/跨库join/跨库事务/分页) + 双写迁移 + ShardingSphere 选型 + 九个自检
- [33-distributed-storage.md](distributed/33-distributed-storage.md) — **分布式存储技术选型与方案**：块/文件/对象三流派 + 一致性模型 + 元数据(CRUSH) + 副本vs纠删码 + Ceph/MinIO/HDFS/S3 地图 + 选型决策树
- [34-fastdfs.md](distributed/34-fastdfs.md) — **FastDFS 文件存储**：三大角色(Tracker/Storage/Group) + file_id 自包含索引 + 上传下载流程 + 适用场景 + 现状与选型(新项目转向 MinIO)
- [36-distributed-workflow.md](distributed/36-distributed-workflow.md) — **分布式工作流技术选型与方案预研**：四能力(持久化/重试/补偿/人审) + Temporal/Flowable/Camunda/Airflow/LangGraph + Saga + 幂等头号陷阱 + AI Agent 编排
- [37-temporal-airflow.md](distributed/37-temporal-airflow.md) — **Temporal 与 Airflow 详解**：代码编排派两大代表对比 + 事件溯源/持久化执行 vs DAG调度 + Java SDK 示例 + 确定性约束 + 选型决策树
- [38-high-concurrency-loadbalancing.md](distributed/38-high-concurrency-loadbalancing.md) — **高并发与负载均衡方案**：四层分流(DNS/L4/L7/客户端) + 六大LB算法 + 一致性Hash + 缓存限流降级三板斧 + 无状态化 + 选型决策树
- [41-idempotency-anti-fraud.md](distributed/41-idempotency-anti-fraud.md) — **幂等防重、防刷方案研究**：幂等五方案(天然/唯一约束/幂等键/乐观锁/分布式锁) + MQ消费幂等 + 防刷分层防线 + 幂等键生成传递

### 安全（`security/`）

- [35-security-framework.md](security/35-security-framework.md) — **安全框架技术清单**：认证/授权/加密/防护/审计/合规六件事 + OAuth2·JWT·RBAC·ABAC + OWASP Top10 + Spring Security 落地 + AI/Agent 安全
- [42-data-masking.md](security/42-data-masking.md) — **数据脱敏方案**：全链路脱敏(存储/展示/日志/测试/AI) + 静态vs动态 + 日志Converter + TypeHandler加解密 + AI场景脱敏

### AI 工程（`ai-engineering/`）

- [14-python-ai-stack.md](ai-engineering/14-python-ai-stack.md) — **Python AI 生态技术栈**：七层全景（工程/数据/训练/微调/推理/RAG/Agent）+ 2026 默认推荐栈 + Java 映射 + 12 周落地
- [19-huggingface-models-taxonomy.md](ai-engineering/19-huggingface-models-taxonomy.md) — **Hugging Face 大模型分类全景（2026-12 快照）**：任务/模态（Tasks 计数）+ 家族机构 + 架构与 MoE + 规模带 + 许可开放度 + 生态位 + 三张榜解读 + 30 秒读模型页
- [20-io-course-analysis.md](ai-engineering/20-io-course-analysis.md) — **《1-IO精讲》夸克网盘课程分析**：13 章/68 集/28.4h 结构地图 + 知识链 + 抽帧证据 + 质量评估 + Java→AI 落点 + 80/20 学习路线 + 全片单
- [43-aigc-stack.md](ai-engineering/43-aigc-stack.md) — **AIGC 技术栈调研（2026-12 快照）**：四层全景(数据/推理/模型/应用) + 五路线架构 + 文/图/视频/音频/3D 各模态 + RAG/Agent + Java 落点 + 选型矩阵
- [44-llm-app-engineering.md](ai-engineering/44-llm-app-engineering.md) — **LLM 应用工程：Java 后端的押注路径**：押耐用不押热点 + 四步(模型接入/RAG+Eval/生产治理/按需Agent) + 推荐栈(Spring AI+pgvector) + PyTorch非前置

---

## 阅读顺序建议

1. 先读 04（智能体由什么组成、为什么上下文最重要）
2. 再读 02（动手写一个最小 Agent）
3. 然后读 01（把产品层面的 AI Native 概念对齐）
4. 最后读 03（放到整个计算产业生态里看价值迁移）
5. 延伸阅读 05 / 06（《2026 奇点临界》文档分析 + 其 12 条来源的事实核查）
6. 行动路线读 07（Java 背景如何转成 AI Agent / 平台工程师，含 12 周计划）
7. 日常实践读 08（让 AI 写出可上线的代码：约束供给、闸门、小步循环）
8. 工具底座读 09（常用数据库分类清单与选型速查，含 Java 视角）
9. 补系统内功读 10（OS 研究版图：子系统、横切议题、前沿与学法）
10. 做 AI Infra / 看懂推理优化读 10.7–10.11（PyTorch 建模 → vLLM 推理 → CUDA 编程模型 → Triton → 大模型 × CUDA 三堵墙：roofline 与显存账本）
11. 跑在 K8s 上就读 11（K8s 生态分层、扩展点、Java 落地与默认推荐栈）
12. 补网络内功读 12（网络研究版图：传输层、数据中心/AI 网络、可编程与观测、学法与自检题）
13. 想动 K8s 源码或写 Operator 就读 13（Go 与 K8s 的关系、为什么选 Go、Informer/Reconcile、Java 转 Go 路径）
14. 动手做 Python 侧 AI 工程读 14（Python AI 技术栈七层、推荐默认栈、Java 经验映射）
15. 在 Java 里接 AI 读 15（Spring 生态：Boot 4 / Spring AI 2.x / Cloud 2026 版本坐标与默认组合）
16. 双栈协同时查 16（Python ↔ Java AI 技术栈对照：按角色映射、接缝、各自不可替代的边界）
17. 选 JDK 发行版/核对许可读 17（Oracle JDK vs OpenJDK：同源、版本坐标、NFTC 时间线、发行版选型）
18. 上容器/调 JVM 参数前读 18（JDK 25 容器基线：内存 75%、GC 选择、jlink 裁剪、Actuator 探针对应）
19. 选开源模型/查许可证读 19（HF 模型分类全景：任务域、家族、MoE 命名、许可、下载/点赞/趋势榜怎么读）
20. 补 IO/网络内核内功或选修 `1-IO精讲` 读 20（课程 28.4h 全景、核心章节、80/20 路线、与 Agent/SSE 的关联）
21. 做异步解耦/事件驱动/Agent 任务队列读 21（消息中间件清单、逐家对比、Spring Kafka/Cloud Stream 接法）
22. 做并发互斥/防重/资金扣减读 22（分布式锁方案、四套可抄代码、失效兜底、锁+幂等叠加）
23. 做缓存加速/防穿透击穿雪崩读 23（缓存技术栈、三大问题代码级方案、一致性三套实现、AI 语义缓存）
24. 做跨库/跨服务一致性读 24（分布式事务：五类方案对比、Seata/RocketMQ/本地消息表/Temporal 骨架、选型决策树、AI 长任务落点）
25. 做流量保护/防打垮读 25（分布式限流：三种算法、Redis Lua 四套可抄代码、四种接法、限流·熔断·降级一体、LLM 限流）
26. 看分布式/微服务全局读 26（母题：分布式六问题、CAP/BASE/共识、微服务九特征与八大挑战、六层技术栈全景、演进路径）
27. 需要一张表速查时读 27（六问题一张表 + 三大共同原则 + AI/Agent 对照，21-26 的总纲索引页）
28. 补分布式剩余子主题读 28-31（ID 生成 28 / 任务调度 29 / 链路追踪可观测 30 / 配置中心 31）
29. 单表破千万、单库扛不住时读 32（分库分表：分片键、四块硬骨头、迁移、选型、自检）
30. 数据量大到单机存不下时读 33（分布式存储：块/文件/对象三流派、一致性、副本vs纠删码、Ceph/MinIO/HDFS/S3 选型决策树）
31. 具体用 FastDFS 或想搞清它为什么被 MinIO 取代时读 34（三大角色、file_id 索引、现状与选型）
32. 做认证授权/加密/防漏洞/审计时读 35（安全六件事、OAuth2·JWT·RBAC·ABAC、OWASP Top10、Spring Security、AI/Agent 安全）
33. 编排长流程/跨服务业务/AI Agent 时读 36（分布式工作流：四能力、Temporal/Flowable/Camunda/Airflow/LangGraph 选型、幂等头号陷阱）
34. 深入 Temporal/Airflow 时读 37（两大代码编排派对比、事件溯源、持久化执行、确定性约束、Java SDK）
35. 流量扛不住/要扛洪峰时读 38（高并发与负载均衡：四层分流、六大算法、一致性Hash、三板斧、无状态化）
36. 要上 Linux 服务器/容器/国产化时读 39（发行版清单与重点版本：Ubuntu/Rocky/Alpine/openEuler、内核 LTS）
37. 装好服务器要初始化/加固/部署 Java 时读 40（SSH加固、防火墙、systemd、Ubuntu vs Alpine 部署差异、自检清单）
38. 写接口防重复扣款/防刷薅羊毛时读 41（幂等五方案、MQ消费幂等、防刷分层防线、幂等键）
39. 敏感数据要隐藏/加密/防泄露时读 42（数据脱敏：全链路、静态vs动态、日志/接口/存储/AI 各层脱敏）
40. 要做 AIGC 应用/了解生成式 AI 全景时读 43（四层技术栈、文图视频音频3D 各模态、RAG/Agent、Java 落点）
41. 要聚焦「该押什么、按什么顺序学 LLM 应用」时读 44（模型接入→RAG+Eval→生产治理→按需Agent，推荐栈）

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

## 配套代码

- `E:\aitools\mycodes\agents\agent.py`：Agent **v2** —— 真实模型 + 结构化输出 + 每步日志 + 超时重试 + eval 断言
  - 离线 `--demo` 模式可直接跑通；`--eval` 跑离线断言集（当前 5/5 通过）
  - `task_worker.py`：多 worker 抢任务示例（SQLite 状态机 CAS + 心跳续约 + 幂等结果写入 + 失联回收）
- 运行方式见 02 号笔记；v2 对应 07 号路线图「阶段一 · W1–2」交付物
