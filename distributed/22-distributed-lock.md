# 分布式锁方案与正确实现

> 覆盖：三大类方案完整对比、Redis 加解锁 / Redisson / ZooKeeper / 数据库乐观锁 四套可抄代码、失效场景与兜底、与 AI/Agent 工程的结合。
> 关联：08（幂等、超时、重试闸门）、09（数据库）、21（消息中间件）、11（K8s 选主）。

---

## 0. 一句话结论

- **够用就行（容忍极低概率失效）→ Redis 单实例 `SET NX PX` + 唯一 token + Lua 解锁**
- **要更强正确性、可重入、自动续期 → Redisson（红锁 RedLock 慎用）**
- **要「绝对」正确（资金、秒杀扣减、幂等）→ 别用锁，用数据库乐观锁 / 唯一约束 / 状态机 CAS，或 ZooKeeper / etcd**

反直觉但最重要的一条：**分布式锁只保证「同一时刻一个执行者」的互斥，锁本身不保证你后续操作正确。** 锁到期了任务还没做完，锁就失效、第二个人就进来了。所以核心永远是两个问题：

1. **锁的过期时间 vs 业务执行时间**（ttl 定短了会「锁提前失效」）；
2. **锁是不是真的互斥**（Redis 主从切换可能产生双锁）。

---

## 1. 三大类方案完整对比

| 维度 | Redis 单实例 | Redisson | ZooKeeper / etcd | 数据库乐观锁/唯一约束 |
|---|---|---|---|---|
| 一致性 | 弱（主从异步复制） | 弱（同左；红锁有争议） | 强（ZAB / Raft） | 强（ACID） |
| 正确性 | 低概率双锁 | 低概率双锁 | 严格互斥 | 严格（靠约束/CAS） |
| 可重入 | 需自己实现 | **内建** | 需自己实现 | 不适用 |
| 自动续期 | 无（要自己续） | **watchdog 内建** | 临时节点靠会话续 | 不适用 |
| 公平性 | 无 | 无（红锁无顺序） | **有（临时顺序节点 FIFO）** | 无 |
| 崩溃自动释放 | 靠 ttl | 靠 ttl/watchdog | **临时节点自动删** | 靠事务回滚/无锁语义 |
| 性能 | 极高 | 高 | 中（写走 Leader） | 低（DB 往返） |
| 运维复杂度 | 低 | 低 | 高 | 低（复用已有 DB） |
| 适用 | 一般互斥、防重、限流 | 需要可重入/续期/读写锁 | 公平锁、选主、严格互斥 | 资金、库存、幂等 |

---

## 2. 正确使用 Redis 锁的三个关键（最容易写错）

1. **加锁一个命令原子完成**：`SET key token NX PX 30000`（`SET` 带 `NX` 和 `PX` 是原子操作）。不要 `SETNX` 后再 `EXPIRE`——两步之间进程挂了，锁就永久存在。
2. **解锁必须校验 token**：用 Lua 只删「自己加的那把锁」，否则可能删掉别人的锁。
3. **ttl 必须 > 业务执行时间**，或用续期；否则任务没做完锁就失效。

### 2.1 Redis 加解锁（Jedis，可抄）

```java
// 加锁：唯一 token + NX + PX 一个原子命令
String token = UUID.randomUUID().toString();
Boolean ok = jedis.set(lockKey, token, SetParams.setParams().nx().px(30_000));
if (!Boolean.TRUE.equals(ok)) {
    throw new RuntimeException("获取锁失败");
}

// 解锁：Lua 原子校验并删除，只删自己的
String lua =
    "if redis.call('get',KEYS[1])==ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end";
Long released = (Long) jedis.eval(lua, List.of(lockKey), List.of(token));
```

### 2.2 带续期的增强版（看门狗思想，不依赖 Redisson）

```java
// 加锁后启动一个守护线程周期性续期；业务完成时停止并解锁
ScheduledExecutorService watchdog = Executors.newSingleThreadScheduledExecutor();
watchdog.scheduleAtFixedRate(() -> {
    // 仅当 token 仍是我时续期，避免给别人的锁续期
    jedis.eval("if redis.call('get',KEYS[1])==ARGV[1] then " +
               "return redis.call('pexpire',KEYS[1],ARGV[2]) else return 0 end",
               List.of(lockKey), List.of(token, "30000"));
}, 10, 10, TimeUnit.SECONDS);

try {
    doBusiness();          // 业务执行时间可超过 ttl
} finally {
    watchdog.shutdownNow();
    jedis.eval(lua, List.of(lockKey), List.of(token));  // 释放
}
```

