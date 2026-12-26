# 36 · 分布式工作流技术选型与方案预研

> 定位：把「一个跨服务、跨步骤、可能跑很久的业务流程」拆成可编排、可持久化、可恢复、可观测的分布式任务。与 07 号（AI 操控者路线第 5 项能力）、24 号（分布式事务/SAGA）、29 号（任务调度）强耦合——**工作流引擎往往就是「SAGA 补偿 + 任务调度 + 状态机」的三合一**。
> 面向：6 年 Java 背景、目标是操控 AI 做事。核心不是背框架，而是理解「工作流引擎替你解决的四个问题」——**持久化、重试、人审、恢复**（07 号原话）。

## 1. 先定义：工作流 ≠ 任务调度 ≠ 消息队列

很多人混用这三个词，先划清边界：

| 概念 | 干什么 | 关键差异 |
|---|---|---|
| **消息队列（21 号）** | 异步解耦、削峰、事件驱动 | 关心「消息怎么可靠传递」，不关心业务步骤编排 |
| **任务调度（29 号）** | 定时/周期触发一个任务 | 关心「什么时候跑」，不关心流程内的分支/回滚 |
| **工作流引擎** | 编排一个有状态的业务流程 | 关心「步骤顺序、条件分支、失败补偿、人工审批、状态恢复」 |

**一句话**：消息队列是「管道」，任务调度是「闹钟」，工作流引擎是「导演」——它指挥多个服务/步骤按剧本演完一整出戏，还负责中途出岔子时「补拍/重拍/喊停」。

**什么时候需要工作流引擎**（满足任一即需要）：
1. 流程有**明确的多步状态**，步骤间有依赖/分支
2. 流程**跑很久**（分钟级到天级），不能一个 HTTP 请求同步做完
3. 中途**可能失败**，需要重试、补偿、人工介入
4. 需要**可观测**（当前卡在哪一步）、**可恢复**（从断点接着跑）
5. 有**人工审批**环节（HITL）

## 2. 核心概念：工作流引擎的四个能力（背下来）

### 2.1 持久化执行（Durable Execution）
流程的**每一步状态都落库**，进程挂了/重启后能从断点恢复，而不是从头再来。这是「分布式工作流」和「一个 while 循环脚本」的本质区别。

### 2.2 重试与退避
步骤失败自动重试（指数退避 + 抖动），区分「可重试错误」（网络抖动）和「不可重试错误」（业务校验失败）。

### 2.3 补偿与 Saga
长流程跨多个服务，没法用一个事务包住 → 用 **Saga**：正向步骤 + 对应的**补偿步骤**（逆操作），失败时按逆序回滚（见 24 号笔记）。

### 2.4 人工介入（HITL）
流程卡在「等领导审批」「等人工确认」时，能挂起、通知人、等信号再继续。

**这四个能力，就是 07 号笔记说的「框架替你解决的问题」——理解它们，比背任何框架 API 都重要。**

## 3. 两条技术路线：状态机派 vs 代码编排派

| 路线 | 代表 | 编排方式 | 特点 |
|---|---|---|---|
| **BPMN/可视化流程** | Flowable、Camunda、Activiti、Zeebe | 图形化画流程（BPMN 2.0 标准） | 业务人员可参与、流程可视化；但 BPMN 复杂、和代码脱节 |
| **代码编排（DSL）** | Temporal、Cadence、Conductor、Prefect、Airflow | 用代码写流程（类普通函数） | 开发者友好、好测试好 debug；但非技术看不懂 |

**趋势（2026）**：**代码编排派（尤其 Temporal）在微服务/数据工程/AI 领域明显占上风**；BPMN 派（Flowable/Camunda）在企业 OA/审批/传统 BPM 场景仍是主流。两者不互斥，很多公司混用。

## 4. 主流产品地图（2026 快照）

### 4.1 代码编排派（微服务/数据/AI 首选）

| 产品 | 语言 | 定位 | 亮点 |
|---|---|---|---|
| **Temporal** | Go（SDK 支持 Go/Java/Python/TS） | 持久化执行事实标准 | 工作流即代码、自动重试、强持久化、多语言 SDK |
| **Cadence** | Go | Temporal 前身（Uber） | 老牌，生态略弱于 Temporal |
| **Conductor** | Java | Netflix 开源，JSON DSL 编排 | 微服务编排、轻量，但持久化/恢复不如 Temporal |
| **Airflow** | Python | 数据工程 ETL 调度编排 | 数据管线事实标准，DAG 编排 |
| **Prefect** | Python | 现代数据工作流 | 比 Airflow 更灵活，动态 DAG |
| **Dagster** | Python | 数据资产编排 | 关注数据资产、可测试 |

