# 《1-IO精讲》课程内容分析

> 分析对象：夸克网盘分享「1-IO精讲」（https://pan.quark.cn/s/56efe19e389f，提取码 g9Xh）
> 分析时间：2026-12-21
> 方法：通过分享 API 取全量目录元数据（68 个视频、每集时长/大小），并抽取 5 个视频的前 2 分钟预览画面核对教学形态；**未逐集看完全片**，分章要点为「标题 + 抽帧证据 + 机制推断」，已分别标注。

---

## 0. 一句话结论

一套 **2019–2021 年前后录制的 Java IO / Netty 体系课**（马士兵教育，代码包名 `com.tjmashibing.system.io`，依赖 `netty-all 4.1.49.Final`）：从 Linux 内核文件系统讲起，一路到 NIO / epoll、手写 Reactor、手写 Netty 模型、手写 RPC 框架与 HTTP 服务器。

**主线清晰、机制挖得深**，是少见的「把 Java IO API 追到内核、再自己造一遍轮子」的课；**短板是长（28.4 小时）、课堂实录节奏、技术栈停在 JDK 8 / Netty 4.1.49**，缺 2022 年后的 io_uring、虚拟线程（Loom）、HTTP/2-3、QUIC、gRPC。

---

## 1. 基本信息（已核对）

| 项 | 内容 |
|---|---|
| 分享标题 | 1-IO精讲 |
| 资源规模 | **13 章、68 个正片 MP4、28.4 小时、6.46 GB** |
| 单集长度 | 平均 25.1 分钟；最短 3.5 分钟，最长 62.5 分钟（Ch2「2-磁盘IO」） |
| 视频规格 | 1440×780 / 24:13，H.264 + AAC（预览流） |
| 杂质文件 | 另有 68 个 `._*.mp4`（各 4 KB）＝ macOS AppleDouble 元数据，**不是视频，下载时忽略** |
| 文件命名 | 全部带「【更多资源微信x923713】」转卖水印 |
| 来源证据 | ① IDEA 项目名 `bimashibing-sysio`，包 `com.tjmashibing.system.io`；② Ch8 的 `pom.xml` 显示 `netty-all 4.1.49.Final`（2021-06 发布）→ 录制于 2021 年或稍后；③ 全片为课堂实时录屏 |

> 版权提示：这是第三方转存/引流版本，非官方渠道。作为个人学习参考可以，长期使用建议走官方正版（含课件、答疑、更新）。

---

## 2. 结构总览：四段递进

| 阶段 | 章节 | 集数 | 时长 | 占比 | 主题 |
|---|---|---|---|---|---|
| 一、内核与文件 IO | Ch1–Ch2 | 9 | 4.9 h | 17.4% | OS 宏观、VFS、fd、IO 重定向、socket pipeline、PageCache、mmap、磁盘 IO |
| 二、网络与多路复用 | Ch3–Ch6 | 27 | 8.9 h | 31.5% | TCP/IP 与参数、C10K、NIO、select/poll/epoll、Java Selector 源码、手写多路复用器 |
| 三、Netty 与手写 RPC | Ch7–Ch12 | 27 | 12.5 h | 44.2% | 手写迷你 Reactor/Netty 模型、ByteBuf/Channel、自定义协议、编解码与粘包、RPC 全流程与分层 |
| 四、手写 HTTP | Ch13 | 5 | 2.0 h | 7.2% | 自定义 HTTP 协议解析、Netty 实现 HTTP server 与客户端 |

**课程设计逻辑（推断，和目录完全吻合）**：自顶向下再自底向上——

1. 先让你理解「一次 `write()` 到底写到哪」：进程 → fd → VFS → PageCache → 磁盘；socket 也不过是一个 fd + 内核缓冲区；
2. 再看「一万个连接为何撑不住」：BIO 一线程一连接 → C10K → 多路复用 → epoll；
3. 然后把 epoll 原理亲手包成 Java 版 Reactor → 再照 Netty 的设计手写迷你 Netty；
4. 最后在迷你 Netty 上逐层搭 RPC（协议、序列化、连接池、requestId）和 HTTP server。

每一段都是下一段的「为什么」，这是这套课比「Netty 入门实战」值钱的地方。

---

## 3. 分章地图与推荐程度

