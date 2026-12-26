# 24. 分布式事务技术栈与方案

> 一句话：**分布式事务解决「一次业务跨越多个数据库/服务，如何要么全成功、要么全失败」的问题。** 本地事务靠数据库 ACID；一旦跨库/跨服务，ACID 被打破，只能靠**补偿、状态机、消息**做到「最终一致」。

---

## 0. 先建立坐标系：从强一致到弱一致

| 方案 | 一致性 | 业务侵入 | 阻塞 | 适用 |
|---|---|---|---|---|
| 2PC / XA | 强一致 | 高 | 同步阻塞 | 单链路、短事务、传统企业、低并发 |
| TCC | 强一致（最终） | **很高** | 低 | 资金、账务、库存扣减 |
| SAGA | 最终一致 | 中 | 低 | 长流程、微服务编排 |
| 事务消息 / 本地消息表 | 最终一致 | 中 | 低 | 异步解耦（下单/支付后通知） |
| 最大努力通知 | 最终一致（弱） | 低 | 无 | 通知、对账、可人工兜底 |

**核心矛盾**：强一致用「锁 + 阻塞」换，代价是性能和可用性；最终一致用「补偿 + 重试 + 幂等」换，代价是中间态和数据窗口。**绝大多数业务选最终一致，只有资金核心才值得上 TCC/2PC。**

---

## 1. 2PC / XA（强一致，同步阻塞）

**原理**：引入协调者 TM，两阶段——先 prepare（参与者锁定资源、写 undo/redo 日志），全部 ready 后统一 commit；任一失败全部 rollback。

**缺点**：同步阻塞（prepare 后锁资源等待）、TM 单点、commit 阶段存在部分成功部分失败的不一致窗口、性能差。

**Java 落地**：JTA + JTS，Spring 用 `Atomikos` / `Narayana` 作 TM。

```java
// pom: atomikos-spring-boot-starter（或 narayana-spring-boot-starter）
@Bean
public PlatformTransactionManager txManager(UserTransactionManager utm,
                                            Transaction tm) {
    return new JtaTransactionManager(utm, tm);
}

@Transactional  // 跨两个 XADataSource 的本地事务被提升为全局事务
public void createOrderWithStock() {
    orderMapper.insert(order);   // 库 A
    stockMapper.deduct(sku);     // 库 B
}
```

**适用**：同一链路、事务短、并发低、必须强一致的场景。互联网高并发慎用（阻塞 + 单点）。

---

## 2. TCC（Try-Confirm-Cancel，补偿型）

**原理**：把业务拆三段，不锁数据库行：

- **Try**：预留资源（冻结库存、预占额度），不改最终态；
- **Confirm**：确认，真正扣减；
- **Cancel**：取消，回滚预留。

**优点**：不阻塞、性能好；**缺点**：业务侵入极强（每个接口写三套），且 Confirm/Cancel **必须幂等**（会被重试）。

```java
// 一个「扣款」被拆成三段
boolean tryFreeze(String orderNo, int amount);      // Try：冻结额度
boolean confirmDeduct(String orderNo);              // Confirm：真正扣（幂等）
boolean cancelRelease(String orderNo);              // Cancel：解冻（幂等）
```

**框架**：Seata TCC、DTM、tcc-transaction、ByteTCC。

**适用**：资金、账务、库存等核心链路，团队能承受改造成本。

---

## 3. SAGA（长事务编排，补偿型）

**原理**：长事务拆成多个本地事务，每个配一个**补偿动作**；顺序执行，某步失败则**逆序执行补偿**。

- **编排式 Orchestration**：中心编排器统一调度，链路清晰；
- **协同式 Choreography**：服务靠事件相互触发，松耦合但难追踪。

```java
// 每个步骤都是「正向 + 补偿」一对
step1: 创建订单   -> 补偿: 取消订单
step2: 扣减库存   -> 补偿: 恢复库存
step3: 扣减余额   -> 补偿: 退还余额
```

