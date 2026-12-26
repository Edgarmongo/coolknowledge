# 37 · Temporal 与 Airflow 详解

> 定位：代码编排派工作流的两大代表（见 36 号笔记）。**Temporal** 是微服务「持久化执行」的事实标准，**Airflow** 是数据工程「调度编排」的事实标准。它们长得像（都用代码编排 DAG），但设计目标和取舍截然不同——放一起对比，才能理解「工作流引擎」的深层差异。
> 面向：6 年 Java 背景。Temporal 有 Java SDK，是你双栈路线里 Java 侧工作流的首选。

## 1. 一句话定位 + 本质差异

| | **Temporal** | **Airflow** |
|---|---|---|
| 一句话 | 让「业务长流程」可靠执行、失败自动恢复 | 让「数据管道」按依赖、按时间可靠调度 |
| 核心问题 | 进程挂了怎么办？失败怎么恢复？ | 几百个任务怎么按依赖跑、跑错怎么重跑？ |
| 典型场景 | 订单、支付、审批、微服务编排、长时 Agent | ETL、数仓、特征工程、报表、ML 训练 |
| 用户 | 后端/微服务工程师 | 数据工程师 |
| 起点 | Uber Cadence（2019） | Airbnb（2014） |
| 语言 | Go（SDK 支持 Go/Java/Python/TS） | Python |

**一句话本质**：Temporal 是「**会记性、会重试的分布式函数**」，Airflow 是「**带依赖和时钟的批量调度器**」。前者重「状态恢复」，后者重「调度依赖」。

## 2. 核心概念对比（这是理解的关键）

### 2.1 Temporal 的核心概念

```
Workflow（工作流）= 编排逻辑，用代码写，像普通函数
   │  调用的是一系列：
   └─ Activity（活动）= 真正的业务步骤（调服务、写库、发请求）

Worker = 执行 Workflow/Activity 的进程
Task Queue = 任务队列，Workflow 和 Activity 通过它投递
```

- **Workflow** 里只写「编排」：调哪个 Activity、怎么分支、怎么补偿，**确定性代码**（不能随机/取时间/直接 IO）
- **Activity** 里写「副作用」：调外部服务、写数据库、发消息，**可重试、要幂等**
- 引擎把 Workflow 的每一步状态**持久化**，Worker 崩了换个 Worker 接着跑

**关键机制——Event Sourcing（事件溯源）**：
Temporal 不存「当前状态」，而是存「发生过的所有事件」（WorkflowStarted → ActivityScheduled → ActivityCompleted → ...）。**恢复 = 重放事件**。所以 Workflow 代码必须确定性——重放时同样的输入必须得到同样的路径。这就是 36 号笔记说的「黄金法则」的底层原因。

### 2.2 Airflow 的核心概念

```
DAG（有向无环图）= 一组任务的依赖关系定义
Task = DAG 里的一个节点（一个算子）
Operator = 任务模板（BashOperator / PythonOperator / ...
Scheduler = 扫描 DAG，到点/满足依赖就触发
Executor = 真正跑 Task 的执行器（Local / Celery / K8s）
```

- **DAG** 是「静态声明」：`task_a >> task_b >> task_c`（>> 表示依赖）
- **Operator** 是任务的「类型」：跑 bash、跑 Python、调外部系统
- **Scheduler** 是核心：不停地看「哪个 DAG 该跑了、哪个 task 的依赖满足了」

**关键机制——DAG 的静态性**：
Airflow 的 DAG 是**定时批处理**模型：按 cron 触发，一批一批地跑。它对「实时、事件驱动、长时单次流程」支持弱——这是它和 Temporal 最大的区别。

## 3. 深入 Temporal

### 3.1 四大杀手锏（为什么它能成为事实标准）