> 说明：Redisson 的 watchdog 本质就是上面的逻辑，但处理了并发续期、锁重入、失效续约边界，生产建议直接用 Redisson 而非自造。

---

## 3. Redisson（可重入 + 自动续期 + 读写锁）

```java
RLock lock = redisson.getLock("order:1001");
// 可重入锁，watchdog 默认每 10s 续期到 30s，持有期间无需关心 ttl
lock.lock();                       // 阻塞获取，默认不设超时，看门狗自动续期
try {
    doBusiness();
} finally {
    if (lock.isHeldByCurrentThread()) lock.unlock();
}

// 带获取超时（防止无限阻塞）
if (lock.tryLock(3, 30, TimeUnit.SECONDS)) {   // 等待3s，锁30s(超过后看门狗续期)
    try { doBusiness(); } finally { lock.unlock(); }
}
```

- **`lock()` 不设租约时间**：Redisson 默认租约 30s，watchdog 每 10s 续期，进程不挂就一直持有 → 解决「业务时间 > ttl」。
- **`tryLock(wait, lease, unit)` 设了 lease**：看门狗不生效，到期不续（适合严格限时任务）。
- **红锁 `getRedLock(...)`：默认别用**。Kleppmann 论证其在节点时钟/GC 停顿下仍有漏洞，且引入多节点复杂度；普通互斥用单实例 + 主从已够，要强正确性上 ZK/etcd 或数据库。

---

## 4. ZooKeeper / etcd（严格互斥 + 公平 + 崩溃自动释放）

### 4.1 ZooKeeper 临时顺序节点（Curator 可抄）

```java
// InterProcessMutex：临时顺序节点 + watch 前一个节点，天然公平、崩溃自动释放
InterProcessMutex lock = new InterProcessMutex(client, "/locks/order-1001");
if (lock.acquire(3, TimeUnit.SECONDS)) {
    try {
        doBusiness();
    } finally {
        lock.release();
    }
}
```

原理：每个竞争者 `create -e -s /locks/order-1001/lock-` 得到递增序号；只有**序号最小**的持锁；其他人 watch 前一个节点，前一个删除（持锁者崩溃 → 临时节点自动删）后自己成为最小 → 获取。天然公平 + 崩溃安全，代价是写操作走 Leader、吞吐较低。

### 4.2 etcd（Raft，K8s 生态）

```java
// etcd v3：lease + txn 原子抢锁；Java 用 jetcd
Lease lease = client.getLeaseClient().grant(30).get();
ByteSequence key = ByteSequence.from("/locks/order-1001".getBytes());
Lock lock = new Lock(client, key, lease.getID());
lock.lock();                 // 内部用 txn 原子 compare-and-put
try { doBusiness(); } finally { lock.unlock(); }
```

etcd 的 `Campaign`/`Mutex`（concurrency 包）已封装好；K8s 内部常用 `Lease` 对象做选主/单实例调度。强一致（Raft）、有租约自动过期，但吞吐不如 Redis。

---

## 5. 数据库乐观锁 / 唯一约束（资金、库存、幂等的正确解）

### 5.1 乐观锁（版本号 CAS）

```sql
-- 库存扣减：只有 version 匹配才成功，失败重试
UPDATE stock
SET count = count - 1, version = version + 1
WHERE id = 1001 AND count > 0 AND version = ?;
-- 影响行数 = 0 说明版本已变或库存不足 → 重试 / 报错
```

```java
// MyBatis / JPA：返回更新行数判断是否抢到
int rows = mapper.decrease(1001, currentVersion);
if (rows == 0) throw new RetryableException("版本冲突，重试");
```

### 5.2 唯一约束去重（幂等）

```sql
CREATE UNIQUE INDEX uk_order_id ON orders(order_id);
-- 重复提交时第二个 INSERT 直接违反唯一约束 → 捕获后返回「已处理」
```

### 5.3 状态机 CAS（抢占一次）

