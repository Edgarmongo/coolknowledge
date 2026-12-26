# 16 · Python ↔ Java（Spring）AI 技术栈对照表

> 汇总自 [14-python-ai-stack.md](../ai-engineering/14-python-ai-stack.md) 与 [15-spring-ecosystem-stack.md](15-spring-ecosystem-stack.md)。
>
> **一句话用法**：不要按「功能名字」对照（很多名字不一样），要按「**角色**」对照——这个环节在 Python 栈里谁负责、在 Java/Spring 栈里谁负责、成熟度差在哪、跨语言接缝放在哪。
>
> 再补一句结论：**Python 负责「发明与运行 AI 能力」，Java/Spring 负责「把 AI 能力接进有事务、权限、审计、批处理的业务系统」**；两者不是互相重写，而是通过 OpenAI 兼容 API / MCP / gRPC / HTTP 接力。

---

## 1. 工程底座

| 能力域 | Python 侧 | Java / Spring 侧 | 差异与备注 |
|---|---|---|---|
| 运行时 | CPython 3.12+ | JVM 21 LTS（Boot 4 基线 Java 17+） | Python 迭代快；JVM 长稳、线程与内存模型成熟 |
| 项目与依赖 | **uv** + `pyproject.toml` + `uv.lock` | Maven / Gradle + BOM（`spring-boot-dependencies`） | uv ≈ Maven 的「解析+锁+环境」三合一；Spring 用 BOM 管版本对齐 |
| 打包产物 | wheel；服务用镜像 | 可执行 jar；镜像；**GraalVM native-image** | Java 侧「打包成单个可运行物」更成熟 |
| 测试框架 | pytest、pytest-mock、pytest-asyncio | JUnit 5、Mockito、AssertJ；`@SpringBootTest` 切片测试 | 角色一致；Spring 多了「容器级切片测试」 |
| 集成测试依赖 | Testcontainers（Python 版） | **Testcontainers**（Spring Boot 原生集成 `@ServiceConnection`） | Java 侧集成更深 |
| 静态检查与格式 | ruff + pyright / mypy | Spotless + Checkstyle / Error Prone | Python 靠类型注解补动态类型；Java 编译期即校验 |
| 数据模型与校验 | **Pydantic v2**（`BaseModel`） | Jakarta Bean Validation（`@Valid`）+ record / DTO | 两边都是「边界校验」；Pydantic 同时充当 schema 生成器 |
| 配置管理 | pydantic-settings / 环境变量 | `application.yml` + `@ConfigurationProperties` + profile；Spring Cloud Config、K8s ConfigMap | Spring 的配置体系更成体系，也更容易过度设计 |
| 模板与脚手架 | `uv init`、Copier | start.spring.io、Maven Archetype | 等价 |
| 任务与 CLI | Typer / Click | **Spring Shell**、picocli | 内部工具两边都够用 |

---

## 2. Web 与业务集成

| 能力域 | Python 侧 | Java / Spring 侧 | 差异与备注 |
|---|---|---|---|
| Web 框架 | **FastAPI + Uvicorn**（或 Flask / Django） | **Spring MVC**（或 WebFlux） | 小服务 Python 启动快；大系统 Java 治理强 |
| 并发模型 | asyncio（`async/await`） | 线程池 / `CompletableFuture` / Reactor（WebFlux）/ **Java 21 虚拟线程** | Python 的 asyncio 是单线程事件循环；Java 三种模型并存 |
| 服务间 HTTP 客户端 | **httpx**（异步）/ requests | **RestClient**（同步，Spring 6.1+）、**WebClient**（响应式）、OpenFeign | RestClient 已取代 RestTemplate |
| 超时 / 重试 / 熔断 | httpx timeout + **tenacity** | Resilience4j（+ Spring Cloud CircuitBreaker）、Spring Retry | 两边都别忘「重试预算 + 幂等」（见 08、12 号笔记） |
| 网关 / BFF | LiteLLM Proxy（模型网关）；FastAPI 前置 Nginx | **Spring Cloud Gateway**；模型网关同样用 LiteLLM Proxy | 混合架构里模型网关通常独立成一跳，与语言无关 |
| 认证鉴权 | FastAPI Depends + Authlib / PyJWT | **Spring Security 7**：SecurityFilterChain、OAuth2 Resource Server、OIDC、方法级 `@PreAuthorize` | Spring Security 是企业级强项，Python 侧更偏轻 |
| 会话（用户登录态） | Starlette Session / Redis | **Spring Session**（Redis/JDBC） | 角色一致 |
| API 文档 | FastAPI 自动 OpenAPI | springdoc-openapi + **Spring REST Docs** | FastAPI 省事；REST Docs 保证文档与响应真实一致 |
| 消息与事件 | Kafka Python client、Celery（任务队列） | **Spring Kafka**、Spring AMQP、**Spring Cloud Stream** | Spring 的声明式监听与事务绑定更成熟 |
| 批处理 | pandas 脚本、Ray Data、Airflow/Dagster | **Spring Batch** + 调度器（K8s CronJob 等） | 海量离线 Java 强项 |
| 缓存 | redis-py / functools.cache | Spring Cache `@Cacheable` + Spring Data Redis | 等价 |
| 持久化访问 | SQLAlchemy / Django ORM | Spring Data JPA / JDBC / MyBatis | 见 09 号数据库清单 |

