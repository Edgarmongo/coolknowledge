# 30. 分布式链路追踪与可观测性

> 一句话：**链路追踪解决「一次请求跨多个服务，出问题时如何定位到具体是哪一跳、哪个服务慢/错」的问题。** 三大支柱（指标 Metrics / 日志 Logging / 追踪 Tracing）合起来才是完整可观测性。

---

## 0. 可观测性三大支柱

| 支柱 | 回答的问题 | 代表 |
|---|---|---|
| **指标 Metrics** | 系统「整体」健康吗？（CPU、QPS、错误率、P99） | Prometheus + Grafana |
| **日志 Logging** | 某个「事件」发生了什么？ | ELK、Loki |
| **追踪 Tracing** | 一次「请求」走过了哪些服务？哪跳慢？ | SkyWalking、Jaeger、Zipkin |

**三者关系**：Metrics 发现问题（红色告警）→ Tracing 定位到哪个服务 → Logging 看那个服务的具体日志。**一条 traceId 贯穿三者**，是定位分布式问题的钥匙。

---

## 一、核心概念

| 概念 | 含义 |
|---|---|
| **Trace** | 一次完整请求的调用链 |
| **Span** | 调用链中的一段（一次 RPC、一次 DB 查询） |
| **traceId** | 贯穿整个 Trace 的全局 ID（用 28 号笔记的 ID 方案生成） |
| **spanId / parentId** | span 之间的父子关系，还原调用树 |
| **上下文传播** | traceId 跨服务透传（HTTP header、RPC 元数据、消息） |

---

## 二、主流方案对比

| 方案 | 类型 | 特点 | 适用 |
|---|---|---|---|
| **SkyWalking** | APM（自动探针） | 国内最流行，Java agent 零侵入，服务拓扑/告警齐全 | 国内 Java 微服务首选 |
| **Jaeger** | 追踪系统 | CNCF，兼容 OpenTelemetry，UI 强 | 云原生/K8s 环境 |
| **Zipkin** | 追踪系统 | 老牌，轻量 | 传统 Spring Cloud |
| **OpenTelemetry (OTel)** | 标准 + SDK | 事实标准，统一指标/日志/追踪，厂商无关 | 新项目首选（采集层） |
| **Grafana Tempo** | 后端存储 | 与 Grafana/Loki 一套，成本低 | 配合 Grafana 栈 |
| **Pinpoint** | APM | 韩国开源，字节码探针，链路详细 | 需要极细粒度 |

---

## 三、标准架构（OTel 为主）

```
应用（OTel SDK / Java agent）
   │  自动采集 trace/metrics/logs
   ▼
OTel Collector（采集、处理、导出）
   │
   ├──→ Prometheus（指标）→ Grafana（可视化）
   ├──→ Loki（日志）→ Grafana
   └──→ Tempo / Jaeger（追踪）→ Grafana
```

**关键：用 OpenTelemetry 做统一采集层**，后端可换（呼应 16 号笔记「两边统一到 OpenTelemetry」）。SkyWalking 也可用 OTel 协议对接。

### Java 侧零侵入接入

```yaml
# 用 java agent 启动，无需改代码
# java -javaagent:skywalking-agent.jar -DSW_AGENT_NAME=order-service ...
# 或 OTel agent：
# java -javaagent:opentelemetry-javaagent.jar ...
```

```java
// 手动埋点（需要更细粒度时）
Span span = tracer.spanBuilder("createOrder").startSpan();
try (Scope scope = span.makeCurrent()) {
    orderService.create();
} finally {
    span.end();
}
```

---

## 四、四大黄金指标（RED/USE）

**服务视角 RED**：
- **Rate**（请求速率）
- **Errors**（错误率）
- **Duration**（延迟 P99）

**资源视角 USE**：
- **Utilization**（利用率）
- **Saturation**（饱和度/队列）
- **Errors**（错误）

**关键指标**：QPS、P99/P95 延迟、错误率、熔断触发次数、GC 时间、线程池饱和、下游依赖时延。

---

## 五、选型速查

| 场景 | 首选 |
|---|---|
| 国内 Java 微服务、要自动探针 + 拓扑 + 告警 | SkyWalking |
| 云原生/K8s、要标准 | OpenTelemetry + Jaeger/Tempo |
| 传统 Spring Cloud 轻量 | Zipkin |
| 需要极细粒度字节码探针 | Pinpoint |
| 统一三支柱 + Grafana 栈 | OTel + Prometheus + Loki + Tempo |

---

## 六、AI/Agent 可观测落点（重点）

Agent 的可观测和微服务略有不同，要额外盯：

| Agent 专项指标 | 说明 |
|---|---|
| **token 消耗** | 每次调用的输入/输出 token、成本 |
| **工具调用轨迹** | 每一步调了哪个工具、参数、耗时、结果（呼应 02 号笔记的 `verbose` 日志） |
| **步数** | 一个任务走了多少步（防死循环） |
| **成功率** | 任务完成率、人工介入率 |
| **LLM 延迟** | TTFT（首 token 时间）、总时延 |

**工具**：Langfuse、LangSmith、Phoenix（LLM 专用）+ 统一到 OpenTelemetry（呼应 16 号笔记「观测统一到 OTel」）。

---

## 七、自检题

1. Metrics / Logging / Tracing 三者各回答什么问题？如何协同？
2. traceId 和 spanId 是什么关系？上下文如何在跨服务间传播？
3. RED 和 USE 分别代表什么？各看什么视角？
4. OpenTelemetry 和 SkyWalking/Jaeger 是什么关系？
5. Java agent 零侵入接入的原理是什么？
6. Agent 可观测比微服务多了哪几个专项指标？

---

## 相关笔记

- [28-distributed-id.md](28-distributed-id.md)：traceId/spanId 的 ID 生成
- [16-python-java-ai-stack-map.md](../java/16-python-java-ai-stack-map.md)：可观测统一到 OTel
- [14-python-ai-stack.md](../ai-engineering/14-python-ai-stack.md)：Langfuse/LangSmith
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：Prometheus/Grafana/Loki 栈
