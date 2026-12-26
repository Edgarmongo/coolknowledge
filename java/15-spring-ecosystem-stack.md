# 15 · Spring 生态重点技术栈

> 来源：spring.io/projects、spring.io/projects/spring-ai、spring.io/projects/spring-cloud（抓取于 2026-12-20）。
>
> 一句话：**Spring 不是一个框架，而是「一个内核 + 一个默认组装 + 一组领域模块」**：
> **Spring Framework（IoC/AOP/TX 内核）→ Spring Boot（约定优于配置、starter 自动组装）→ Spring Data / Security / Cloud / Batch / AI（按领域按需取用）**。它最大的方法论是**可移植抽象**：同一套代码换数据库、换消息中间件、换模型厂商，只换 starter 与配置。

## 0. 先记住当代版本坐标（2026-12 官网显示）

| 项目 | 当前版本 | 一句话 |
|---|---|---|
| Spring Boot | 4.2.1 | 应用入口、starter、自动配置、Actuator |
| Spring Framework | 7.1.1 | 内核：DI、AOP、事务、MVC/WebFlux |
| Spring Data | 2026.1.1 | 数据访问统一抽象（多模块 BOM） |
| Spring Cloud | 2026.0.1 | 分布式系统模式工具箱（BOM + 发布列车） |
| Spring AI | 2.1.1 | AI 工程框架（ChatClient、工具、MCP、RAG） |
| Spring Security | 7.2.1 | 认证、授权、OAuth2、方法级安全 |
| Spring Integration | 7.2.1 | 企业集成模式（EIP）、消息流 |
| Spring Batch | 6.1.1 | 大批量离线处理、事务分片 |
| Spring for Apache Kafka | 4.2.1 | Kafka 抽象 |
| Spring AMQP | 4.2.1 | RabbitMQ / AMQP 抽象 |
| Spring for GraphQL | 2.1.1 | GraphQL 服务端 |
| Spring gRPC | 1.1.2 | gRPC 的 Spring 风格封装 |
| Spring Session | 4.2.0 | 分布式会话（Redis/JDBC） |
| Spring Modulith | 2.2.0 | 模块化单体、模块边界与事件 |
| Spring REST Docs | 4.1.0 | 测试驱动的 REST 文档 |
| Spring HATEOAS | 3.2.0 | 超媒体驱动 REST |
| Spring Shell | 4.0.4 | 命令行应用 |
| Spring LDAP | 4.2.1 | LDAP 访问 |
| Spring Web Services | 5.1.1 | 契约优先 SOAP |
| Spring Web Flow | 4.0.3 | 有状态页面流程 |
| Micrometer / Project Reactor | 页面未列版本 | 观测门面 / 响应式基础 |

**代际提醒**：Boot 4 / Framework 7 / Security 7 是新大版本（Java 17+ 基线、Jakarta EE 11 代际）；Boot 3.5 是 3.x 最后一条线，OSS 支持已在 2026 年中到期，**新项目直接起 4.x**。Spring Cloud 发布列车必须与 Boot 版本匹配（如 2025.1.x ↔ Boot 4.0/4.1，2026.0.x ↔ Boot 4.2）。

---

## 1. 七层地图（对应图，自上而下）