---

## 3. AI / Agent 专属（重点）

| 能力域 | Python 侧 | Java / Spring 侧（Spring AI 2.x 为主） | 差异与备注 |
|---|---|---|---|
| 模型调用客户端 | OpenAI / Anthropic / Google SDK | **Spring AI `ChatClient`**（同步/流式）；必要时官方 SDK 或 OpenAI 兼容 HTTP | ChatClient ≈ RestClient 的 AI 版；**多厂商可移植**是 Spring AI 的核心卖 growth 点 |
| 统一模型网关 | LiteLLM（库或 Proxy） | LiteLLM Proxy（HTTP，与语言无关）；Spring AI 自身抽象多 provider | 生产建议用一跳网关统一 key、限流、记账、fallback |
| 结构化输出 | Pydantic model + `response_format` / instructor / outlines | **Spring AI Structured Outputs**（映射为 POJO） | 对应关系 1:1；Java 侧还能叠 Bean Validation |
| 多模态 | 直接传 image/audio 到 SDK | Spring AI Multimodality | 等价 |
| 工具调用 | 函数 + JSON Schema；MCP SDK / FastMCP | **Spring AI Tool Calling**（`@Tool` / `@Bean`）+ **Tool Search**（大工具集） | 工具描述仍是「写给新同事的说明」（见 02 号笔记） |
| 写操作人审闸门 | LangGraph `interrupt` 或自写确认流程 | **Spring AI Tool Call Confirmation**（内建）+ 业务审批表/状态机 | Java 侧这块是现成能力，正好对上 08 号笔记 |
| 对话记忆 / 会话 | LangGraph checkpointer（SQLite/PG）、mem0 等 | **Spring AI Session API**（追加事件日志、按轮压缩、回忆、JDBC 存储；取代已弃用 Chat Memory） | 不要再用老 Chat Memory 教程 |
| Agent 编排 | LangGraph、Pydantic AI、LlamaIndex、DSPy、OpenAI Agents SDK、CrewAI | **Spring AI Advisors + Agent workflow patterns + ChatClient 工具循环**；复杂编排补 Spring 状态机 / Temporal Java SDK / Camunda；另一条路线是 **LangChain4j** | Python 的创新迭代更快；Java 胜在可运维、能嵌进现有系统。**一个系统只选一条主线**，别同时 LangGraph+LangChain4j+Spring AI 三套并存 |
| 编排中间件（Advisor/拦截器） | LangChain 回调、LangGraph 节点前后钩子 | **Spring AI Advisors API**（等价 Filter/Interceptor 链） | 护栏、RAG 注入、记忆、日志都挂这里 |
| 长流程持久化 | Temporal Python SDK、Prefect、Dagster | **Temporal Java SDK**、Camunda、Spring Batch | Agent 跨小时/跨天任务要持久化状态机 |
| MCP 协议 | 官方 MCP Python SDK、FastMCP | **Spring AI MCP Boot Starters + MCP Java 注解**（client/server 皆可，含新旧两代协议）；官方 MCP Java SDK | 这是跨语言互操作的**首选接缝**：Python 写 MCP server，Java 消费；反之亦然 |
| RAG 文档解析 | **Docling**、Unstructured、PyMuPDF、marker | Apache Tika / PDFBox，或直接调 **Docling 的 HTTP 服务（docling-serve）/ Unstructured API** | 复杂版式解析仍以 Python 侧为强；Java 侧多数调服务 |
| 切分与 ETL | LangChain/LlamaIndex splitter、自写 | **Spring AI ETL Pipeline**（Reader → Transformer/Splitter → VectorStore） | 语义相同；先调结构切分，别盲目定长 |
| Embedding | sentence-transformers、**TEI**（服务）、BGE / FlagEmbedding | Spring AI `EmbeddingModel`（接 OpenAI 兼容端点，如 TEI 或云 API） | 本地跑 embedding 几乎都在 Python/C++；Java 侧调服务 |
| Rerank | bge-reranker、cross-encoder、Cohere Rerank | Spring AI 调同款 HTTP 服务（或自建重排服务） | 同样「重活在 Python，调用在 Java」 |
| 向量存储 | FAISS、pgvector、Chroma、Milvus、Qdrant、LanceDB | **Spring AI VectorStore 统一抽象**：PGVector、Redis、Elasticsearch、Milvus、Chroma、Qdrant、Neo4j、MongoDB Atlas、Typesense、Weaviate 等 | Java 侧抽象真能换库；见 09 号笔记「先 pgvector 后专用库」 |
| RAG 评估 | **RAGAS**、DeepEval、TruLens | Spring AI 2.1 提供官方评测工具（较新、较薄）；**RAGAS / DeepEval 仍走 Python**（独立 eval 服务或 CI 步骤） | 评估天然适合 Python 侧；Java 业务侧用 JUnit 断言兜底 |
| 通用模型评测 | lm-evaluation-harness、Inspect AI、promptfoo | 无对等主流库；**调 Python 评测服务** | 推理/基准评测几乎全是 Python |
| 可观测 / 追踪 | Langfuse、LangSmith、Phoenix、Opik、OpenTelemetry | **Micrometer + Spring AI Observability**（Micrometer 观测 AI 操作）+ Micrometer Tracing / OTel；日志可经 OTel 送 Langfuse | 两边统一到 **OpenTelemetry** 最省事 |
| 护栏 / PII / 内容安全 | NeMo Guardrails、Guardrails AI、Presidio、LLM Guard | Spring AI **Advisors 自写护栏** + Tool Call Confirmation + Spring Security；或调护栏服务 | 护栏通常做成模型网关的一层，与业务语言解耦 |
| 微调 / 后训练 | PEFT、TRL、Unsloth、Axolotl、LLaMA-Factory、verl | **不在 Java 侧**：Java 只负责「触发微调作业、拿模型版本、切流量」 | 训练算法/显存优化仍 Python 独占 |
| 推理引擎 | vLLM、SGLang、TGI、TensorRT-LLM、LMDeploy、Ollama、llama.cpp | **不实现引擎**，用 Spring AI 调 OpenAI 兼容接口（vLLM/SGLang/TGI 都提供） | 两种语言共享同一个模型端点 |
| 本地开发模型 | Ollama、llama.cpp | Spring AI Ollama 模块调用 | 等价 |
| 模型服务编排 | Ray Serve、Triton、BentoML | KServe、KubeRay、GPU Operator、Triton on K8s | 部署层看 11 号笔记 |
| 向量/业务数据库迁移 | Alembic、Django migrations | Flyway / Liquibase | 角色一致 |

