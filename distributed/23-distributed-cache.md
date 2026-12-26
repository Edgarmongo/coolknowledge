# 分布式缓存技术栈与方案

> 覆盖：技术栈分层、缓存穿透/击穿/雪崩的代码级方案、Cache-Aside/延时双删/Canal 三套一致性实现、Spring Cache/Redisson 接法、AI 语义缓存落点。
> 关联：09（数据库）、21（消息中间件）、22（分布式锁）、08（幂等/超时/重试闸门）。

---

## 0. 一句话结论

- **应用内缓存**：Caffeine（进程内，最快，单实例有效）。
- **集中式缓存**：Redis（事实标准，覆盖 90% 场景）。
- **多级缓存**：Caffeine + Redis 二级（兼顾延迟与一致性）。
- **一致性难题**：穿透/击穿/雪崩/双写，靠「Cache-Aside + 空值/互斥/过期抖动 + 延时双删/Canal」解决。

**核心认识**：缓存不是「把数据再存一份」，而是「用一致性换性能」的权衡。每加一层缓存就多一层「DB 与缓存不同步」的风险，所以方案重点永远是「什么时候失效、怎么保证最终一致」，而不是「怎么存」。

---

## 1. 技术栈分层

| 层 | 代表 | 定位 |
|---|---|---|
| 应用内缓存 | Caffeine、Guava Cache、Ehcache、Spring Cache 抽象 | 单机最快，命中无网络开销 |
| 集中式 KV 缓存 | **Redis**、Memcached、KeyDB、Valkey | 分布式共享缓存，事实标准 |
| 多级缓存 | Caffeine + Redis 二级、JetCache、热 key 本地缓存 | 兼顾延迟与一致性 |
| 专用/云托管 | Redis Cluster、云 Redis（腾讯/阿里/AWS ElastiCache）、Tendis/Codis | 高可用与水平扩展 |

**主流清单**：

| 方案 | 类型 | 特点 / 适用 |
|---|---|---|
| Redis | 集中式 KV | string/hash/list/set/zset + 持久化 + 锁 + Stream + 向量(Redis Stack) |
| Memcached | 集中式 KV | 纯内存、极简、多线程；无丰富结构，老项目 |
| KeyDB | Redis 兼容 | 多线程版 Redis，吞吐更高 |
| Valkey | Redis 兼容 | Redis 换许可证后的 Linux 基金会分支，社区主推替代 |
| Caffeine | 应用内 | JVM 本地缓存，W-TinyLFU 淘汰，Spring Boot 默认 |
| Guava Cache / Ehcache | 应用内 | 老牌；Ehcache 支持分布式 |
| JetCache | 多级 | 阿里开源，本地+远程二级注解式接入，自动刷新 |
| Redis Cluster / 云托管 | 高可用 | 分片 + 主从 + 哨兵；云上免运维 |

---

## 2. 缓存三大经典问题（代码级方案）

### 2.1 缓存穿透（查不存在的 key，直接打 DB）

```java
// 方案A：空值缓存（短过期）
public User getUser(String id) {
    User u = redis.get("user:" + id);
    if (u != null) return u;
    if (redis.hasKey("user:" + id + ":null")) return null;  // 空值标记
    u = db.findById(id);
    if (u == null) {
        redis.set("user:" + id + ":null", "1", Duration.ofMinutes(2)); // 空值短缓存
        return null;
    }
    redis.set("user:" + id, u, Duration.ofMinutes(30));
    return u;
}
```

```java
// 方案B：布隆过滤器前置拦截（适合大量非法 id）
// 用 Redisson 的 RBloomFilter 或 Guava BloomFilter 预先标记所有合法 id
RBloomFilter<String> filter = redisson.getBloomFilter("user:ids");
filter.tryInit(1_000_000L, 0.01);      // 容量 100 万，误判率 1%
public User getUser(String id) {
    if (!filter.contains(id)) return null;   // 一定不存在的直接拦截
    // ... 再走 Cache-Aside
}
```

