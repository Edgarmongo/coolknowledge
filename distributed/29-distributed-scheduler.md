# 29. 分布式任务调度方案

> 一句话：**分布式任务调度解决「定时任务在多实例下如何保证不重复执行、支持分片、支持失败重试、支持动态调度」的问题。** 单机的 `@Scheduled`/cron 在多实例部署时每个实例都会跑一遍，必然重复执行。

---

## 0. 核心问题

| 问题 | 说明 |
|---|---|
| 不重复执行 | 多实例下同一任务只跑一次 |
| 分片 | 大任务拆到多实例并行 |
| 失败重试 | 任务失败自动重试、告警 |
| 动态调度 | 不重启就改 cron 表达式 |
| 高可用 | 调度器挂了不丢任务 |
| 任务可视化 | 看执行历史、日志、状态 |

---

## 一、主流方案对比

| 方案 | 类型 | 特点 | 适用 |
|---|---|---|---|
| **XXL-JOB** | 中心化调度 | 国内最流行，轻量、可视化、分片/路由/失败重试齐全 | 中小团队首选 |
| **Elastic-Job** | 去中心化调度 | 基于 ZooKeeper，分片灵活，作业弹性伸缩 | 要 ZK、强分片 |
| **Quartz** | 库表持久化调度 | 老牌，支持集群（数据库锁），但功能相对原始 | 传统 Java 项目 |
| **Spring @Scheduled + 锁** | 代码内 + 分布式锁 | 最简单，用 22 号笔记的锁保证单实例执行 | 极简单场景 |
| **PowerJob** | 新一代中心化 | 分布式计算 + 调度一体，支持 MapReduce 分片 | 要计算型任务 |
| **K8s CronJob** | 云原生 | 无状态定时任务，K8s 保证单实例 | 已在 K8s（呼应 11） |
| **Temporal** | 工作流调度 | 强韧长任务、自动重试恢复 | Agent 长任务（呼应 24） |

---

## 二、各方案要点

### 1. XXL-JOB（国内事实标准）

- **架构**：调度中心（admin，可视化）+ 执行器（executor，业务侧注册）。
- **特性**：cron 在线编辑、分片广播、路由策略（轮询/故障转移/一致性哈希）、失败重试、任务依赖、告警、GLUE（在线写代码）。
- **原理**：调度中心把任务分发给执行器，通过「分片参数 + 路由策略」保证不重复。

```java
@XxlJob("orderSyncJob")
public void syncOrder() {
    // 拿到分片参数
    int shardIndex = XxlJobHelper.getShardIndex();
    int shardTotal = XxlJobHelper.getShardTotal();
    // 每个实例只处理自己的分片数据
    List<Order> orders = orderMapper.selectByShard(shardIndex, shardTotal);
    // ...
}
```

### 2. Elastic-Job（去中心化，ZK）

- **原理**：所有实例通过 ZooKeeper 注册，ZK 选举 + 分片，无中心调度节点（高可用）。
- **分片**：`分片项`动态分配到各实例，实例增减自动 rebalance。
- **缺点**：依赖 ZK，运维重一些；近年维护放缓。

### 3. Spring @Scheduled + 分布式锁（最小方案）

```java
@Scheduled(cron = "0 0 2 * * ?")
public void dailyReport() {
    String token = UUID.randomUUID().toString();
    // 用 22 号笔记的 SET NX PX 抢锁，抢到才执行
    boolean got = redis.setIfAbsent("report:lock", token, 30, TimeUnit.SECONDS);
    if (!got) return;   // 别的实例在跑
    try {
        doReport();
    } finally {
        // Lua 校验 token 解锁
        unlock("report:lock", token);
    }
}
```

- **优点**：零依赖，复用现有 Redis。
- **缺点**：无分片、无重试、无可视化，适合极简单场景。

### 4. K8s CronJob（云原生）

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: report:latest
```

- K8s 保证同一时刻只创建一个 Job（不重复），失败按 `restartPolicy` 重试（呼应 11 号笔记）。

---

## 三、选型速查

| 场景 | 首选 |
|---|---|
| 中小团队、要可视化、分片、重试 | XXL-JOB |
| 要强分片、ZK 环境 | Elastic-Job |
| 极简单、已有 Redis | @Scheduled + 分布式锁 |
| 已在 K8s、无状态定时任务 | K8s CronJob |
| 传统 Java 项目 | Quartz（集群模式） |
| 计算型/MapReduce 分片 | PowerJob |
| Agent 长任务编排 | Temporal（呼应 24） |

---

## 四、关键坑与原则

1. **多实例重复执行**：单机 cron 上多实例，必须上「锁/中心调度/K8s Job」之一，否则任务重复跑。
2. **任务幂等**：即使调度层防重，业务也要幂等（呼应 22/24），因为重试会重复触发。
3. **分片要正确路由**：分片任务每个实例只处理自己的片段，避免全量重复。
4. **失败告警**：任务静默失败最危险，必须配告警。

---

## 五、AI/Agent 落点

- **异步 Agent 任务调度**：定时触发 Agent 任务（如每日摘要、批量评测），用 XXL-JOB 或 K8s CronJob。
- **Agent 长任务重试恢复**：Temporal 自动重试（呼应 24）。
- **多 worker 分片处理**：`task_worker.py` 的状态机 CAS + 心跳，本质就是「去中心化任务调度」的最小实现。

---

## 相关笔记

- [22-distributed-lock.md](22-distributed-lock.md)：@Scheduled + 锁的最小方案
- [24-distributed-transaction.md](24-distributed-transaction.md)：Temporal 长任务
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：K8s CronJob
- [28-distributed-id.md](28-distributed-id.md)：任务 ID 生成