---

## 4. 把「接缝」画清楚：一张接力关系

```
┌────────────── Python 侧（产出/实验） ──────────────┐      ┌───────── Java/Spring 侧（业务入口/治理） ─────────┐
│ 数据清洗 · 训练/微调（PyTorch/TRL）                 │      │ Spring Boot：订单/账务/工单/风控/审批          │
│ 推理引擎（vLLM/SGLang）→ OpenAI 兼容 API            │◄────►│ Spring MVC + Security + Spring Data + Batch     │
│ Embedding/Reranker 服务（TEI 等）                   │      │ Spring AI ChatClient/Advisors/Tool Calling      │
│ 评测（lm-eval/RAGAS/DeepEval）                      │      │ Spring AI Session + MCP + VectorStore            │
│ MCP Server（FastMCP）                               │◄────►│ Micrometer 观测 + Tool Confirmation 人审闸门    │
└─────────────────────────────────────────────────────┘      └──────────────────────────────────────────────────┘
          接缝：OpenAI 兼容 HTTP · MCP · gRPC(REST) · OTel · LiteLLM Proxy（统一入口）
```

接缝选型原则：
1. **模型调用统一走 OpenAI 兼容端点**（vLLM/SGLang/TGI 或 LiteLLM Proxy），两边 SDK 都只认 `base_url`，换模型不改业务。
2. **工具互通走 MCP**；同语言内部直接调用就行，不必强行 MCP 化。
3. **观测统一走 OpenTelemetry**（traceId 贯穿网关 → 模型 → 工具 → 数据库）。
4. **评估放 Python，业务断言放 Java**：不要为了「统一语言」把 eval 硬写成 Java 单元测试，也不要只在 Python 侧评测而业务侧毫无校验。

---

## 5. 关键判断：各自不可替代的地方

| 结论 | 理由 |
|---|---|
| **训练、微调、推理引擎内核、评测基准「不可被 Java 替代」** | 新架构/新量化/新 RL 算法第一份实现只会有 Python；Java 侧通常要等 1–2 个版本或直接调服务 |
| **企业业务系统的事务、权限、审批、批处理、消息治理「短期不会被 Python 取代」** | Spring 的事务传播、Security、Batch、Spring Kafka 的成熟度与人才存量仍在 |
| **Agent 应用层两边都能做，但路线不同** | Python：LangGraph/DSPy 等创新前置，适合从零做 Agent 产品；Java：Spring AI 直接嵌进已有业务系统，企业买单更容易 |
| **不要二选一做重写** | 双栈接力是 2026 年最稳形态（这也是 07 号笔记的结论） |