**要点**：穿透的本质是「缓存和 DB 都没有」，所以要「让不存在也有个缓存标记」（空值缓存）或「在缓存前再挡一层」（布隆过滤器）。

### 2.2 缓存击穿（热 key 过期瞬间，大量请求打 DB）

```java
// 方案A：互斥锁，只放一个去查库（复用 22 号笔记的分布式锁思想）
public User getUser(String id) {
    User u = redis.get("user:" + id);
    if (u != null) return u;
    String lockKey = "lock:user:" + id;
    String token = UUID.randomUUID().toString();
    try {
        if (redis.set(lockKey, token, SetParams.setParams().nx().px(10_000))) {
            u = db.findById(id);                          // 只有抢到锁的查库
            if (u != null) redis.set("user:" + id, u, Duration.ofMinutes(30));
            return u;
        }
        Thread.sleep(50);                                 // 没抢到，稍等重试
        return getUser(id);
    } finally {
        redis.eval("if redis.call('get',KEYS[1])==ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end",
                   List.of(lockKey), List.of(token));
    }
}
```

```java
// 方案B：逻辑过期（不设物理过期，value 里带过期时间，异步重建）
// 结构：{data, expireAt}；读到时若 expireAt < now，返回旧值 + 异步刷新
// 好处：热 key 永不过期，不会击穿；坏处：短暂返回旧数据
public User getUser(String id) {
    CacheEntry e = redis.get("user:" + id);
    if (e == null) { e = loadFromDb(id); return e.data; }
    if (e.expireAt < System.currentTimeMillis()) {
        asyncRefresh(id);         // 异步重建，不阻塞
    }
    return e.data;                // 先返回旧值
}
```

**要点**：击穿的本质是「热点集中在同一刻过期」，所以要么「只放一个去查」（互斥锁），要么「不设物理过期」（逻辑过期）。

### 2.3 缓存雪崩（大量 key 同一时间过期）

```java
// 方案A：过期时间加随机抖动
int ttl = 30 * 60 + ThreadLocalRandom.current().nextInt(300);  // 30min ± 5min
redis.set(key, value, Duration.ofSeconds(ttl));

// 方案B：多级缓存兜底（本地缓存扛过 DB 恢复期）
// 方案C：限流 + 降级（网关/服务层对 DB 做限流，超限返回兜底值或熔断）
```

**要点**：雪崩的本质是「过期时间撞在一起」，核心是「打散过期时间」+「兜底」。

---

## 3. 缓存一致性（最难的部分）

### 3.1 Cache-Aside（旁路缓存，最常用）

```java
// 读：先缓存，未命中查 DB 再回填
public User getUser(String id) {
    User u = redis.get("user:" + id);
    if (u == null) { u = db.findById(id); redis.set("user:" + id, u, ttl); }
    return u;
}
// 写：先更 DB，再删缓存（顺序不能反）
public void updateUser(User u) {
    db.update(u);               // 1) 先更 DB
    redis.del("user:" + u.id);  // 2) 再删缓存（删比改安全，幂等）
}
```

**原则**：
- **先更 DB 再删缓存**，不要反过来（先删缓存再更 DB，并发时易被旧数据回填成脏数据）。
- **删缓存**而非「改缓存」：删是幂等的，改要算增量、易错。

### 3.2 延时双删（应对「删早了被旧数据回填」的并发窗口）

```java
public void updateUser(User u) {
    db.update(u);
    redis.del("user:" + u.id);
    // 延迟再删一次，兜住「并发读把旧值写回」的窗口
    scheduledExecutor.schedule(() -> redis.del("user:" + u.id), 500, TimeUnit.MILLISECONDS);
}
```

### 3.3 Canal / 订阅 binlog 异步更新（最终一致、解耦业务代码）

```
MySQL 写入 → binlog → Canal 订阅 → 解析变更 → 异步刷新/删除 Redis
```

- 优点：业务代码不用到处写缓存逻辑，一致性收敛到一个管道。
- 缺点：多一个组件、有延迟（最终一致，非强一致）；适用「读多写少、容忍短暂不一致」的场景。
- 类似工具：Canal、Debezium、Flink CDC。