| 章 | 集数 / 时长 | 主要内容 | 推荐 | 备注 |
|---|---|---|---|---|
| 1-虚拟文件系统，文件描述符，IO重定向 | 6 / 153 min | 操作系统宏观、VFS、fd 与 nodeid、脏读、socket pipeline、Linux 基本使用、PageCache | ★★★★☆ | 建立「文件/网络统一为 fd」的直觉 |
| 2-内核中 PageCache、mmap、Java 文件 IO、NIO、内存缓冲区 | 3 / 143 min | 内核 PageCache、磁盘 IO、总结 | ★★★★ | 单集最长（52 + 62 min），信息密度高需分段 |
| 3-Socket 编程 BIO 及 TCP 参数 | 4 / 128 min | TCP/IP、tcp 内核数据遗失、tcpip 参数、网络 IO 变化模型 | ★★★★★ | 课程「恍然大悟」点之一，参数与排查强相关 |
| 4-C10K 问题及 NIO 精讲和 IO 模型性能压测 | 7 / 122 min | C10K、拓扑结构、Linux 速度慢的原因、答疑、连接数超时 102184、github 移库 | ★★★★ | 答疑/移库可跳；排障案例值得看 |
| 5-多路复用器及 Epoll 精讲 | 8 / 152 min | 多路复用器引入、同步/异步/阻塞/非阻塞、中断处理、epoll、epoll vs select/poll、Java 底层 Selector | ★★★★★ | **全课核心**，必须精看 |
| 6-Java API 实战多路复用器开发 | 8 / 134 min | 回顾、三次握手四次分手、poll 演示、epoll 演示、懒加载、写事件、模型、答疑 | ★★★★★ | 手写 epoll 版服务端，动手价值最高 |
| 7-全手写急速理解 Netty 模型及 IO 模型应用实战 | 6 / 124 min | SelectorThread IO 架构、MainThread 步骤、创建 IOThread 组队列、混杂模式、全局模型、答疑 | ★★★★ | 从 0 写迷你 Reactor，承接 Netty |
| 8-Netty 之 IO 模型开发本质手写推导篇 | 4 / 130 min | ByteBuf、NIO 客户端、NIO 服务端、Channel 详解 | ★★★★ | Netty 核心抽象；也是唯一用 Netty 库的一章 |
| 9-全手写基于 Netty 的 RPC 框架：自定义协议、连接池 | 3 / 118 min | RPC 通信 demo、客户端响应、响应处理器 | ★★★★ | 教学用协议，离 gRPC 还有距离 |
| 10-全手写 RPC：协议编解码、粘包拆包与内核关系 | 4 / 123 min | 上节回顾、解码 decode、NioEventGroup、Netty 演示 | ★★★★ | requestId、帧解码，MCP/gRPC 同理 |
| 11-全手写 RPC：provider 端 dispatcher 与调用全流程 | 4 / 120 min | RPC 过程回顾、Netty 线程介绍、答疑 eventLoop、IO 密集型和内核 | ★★★★☆ | 「IO 密集型 + 内核」一集把线程模型串起来 |
| 12-全手写 RPC：框架分层、传输本质、有/无状态 RPC | 6 / 136 min | 概念、RPC 封装过程、过程梳理、并发量能到多大、RPC 流层分析、课后答疑 | ★★★★ | 讲「并发上限与流式分层」，离 Agent 工具调用很近 |
| 13-自定义 HTTP 协议解析和 HTTP server 实现 | 5 / 123 min | 课前概述、服务端接收返回、Netty 建连、Netty 客户端、课堂小结 | ★★★ | 与 LLM 的 SSE/OpenAI 兼容接口最相关 |

---

## 4. 知识链（把目录翻译成可复习的要点）

### 4.1 文件 IO（Ch1–Ch2）
- **fd 是进程打开文件的编号**，`struct file` + dentry/inode + `file_operations`；一切皆文件 → socket 也是 fd，所以 `read/write` 对文件与网络统一。
- **IO 重定向**只改进程 fd 表里的指向（`dup2`），不复制数据。
- **PageCache**：`write()` 默认先写内核页缓存就返回 → **返回成功 ≠ 落盘**；脏页由内核线程回写，断电会丢；`fsync`/`O_DIRECT`/`mmap` 的区别在这里。
- **mmap**：把文件页映射进进程地址空间，读写走缺页异常，少了用户态/内核态一次拷贝；代价是缺页、脏页回写与 SIGBUS。
- 抽帧所见：白板批注「C10K：每循环一次 O(n) 复杂度 recv，很多调用无意义，无效的 read 别调起」；`SocketIOProperties` 里列了 `SO_RCVBUF/SO_TIMEOUT/BACK_LOG/CLI_*` 等参数。

