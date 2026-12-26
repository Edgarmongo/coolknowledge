# 分布式消息中间件清单与选型

> 覆盖：逐家协议/持久化/顺序/事务对比、Java SDK 落点、与 Spring Cloud Stream / Spring Kafka 的接法，以及 AI/Agent 工程里的落地位置。
> 关联：09（数据库）、08（生产级代码与幂等/重试闸门）、11（K8s 上的 Kafka Operator）、12（网络，尤其是连接与背压）。

---

## 0. 一句话分类

按「吞吐/延迟 vs 功能/协议」把主流 MQ 分成四大派系：

| 派系 | 代表 | 关键词 |
|---|---|---|
| 日志型 / 流平台 | Kafka、RocketMQ、Pulsar | 高吞吐、持久化、分区顺序、大堆积 |
| 代理型 / AMQP | RabbitMQ、ActiveMQ(Artemis) | 路由灵活、协议兼容、轻量易运维 |
| 轻量 / 云原生 | NATS、NSQ、Redis Stream | 低延迟、简单、控制面/微服务 |
| 消息库 / 嵌入式 | ZeroMQ | 无 broker、自定义拓扑 |

---

## 1. 逐家对比总表

| 维度 | Kafka | RocketMQ | Pulsar | RabbitMQ | NATS JetStream | Redis Stream |
|---|---|---|---|---|---|---|
| 语言 | Scala/Java | Java | Java | Erlang | Go | C |
| 协议 | 自有(二进制) | 自有(Remoting/TCP) | 自有 + Kafka/AMQP 兼容层 | AMQP 0-9-1 | 自有(文本/二进制) | RESP |
| 模型 | 分区日志 | 队列+主题(topic 下 queue) | 计算存储分离+多租户 | exchange/binding/queue | subject + stream | 流 + 消费者组 |
| 持久化 | 顺序写盘(段文件) | commitlog+consumequeue | BookKeeper 副本 | 消息+索引落盘 | 可配(file/mem) | 内存 + 可选 AOF |
| 顺序保证 | 分区内有序 | 队列内有序 | 分区/键内有序 | 单队列 FIFO | 流内按序 | 流内按序 |
| 事务消息 | 无原生(靠事务 API) | **有(半消息+回查)** | 有(事务) | 有(TX/Publisher Confirms) | 无 | 无(靠 MULTI/EXEC 近似) |
| 延时/定时消息 | 无原生(插件) | **有(分级延时)** | 有(延迟投递) | 插件/死信+TTL | 无 | 无 |
| 死信队列 DLQ | 有(消费失败重试) | **有** | 有 | **有** | 有 | 无(自己实现) |
| 消费方式 | 拉(pull) | 拉(长轮询) | 拉 | 推(push，可 prefetch) | 推/拉 | 拉(读) |
| 可观测 | 强(指标丰富) | 强 | 强 | 中 | 中 | 弱 |
| 典型吞吐 | 最高(百万级/秒) | 高(十万级/秒) | 高 | 中(万级/秒) | 高(低延迟) | 高(单机内存) |
| 运维复杂度 | 高(Kraft/多组件) | 中 | 高(多组件) | 低 | 低 | 低 |

---

## 2. 主流清单（含定位）

### 日志型 / 流平台
- **Apache Kafka**：吞吐最高、分区有序、持久化强，事实标准。生态：Kafka Connect（异构数据管道）、Kafka Streams（流处理）、Kraft（去 ZooKeeper）。缺原生事务/延时消息。
- **Apache RocketMQ**：阿里开源，事务消息、顺序、延时消息成熟，金融/电商常用。4.x 用 NameServer，5.x 主从/控制器演进。
- **Apache Pulsar**：计算(broker)与存储(BookKeeper)分离，多租户、分层存储(冷数据下沉 S3/OSS)、地理复制；支持多协议接入。

### 代理型 / AMQP
- **RabbitMQ**：exchange（direct/topic/fanout/headers）路由最灵活，可靠性与运维轻，中低吞吐首选；镜像队列/quorum queue、死信、TTL。
- **ActiveMQ / ActiveMQ Artemis**：老牌 JMS，多协议(JMS/AMQP/MQTT/STOMP)，Artemis 是重写的高性能版。

