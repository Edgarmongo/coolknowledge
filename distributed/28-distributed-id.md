# 28. 分布式 ID 生成方案

> 一句话：**分布式 ID 解决「多实例并发生成主键，如何保证全局唯一、且尽量有序、高性能」的问题。** 单机自增 `AUTO_INCREMENT` 在分库分表后必然冲突，需要全局唯一 ID 方案。

---

## 0. 一个好的分布式 ID 的五个要求

| 要求 | 含义 |
|---|---|
| 全局唯一 | 跨机器、跨库不重复（硬要求） |
| 趋势递增 | 便于索引、分页（最好单调递增，至少趋势递增） |
| 单调递增 | 严格递增才能用 ID 当排序键 |
| 信息安全 | 不暴露业务量（连续自增会泄露订单量） |
| 高性能/低延迟 | 生成 ID 不能成为瓶颈 |

---

## 一、主流方案对比

| 方案 | 全局唯一 | 趋势递增 | 单调 | 安全 | 性能 | 依赖 | 适用 |
|---|---|---|---|---|---|---|---|
| **UUID** | ✅ | ❌ 随机 | ❌ | ✅ | 高 | 无 | 非主键、日志、traceId |
| **数据库自增** | ✅ | ✅ | ✅ | ❌ 泄露量 | 中 | DB | 单库/少量分片 |
| **数据库号段模式** | ✅ | ✅ | ✅ | ❌ | 高 | DB | 主流分库分表 |
| **Redis INCR** | ✅ | ✅ | ✅ | ❌ | 高 | Redis | 需 Redis 环境 |
| **雪花算法 Snowflake** | ✅ | ✅ | ✅ | ✅ | 极高 | 无（依赖时钟） | 主流、高并发 |
| **美团 Leaf** | ✅ | ✅ | ✅ | 可选 | 极高 | DB/ZK | 生产级封装 |

---

## 二、各方案详解

### 1. UUID

```java
String id = UUID.randomUUID().toString();  // 32 位 + 4 个连字符
```

- **缺点**：随机无序 → B+ 树索引频繁分裂、页分裂严重；字符串占空间大。
- **适用**：非主键场景（日志 id、traceId、临时标识），或改用有序变体 `UUID v7`（时间前缀 + 随机）。

### 2. 数据库自增（单库够用）

```sql
CREATE TABLE t (id BIGINT AUTO_INCREMENT PRIMARY KEY, ...);
```

- 简单，但**分库分表后各库各自自增 → 冲突**，且暴露业务量。

### 3. 数据库号段模式（Leaf-segment，最实用）

每次从数据库批量取一段号段（如 1000 个），内存里用，用完再取。**减少 DB 访问频率**，性能高。

```sql
-- 号段表
CREATE TABLE id_allocator (
  biz_tag VARCHAR(32) PRIMARY KEY,   -- 业务标识
  max_id  BIGINT NOT NULL,           -- 已分配的最大 id
  step    INT NOT NULL               -- 每次取的号段长度
);
```

```java
// 取号段：UPDATE ... SET max_id = max_id + step，返回旧值作为起点
// 然后本地从 start 到 start+step 递增发号，用完再取
```

- **优点**：性能高、趋势递增、DB 故障影响小（号段缓存兜底）。
- **缺点**：仍是 DB 依赖；段内 ID 可能不连续（服务重启丢弃剩余号段），但「趋势递增」够用。

### 4. Redis INCR

```java
long id = redis.incr("order:id");  // 原子自增，天然全局唯一 + 单调
```

- **优点**：极简单、单调递增。
- **缺点**：依赖 Redis 持久化（RDB/AOF 丢失可能回退）；不适合大数据量主键。

### 5. 雪花算法 Snowflake（最主流）

64 位长整型，按位拆分：

```
1bit(符号,固定0) | 41bit(毫秒时间戳) | 10bit(机器ID) | 12bit(序列号)
```

- **41bit 时间戳**：可表示约 69 年（从自定义纪元起算）。
- **10bit 机器 ID**：最多 1024 个节点（分 datacenter + worker，或纯 worker）。
- **12bit 序列号**：同一毫秒内最多 4096 个 ID。

```java
public class SnowflakeIdWorker {
    private final long workerId;          // 机器 ID
    private final long epoch = 1577808000000L;  // 自定义纪元 2020-01-01
    private final long workerIdBits = 10L;
    private final long sequenceBits = 12L;
    private final long maxWorkerId = -1L ^ (-1L << workerIdBits);
    private final long sequenceMask = -1L ^ (-1L << sequenceBits);
    private long sequence = 0L;
    private long lastTimestamp = -1L;

    public synchronized long nextId() {
        long timestamp = System.currentTimeMillis();
        if (timestamp < lastTimestamp) {      // 时钟回拨
            throw new RuntimeException("Clock moved backwards");
        }
        if (timestamp == lastTimestamp) {
            sequence = (sequence + 1) & sequenceMask;
            if (sequence == 0) {              // 本毫秒用完，等下一毫秒
                timestamp = tilNextMillis(lastTimestamp);
            }
        } else {
            sequence = 0L;
        }
        lastTimestamp = timestamp;
        return ((timestamp - epoch) << (workerIdBits + sequenceBits))
             | (workerId << sequenceBits)
             | sequence;
    }
}
```

**核心坑：时钟回拨**。雪花算法依赖机器时钟单调，NTP 校时导致时钟回拨会产生重复 ID。应对：
- 回拨小（< 5ms）→ 等待追上；
- 回拨大 → 抛异常拒绝，或改用「上次时间戳 + 1」继续发。

### 6. 美团 Leaf（生产级封装）

- **Leaf-segment**：号段模式（对应方案 3）。
- **Leaf-snowflake**：雪花 + ZooKeeper 动态分配 workerId，解决机器 ID 手动配置问题。

---

## 三、选型速查

| 场景 | 首选 |
|---|---|
| 分库分表主键、高并发 | 雪花算法（或 Leaf-snowflake） |
| 需要严格单调递增、能接受 DB 依赖 | 数据库号段模式（Leaf-segment） |
| 日志/traceId/非主键 | UUID（或 UUID v7） |
| 已有 Redis、量不大 | Redis INCR |
| 单库 | 数据库自增即可 |

---

## 四、关键坑与原则

1. **ID 与索引**：随机 UUID 会打散 B+ 树，导致页分裂，主键尽量用趋势递增 ID。
2. **时钟回拨**：雪花算法必须处理，否则重复 ID 是灾难。
3. **不要用 ID 当排序键时要求绝对单调**：号段模式段内会跳号，只保证「趋势递增」。
4. **信息安全**：连续自增泄露业务量，敏感场景用雪花或加扰。

---

## 五、AI/Agent 落点

- **Agent 任务 ID**：异步 Agent 任务的唯一标识，用雪花算法（`task_worker.py` 的任务表可用）。
- **traceId / spanId**：Agent 可观测的链路 ID，用 UUID 或雪花。
- **幂等键**：分布式事务/消息消费的幂等键，常复用业务 ID（呼应 22/24 号笔记）。

---

## 相关笔记

- [22-distributed-lock.md](22-distributed-lock.md)：ID 与幂等键的关系
- [24-distributed-transaction.md](24-distributed-transaction.md)：事务消息的幂等键
- [09-database-catalog.md](../java/09-database-catalog.md)：分库分表的 ID 前提