| 层 | 核心项目 | 解决什么 |
|---|---|---|
| 应用入口与 AI | **Spring Boot**、**Spring AI**、Spring Modulith、DevTools | 让应用「一行依赖就起得来」；把模型、工具、RAG、MCP 接进业务 |
| Web 与 API | Spring MVC、Spring WebFlux、GraphQL、gRPC、HATEOAS、Session、REST Docs、Web Services | HTTP 接口的多种风格：同步、异步、GraphQL、RPC、超媒体、文档 |
| 分布式与云 | Spring Cloud（Gateway、Config、OpenFeign、LoadBalancer、CircuitBreaker、Commons、Bus、Stream、Function、Task、Kubernetes、Consul、Netflix、Vault、Zookeeper） | 配置、网关、服务调用、熔断、服务发现、消息总线 |
| 集成与批处理 | Spring Integration、Spring Batch、Spring Kafka、Spring AMQP、Spring Cloud Stream、Spring Shell | 企业集成模式、海量离线、事件流、CLI |
| 数据访问 | Spring Data（JPA、JDBC、R2DBC、Redis、MongoDB、Elasticsearch、Cassandra、Neo4j…）、Spring 声明式事务 | 统一 Repository 抽象，换库少改业务代码 |
| 核心与响应式 | **Spring Framework**（IoC/DI、AOP、TX、SpEL、Validation、测试支持）、Project Reactor | 一切模块的地基 |
| 安全与观测 | **Spring Security**、Micrometer、Actuator、GraalVM Native、REST Docs | 认证授权、指标/追踪、健康检查、原生镜像、接口文档 |

---

## 2. 各层要点

### 2.1 内核：Spring Framework 7
- **IoC / DI**：Bean 容器、`@Bean`/构造器注入、作用域、生命周期；**面向接口编程**是生态能「换实现」的根。
- **AOP**：`@Transactional`、`@Cacheable`、`@Async` 都是 AOP 产物；注意代理自调用失效。
- **抽象**：`JdbcTemplate`、`RestClient`、`WebClient`、`JmsTemplate`——模板方法 + 回调。
- **Web 两套**：Spring MVC（线程池 + Servlet，同步阻塞）与 Spring WebFlux（事件循环 + **Project Reactor**，非阻塞）；**不是「WebFlux 更先进」**，普通 CRUD + Java 21 虚拟线程下 MVC 足够，流式/高并发 IO 密集再 WebFlux。
- **测试**：`@SpringBootTest`、切片测试 `@WebMvcTest`/`@DataJpaTest`、`MockMvc`、`WebTestClient`。

### 2.2 Spring Boot 4
- **Starter**：一组依赖的预设（`spring-boot-starter-web`、`-data-jpa`、`-security`、`-test`、`-actuator`）。
- **自动配置**：类路径有驱动就配好数据源/事务/Jackson，可被 `@Conditional` 体系覆盖。
- **外部化配置**：`application.yml`、profile、`@ConfigurationProperties`（类型安全绑定）、配置优先级。
- **Actuator**：`/actuator/health`、`/metrics`、`/info`、`/loggers`，K8s 探针直接对接（见 11 号笔记）。
- **AOT / GraalVM Native**：启动快、内存低，适合 Serverless 与 CLI；代价是反射与动态特性要配置。
- **DevTools / Initializr**（start.spring.io）：脚手架与热重启。

### 2.3 Web 与 API 层
- **Spring MVC**：`@RestController`、参数校验 `@Valid`、全局 `@RestControllerAdvice`、内容协商、拦截器。
- **Spring WebFlux**：Reactor 的 `Mono`/`Flux`、`WebClient`、SSE/流式；背压机制。
- **Spring for GraphQL 2.x**：`@QueryMapping`、`@SchemaMapping`，起步门槛高于 REST，前端按需取数场景用。
- **Spring gRPC 1.x**：新进入主干项目，把 gRPC 服务/客户端做成 Spring 风格 bean，配 `spring-boot-starter-grpc`（属较新项目，生产采用前看清版本成熟度）。
- **Spring HATEOAS**：REST 响应带链接（`_links`）；对外公开 API 成熟度指标。
- **Spring REST Docs**：用测试断言生成文档片段，保证「文档一定对应真实响应」；与 OpenAPI（springdoc）互补。
- **Spring Session**：把 HTTP Session 存到 Redis/JDBC，支持多实例与无状态部署。
- **Spring Web Services**：SOAP，老系统集成用。
- **Spring Web Flow**：有状态流程（订票、贷款申请），现代项目很少用。