### 4.2 BPMN/可视化派（企业审批/传统 BPM）

| 产品 | 定位 | 亮点 |
|---|---|---|
| **Flowable** | 轻量 BPM，Activiti 原班人马分支 | 灵活、社区活跃，中国项目用得多 |
| **Camunda** | 企业 BPM 标杆 | 引擎健壮、Zeebe 支持云原生、生态完善 |
| **Activiti** | BPMN 老牌 | 较早，现热度被 Flowable/Camunda 分流 |
| **Zeebe** | Camunda 的云原生工作流引擎 | 水平扩展、事件驱动 |

### 4.3 状态机/轻量派

| 产品 | 定位 |
|---|---|
| **Spring StateMachine** | Spring 生态状态机，适合简单流程 |
| **Cola StateMachine** | 阿里 COLA 的状态机实现，领域驱动友好 |

## 5. AI Agent 工作流（你的主战场，重点）

07 号路线图点名的 **LangGraph**，是「工作流思想用在 Agent 编排」的典型。这里把 Agent 编排和传统工作流对齐：

| 维度 | 传统工作流（Temporal 等） | Agent 编排（LangGraph 等） |
|---|---|---|
| 编排单位 | 服务调用 / 任务步骤 | LLM 调用 / 工具调用 / 子 Agent |
| 状态 | 业务数据 + 流程状态 | 对话历史 + 中间结果 + 记忆 |
| 分支 | 确定性条件 | 模型「自主决策」分支（不确定性） |
| 恢复 | 从断点重放步骤 | 从 checkpoint 重放（含 LLM 输出） |
| 人审 | 审批节点 | HITL 节点（工具调用确认等） |

**主流 Agent 编排框架（2026）**：

| 框架 | 语言 | 定位 |
|---|---|---|
| **LangGraph** | Python/JS | 图状态机编排 Agent，LangChain 生态，最主流 |
| **AutoGen** | Python | 微软多 Agent 对话编排 |
| **CrewAI** | Python | 多角色 Agent 协作，轻量 |
| **Spring AI** | Java | Java 侧 Agent/MCP 编排（ChatClient + Advisors） |
| **Temporal + LLM** | 多语言 | 用持久化执行做长时 Agent 任务（生产级兜底） |

**关键洞察（对你转型最重要）**：**Agent 本质上就是一个「不确定分支 + 工具调用 + 持久化 checkpoint」的工作流**。你 6 年 Java 里的状态机、Saga 补偿、可观测、人审这些经验，全部可以平移过来——这正是 07 号「能力迁移映射」的落地。

## 6. 关键技术点：选型必看

### 6.1 持久化与恢复（分水岭）
- **Temporal**：工作流状态强持久化，进程重启/宕机自动恢复，这是它最大的护城河
- **Airflow**：DAG 状态持久化，但「重跑」粒度是 task，不是「从断点续跑」
- **LangGraph**：checkpoint 持久化，支持 time-travel 回放，但需要自己接存储后端

### 6.2 一致性模型
- 工作流引擎大多是**最终一致**：步骤之间通过事件/消息衔接，不追求强一致事务
- 需要强一致的部分（如「扣款 + 下单」）→ 用 Saga 补偿，或局部事务 + 幂等

### 6.3 幂等与去重（重中之重）
分布式工作流的**头号陷阱**：网络重试导致**步骤被执行两次**。必须：
- 每个步骤**幂等**（天然幂等或幂等键）
- 引擎层**去重**（消息去重、任务去重）

### 6.4 可观测性
工作流最容易「卡死在某一步没人知道」。必须：
- 每一步的**状态、耗时、输入输出**可追踪
- 失败**告警** + 失败**死信队列** + 人工重跑入口

## 7. 选型决策树（照着走）

```
你的流程是什么性质？
├─ 企业审批/OA/传统 BPM，业务人员要可视化 ──► Flowable / Camunda（BPMN 派）
├─ 微服务长流程，要强持久化+自动恢复 ─────► Temporal（代码编排首选）
├─ 数据 ETL/调度管线 ─────────────────────► Airflow / Prefect / Dagster
├─ 简单状态流转，不想引重框架 ───────────► Spring StateMachine / Cola
├─ AI Agent 编排 ─────────────────────────► LangGraph（Python）
│                                              └─ Java 侧 → Spring AI
└─ 生产级长时 Agent 任务(要持久化+恢复) ──► Temporal + LLM

再叠一层判断：
- 纯 Java 团队 + 微服务 → Temporal（Java SDK）或 Conductor
- 团队要轻量、快速验证 → 先 Cola/StateMachine，够用别上重型
- 数据团队为主 → Airflow（生态最全）
```