**框架**：Seata SAGA、DTM、Camunda/Zeebe、Temporal、Eventuate Tram。

**适用**：长流程、跨多服务、需灵活编排（下单、退款、发货）。

---

## 4. 事务消息 / 本地消息表（最终一致，互联网最常用）

**要解决的问题**：「DB 更新成功但消息没发出」或「消息发了但 DB 回滚」的双写不一致。

### ① 本地消息表（Local Message Table / Outbox）

业务和消息写**同一个库、同一个本地事务**，后台定时任务扫描投递，消费方幂等消费。

```sql
BEGIN;
  INSERT INTO orders(id, ...) VALUES(...);                    -- 业务
  INSERT INTO outbox(id, topic, payload, status)              -- 消息
    VALUES(..., 'order.created', '{"id":123}', 'PENDING');
COMMIT;
-- 后台线程：扫描 status='PENDING' 投递 MQ，成功后置 'SENT'
```

```java
// 后台投递器
public void pollOutbox() {
    List<Outbox> rows = outboxMapper.selectPending();   // status=PENDING
    for (Outbox r : rows) {
        try {
            kafkaTemplate.send(r.getTopic(), r.getPayload());
            outboxMapper.markSent(r.getId());           // 投递成功才置 SENT
        } catch (Exception e) { /* 留下次重试 */ }
    }
}
```

### ② RocketMQ 事务消息（半消息 + 回查）

生产者先发「半消息」（暂不可见）→ 执行本地事务 → 成功 commit / 失败 rollback；MQ 定时**回查**本地事务状态，防生产者挂掉。

```java
TransactionMQProducer producer = new TransactionMQProducer("tx_group");
producer.setTransactionListener(new TransactionListener() {
    @Override
    public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
        try { orderService.createOrder(); return COMMIT_MESSAGE; }
        catch (Exception e) { return ROLLBACK_MESSAGE; }
    }
    @Override
    public LocalTransactionState checkLocalTransaction(MessageExt msg) {
        // 回查：本地事务到底成没成
        return orderService.isOrderCreated(msg) ? COMMIT_MESSAGE : ROLLBACK_MESSAGE;
    }
});
```

**对比**：本地消息表通用（不依赖特定 MQ），事务消息只适用于 RocketMQ 等支持半消息的 MQ。

**适用**：异步解耦的最终一致，如「下单后发消息扣库存」「支付后发消息发货」。

---

## 5. 最大努力通知（Best-Effort Notification）

**原理**：主动方尽最大努力通知，失败不断重试 + 提供查询接口让被动方主动拉取对账。**不保证强一致，靠对账兜底。**

**适用**：支付结果通知、短信通知、第三方回调等「通知型」场景。

---

## 二、主流框架清单

| 框架 | 模式 | 语言 | 特点 |
|---|---|---|---|
| **Seata** | AT / TCC / SAGA / XA | Java | 阿里开源，国内事实标准；**AT 模式零侵入** |
| **DTM** | SAGA / TCC / XA / 消息 | Go | 新一代，多语言，轻量 |
| **RocketMQ 事务消息** | 事务消息 | Java | 半消息 + 回查，异步最终一致首选 |
| **Temporal** | 工作流/长事务 | Go/多语言 | 强韧长流程编排，自动重试/恢复/补偿，AI Agent 长任务首选 |
| **Camunda / Zeebe** | BPMN 工作流 | Java | 企业流程编排，可视化 |
| **Eventuate Tram** | SAGA / 事件溯源 | Java | 微服务事务与事件溯源 |
| **Atomikos / Narayana** | JTA/XA TM | Java | 传统 2PC 事务管理器 |

### Seata AT 模式（重点）

拦截 SQL → 生成 undo log → 全局锁 → 失败自动回滚，对业务**几乎零侵入**。代价：依赖全局事务协调器 TC，性能略低于 TCC。