### 2.4 数据访问层
- **Spring Data 是 BOM，不是单个 jar**：`spring-boot-starter-data-jpa`（Hibernate）、`-data-jdbc`、`-data-r2dbc`、`-data-redis`、`-data-mongodb`、`-data-elasticsearch`、`-data-cassandra`、`-data-neo4j`。
- **Repository 抽象**：接口声明方法名就能查（`findByStatusAndCreatedAtAfter`）；`@Query` 写 JPQL/SQL；`Pageable`/`Sort` 分页；`Specification` 动态条件。
- **声明式事务** `@Transactional`：传播行为、隔离级别、回滚规则——**6 年 Java 经验里最值钱的 Spring 知识之一**，AI 生成代码最容易错。
- 实践建议：默认 `spring-boot-starter-data-jpa` + Flyway/Liquibase 管迁移；复杂 SQL 用 JdbcClient / MyBatis；只读分析可走 R2DBC/原生连接；避免在循环里 `LazyInitializationException` 与 N+1（08 号笔记要求的人审重点）。
- **数据库选型**见 09 号笔记：MySQL/PostgreSQL + Redis 覆盖 90% 业务。

### 2.5 集成、批处理、消息
- **Spring Integration**：企业集成模式（EIP）实现：通道、路由、过滤器、聚合、拆分；老牌 ESB 风格集成。
- **Spring Batch 6**：离线大批量：Job/Step 分块、跳过/重试、分片（`@StepScope`），配合调度器（K8s CronJob、Quartz、XXL-Job）。
- **Spring Kafka / Spring AMQP**：`@KafkaListener`/`@RabbitListener`、手动 ack、死信、事务 outbox；Kafka 事务与消费幂等仍是人审重点。
- **Spring Cloud Stream**：用 Binder 把 Kafka/RabbitMQ 抽象掉，换中间件少改代码（可移植抽象的又一次体现）。
- **Spring Shell**：给运维/内部工具做 CLI。

### 2.6 分布式与云：Spring Cloud 2026.0.x
- **核心主项目（官网列出）**：Config（Git 配置中心）、Gateway（**Spring Cloud Gateway** 响应式网关）、Netflix（Eureka 注册中心）、Consul、Zookeeper、Kubernetes（服务发现 + ConfigMap 配置）、OpenFeign（声明式 HTTP 客户端）、Commons（通用抽象）、Circuit Breaker（做熔断抽象，常配 Resilience4j）、Bus（事件总线）、Stream（消息绑定）、Function（函数式无服务器模型）、Task（短任务）、Vault（密钥）、Open Service Broker。
- **社区/厂商项目**：Spring Cloud Alibaba（Nacos、Sentinel、Dubbo、RocketMQ 集成）、Azure、AWS、GCP。
- **2026 年的现实取舍**：
  - 全新项目优先 **K8s 原生**：Service + Gateway API/Ingress（见 11 号笔记）+ Spring Cloud Gateway 做 BFF/聚合层；配置用 ConfigMap/Secret（或 Apollo/Nacos）；服务调用用 **Spring 6 的 `RestClient` / HTTP Interface**（无需 OpenFeign 也能声明式），保留 OpenFeign 作为存量。
  - **Eureka / Ribbon / Hystrix / Zuul 1 不要用于新架构**（组件已停更或迁移）。
  - 账号/权限/密钥：Vault 或云 KMS；配置加密不要硬编码。
  - 服务间超时、重试、熔断（Resilience4j）——与 08 号笔记、12 号网络笔记的「重试雪崩」连起来：**重试必须限预算 + 幂等**。
- **Spring Modulith**：配合「模块化单体优先」策略，校验模块边界、事件驱动、生成文档；小团队比微服务靠谱的默认起点。