**结论**：资金/库存等强一致场景**别用缓存做主存储**，用 DB + 版本号；缓存只做读加速、容忍短暂不一致。

---

## 4. Spring Cache / Redisson 接法

### 4.1 Spring Cache 抽象 + Caffeine/Redis

```java
@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager m = new CaffeineCacheManager();
        m.setCaffeine(Caffeine.newBuilder().maximumSize(10_000).expireAfterWrite(30, TimeUnit.MINUTES));
        return m;
    }
}

@Service
public class UserService {
    @Cacheable(value = "user", key = "#id")
    public User getUser(String id) { return db.findById(id); }

    @CacheEvict(value = "user", key = "#user.id")   // 更新时删缓存
    public void updateUser(User user) { db.update(user); }
}
```

### 4.2 Spring Data Redis（RedisTemplate / StringRedisTemplate）

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST}
      port: 6379
      lettuce:              # 连接池（Lettuce，生产默认）
        pool:
          max-active: 16
          max-idle: 8
```

```java
@Autowired StringRedisTemplate redis;
redis.opsForValue().set("k", "v", Duration.ofMinutes(30));
String v = redis.opsForValue().get("k");
```

### 4.3 Redisson（锁 + 布隆过滤器 + 分布式对象）

```java
// 分布式锁（见 22 号笔记）
RLock lock = redisson.getLock("order:1001");
// 布隆过滤器（穿透拦截）
RBloomFilter<String> bf = redisson.getBloomFilter("user:ids");
// 原子计数器 / 限流
RAtomicLong counter = redisson.getAtomicLong("req:cnt");
```

---

## 5. 选型速查

| 场景 | 推荐 |
|---|---|
| 一般业务缓存、会话、计数、排行榜、锁、消息 | Redis |
| 热点数据、极低延迟、单实例内 | Caffeine 本地缓存 |
| 既要低延迟又要共享 | Caffeine + Redis 二级（JetCache） |
| 大量「查不到」的非法 key | Redis + 布隆过滤器 |
| 强一致（资金、库存） | **别用缓存做主存储**，DB + 版本号，缓存只读加速 |
| 已在云上 | 云托管 Redis |

---

## 6. AI / Agent 工程落点

| 场景 | 做法 |
|---|---|
| 模型/Agent 结果缓存 | 相同 prompt+参数缓存推理结果（**语义缓存**：对相似 prompt 命中近似结果），省 token 与延迟 |
| RAG 检索缓存 | 向量检索、文档解析结果缓存；热文档本地缓存 |
| 限流/计数器 | Redis 做 token 限流、调用计数、配额 |
| 幂等/去重 | Redis `SET NX` 做「进行中」标记（呼应 22 号笔记） |
| 会话/上下文缓存 | 多轮 Agent 会话状态、上下文快照（TTL 控制内存） |

**语义缓存（AI 特有）**：传统缓存按 key 精确匹配，语义缓存对「语义相近」的 query 也能命中——用 embedding 相似度阈值判断是否复用上次结果，配合 Redis Stack 的向量检索实现。适合「重复问题多、推理贵」的客服/问答 Agent。

---

## 7. 自检题

1. 缓存穿透 / 击穿 / 雪崩分别是什么现象？各用什么方案？
2. Cache-Aside 的读写顺序为什么是「先更 DB 再删缓存」？
3. 为什么「删缓存」比「改缓存」安全？
4. 延时双删解决什么并发窗口？和 Canal 相比各自的取舍？
5. 逻辑过期 vs 互斥锁，处理热 key 击穿时怎么选？
6. 资金/库存为什么不能用缓存做主存储？
7. 语义缓存和传统缓存的核心区别是什么？适合什么场景？

---

## 相关笔记

- [09-database-catalog.md](../java/09-database-catalog.md)：缓存与 DB 的边界、Redis 定位
- [22-distributed-lock.md](22-distributed-lock.md)：Redis 锁、布隆过滤器、幂等
- [21-mq-catalog.md](21-mq-catalog.md)：Canal/binlog 异步一致性
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：幂等、降级、熔断闸门