### 常见误解

1. **「Spring AI 只是把 LangChain 翻译成 Java」**——它的差异化在可移植抽象（换模型/换向量库）、企业级可观测、以及 **Tool Call Confirmation** 这类治理型内建能力。
2. **「Java 做不了 RAG」**——Spring AI 的 ETL Pipeline + VectorStore + RAG Advisor 已覆盖主流流程；真正短板只在「最新解析模型/评估库」的先发速度。
3. **「两边各写一套 prompt 资产」**——prompt 版本应集中管理（文件或 prompt 管理平台），两边都只做参数注入；否则 A/B 结论无法复用。
4. **「Python 也能做业务后端，所以全用 Python」**——小规模可行；涉及事务一致性、复杂权限、遗留系统集成，Java 成本更低。
5. **「把模型 key 散落在两个服务的配置里」**——全部走 LiteLLM Proxy 或模型网关，key 只存一处。

---

## 6. 两套最小落地组合

| | 纯 Python 团队 | Java / Spring 团队 |
|---|---|---|
| 入口 | FastAPI + Uvicorn | Spring Boot 4 + Spring MVC |
| 模型 | OpenAI SDK（`base_url` 指向 vLLM/LiteLLM） | Spring AI `ChatClient`（同一端点） |
| 编排 | LangGraph（或 Pydantic AI） | Spring AI Advisors + Tool Calling + Session；复杂流程接 Temporal |
| 工具 | FastMCP | Spring AI MCP（`@Tool` + Tool Call Confirmation） |
| 检索 | sentence-transformers + pgvector + RAGAS | Spring AI VectorStore(PGVector) + ETL；RAGAS 作为独立 eval 服务 |
| 观测 | Langfuse / OTel | Micrometer + Actuator + OTel（可上报 Langfuse） |
| 评测 | DeepEval / RAGAS / lm-eval-harness | JUnit 断言 + 调 Python eval 服务 |
| 部署 | 容器 + K8s（Ray Serve 可选） | Jib/Buildpacks + K8s（KServe 跑模型） |

---

## 7. 按你的路线怎么用这张表

- 你是 **6 年 Java 工程师**：主战场选 **Java/Spring 侧的上层（业务系统内嵌 AI）**，这是你现有筹码最多、企业最愿意付费的位置；Python 学到「能读、能改、能调服务」即可（对应 07 号笔记的五项能力）。
- **本周就能做的对照练习**（1–2 天）：用 Spring AI 2.x 写一个 `ChatClient` 调本地 vLLM（OpenAI 兼容）；再用 Python `openai` SDK 调同一个端点，对比：
  1. 同一 prompt 的 TTFT 与 token 统计；
  2. 两边各自的结构化输出报错方式；
  3. 把工具抄到两边，各自实现一次工具调用，比较 Spring AI 的 `@Tool` 与 Python 函数 schema；
  4. 把 trace 都送到同一个 Langfuse，看两边 span 是否可对齐。
- 做完这一圈，你对「跨语言 AI 系统」的理解会比读十篇文章扎实。

---

## 8. 自检问题

1. `ChatClient` 与 Python `OpenAI SDK` 的抽象差异在哪？什么时候该绕过 Spring AI 的抽象直接发 HTTP？
2. 为什么说「评估放 Python，断言放 Java」？两边的职责怎么切？
3. 模型网关（LiteLLM Proxy）横在中间解决了哪四个问题？（key 管理、计费、限流/fallback、多语言统一）
4. Python 负责 embedding/rerank 服务时，Java 侧如何做超时、批量与失败降级？
5. 如果业务要求「模型只能看到当前租户的数据」，这层隔离该放在 Spring Security、Spring AI VectorStore 过滤、还是网关？三者各防什么？
6. 什么情况下用 MCP 跨语言互通，什么情况下直接 HTTP/gRPC 更简单？
7. 同一个模型端点，Python 与 Java 的 OTel trace 如何串成一条链路？

## 相关笔记

- [14-python-ai-stack.md](../ai-engineering/14-python-ai-stack.md)：Python AI 七层栈
- [15-spring-ecosystem-stack.md](15-spring-ecosystem-stack.md)：Spring 生态与版本坐标
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：转型路线与 12 周计划
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：生产级代码闸门
- [12-network-research-map.md](../network/12-network-research-map.md)：超时、重试、gRPC
