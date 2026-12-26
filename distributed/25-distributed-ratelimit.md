# 25. 分布式限流技术栈与方案

> 一句话：**限流解决「在系统能力边界处，把请求量控制在能承受的范围，保护后端不被流量打垮」的问题。** 核心是三种算法 + 单机/分布式两个维度的取舍。分布式限流的关键难点是「多实例共享同一个计数器」，需要集中式存储。

---

## 0. 先分清两个维度

| 维度 | 说明 | 代表 |
|---|---|---|
| **单机限流** | 进程内计数，只对单个实例生效 | Guava RateLimiter、Semaphore、Atomic 计数器 |
| **分布式限流** | 多实例共享计数，需集中存储 | Redis + Lua、Sentinel 集群、网关层 |

**关键认识**：单机限流 N，N 个实例加起来就是 N×N 的总流量，所以集群场景必须用**分布式限流**，或在入口（网关/Nginx）统一限流。

---

## 一、三种核心算法

### 1. 固定窗口（Fixed Window）
时间切成固定区间（如 1s），窗口内计数，超阈值拒绝。
- **优点**：实现最简单。
- **缺点**：**临界突发**——上一秒末和下一秒初各来一批，1s 内实际放过了 2 倍阈值。

### 2. 滑动窗口（Sliding Window）
窗口随时间滑动，统计任意连续时间内的请求数。
- **优点**：精确，无临界突发。
- **缺点**：要记录每个请求时间戳，内存开销大。可用「滑动窗口计数」折中（把窗口切 N 个小格）。

### 3. 令牌桶（Token Bucket）/ 漏桶（Leaky Bucket）
- **令牌桶**：固定速率放令牌，请求拿令牌才放行，**可容忍突发**（桶未空时可一次拿多个令牌）。
- **漏桶**：请求进桶，固定速率流出，**强制平滑**（不能突发）。

令牌桶是 Guava RateLimiter 和大多数网关的默认，兼顾平滑 + 允许有限突发。

---

## 二、Redis Lua 完整可抄代码

### ① 固定窗口（原子：INCR + EXPIRE 一个脚本）

```lua
-- KEYS[1]=限流key  ARGV[1]=阈值  ARGV[2]=窗口秒
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[2])   -- 首次设置过期
end
if current > tonumber(ARGV[1]) then
    return 0   -- 超限
end
return 1
```

### ② 滑动窗口（ZSET 记录时间戳，精确版）

```lua
-- KEYS[1]=限流key  ARGV[1]=窗口毫秒  ARGV[2]=阈值  ARGV[3]=当前毫秒
local key = KEYS[1]
local window = tonumber(ARGV[1])
local limit = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local start = now - window

redis.call('ZREMRANGEBYSCORE', key, 0, start)   -- 删除窗口外的旧记录
local count = redis.call('ZCARD', key)
if count < limit then
    redis.call('ZADD', key, now, now)          -- 用时间戳作 member
    redis.call('PEXPIRE', key, window)
    return 1
end
return 0
```

> 内存优化：member 用时间戳 + 随机后缀（或 worker 标识）避免同毫秒覆盖；也可以用「滑动窗口计数」（固定 N 个小格子 + 加权）折中省内存。

### ③ 令牌桶（Hash 存 tokens + lastTime）

```lua
-- KEYS[1]=tokens_key  KEYS[2]=timestamp_key
-- ARGV[1]=rate(每秒补充)  ARGV[2]=capacity(容量)  ARGV[3]=now(秒)  ARGV[4]=requested(请求令牌数)
local tokens_key = KEYS[1]
local timestamp_key = KEYS[2]
local rate = tonumber(ARGV[1])
local capacity = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

local last_tokens = tonumber(redis.call('GET', tokens_key) or capacity)
local last_refreshed = tonumber(redis.call('GET', timestamp_key) or now)

local delta = math.max(0, now - last_refreshed)
local filled = math.min(capacity, last_tokens + (delta * rate))
local allowed = filled >= requested
local new_tokens = filled
if allowed then
    new_tokens = filled - requested
end
redis.call('SET', tokens_key, new_tokens)
redis.call('SET', timestamp_key, now)
redis.call('EXPIRE', tokens_key, 10)
redis.call('EXPIRE', timestamp_key, 10)
return allowed and 1 or 0
```

### ④ 漏桶（Hash 存水位 + lastTime）

```lua
-- 固定速率流出，请求先入桶，桶满拒绝
local key = KEYS[1]
local rate = tonumber(ARGV[1])       -- 每秒流出
local capacity = tonumber(ARGV[2])   -- 桶容量
local now = tonumber(ARGV[3])

local water = tonumber(redis.call('GET', key .. ':water') or 0)
local last = tonumber(redis.call('GET', key .. ':last') or now)

local leaked = (now - last) * rate   -- 这段时间流出的量
local water = math.max(0, water - leaked)
if water < capacity then
    redis.call('SET', key .. ':water', water + 1)
    redis.call('SET', key .. ':last', now)
    redis.call('EXPIRE', key .. ':water', 10)
    redis.call('EXPIRE', key .. ':last', 10)
    return 1
end
return 0
```

---