```sql
-- 任务从 IDLE 抢到 RUNNING，只有第一个能成功
UPDATE task SET status='RUNNING', worker=? , heartbeat=NOW()
WHERE id=? AND status='IDLE';
```

**要点**：资金/库存/幂等场景，锁只是「串行化」手段，真正的正确性来自**数据库约束 + 事务 + CAS**；乐观锁冲突时指数退避重试，或用队列/唯一约束把「抢」变成「幂等落库」。

---

## 6. 失效场景与兜底

| 失效场景 | 后果 | 兜底 |
|---|---|---|
| **锁提前过期**（ttl < 业务时间） | 第二个人进来，双执行 | 续期(看门狗)；或 ttl 设足够大；或业务侧再加幂等 |
| **误删别人的锁**（未校验 token） | 并发互斥失效 | Lua 校验 token 后删 |
| **主从切换 / 脑裂** | 双锁 | 要强一致上 ZK/etcd；或「Redis 锁 + DB 唯一约束」双保险 |
| **进程崩溃未解锁** | 锁泄漏 / 永久阻塞 | 靠 ttl 过期 / ZK 临时节点自动删 / watchdog 停止 |
| **GC 停顿 / 时钟回拨** | 续期错乱、锁提前失效 | Redisson 红锁也不能根治；关键场景用数据库/etcd |
| **网络抖动 / 超时** | 误判加锁失败或重复加锁 | 幂等 token；重试带退避；失败可重入 |

**兜底原则**：**锁是「尽力而为」的并发控制，关键路径永远再叠一层幂等**（唯一约束、状态机、乐观锁），不要只靠锁保证资金与库存正确。

---

## 7. 选型速查

| 场景 | 推荐 |
|---|---|
| 一般互斥（防重复提交、防并发刷单），容忍极低概率失效 | Redis `SET NX PX` + token + Lua |
| 需可重入 / 读写锁 / 自动续期，已用 Redis | Redisson（默认别开红锁） |
| 公平锁、严格顺序、崩溃自动释放 | ZooKeeper 临时顺序节点 / etcd Mutex |
| 资金扣减、秒杀库存、幂等 | **不用锁**：乐观锁 + 唯一约束 + 状态机 CAS |
| K8s 内部选主 / 任务调度 | etcd lease 或 K8s Lease 对象 |

---

## 8. 结合 Java + AI/Agent 工程

| 场景 | 做法 |
|---|---|
| 多个 Agent worker 抢同一批任务 | 状态机 CAS（`WHERE status='IDLE'`）+ 乐观锁 + 心跳续约 |
| 同一用户重复触发 Agent 请求 | Redis `SET NX PX` 做「进行中」标记 + 幂等去重 |
| 定时任务多实例单执行 | `SET NX PX` 抢锁；K8s 用 Job / Leader 选举 |
| 限流 / 防抖 | Redis 锁 + 滑动窗口限流 |

**核心一致性（呼应 08 号笔记）**：Agent 长任务、工具调用、资金/库存场景，**锁只负责互斥，正确性靠幂等与状态机**——把「抢」变成「幂等落库」，而不是只依赖一把可能失效的锁。

---

## 9. 自检题

1. 为什么 `SETNX` + `EXPIRE` 分开两步是错的？正确写法是什么？
2. 解锁为什么要校验 token？不校验会发生什么？
3. 锁的 ttl 和业务执行时间的关系是什么？watchdog 解决了什么？
4. Redis 主从切换为什么可能产生「双锁」？RedLock 能根治吗？
5. ZooKeeper 临时顺序节点为什么「公平 + 崩溃自动释放」？代价是什么？
6. 资金扣减为什么应该用乐观锁 / 唯一约束，而不是分布式锁？
7. 锁、幂等、状态机三者各解决什么问题？为什么关键路径要「锁 + 幂等」叠加？

---

## 相关笔记

- [08-ai-production-code.md](../ai/08-ai-production-code.md)：幂等、超时、重试与生产闸门
- [09-database-catalog.md](../java/09-database-catalog.md)：乐观锁/唯一约束落在哪类库
- [21-mq-catalog.md](21-mq-catalog.md)：消息队列的幂等消费与分布式锁配合
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：K8s Lease 选主