### 轻量 / 云原生
- **NATS / NATS JetStream**：极致轻量低延迟，JetStream 补持久化与流；微服务、边缘、控制面、事件网格常用。
- **NSQ**：Go 写，去中心化高可用，简单，适合大规模低频事件。
- **Redis Stream**：5.0 起，消费者组 + 消息 ID，适合小规模/可接受内存语义的任务队列。

### 消息库 / 嵌入式
- **ZeroMQ**：不是 broker，是嵌入式消息内核，构建自定义拓扑（REQ/REP、PUB/SUB、ROUTER/DEALER）。

### 云托管
- AWS SQS/SNS、Azure Service Bus、GCP Pub/Sub；国内：阿里云 RocketMQ/MQTT/EventBridge、腾讯 CMQ/TDMQ、华为 DMS。

---

## 3. 选型速查

| 场景 | 首选 | 原因 |
|---|---|---|
| 大数据/日志/事件流/高吞吐 | Kafka | 顺序写盘、分区扩展、生态 |
| 金融/电商，要事务/顺序/延时 | RocketMQ | 事务半消息、分级延时成熟 |
| 多租户、计算存储分离、云原生新项目 | Pulsar | 分层存储、地理复制、多协议 |
| 传统企业集成、路由复杂、中低吞吐 | RabbitMQ | 路由灵活、轻量、AMQP 标准 |
| 微服务间轻量异步、边缘/控制面 | NATS JetStream | 低延迟、极简 |
| 单机/小团队临时任务队列 | Redis Stream | 免额外组件 |
| 不想运维、在云上 | 对应云托管 MQ | 免运维 |

---

## 4. 核心概念（选型与面试绕不开）

1. **队列模型 vs 发布订阅**：点对点（一条消息一个消费者）vs 广播（一条消息多个订阅组，Kafka 的 consumer group）。
2. **投递语义**：至少一次（默认）/ 至多一次 / 精确一次。业务「恰好一次」靠 **幂等消费 + 事务去重** 实现，不是 MQ 单方面保证。
3. **顺序**：只保证「分区/队列内有序」；全局有序需单分区/单队列，牺牲并行。
4. **延时/定时消息、事务消息（半消息+回查）、死信队列 DLQ、消费位点/offset**。
5. **push vs pull**：RabbitMQ 默认 push（要控 prefetch），Kafka/RocketMQ 消费端 pull（自己控速、天然背压）。
6. **持久化**：Kafka 日志落盘、RocketMQ commitlog、Pulsar BookKeeper；Redis 默认内存、可 AOF。

---

## 5. Java SDK 落点

| MQ | SDK | 关键类/注解 | 备注 |
|---|---|---|---|
| Kafka | `spring-kafka` / `kafka-clients` | `@KafkaListener`、`KafkaTemplate`、`ProducerFactory` | 与 Boot 集成最顺 |
| RocketMQ | `rocketmq-spring-boot-starter` / `rocketmq-client` | `@RocketMQMessageListener`、`RocketMQTemplate` | 注意 topic/tag 模型 |
| Pulsar | `pulsar-client` / `spring-pulsar`(3.1+) | `@PulsarListener`、`PulsarTemplate` | 多租户 namespace |
| RabbitMQ | `spring-boot-starter-amqp` | `@RabbitListener`、`RabbitTemplate`、`@RabbitHandler` | 手动 ack + DLQ 配置 |
| NATS | `jnats` | `Connection`、`Dispatcher`、`JetStream` | 极简 API |
| Redis Stream | `spring-data-redis` | `StreamOperations`、`Consumer`/`StreamListener` | 消费者组自管 |

**通用三条约定（呼应 08 号笔记的生产闸门）**：
- **生产端**：`acks=all`（Kafka）+ 幂等 `enable.idempotence=true`；消息体带 `messageId` 唯一键。
- **消费端**：手动 ack（`Acknowledgment`/`ManualImmediate`），处理成功再确认；异常进重试/DLQ。
- **配置外置**：broker 地址、topic、group、并发度走环境变量/ConfigMap，不硬编码。

---