1. **持久化执行（Durable Execution）**：Workflow 状态强持久化，Worker/进程/机器挂了，自动从断点恢复，**Activity 不会重复执行**（引擎保证 exactly-once 语义）
2. **自动重试**：Activity 失败按策略自动重试（指数退避 + 抖动），可区分可重试/不可重试错误
3. **Saga 补偿**：`Saga` 接口天然支持「正向 + 补偿」对，失败自动逆序补偿
4. **多语言 SDK + 强可观测**：Go/Java/Python/TS 同套语义；自带 Web UI、查询、审计

### 3.2 确定性约束（最容易踩的坑）

Workflow 代码里**禁止**：
- `System.currentTimeMillis()` / `new Date()`（要用 `Workflow.currentTimeMillis()`）
- 随机数、UUID（要用 `Workflow.random()`）
- 直接 IO、网络调用（这些都放 Activity 里）
- 线程、goroutine 并发（用 `Async.function`）

**原因**：恢复靠重放事件，不确定代码会让重放路径和原路径分叉 → 状态错乱。

### 3.3 Java SDK 落地（完整示例）

```java
// 1) Workflow 接口：编排，确定性
@WorkflowInterface
public interface OrderWorkflow {
    @WorkflowMethod
    String processOrder(String orderId);
}

// 2) Activity 接口：业务副作用，幂等
@ActivityInterface
public interface OrderActivities {
    String charge(String orderId);    // 扣款——必须幂等
    String ship(String orderId);      // 发货——必须幂等
    String compensateCharge(String orderId);  // 补偿
}

// 3) Workflow 实现：编排 + Saga 补偿
public class OrderWorkflowImpl implements OrderWorkflow {
    private final OrderActivities activities =
        Workflow.newActivityStub(OrderActivities.class, ActivityOptions.newBuilder()
            .setStartToCloseTimeout(Duration.ofSeconds(10))
            .setRetryOptions(RetryOptions.newBuilder()
                .setInitialInterval(Duration.ofSeconds(1))
                .setMaximumAttempts(5)
                .setBackoffCoefficient(2.0)
                .build())
            .build());

    @Override
    public String processOrder(String orderId) {
        try {
            activities.charge(orderId);   // 失败自动重试5次，进程重启从这步恢复
        } catch (Exception e) {
            activities.compensateCharge(orderId);  // 扣款失败走补偿
            throw e;
        }
        activities.ship(orderId);
        return "OK";
    }
}
```

**要点**：重试/超时/补偿全部通过 `ActivityOptions` 声明式配置，业务代码只写正向逻辑 + 补偿逻辑。这就是「框架替你解决重试/恢复/人审」的具体体现。

## 4. 深入 Airflow

### 4.1 四大核心

1. **DAG 声明式编排**：`task_a >> task_b` 表达依赖，清晰直观
2. **调度器（Scheduler）**：按 cron/依赖，持续触发该跑的任务
3. **执行器（Executor）**：LocalExecutor（单机）/ CeleryExecutor（分布式）/ KubernetesExecutor（容器化）
4. **回填（Backfill）**：补跑历史数据，数据工程刚需

### 4.2 典型 DAG（数据管道）

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def extract(**ctx): ...
def transform(**ctx): ...
def load(**ctx): ...

with DAG("etl_daily", schedule="@daily", start_date=datetime(2026, 1, 1)) as dag:
    e = PythonOperator(task_id="extract", python_callable=extract)
    t = PythonOperator(task_id="transform", python_callable=transform)
    l = PythonOperator(task_id="load", python_callable=load)

    e >> t >> l   # extract → transform → load