### 2.7 AI 层：Spring AI 2.1（当前最值得关注的新增）
官网列出的能力（2026-12 抓取）：
- **ChatClient**：流式风格 API（类似 WebClient/RestClient），同步/流式调用。
- **Advisors API**：把重复的生成式模式（上下文注入、RAG、记忆、护栏）封装为链式 Advisor，等价于「模型调用中间件」。
- **Structured Outputs**：模型输出直接映射为 POJO（类似 Python 的 Pydantic 结构化输出）。
- **Multimodality**：文本+图像/音频同消息。
- **Tool Calling**：模型调用应用侧 `@Bean` 函数；**Tool Search** 处理超大工具集；**Tool Call Confirmation** 支持人在审阅后批准工具调用（天然是 08 号笔记里的「写操作人审闸门」）。
- **Session API**：追加式会话事件日志、按轮压缩、回忆、JDBC 存储——**取代已弃用的 Chat Memory**，是 Spring AI 2 的重构重点。
- **Agent workflow patterns**：官方用 ChatClient + 工具给出常见 agentic 模式示例。
- **模型支持**：Anthropic、OpenAI、Amazon Bedrock、Google、Ollama、Mistral AI、DeepSeek 等；模型类型覆盖 Chat、Embedding、Text-to-Image、Audio Transcription、TTS、Moderation、**Decision**（带概率的 yes/no 选择）。
- **向量库与 RAG**：PGVector、Redis、Elasticsearch、Chroma、Milvus、Neo4j、MongoDB Atlas、Qdrant、Typesense、Weaviate、Oracle、Cassandra、S3 等；ETL 管道做文档摄取；Advisor 形式的内置 RAG 流程与可定制模块化 RAG。
- **MCP**：Boot Starters + MCP Java 注解，既能做 MCP client 消费外部 server，也能把 Spring 服务暴露成 MCP server（含新旧两代协议）。
- **Observability 与评测**：Micrometer 观测 AI 操作；提供评估工具辅助检测幻觉。
- **生态补充**：Spring AI Alibaba（阿里社区，百炼/DashScope 适配，国内落地常用）；LangChain4j 是另一条 Java 路线（更轻，生态另算）。二者不必混用，选一个。

**Java 工程师怎么理解 Spring AI**：
`ChatClient` ≈ `RestClient`；`Advisors` ≈ Filter/Interceptor 链；`Tool Calling` ≈ `@Bean Function` 暴露给模型；`Tool Call Confirmation` ≈ 人审闸门；`Session API` ≈ 有状态的对话日志；`Structured Output` ≈ `@Valid` 自动绑定到 POJO；`MCP` ≈ 跨进程的工具协议。和 14 号笔记里的 Python 栈完全一一对应。

### 2.8 安全与观测
- **Spring Security 7**：过滤器链、`SecurityFilterChain` 配置、方法级 `@PreAuthorize`、OAuth2 Client / Resource Server / Authorization Server、OIDC、SAML、CAS、LDAP、WebAuthn（Passkeys）、ACL、CSRF/CORS、SecurityContext 传播。**网关做认证、服务做鉴权**；服务间 mTLS。
- **Micrometer + Actuator**：`micrometer-registry-prometheus` 暴露指标，`micrometer-tracing` 接 OpenTelemetry/Zipkin；自定义业务指标；日志建议 JSON 结构化输出到 stdout（K8s 友好）。
- **GraalVM Native / Buildpacks**：`spring-boot-maven-plugin` 构建；Boot 4 继续完善 AOT。

---

## 3. 2026 默认推荐组合（给 Java 团队）