## 6. 与 Spring Cloud Stream / Spring Kafka 的接法

### 6.1 Spring Cloud Stream（抽象绑定，屏蔽底层 MQ）

```
app → Binder 抽象 → 底层 MQ（Kafka / RabbitMQ / Pulsar ...）
      └─ 输入通道(input) / 输出通道(output) / 函数式 Supplier-Function-Consumer
```

- 核心：`spring-cloud-stream` + binder（`spring-cloud-stream-binder-kafka` 等），业务只面向 `MessageChannel` 编程，换 MQ 只换 binder。
- 函数式模型（推荐，替代旧 `@EnableBinding`）：`@Bean Function<String,String> process()`，配置 `spring.cloud.function.definition=process`。
- 何时用：要「业务与 MQ 解耦、将来可能换 MQ」，或做统一事件驱动框架。
- 代价：多一层抽象，底层高级特性（RocketMQ 事务消息、Kafka 精确顺序）需下沉到 binder 配置，排查多一层。

### 6.2 Spring Kafka（直接用 Kafka，最主流）

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BROKERS}
    consumer:
      group-id: agent-worker
      auto-offset-reset: earliest
      enable-auto-commit: false      # 手动提交
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
    producer:
      acks: all
      retries: 3
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
```

```java
@KafkaListener(topics = "inference.request", concurrency = "4")
public void onRequest(String payload, Acknowledgment ack) {
    try {
        // 幂等处理：按 messageId 去重
        process(payload);
        ack.acknowledge();          // 成功才提交 offset
    } catch (Exception e) {
        // 进入重试 / 写 DLQ，不 ack，或 ack 后手动投递 DLQ
        sendToDlq(payload, e);
        ack.acknowledge();
    }
}
```

**结论**：
- 明确只用 Kafka、要榨性能与高级特性 → **Spring Kafka 直用**。
- 想统一抽象、可能多 MQ 并存 → **Spring Cloud Stream**（函数式）。
- 国内金融/电商要事务消息 → **RocketMQ**（RocketMQTemplate 的事务半消息），或 Kafka + 本地消息表(transactional outbox) 自实现。

---

## 7. AI / Agent 工程落地

| 场景 | 做法 |
|---|---|
| 异步 Agent 任务 / 推理请求削峰 | 网关收请求 → 投递 `inference.request` → worker 消费 → 结果回 `inference.response` |
| 长时任务编排 | 延时消息做超时检查、DLQ 做失败兜底、重试队列 + 幂等消费 |
| 工具调用/回调解耦 | Agent 调外部工具改为投递事件，工具侧消费并回写结果 |
| 实时特征/日志/埋点 | Kafka → Flink/Spark 做实时聚合、LLM 调用审计日志 |
| 事件溯源 / 记忆外置 | Kafka 作为 agent 记忆/决策的事件日志源（append-only，天然适合 audit） |

**关键：和 08 号笔记「幂等、超时、重试」闸门一致** —— MQ 只保证至少一次投递，业务必须幂等；Agent 长任务的重试、死信、超时正是 MQ 的延时消息 + DLQ + 手动 ack 的映射。

---

## 8. 自检题

1. Kafka 的「分区内有序」和「全局有序」怎么权衡？为什么同分区才能并行？
2. 「至少一次」和「精确一次」的区别？业务上怎么做到恰好一次？
3. RabbitMQ 的 exchange 有哪几类，各用于什么路由场景？
4. RocketMQ 的事务消息（半消息 + 回查）解决什么问题？和 Kafka 的 transactional outbox 异同？
5. push 和 pull 消费各有什么背压/控速含义？为什么大吞吐场景倾向 pull？
6. DLQ + 重试队列在 Agent 长任务里分别扮演什么角色？
7. 换 MQ 时，Spring Cloud Stream 的 binder 抽象省了什么、又牺牲了什么？

---

## 相关笔记

- [09-database-catalog.md](../java/09-database-catalog.md)：Redis/etcd 等与 MQ 的存储边界
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：幂等、重试、DLQ 与生产闸门
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：Kafka Operator、事件驱动在 K8s 上
- [12-network-research-map.md](../network/12-network-research-map.md)：连接、背压、长连接治理