```

### 4.3 Airflow 的局限（选型必知）

- **非事件驱动**：靠轮询调度，不适合「来一个订单就触发一次」的实时场景（要实时得靠 Sensor 轮询，或换别的）
- **不是持久化执行**：Task 失败重跑，是从该 Task 重跑，不是「从断点续跑」，Task 内部状态不持久化
- **Task 粒度粗**：一个 Task 是个「算子」，不是「可恢复的步骤」
- **重跑可能重复**：需要自己保证幂等，引擎不提供 exactly-once

## 5. 一张表看清 Temporal vs Airflow

| 维度 | Temporal | Airflow |
|---|---|---|
| 目标 | 业务长流程可靠执行 | 数据管道定时调度 |
| 触发方式 | 事件驱动（随时起一个 workflow） | 时间驱动（cron 调度）+ 依赖 |
| 状态恢复 | **强持久化，断点恢复，exactly-once** | Task 级重跑，需自己幂等 |
| 补偿 | 原生 Saga | 无原生，靠 branch/callback 自己写 |
| 实时性 | 强（毫秒级启动） | 弱（调度轮询，秒到分钟级） |
| 长时单次流程 | 强项 | 弱项 |
| 批量/回填 | 弱 | **强（Backfill）** |
| 生态 | 微服务、分布式系统 | 数据工程、ML 平台 |
| 语言 | Go + 多语言 SDK | Python only |
| 学习曲线 | 中（确定性约束要理解） | 低（Python 直观） |

## 6. 什么时候用哪个（决策树）

```
流程是「事件驱动、单次长流程、要强恢复」？
├─ 是 → Temporal（订单/支付/审批/微服务编排/长时 Agent）
└─ 否 → 流程是「定时批量、依赖编排、数据管道」？
         ├─ 是 → Airflow（ETL/数仓/特征/报表/ML）
         └─ 否 → 简单流程，别上重型引擎（状态机+MQ+幂等，见36号）

特殊情况：
- Java 团队 + 微服务长流程 → Temporal（Java SDK）
- 数据团队 + 已有 Python 生态 → Airflow
- 既要数据管线又要业务长流程 → 可混用（各管各的）
```

## 7. 与 AI Agent 的关系（你的主线）

- **Temporal + LLM**：把「长时 Agent 任务」当持久化工作流跑——LLM 调用是 Activity，Agent 的决策路径是 Workflow，天然获得「恢复 + 重试 + 人审 + 审计」。这是生产级 Agent 的一个主流兜底方案（36 号笔记已提）。
- **Airflow + LLM**：批量场景（批量 embedding、批量摘要、批量评测），用 DAG 编排大批 LLM 调用。

**对你转型的启示**：如果以后要做「生产级 AI Agent 平台」，Temporal 是你值得优先吃透的——它把「持久化、重试、人审、恢复」四个能力（07 号路线图第 5 项）做得最彻底，而你 Java 背景能直接用它的 Java SDK。

## 8. 七个自检问题

1. 我的流程是「事件驱动的长流程」还是「定时批量的管道」？（决定 Temporal 还是 Airflow）
2. 需要 exactly-once / 断点恢复吗？（Temporal 强项，Airflow 做不到）
3. 我的 Task 要幂等吗？重跑会不会重复写数据？
4. Temporal 的 Workflow 里，有没有误用时间/随机数/IO？（确定性约束）
5. 我需要 Saga 补偿吗？Temporal 的 Saga 接口用了吗？
6. 是数据团队/纯 Python 栈吗？还是微服务/Java 团队？
7. 是不是简单流程，其实用状态机 + MQ 就够，不用上这两者？

## 9. 一句话总结

> **Temporal 是「会记性、会重试、会补偿的分布式函数」，用事件溯源 + 持久化实现 exactly-once 断点恢复，是微服务长流程的事实标准；Airflow 是「带依赖和时钟的批量调度器」，用 DAG 声明式编排数据管道，是数据工程的事实标准。前者重「状态恢复」，后者重「调度依赖」——选型就看你的流程是「事件驱动长流程」还是「定时批量管道」。**

## 相关笔记

- [36-distributed-workflow.md](36-distributed-workflow.md)：分布式工作流全景（本文是其中两大代表的详解）
- [07-java-to-ai-orchestrator.md](../ai/07-java-to-ai-orchestrator.md)：AI 操控者路线（第 5 项：Agent 运行时）
- [24-distributed-transaction.md](24-distributed-transaction.md)：Saga 补偿（Temporal 原生支持）
- [29-distributed-scheduler.md](29-distributed-scheduler.md)：任务调度（Airflow 是数据场景的调度）
- [30-distributed-observability.md](30-distributed-observability.md)：工作流可观测