| 场景 | 默认栈 | 备选 / 备注 |
|---|---|---|
| 普通业务服务（首选模块化单体） | Boot 4 + Java 21 LTS + Spring MVC + Validation + Spring Data JPA + MySQL/PG + Flyway + Security(Resource Server) + Actuator/Micrometer + Testcontainers | WebFlux 仅用于流式/网关；MyBatis 用于复杂 SQL 团队 |
| 分布式 / 微服务 | Spring Cloud Gateway + OpenFeign/RestClient + Resilience4j CircuitBreaker + Spring Cloud Kubernetes + K8s Service | 不要起 Eureka/Hystrix；小团队先用 Modulith |
| 事件驱动 | Spring Kafka 或 Spring Cloud Stream + 事务 outbox + 消费者幂等 | RabbitMQ 用 Spring AMQP |
| 批处理 | Spring Batch + K8s CronJob/调度器 | 大数据链路外接 Flink/Spark |
| AI / Agent（你当前方向） | **Spring AI 2.x**：ChatClient + Advisors + Tool Calling（写操作开 Tool Call Confirmation）+ MCP + PGVector RAG + Session API + Micrometer/OTel + 官方评测工具 | 模型网关可用 LiteLLM 等；国内接百炼可加 Spring AI Alibaba |
| 内部工具 | Spring Shell | — |
| 启动速度敏感 | GraalVM Native + AOT | 注意反射配置与三方库兼容 |

---

## 4. 重点学习优先级（Java 6 年 → AI 操控者）

**已经熟了但值得回炉加深的**
1. `@Transactional` 传播/回滚/自调用失效、`@Async` 代理——AI 最容易写错的地方。
2. 测试切片（`@WebMvcTest`/`@DataJpaTest`）+ `MockMvc` + Testcontainers——让 AI「先红后绿」的设施。
3. Actuator 健康/指标 + Micrometer 自定义指标——可观测的基准。
4. Security 的 `SecurityFilterChain` 与 OAuth2 Resource Server——别再用 `WebSecurityConfigurerAdapter`。

**新增 / 要花时间的**
1. **Spring AI 2.x**（ChatClient、Advisors、Tool Calling/Confirmation、MCP、Session、PGVector RAG、结构化输出）。
2. **Spring Modulith**：模块边界 + 事件，做可控演进。
3. **Spring Cloud Gateway + Resilience4j**（网关/超时/限流/熔断）。
4. GraalVM Native 基础（了解即可）。
5. Spring gRPC（按需，做服务间高性能 RPC 时）。

**不必花时间的**：Zuul 1 / Ribbon / Hystrix、JSP、XML 配置、Web Flow、自建 Eureka、把 Spring Cloud Alibaba 全量塞进新项目、追每个小版本的 release notes。

---

## 5. 自检问题

1. Spring Boot 的自动配置原理？`@ConditionalOnClass` / `@ConditionalOnMissingBean` 是做什么的？
2. `@Transactional` 什么情况下会失效？自调用、private 方法、非受检异常的默认策略各是什么？
3. Spring MVC 和 WebFlux 的线程模型差异？为什么普通 CRUD 不必上 WebFlux？
4. Spring Data Repository 方法名的查询推导边界是什么？N+1 怎么发现和解决？
5. 为什么 Spring Cloud 2026 的新项目不建议 Eureka/Hystrix/Zuul？
6. Spring AI 的 Advisors 和 Spring MVC 拦截器/过滤器是什么关系？Tool Call Confirmation 对应你生产闸门的哪一步？
7. Spring AI 的 Structured Output 和 Pydantic 结构化输出解决同一个什么问题？
8. 如何让 Spring Security 同时支持「浏览器登录（OIDC）」和「服务间调用（mTLS / OAuth2 client credentials）」？
9. Boot 4 里怎么用 Testcontainers 做集成测试？`@ServiceConnection` 省了什么？
10. 什么时候应该用 Spring Modulith 而不是拆微服务？

## 相关笔记

- [08-ai-production-code.md](../ai/08-ai-production-code.md)：写出生产级代码的四道闸门
- [09-database-catalog.md](09-database-catalog.md)：数据库选型（Spring Data 背后）
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：Actuator 探针、K8s 部署、Spring Cloud Kubernetes
- [12-network-research-map.md](../network/12-network-research-map.md)：超时重试、gRPC、网关
- [13-go-and-kubernetes.md](../container/13-go-and-kubernetes.md)：Java ↔ Go、K8s API
- [14-python-ai-stack.md](../ai-engineering/14-python-ai-stack.md)：Python AI 栈（与 Spring AI 一一对应）