```yaml
# seata 客户端接入（配合 seata-server 的 TC）
seata:
  tx-service-group: my_tx_group
  service:
    vgroup-mapping:
      my_tx_group: default
```

```java
@GlobalTransactional  // 开启全局事务，替代 @Transactional
public void createOrder() {
    orderService.create();   // 库 A
    stockService.deduct();   // 库 B（远程调用）
    accountService.pay();    // 库 C
}
```

---

## 三、选型决策树

```
需要强一致 + 单链路短事务 + 低并发？
  └─ 是 → 2PC/XA（Atomikos/Narayana）

需要强一致 + 可回滚 + 资金/库存核心？
  └─ 是 → TCC（改造大）或 Seata AT（零侵入）

长流程 + 多服务编排 + 要可视化/可追踪？
  └─ 是 → SAGA / Temporal / Camunda

异步解耦 + 下单/支付后通知？
  └─ 是 → 事务消息（RocketMQ 半消息）或本地消息表

只是通知/回调/对账？
  └─ 是 → 最大努力通知 + 定时对账

AI Agent 长任务编排（多步、要重试恢复）？
  └─ 是 → Temporal / 状态机 + 幂等
```

---

## 四、贯穿全篇的框架原则（呼应 08/22/23 号笔记）

1. **事务 + 幂等是双保险**：分布式事务框架保证「流程一致」，但网络重试仍可能重复执行，所以 Confirm/Cancel/消费**都要幂等**（呼应 22 号「锁只保证互斥，正确性靠幂等与状态机」）。
2. **本地消息表 vs 事务消息**：本地消息表通用，事务消息只适用于支持半消息的 MQ。
3. **先本地事务，再考虑分布式**：能在一个库一个事务内解决，绝不拆成分布式事务；分布式事务是最后手段。
4. **最终一致是默认，强一致是例外**：只有资金核心才值得上 TCC/2PC 的成本。

---

## 五、AI / Agent 长任务落点

- **Agent 多步编排**：一次 Agent 任务往往跨「检索 → 工具调用 → 写库 → 通知」多步，用 **Temporal** 或**状态机 + 幂等**做长事务（自动重试、超时、补偿）。
- **工具调用的事务性**：Agent 调用外部工具（发邮件、写库、支付）时，把工具设计成「先 draft → 人审 → 执行」的三段（呼应 08 号笔记的写操作人审闸门、Spring AI 的 Tool Call Confirmation）。
- **异步 Agent 任务队列**：配合 21 号（MQ）+ 22 号（锁/状态机 CAS），用**本地消息表/Outbox**保证「任务入库 + 消息投递」原子。

---

## 六、自检题

1. 2PC 的 prepare 和 commit 分别做什么？为什么它「阻塞」？
2. TCC 的 Try/Confirm/Cancel 三段各改什么状态？为什么 Confirm/Cancel 必须幂等？
3. SAGA 的「编排式」和「协同式」区别？补偿为什么逆序执行？
4. 本地消息表如何保证「业务 + 消息」原子？后台投递失败怎么办？
5. RocketMQ 事务消息的「半消息」和「回查」各解决什么问题？
6. 为什么说「先本地事务，再考虑分布式」？
7. 最终一致和强一致各自的代价是什么？资金扣减该选哪个？
8. 一个 Agent 长任务跨多个工具调用，如何保证中途失败能重试/补偿？

---

## 相关笔记

- [21-mq-catalog.md](21-mq-catalog.md)：消息中间件清单（事务消息/本地消息表的 MQ 底座）
- [22-distributed-lock.md](22-distributed-lock.md)：分布式锁（「正确性靠幂等与状态机」的姊妹结论）
- [23-distributed-cache.md](23-distributed-cache.md)：缓存一致性（同样在讲「最终一致」的权衡）
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：幂等/超时/重试闸门、写操作人审