**预研结论（一句话给建议）**：
- **微服务长流程**：Temporal 是第一选择（持久化执行是刚需时）
- **企业审批**：Flowable 或 Camunda
- **数据工程**：Airflow
- **Agent 编排**：LangGraph 起步，生产化用 Temporal 兜底
- **别过度设计**：流程简单就用状态机 + 消息队列 + 幂等，别一上来上重型引擎

## 8. Java 落地速查

### 8.1 Temporal（Java SDK 概念速记）
```java
// 工作流接口（要持久化、可重放，必须无副作用/确定性）
@WorkflowInterface
public interface OrderWorkflow {
    @WorkflowMethod
    String process(Order order);
}

// 活动（真正的业务步骤，可重试、幂等）
@ActivityInterface
public interface OrderActivities {
    String pay(Order order);      // 扣款（要幂等）
    String ship(Order order);     // 发货
}

// 工作流实现：编排步骤，框架负责持久化/重试/恢复
public class OrderWorkflowImpl implements OrderWorkflow {
    private final OrderActivities activities =
        Workflow.newActivityStub(OrderActivities.class);

    @Override
    public String process(Order order) {
        activities.pay(order);     // 失败自动重试，进程重启从这步恢复
        activities.ship(order);
        return "done";
    }
}
```
**Temporal 黄金法则**：工作流代码要**确定性**（不能 `System.currentTimeMillis()`、不能随机数、不能直接 IO），否则重放结果不一致。这是它和普通代码最大的区别。

### 8.2 Flowable / Spring 集成
```java
// Spring Boot 集成 Flowable 后，直接注入引擎 API
@Autowired RuntimeService runtimeService;
@Autowired TaskService taskService;

ProcessInstance pi = runtimeService.startProcessInstanceByKey("orderProcess", vars);
List<Task> tasks = taskService.createTaskQuery().assignee("boss").list();
```

## 9. 与已有笔记的衔接（本主题的定位）

| 关系 | 说明 |
|---|---|
| 24 号（分布式事务） | 工作流引擎是 **Saga 的天然载体**（Temporal/Seata SAGA 都是） |
| 29 号（任务调度） | 工作流引擎内置了「调度」，可替代部分 XXL-JOB 场景 |
| 21 号（消息中间件） | 工作流引擎底层常靠 MQ 衔接步骤，但多了编排/恢复 |
| 07 号（AI 操控路线） | 第 5 项能力「Agent 运行时」= 工作流思想 + LLM |
| 32 号（分库分表） | 工作流状态表也会大，量大了同样要分片/归档 |

## 10. 九个自检问题（答不出别选型）

1. 我的流程是「长流程 + 要恢复」吗？还是其实一个 MQ + 重试就够？
2. 需要业务人员可视化编排，还是开发者用代码编排即可？
3. 每个步骤幂等吗？网络重试会不会导致重复扣款/重复发货？
4. 流程卡死时，我怎么发现？有死信队列和告警吗？
5. 需要 Saga 补偿吗？补偿步骤设计了吗？补偿失败怎么办？
6. 进程宕机后，流程能从断点恢复，还是从头重跑（导致重复副作用）？
7. 有人工审批环节吗？挂起/通知/续跑怎么做的？
8. 工作流状态表数据量会涨到多大？需要分片/归档吗？
9. 如果是 Agent 编排，LLM 输出不确定带来的分支和失败，你怎么兜底？

## 11. 一句话总结

> **分布式工作流 = 把长流程拆成「可持久化、可重试、可补偿、可人审、可恢复」的步骤编排。选型看性质：微服务长流程用 Temporal（持久化执行）、企业审批用 Flowable/Camunda（BPMN）、数据工程用 Airflow、Agent 编排用 LangGraph（生产化用 Temporal 兜底）。头号陷阱是「重复执行」——每一步都要幂等。而你 6 年 Java 的状态机/Saga/可观测/人审经验，正是 Agent 工作流的直接弹药。**

## 相关笔记

- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：AI 操控者路线（第 5 项能力：Agent 运行时）
- [24-distributed-transaction.md](24-distributed-transaction.md)：Saga 补偿（工作流的补偿机制）
- [29-distributed-scheduler.md](29-distributed-scheduler.md)：任务调度（工作流的上游能力）
- [21-mq-catalog.md](21-mq-catalog.md)：消息中间件（工作流步骤衔接的管道）
- [30-distributed-observability.md](30-distributed-observability.md)：工作流可观测
- [32-sharding-database-table.md](32-sharding-database-table.md)：工作流状态表分片