### 4.2 网络 IO 与多路复用（Ch3–Ch6）
- **发送/接收都是拷贝**：用户缓冲 → 内核 socket 发送队列 → 网卡；接收方向反之；内核队列满时 `write` 阻塞或短写，读空时 `read` 返回 0（对端关闭）。
- **TCP 参数**：`backlog`（半连接/全连接队列）、`SO_RCVBUF/SNDBUF`、`TCP_NODELAY`、`SO_KEEPALIVE`、`SO_REUSEADDR`、`TIME_WAIT`；「连接数超时 102184」这类故障就是队列/参数/上限问题。
- **BIO 的崩溃点**：一连接一线程，线程栈 + 上下文切换 + 大部分线程在阻塞等待 → C10K 时内存和调度先崩，不是 CPU 先崩。
- **select → poll → epoll**：
  - select：fd 集合每次用户态/内核态来回拷 + O(n) 扫描 + FD_SETSIZE 上限；
  - poll：去掉上限，仍 O(n) 全量扫描；
  - epoll：`epoll_create` + `epoll_ctl`（红黑树注册回调）+ `epoll_wait`（就绪链表）；**只返回就绪的 fd**，O(就绪数)；要分清 **LT/ET** 与「读/写事件何时注册」。
- **两轴四象限**：同步/异步（结果谁准备） × 阻塞/非阻塞（调用是否等）；**`selector.select()` 是阻塞的，多路复用本质仍偏同步**，不要望文生义。
- 手写 Java 版 epoll 服务端（Ch6）：`Selector` + `SocketChannel` + `ByteBuffer`，处理**半包、粘包、写事件（OP_WRITE）**、空轮询与「懒加载」。

### 4.3 Netty 与 RPC（Ch7–Ch12）
- **Reactor 演进**：单 Reactor 单线程 → 单 Reactor 多线程 → 主从 Reactor；Netty 的 `EventLoopGroup`（boss/worker）+ 每 Channel 绑定一个 EventLoop 就是主从模型。
- **自写迷你 Netty（Ch7）**：`SelectorThread` 负责 `select`，`MainThread` 负责注册，`IOThread` 队列解耦，取任务队列做「混杂模式」——手工复刻 Netty 的 EventLoop + task queue。
- **Netty 核心（Ch8）**：`ByteBuf`（读写指针、池化、堆内/堆外、引用计数）、`Channel`、`ChannelPipeline`（责任链）、`EventLoop`。
- **RPC（Ch9–Ch12）**：自定义协议头（magic / version / flag / 序列化类型 / requestId / body 长度）→ 编解码器 → 粘包拆包 → 动态代理发起调用 → provider `Dispatcher` 分发 → `ResponseMappingCallback` 用 **requestId 关联**响应 → 连接池 / 超时重连。抽帧看到项目结构：`protocol(MyContent/MyHeader)`、`transport(ClientFactory/ClientPool/ClientResponses/ServerDecode/ServerRequestHandler/Dispatcher/ResponseMappingCallback)`、`service(Car/Fly)`、`util(Packmsg/SerDerUtil)`。
- Ch12 讨论「并发量可达到多大」「RPC 流层分析」「有状态 vs 无状态 RPC」：同步/异步、连接复用、背压与超时传递——这一节对今天做 AI 工具调用/流式响应仍直接适用。

### 4.4 手写 HTTP（Ch13）
- HTTP 是文本协议：请求行/头/空行/体；`Content-Length` 或 `chunked` 决定边界；
- 在 Netty 上自己解析、路由、返回，本质就是「字节流解码 → 业务处理 → 编码」；放回 AI 场景，就是 **SSE/流式 API** 的底层：HTTP chunked + 长连接 + 背压。

---

## 5. 教学形态（抽帧所见）