## 三、Java 侧四种接法

### ① Guava RateLimiter（单机令牌桶）

```java
RateLimiter limiter = RateLimiter.create(100.0);   // 每秒 100 个令牌
if (limiter.tryAcquire(1, TimeUnit.SECONDS)) {     // 尝试拿令牌，等最多 1s
    // 放行
} else {
    // 拒绝/降级
}
```

### ② Redisson RRateLimiter（分布式令牌桶）

```java
RRateLimiter limiter = redisson.getRateLimiter("order:limit");
limiter.trySetRate(RateType.OVERALL, 100, 1, RateIntervalUnit.SECONDS);
if (limiter.tryAcquire()) {
    // 放行
}
```

### ③ Sentinel（滑动窗口 + 集群流控 + 熔断降级）

```java
// 代码埋点
try (Entry entry = SphU.entry("orderResource")) {
    // 业务
} catch (BlockException e) {
    // 被限流/熔断，走降级
}
```

```yaml
# 用 Sentinel Dashboard 或配置规则：QPS 阈值、集群流控、热点参数限流、熔断降级
```

### ④ Spring Cloud Gateway（网关统一限流）

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100     # 每秒补充
                redis-rate-limiter.burstCapacity: 200     # 突发容量
                key-resolver: "#{@ipKeyResolver}"         # 按 IP 或用户限流
```

---

## 四、限流·熔断·降级三者一体（完整高可用）

限流只是「拒绝多余请求」，还要配套：

| 机制 | 作用 | 触发时机 | 代表 |
|---|---|---|---|
| **限流** | 挡在入口，拒绝超量请求 | 流量超过阈值 | Nginx/Gateway/Sentinel/Redis |
| **熔断** | 下游故障时快速失败，防雪崩 | 下游错误率/时延超阈值 | Resilience4j、Sentinel |
| **降级** | 被限流/熔断后返回兜底结果 | 不可用时 | 缓存、默认值、排队页 |

**原则**：限流在入口挡，熔断在依赖侧挡，降级保证「有东西可回」。三者组合才是完整的高可用；「排队/背压」（Semaphore、MQ 削峰）是第四种，配合 21 号笔记的消息中间件。

---

## 五、选型速查

| 场景 | 推荐 |
|---|---|
| 单机、简单、快速 | Guava RateLimiter |
| 微服务统一入口 | Spring Cloud Gateway + Redis |
| 熔断降级 + 集群流控 + 热点参数 | Sentinel |
| 分布式令牌桶，已用 Redis/Redisson | Redisson RRateLimiter |
| 轻量、与 Resilience4j 体系一致 | Resilience4j |
| 传统 Nginx 反代 | Nginx limit_req |
| 自研、要精确控制语义 | Redis + Lua |

---

## 六、分布式限流的三个坑

1. **Redis 主从不一致**：限流计数器主从异步复制可能丢计数，限流偏松。**可接受**（限流是「尽力而为」的保护，不是精确计费）；要精确用单机内存或接受误差。
2. **Lua 脚本必须原子**：`INCR` + `EXPIRE` 写在一个 Lua 里；分开写两步之间挂了 key 就不过期，永久限流。
3. **粒度要分层**：全局限流、按用户、按 IP、按接口，粒度不同 key 不同，别混在一个计数器。

---

## 七、AI / LLM 限流落点

- **LLM API 限流**：模型服务有 TPM/RPM 配额，用令牌桶对调用方限流（Redisson RRateLimiter / Sentinel），防止超配额被拒或成本失控。
- **Agent 工具调用限流**：防止 Agent 循环无限调用工具，用计数器限制每步/每次任务最大工具调用次数（呼应 02 号笔记的 `max_steps`）。
- **RAG 检索限流**：向量库并发保护。
- **网关统一限流**：模型网关做统一入口，LiteLLM Proxy + 网关限流（呼应 16 号笔记）。

---

## 八、自检题

1. 固定窗口的「临界突发」是什么？滑动窗口如何解决？
2. 令牌桶和漏桶的本质区别？为什么网关默认用令牌桶？
3. 固定窗口 Redis Lua 为什么要把 INCR 和 EXPIRE 写在一个脚本里？
4. 单机限流 N 和分布式限流 N 有什么区别？集群为什么必须分布式？
5. 限流、熔断、降级三者各自解决什么问题？为什么缺一不可？
6. 滑动窗口 ZSET 实现的 member 用什么？为什么不能直接用时间戳？
7. Redisson RRateLimiter 的 RateType.OVERALL 和 PER_CLIENT 区别？
8. 给 LLM 调用做限流，粒度应该怎么设计（全局/用户/模型）？

---

## 相关笔记

- [22-distributed-lock.md](22-distributed-lock.md)：同样基于 Redis + Lua 原子性（锁与限流是姊妹模式）
- [21-mq-catalog.md](21-mq-catalog.md)：排队/削峰（背压的另一种实现）
- [24-distributed-transaction.md](24-distributed-transaction.md)：分布式一致性脉络的一部分
- [16-python-java-ai-stack-map.md](../java/16-python-java-ai-stack-map.md)：模型网关（LiteLLM）统一入口