- **白板 + 手绘图**：ProcessOn 类工具画结构图，红色大字批注（如 C10K 那页、同步/异步四象限页），先讲「为什么」再进代码。
- **IDEA 现场改代码**：从 `SocketIOProperties` 的 socket 参数，到 NIO 客户端/服务端、ByteBuf/Channel；代码即演示，不是念 PPT。
- **Linux 命令与故障场景**：「Linux 速度慢的原因」「连接数超时 102184 的原因」属于「现象 → 内核机制 → 参数」的排查式教学。
- **课堂实录**：有答疑、上节回顾、github 移库等低信息密度片段；平均 25 分钟/集，适合倍速和跳看。

---

## 6. 质量评估

### 做得好的
1. **机制链完整**：OS → Java API → 框架源码 → 自己造轮子，四层打通，国内同类课里少见。
2. **讲为什么而不是 API 用法**：fd、PageCache、中断、epoll 回调、TCP 攒批、粘包与内核缓冲区的关系。
3. **手写到底**：迷你 Reactor、RPC、HTTP 都是手写，不靠调包演示。
4. **结合排障与参数调优**：能直接用于线上「连接超时、读不到数据、Linux 慢」类问题。
5. **正好补 Java 开发者的最大断层**：平时写 Spring/MyBatis 很难建立内核直觉，这套课把它接上了。

### 短板与风险
1. **时长久且节奏慢**：28.4 小时里约 4 小时是回顾/答疑/移库/总结（13 集，234 分钟）；无字幕、无官方笔记/作业/章节索引。
2. **技术栈停在 2021**：Netty 4.1.49、JDK 8/11 风格；**未覆盖** JDK 21 虚拟线程（Loom 对「阻塞 IO 重新变便宜」的影响）、io_uring、HTTP/2、HTTP/3/QUIC、gRPC、TLS 握手细节、可观测（metrics/tracing）与标准化压测。
3. **RPC 章节是教学协议**：没有 IDL、服务发现、负载均衡、治理、超时传递、链路追踪、熔断；和 gRPC/Dubbo 生产实践还有距离。
4. **部分结论需复核**：现场板书/口述的「脏读」、PageCache 表述可能与严格术语有出入，配合 10 号 OS 笔记和 `man`/内核文档交叉验证。
5. **来源是第三方转存**：带引流水印、内容与时效无保障；且没有任何字幕/文字资料，检索不方便。

---

## 7. 与你当前路线的关系（6 年 Java → AI 应用/Agent 工程师）

| 课程部分 | 在 2026 的落点 | 价值 |
|---|---|---|
| Ch1–Ch2（fd / PageCache / mmap） | 容器与 JVM 内存、K8s volume、文件解析/向量库落盘、Agent 沙箱 IO | 中：建立「写到哪了」的直觉 |
| Ch3–Ch6（TCP 参数 / C10K / epoll / Java NIO） | LLM 网关与代理、SSE 流式、长连接、超时重试、连接池耗尽、C10K | **最高** |
| Ch7–Ch8（Reactor / Netty / ByteBuf） | Spring WebFlux、gRPC-Java、Lettuce、vLLM/KServe 网关、模型推理服务链路 | **高** |
| Ch9–Ch12（RPC 协议 / requestId / 连接池 / 流层） | MCP、gRPC、Agent 工具调用、超时/幂等/背压 | 中高 |
| Ch13（HTTP 解析） | OpenAI 兼容 API、SSE/chunked 流式解析 | 中 |

**三个最直接的迁移**：
1. **流式响应（SSE）不玄**：HTTP chunked + 长连接 + 背压 + 超时；Ch6「写事件」和 Ch13 是同一回事。
2. **工具调用治理**：RPC 的 requestId、连接池、超时/重连、同步异步 → 就是 Agent 调 MCP/gRPC 工具时的工程细节。
3. **网关与代理**：多路复用 + Reactor 是理解 Jetty/Netty/Undertow、以及 Spring AI 流式链路的底座。

**定位建议**：这门课是「内功选修」，不是「AI 主线必修」。目标是 AI 应用/Agent 工程师，按下面的 80/20 路线投入 12–14 小时即可，不必线性听完 28.4 小时。

---

## 8. 推荐学习路线（80/20）

**总原则**：1.5–2x 倍速；跳过答疑/回顾/移库（约 4 h）；代码**不要跟着敲**，课后自己写；每章产出 1 页笔记 + 1 个可运行实验；遇到结论用 `strace`/`/proc`/`ss` 亲自验证。

| 周 | 看哪些 | 动手实验 | 验收标准 |
|---|---|---|---|
| W1 | Ch1 的 1/2/3/6；Ch2 的 1/2 | `strace -f` 看 `write/open`；`dd` 写文件后看 `/proc/meminfo` 的 `Dirty`；同一文件 `read` vs `mmap` 对比；`lsof` 看 fd | 能说清「`write` 返回成功到数据落盘之间会丢什么」，`fsync` 与 `mmap` 各自代价 |
| W2 | Ch3 的 1/3/4；Ch4 的 1/3/5；Ch5 的 1/2/3/4/6/7 | 写 BIO（每连接一线程）与 NIO/epoll 两个 echo server，用 `wrk`/`ab` 压测，观察线程数、fd 上限、`TIME_WAIT` | 能讲清 C10K 的瓶颈在内存/调度而非 CPU；能讲 select/poll/epoll 复杂度与 LT/ET 差异 |
| W3 | Ch5 的 8；Ch6 的 4/6/7；Ch7 的 1/2/5；Ch8 的 1/4 | 手写迷你 Reactor（`Selector` + 任务队列）；读 Netty `EventLoop`/`ByteBuf` 源码；写一个 Netty echo server 压测 | 能说清主从 Reactor、`Channel` 绑定单 EventLoop 的原因、ByteBuf 读写指针与零拷贝 |
| W4（可选） | Ch9–Ch13 选看 | 写一个最小 RPC（自定义协议 + requestId + 连接池）或 Netty HTTP server；对照 gRPC / Spring AI 的 SSE 实现 | 能画出 RPC 调用时序图，并指出与 gRPC 的差距（IDL、超时传递、流式） |

- **只有 6 小时**：Ch5 的 2/3/6/7 + Ch6 的 4/6/7 + Ch7 的 1/2/5 + Ch8 的 1（直接补 Reactor/epoll 直觉）。
- **只做应用层 Agent**：3 小时就够——Ch5 的 2/3/6 + Ch13 的 2/4，能理解 SSE、长连接、超时。
- **后续补新内容**：JDK 21 虚拟线程与结构化并发、io_uring、HTTP/3/QUIC、gRPC-Java、Netty 4.2、Cilium/eBPF 观测——这些是 2021 年之后才成体系的，课里没有。

---

## 9. 自检题（看完能答上来 = 真的掌握）

1. `write()` 返回成功时数据在哪？什么情况下会丢？`fsync` 做了什么？
2. `mmap` 为什么可能少一次拷贝？缺页、脏页回写、SIGBUS 分别怎么发生？
3. fd 是什么？为什么 socket 也能 `read/write`？IO 重定向改了哪张表？
4. BIO 为什么撑不到 C10K？成本拆成线程栈、上下文切换、调度来说。
5. select / poll / epoll 在「拷贝、扫描、就绪通知」三点上各差在哪？LT 与 ET 分别怎么读写？
6. 同步/异步、阻塞/非阻塞怎么组合？`selector.select()` 是哪种？`epoll_wait` 返回就绪后，读数据是谁在读？
7. Reactor 的单线程、多线程、主从模型分别是谁在 `select`、谁在干业务？Netty 为什么把 Channel 绑到单个 EventLoop？
8. 自定义 RPC 协议里 `requestId` 解决什么问题？粘包拆包在协议层怎么解？连接池如何处理超时、重连与队头阻塞？

---

## 附录：全片单（时长，分钟）

**Ch1 虚拟文件系统，文件描述符，IO重定向（6 集 / 153 min）**
1-操作系统宏观介绍 13.3 ｜ 2-虚拟文件系统 37.1 ｜ 3-文件描述符 nodeid、脏读 13.8 ｜ 4-socket pipeline 40.2 ｜ 5-Linux 的基本使用 20.2 ｜ 6-PageCache 27.9

**Ch2 内核中 PageCache、mmap、Java 文件 IO、NIO、内存缓冲区（3 集 / 143 min）**
1-PageCache kernel 52.2 ｜ 2-磁盘 IO 62.5 ｜ 3-总结 28.3

**Ch3 Socket 编程 BIO 及 TCP 参数（4 集 / 128 min）**
1-TCP/IP 40.9 ｜ 2-tcp 内核数据遗失 16.2 ｜ 3-tcpip 参数 24.3 ｜ 4-网络 IO 变化模型 46.4

**Ch4 C10K 问题及 NIO 精讲和 IO 模型性能压测（7 集 / 122 min）**
1-C10K 23.4 ｜ 2-拓扑结构 8.2 ｜ 3-Linux 速度慢的原因 27.5 ｜ 4-答疑 1 35.7 ｜ 5-连接数超时 102184 的原因 6.7 ｜ 6-答疑 2 9.9 ｜ 7-github 移库 10.7

**Ch5 网络编程之多路复用器及 Epoll 精讲（8 集 / 152 min）**
1-多路复用器的引用 14.8 ｜ 2-同步异步阻塞非阻塞 11.1 ｜ 3-多路复用器 16.1 ｜ 4-中断处理 26.1 ｜ 5-解决问题 11.5 ｜ 6-epoll 15.1 ｜ 7-epoll vs select/poll 11.5 ｜ 8-Java 底层 Selector 45.6

**Ch6 网络编程 Java API 实战多路复用器开发（8 集 / 134 min）**
1-回顾演示 9.2 ｜ 2-三次握手、四次分手 20.0 ｜ 3-poll 演示 12.7 ｜ 4-epoll 演示 10.9 ｜ 5-懒加载 6.0 ｜ 6-写事件 15.1 ｜ 7-模型 42.2 ｜ 8-答疑 17.6

**Ch7 全手写急速理解 Netty 模型及 IO 模型应用实战（6 集 / 124 min）**
1-SelectorThread-IO 基本架构 27.9 ｜ 2-MainThread 整体步骤 5.9 ｜ 3-创建 IOThread 组队列 40.7 ｜ 4-混杂模式 15.7 ｜ 5-全局模型实现 30.2 ｜ 6-回答问题 3.5

**Ch8 Netty 之 IO 模型开发本质手写部分实现推导篇（4 集 / 130 min）**
1-ByteBuf 介绍 22.8 ｜ 2-NIO 客户端 36.2 ｜ 3-NIO 服务端 33.9 ｜ 4-Channel 详解 36.7

**Ch9 全手写基于 Netty 的 RPC 框架：自定义协议，连接池（3 集 / 118 min）**
1-rpc 通信 demo 43.4 ｜ 2-客户端响应 43.6 ｜ 3-响应处理器 31.4

**Ch10 全手写 RPC：协议编解码、粘包拆包与内核关系（4 集 / 123 min）**
1-上节回顾 31.8 ｜ 2-解码 decode 14.7 ｜ 3-NioEventGroup 39.0 ｜ 4-Netty 演示 NioEventGroup 过程 37.3

**Ch11 全手写 RPC：provider 端 dispatcher 与调用全流程（4 集 / 120 min）**
1-rpc 过程回顾 15.9 ｜ 2-Netty 线程介绍 30.3 ｜ 3-课堂答疑 netty eventLoop 25.9 ｜ 4-IO 密集型和内核 48.0

**Ch12 全手写 RPC：框架分层、传输本质、有/无状态 RPC 区别（6 集 / 136 min）**
1-知识点概念讲解 13.5 ｜ 2-rpc 封装过程 49.6 ｜ 3-rpc 过程梳理 23.4 ｜ 4-问题之并发量可达到多大 8.5 ｜ 5-rpc 流层分析 23.5 ｜ 6-课后答疑 17.0

**Ch13 自定义 HTTP 协议解析和 HTTP server 调用实现（5 集 / 123 min）**
1-课前概述 12.2 ｜ 2-服务端完成接收和返回 36.8 ｜ 3-通过 Netty 建立 IO 连接 15.8 ｜ 4-Netty 客户端实现 41.5 ｜ 5-课堂小结 16.7

---

## 相关笔记

- [10-os-research-map.md](../os/10-os-research-map.md)：fd、VFS、PageCache、中断、epoll 的 OS 理论坐标
- [12-network-research-map.md](../network/12-network-research-map.md)：TCP/QUIC、连接与拥塞的更大图景
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：容器里的 fd、namespace、网络栈
- [18-jdk25-container-runtime-baseline.md](../java/18-jdk25-container-runtime-baseline.md)：JVM 内存/线程/DirectByteBuffer 与容器基线
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：把这份内功放进 12 周转型路线
