# 18 · JDK 25 容器与启动参数基线

> 一句话：**容器里不要写死 `-Xmx`，交给 JVM 的容器感知去算，并把堆上限从默认的 25% 调到 75%；其余三件事——GC 选型、jlink 裁剪、Actuator 探针对应——都围绕这条基线服务。**
>
> 适用：JDK 25 LTS（Temurin / Corretto / Oracle JDK 25 均可）+ Spring Boot 4 + Kubernetes。截至 2026-12。

---

## 0. 四条原则（先记这个，再看参数）

1. **让 JVM 读容器限制，而不是人拍一个 `-Xmx`**：`-XX:+UseContainerSupport` 默认开启，JDK 25 在 cgroup v2 下直接读 `/sys/fs/cgroup`。写死 `-Xmx` 会导致改大限制不生效、改小限制被 OOMKilled。
2. **堆不是全部**：`-Xmx` 只算堆；Metaspace、线程栈、Code Cache、Direct Buffer、GC/JIT 结构都在堆外，所以**堆只能拿容器内存的一部分（基线 75%）**，剩下 25% 是这些内容的预算。
3. **GC 由堆大小和延迟目标决定**：默认 G1 对 90% 的服务够用；ZGC 是“拿 CPU 和内存换亚毫秒暂停”，只在堆大且 P99 敏感时上。
4. **产能优化按 ROI 排序**：先 AOT（Spring Boot 构建期处理）→ 再 CDS/AppCDS（类数据共享）→ 最后才是 jlink（减体积）；GraalVM Native 是另一条路，不是默认选项。

配套一张开箱即用的参数清单（第 6 节），可直接抄。

---

## 1. 容器内存地图：默认只给 25%，这是最大的坑

### 1.1 JVM 能看到的四类内存（JDK 25，Linux x64，容器内）

| 区域 | 装什么 | 大小控制 | 默认值 | 打满后 |
|---|---|---|---|---|
| 堆 Heap | 对象、数组、字符串常量池 | `-XX:MaxRAMPercentage` / `-Xmx` | **容器内存的 25%** | `OutOfMemoryError: Java heap space` |
| Metaspace | 类元数据、方法字节码、常量池 | `-XX:MaxMetaspaceSize` | **默认无上限**（只受容器限制） | `OutOfMemoryError: Metaspace` |
| 线程栈 | 每线程一帧栈，Linux x64 | `-Xss` | **1 MiB / 线程** | `StackOverflowError` |
| Code Cache | JIT 编译后的机器码 | `-XX:ReservedCodeCacheSize` | **240 MiB** | JIT 停止编译（警告，不崩） |
| Direct Buffer | Netty / NIO 的堆外缓冲 | `-XX:MaxDirectMemorySize`（默认≈堆大小） | 跟随堆 | `OutOfMemoryError: Direct buffer memory` |
| GC / JIT 结构、共享库 | 卡表、标记位图、符号表等 | 不可直接设 | 与 GC 选择有关 | 容器 OOMKilled |

**一条直觉**：`-Xmx1g` 的 Java 进程，RSS 常在 1.3–1.6 GiB。容器 limit 卡在 1 GiB 时，进程会被内核从**外面**杀掉——日志里**没有 OutOfMemoryError**，只有 `exitCode: 137 / reason: OOMKilled`。

### 1.2 三个默认百分比（最容易记错的点）

| 参数 | 默认值 | 含义 | 什么时候生效 |
|---|---|---|---|
| `-XX:MaxRAMPercentage` | **25.0** | 最大堆占可用内存百分比 | 未显式给 `-Xmx` 时 |
| `-XX:InitialRAMPercentage` | **1.5625** | 初始堆百分比 | 未显式给 `-Xms` 时 |
| `-XX:MinRAMPercentage` | **50.0** | **小内存**（约 < 250 MB）场景下的“最大堆”百分比 | 名字有误导：它**不是**最小堆下限，小内存系统用它当上限 |

> 名字坑：
> - `MinRAMPercentage` 不是“最少给多少”，是“内存很小时最多给多少”。
> - `MaxRAMPercentage` 和 `-Xmx` 同时存在时，**`-Xmx` 优先**；两个都写只会让人在生产上算不清。
> - `InitialRAMPercentage=1.5625` 意味着 1 GiB 容器初始堆只有约 16 MiB，**启动阶段要反复扩容并触发多次 GC**；想要启动即满额，就把 Initial 设成和 Max 相同（代价是启动时提交满，对密度不友好）。

### 1.3 常见容器规格对照（基线代入）

| 容器内存 limit | 默认堆（25%） | 基线堆（75%） | 非堆余量 | 判断 |
|---|---|---|---|---|
| 512 MiB | 128 MiB | 384 MiB | 128 MiB | **太紧**，Spring Boot 光 Metaspace + 线程栈就可能超；只适合小工具 |
| 1 GiB | 256 MiB | 768 MiB | 256 MiB | 轻量 API（需压测确认 Metaspace/线程数） |
| 2 GiB | 512 MiB | 1.5 GiB | 512 MiB | **常规 Spring Boot 推荐起点** |
| 4 GiB | 1 GiB | 3 GiB | 1 GiB | 较重业务、缓存多、堆内对象多 |
| 8 GiB+ | 2 GiB | 6 GiB+ | — | 考虑是否真需要大堆，或换 ZGC |

> 记住：**容器内存请求/限制（requests/limits）一旦等于 75% 的分母，`jvm.memory.max` 应约等于 limit × 75%**。如果发现 `jvm.memory.max` ≈ limit × 25%，说明 `MaxRAMPercentage` 没生效（参数没传进去、用了 `-Xmx` 覆盖、或 `JAVA_TOOL_OPTIONS` 拼错）。

### 1.4 线程栈与虚拟线程：75% 可以更宽吗？

- 平台线程：Tomcat 默认 `maxThreads=200`，每线程 1 MiB ≈ **200 MiB**，再加连接池、定时任务线程，非堆很容易吃掉 300–500 MiB。
- 虚拟线程（Spring Boot 4 可用，`spring.threads.virtual.enabled=true`）：载体线程数 ≈ CPU 核数（容器感知），栈开销大幅下降，**这时 75%–80% 更宽裕**。但仍要给 Netty Direct Buffer、Metaspace、GC 结构留余量。
- 结论：**75% 是通用安全基线，80% 只在“已经压测过 + 非堆实测很小 + 堆是主要消耗”时使用。**

---

## 2. 启动参数基线

### 2.1 内存组

```bash
-XX:+UseContainerSupport          # JDK 10+ 默认 true，显式写便于审计/自检
-XX:MaxRAMPercentage=75.0         # 核心：把堆从 25% 提到 75%
-XX:InitialRAMPercentage=75.0     # 可选：启动即满额，省掉扩容抖动
-XX:MaxMetaspaceSize=512m         # 兜底：防止 Metaspace 缓慢泄漏吃光容器
-XX:MaxDirectMemorySize=512m      # 使用 Netty/大量 NIO 时显式设；未用时可不设
-XX:ReservedCodeCacheSize=240m    # 默认值即 240m，一般不用写
```

> 取舍：`InitialRAMPercentage=MaxRAMPercentage` 是 Guaranteed-QoS 风格，启动稳定但**内存提交更满、坏处是密度下降**；混部忍不了就用默认 Initial，让 JVM 按需增长。

### 2.2 CPU 组：容易漏掉，直接决定线程池规模

- JVM 的“可用 CPU”= cgroup CPU quota（`cpu.max` / `--cpus`），决定 **GC 线程数、ForkJoinPool 并行度、虚拟线程载体池大小、`Runtime.availableProcessors()`**。
- **CPU limit 不是 CPU 份额**：按 limit 建 200 个平台线程、但 limit 只有 2 核时，线上表现是 **CPU 限流（throttling）+ P99 抖动**，不是 OOM，不容易发现。
- 显式指定：`-XX:ActiveProcessorCount=4`（当 JVM 读不到 quota、或你想把线程池压到比 limit 更小、或 requests 远小于 limits 时）。
- **cgroup 限制是启动时读一次**：改 Pod limit 必须重启进程才生效；“热调内存限制但 JVM 没变”是常见幽灵问题。

### 2.3 GC 组

| 选择 | 适用 | 关键参数 | 注意 |
|---|---|---|---|
| **G1**（默认） | 堆 < 8 GiB，P99 几十 ms 可接受 | `-XX:MaxGCPauseMillis=200`（默认 200） | 别一上来调一堆 G1 参数；先看 GC 日志和 JFR |
| **ZGC** | 堆 8–32 GiB+ 且 P99 敏感、CPU 富余 | `-XX:+UseZGC`、`-XX:SoftMaxHeapSize` | 暂停亚毫秒级，但**多耗 CPU、内存冗余要求更高**；堆要留 15–20% 余量 |
| **Parallel** | 离线批处理、容忍长暂停 | `-XX:+UseParallelGC` | 吞吐高，不适合在线低延迟 |
| **Serial** | 小容器 / CLI / 单请求工具 | `-XX:+UseSerialGC` | **注意**：JVM 判断“不是 server class”（< 2 CPU 或小内存）时**默认可能就是 Serial**；要 G1 就显式写 |

- JDK 23 起 ZGC 默认就是分代（JEP 474），不需再写 `-XX:+ZGenerational`；JDK 25 上不存在非分代 ZGC。
- JDK 25 值得 A/B 的一个新特性：**Compact Object Headers**（JEP 519，产品级选项，**默认关闭**，JDK 27 才默认开）：`-XX:+UseCompactObjectHeaders`。OpenJDK 官方基准里堆占用约降 22%、GC 次数减少，但**需要验证序列化、JNI/JVMTI agent、堆转储工具兼容性**，建议先在预发做 A/B。
- 开关统一从“默认 G1”起手：**先看 GC 日志再改**，别把 GC 选择当性能开关。

### 2.4 启动加速组

| 手段 | 做法 | 收益 | 成本 / 风险 |
|---|---|---|---|
| **AOT**（Spring Boot） | 构建期 `spring-boot:process-aot`（Boot 4 可在 `spring-boot-maven-plugin` 配置里触发），把 Bean 定义、代理在构建期生成，减少运行时反射 | 启动更快、内存更低 | 动态生成的反射/代理需配置；第三方库不兼容 AOT 时降级 |
| **CDS / AppCDS** | 训练跑一次 `-XX:ArchiveClassesAtExit=app.jsa`，线上 `-XX:SharedArchiveFile=app.jsa`；或 JDK 19+ `-XX:+AutoCreateSharedArchive` 自动生成 | 类加载阶段提速，启动时间下降 | 需要可写路径或构建期产出，jar 变了要重建归档 |
| **jlink** | 只保留所需模块生成 runtime（见第 4 节） | 镜像可小几十到上百 MB | 反射路径容易踩坑，建议只做完整 JRE 的裁剪版 + 全量回归 |
| **GraalVM Native** | `native-image` 编译成可执行文件 | 启动 100 ms 级、常驻内存低 | 构建慢、动态能力受限、调试难；只在 scale-to-zero/Serverless 场景 ROI 高 |

> 顺序建议：**先用 AOT + CDS 解决启动速度（不改运行时形态），确有必要再上 jlink（改镜像），极低启动延迟需求才上 Native。** 排查“启动到底慢在哪”用 `-Xlog:class+load`、JFR 和 Actuator 指标 `application.started.time`。

### 2.5 退出、诊断与日志组

```bash
-XX:+ExitOnOutOfMemoryError                     # OOM 后立刻退出，让 K8s 重启；避免进程半死不活
-XX:+HeapDumpOnOutOfMemoryError                  # 可选：需要堆转储时再开，路径挂 emptyDir
-XX:HeapDumpPath=/tmp/heapdump.hprof             # 注意：dump 大堆会停顿数秒到数十秒，并占盘
-Xlog:gc*:stdout:time,uptime,level,tags          # GC 日志走 stdout，由容器日志系统采集
-Xlog:safepoint:stdout:time,uptime,level,tags    # 延迟抖动时排查 safepoint
-XX:NativeMemoryTracking=summary                 # 只在诊断环境开（约 5–10% 内存开销）
-Duser.timezone=Asia/Shanghai
-Dfile.encoding=UTF-8                            # JDK 18+ 默认即 UTF-8，显式写只是防御
```

- **日志一定要打到 stdout**，不要让 GC 日志写容器内文件；文件既难采集，又可能被写满。
- **排障三步**：`jcmd <pid> VM.flags` 看参数是否真的生效 → `jcmd <pid> VM.native_memory summary`（开了 NMT）看内存去哪了 → JFR/GC 日志看暂停和分配。
- OOM 两种死法要分清：
  - `OutOfMemoryError`（Java 堆/Metaspace/Direct）→ `ExitOnOutOfMemoryError` 直接退出，exit code 1。
  - **OOMKilled / exitCode 137**（容器 limit 被捅破）→ Java 层看不到异常，只有内核杀进程。这时用 `jvm.memory.used` / `jvm.buffer.memory.used` + NMT 判断是堆太大还是堆外泄漏。

### 2.6 JVM 参数怎样传进容器（Java 工程师常犯的 3 个小错）

| 方式 | 说明 | 建议 |
|---|---|---|
| `ENTRYPOINT ["java", "$JAVA_OPTS", "-jar", ...]` | JSON 数组形式**不展开变量**，`$JAVA_OPTS` 会被当成一个参数 | 用 `sh -c "exec java $JAVA_OPTS -jar app.jar"`，**别忘了 `exec`**，否则 Java 不是 PID 1，收不到 SIGTERM |
| `JAVA_TOOL_OPTIONS` | 对所有 JVM 生效（包括构建工具、`jcmd` 等），并会打印一行 "Picked up..." | 生产慎用；需要全局生效可接受 |
| `JDK_JAVA_OPTIONS`（JDK 9+） | 只对 `java` 启动器生效，也会打印提示 | 比 `JAVA_TOOL_OPTIONS` 干净，仍建议在部署脚本里显式传 |

---

## 3. jlink 裁剪：什么时候值得，怎么裁

### 3.1 先判断值不值

| 方案 | 镜像体积（量级） | 适用 |
|---|---|---|
| `eclipse-temurin:25-jdk` | ~450 MB | 只在构建阶段用 |
| `eclipse-temurin:25-jre` | ~180–230 MB | **默认推荐**，Spring Boot 直接跑 |
| distroless Java 基础镜像 / 精简 JRE | ~120–180 MB | 想要小镜像又不想处理模块图，**优先于 jlink** |
| jlink 自定义 runtime | ~40–80 MB | 镜像体积敏感 + 愿意维护模块清单 |
| GraalVM Native | 单独可执行文件，~60–150 MB | 启动/内存极度敏感 |

> 对大多数 Spring Boot 服务：**`jlink` 是“锦上添花”，不是“必须项”**。Spring（大量反射、动态代理、ServiceLoader、JDBC 驱动、TLS 提供者）需要验证的模块依赖很多，省下的几十 MB 往往不如换 distroless 基础镜像划算。**只有镜像拉取/分发成本真的构成问题时再上。**

### 3.2 裁剪步骤（JDK 25）

```bash
# 1. 找依赖模块（忽略缺失依赖，避免非模块化 jar 报错）
jdeps --ignore-missing-deps --multi-release 25 --print-module-deps app.jar

# 2. 生成 runtime（在 FULL JDK 上执行）
jlink --add-modules java.base,java.logging,java.naming,java.sql,java.instrument,java.management,java.xml,java.desktop,jdk.unsupported,jdk.crypto.ec,jdk.zipfs,jdk.localedata \
      --strip-debug --no-man-pages --no-header-files \
      --compress=zip-6 \
      --output /opt/jre

# 3. 用自建 runtime 跑
/opt/jre/bin/java -version
```

- `--compress=zip-6` 是 JDK 21+ 的写法（旧写法 `--compress=2` 已废弃）。
- Spring Boot 典型必需模块：`java.base`、`java.logging`、`java.naming`、`java.sql`、`java.instrument`、`java.management`、`java.xml`、`java.desktop`（字体/部分图表依赖）、**`jdk.unsupported`（`sun.misc.Unsafe`，很多库依赖）**、`jdk.crypto.ec`（TLS 椭圆曲线）、`jdk.zipfs`（jar 文件系统）、`jdk.localedata`（非英文 locale）、`jdk.management`。
- 依赖 JFR/Actuator/HTTPS 时还要加 `jdk.jfr`、`java.net.http`、`jdk.httpserver` 等——**jdeps 输出只是起点，最终以“完整测试套件 + 冒烟启动”为准**；漏模块的典型症状是启动时报 `ClassNotFoundException` 或 `NoClassDefFoundError`。
- 可以在 `jlink` 出来的 runtime 上继续做 CDS：`-XX:ArchiveClassesAtExit` 生成归档，效果与标准 JRE 一致。

### 3.3 别踩这两个坑

1. **以为 jlink 会裁掉 fat jar 里的无用依赖**：它只裁 JDK 模块，不裁应用的 jar。类路径瘦身靠依赖分析，不是 jlink。
2. **用了 `--add-modules ALL-MODULE-PATH`**：等于全量保留，只省了个 `src.zip` 和文档，白忙一场（最多小 20–30 MB）。

---

## 4. Actuator 与 K8s 探针对应

### 4.1 三张探针各回答一个问题

| 探针 | 它问的 | 对应 Actuator 端点 | 失败后果 | 规则 |
|---|---|---|---|---|
| **startupProbe** | 进程“启动完了吗” | `/actuator/health/liveness`（复用 liveness 的 livenessState） | 重启容器 | `failureThreshold × periodSeconds` 要覆盖**最坏启动时间**（含类加载、连接池预热、缓存加载） |
| **livenessProbe** | 进程“还活着吗/卡死了吗” | `/actuator/health/liveness` | 重启容器 | **只查自身**，绝不能包含 DB/Redis/下游调用 |
| **readinessProbe** | 进程“能接流量了吗” | `/actuator/health/readiness` | 从 Service Endpoints 摘除 | 依赖不可用 → not ready（摘流量，**不重启**） |

**金句**：**liveness 查自身，readiness 查依赖，startup 查启动。** 把下游依赖放进 liveness，是线上“DB 抖动 → 全量 Pod 重启 → 雪崩”的标准配方。

### 4.2 Spring Boot 侧配置

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus   # 按需，不要 * 
      base-path: /actuator
  endpoint:
    health:
      probes:
        enabled: true                      # 显式开；K8s 环境下 Boot 也会自动探测
        show-details: never
  server:
    port: 8081                             # 管理端口与业务端口分离，不对外暴露
```

- 探针默认只含 `livenessState` / `readinessState`；要把 DB 纳入 readiness，`management.endpoint.health.group.readiness.include=readinessState,db`（在 read 组里加 `db`，**不要加进 liveness 组**）。
- 端点路径：`/actuator/health/liveness`、`/actuator/health/readiness`；`/actuator/health` 聚合根路径返回整体状态。
- 生产注意：`show-details: never`；不要暴露 `env`、`heapdump`、`loggers` 到外部；Actuator 端口用单独 Service 或仅集群内可访问。

### 4.3 K8s 侧 YAML 片段

```yaml
containers:
- name: app
  image: registry.example.com/app:1.4.2        # 不可变 tag，不要 latest
  resources:
    requests: { cpu: "1", memory: "2Gi" }
    limits:   { cpu: "2", memory: "2Gi" }      # 内存 requests=limits → Guaranteed，避免驱逐
  env:
  - name: JAVA_OPTS
    value: >-
      -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError
      -Xlog:gc*:stdout:time,uptime,level,tags
  startupProbe:
    httpGet: { path: /actuator/health/liveness, port: 8081 }
    periodSeconds: 2
    failureThreshold: 30                        # 最多给 60s 启动
  readinessProbe:
    httpGet: { path: /actuator/health/readiness, port: 8081 }
    periodSeconds: 5
    timeoutSeconds: 1
    failureThreshold: 2
  livenessProbe:
    httpGet: { path: /actuator/health/liveness, port: 8081 }
    periodSeconds: 10
    timeoutSeconds: 1
    failureThreshold: 3
  lifecycle:
    preStop:
      exec: { command: ["sh", "-c", "sleep 8"] }   # 等 kube-proxy 摘掉 endpoint
  terminationGracePeriodSeconds: 60

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
server:
  shutdown: graceful
```

**下线顺序**：`preStop sleep 8` → 等 Endpoints 摘除 → 收到 SIGTERM → `graceful shutdown` 处理完在途请求 → 进程退出。`terminationGracePeriodSeconds` 必须 **大于** `preStop` + 优雅停机超时 + 缓冲（上例 8 + 30 + 22 = 60）。

### 4.4 Actuator 指标如何验证基线生效

| 指标 | 期望 |
|---|---|
| `jvm.memory.max{area="heap"}` | ≈ 容器 limit × 0.75（不是 0.25，也不是 limit 本身） |
| `jvm.memory.used{area="heap"}` | 稳定低于 max，GC 后回落 |
| `jvm.buffer.memory.used` | 看 Direct Buffer 是否无上限增长 |
| `jvm.gc.pause` | P99 与 GC 次数符合预期；ZGC 下应接近 0–1 ms |
| `jvm.threads.live` | 线程数与线程栈预算匹配（每线程 ~1 MiB） |
| `application.started.time` / `application.ready.time` | 启动耗时与 startupProbe 阈值匹配 |
| `process.cpu.usage` / `system.cpu.usage` | 是否接近 CPU limit 导致限流 |
| `jvm.info` | 确认运行时版本确实是 25 |

需要 `micrometer-registry-prometheus` 依赖 + `management.endpoints.web.exposure.include` 含 `prometheus`。

---

## 5. 常见误区（8 条）

1. **写死 `-Xmx`**（尤其 `-Xmx` == 容器 limit）→ 堆把容器吃满，被内核 OOMKilled，Java 日志一片空白。正确做法：`-XX:MaxRAMPercentage`。
2. **不知道默认只有 25%** → 2 GiB 容器只用了 512 MiB 堆，另外 1.5 GiB 闲置，还怪 JVM“吃内存又慢”。
3. **`InitialRAMPercentage` 太低**（默认 1.5625）→ 启动期反复扩容 + 多次 GC，误以为“应用启动慢”。
4. **`MinRAMPercentage` 当成最小堆** → 名字误导；它是小内存机器的**最大**堆百分比。
5. **liveness 里塞 DB/Redis 检查** → 下游一抖动，全量 Pod 被重启；应放 readiness 或干脆不放。
6. **没有 startupProbe** → 慢启动（AOT 未开、缓存预热、类加载多）被 liveness 在启动期误杀。
7. **jlink 当万能瘦身** → 只裁 JDK 模块、不裁依赖 jar；反射/动态代理模块漏了启动才炸；追求体积不如先换 distroless JRE 基础镜像。
8. **JFR/HeapDump 写到容器 rootfs** → 大堆 dump 几十秒、写满可写层，Pod 被驱逐或挂死；要写就挂 `emptyDir` 并设 `sizeLimit`，最好只在诊断时开启。

---

## 6. 可直接抄的基线（一页版）

### Dockerfile

```dockerfile
FROM eclipse-temurin:25-jre

WORKDIR /app
COPY --chown=1000:1000 app.jar /app/app.jar

USER 1000

ENV TZ=Asia/Shanghai \
    JAVA_OPTS="-XX:MaxRAMPercentage=75.0 \
               -XX:+ExitOnOutOfMemoryError \
               -Xlog:gc*:stdout:time,uptime,level,tags \
               -Duser.timezone=Asia/Shanghai"

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
```

### 参数清单（按用途分组）

| 组 | 参数 | 是否必选 |
|---|---|---|
| 内存 | `-XX:MaxRAMPercentage=75.0`、`-XX:InitialRAMPercentage=75.0`（可选） | **必选** |
| 内存兜底 | `-XX:MaxMetaspaceSize=512m`、`-XX:MaxDirectMemorySize=512m`（用 Netty 时） | 推荐 |
| CPU | `-XX:ActiveProcessorCount=N`（只有读不到 quota / requests≠limits 时） | 按需 |
| GC | 默认 G1 即可；大堆低延迟 `-XX:+UseZGC`；可 A/B `-XX:+UseCompactObjectHeaders` | 按需 |
| 启动 | AOT（构建期）+ `-XX:SharedArchiveFile` / `-XX:+AutoCreateSharedArchive` | 按需 |
| 退出 | `-XX:+ExitOnOutOfMemoryError` | **必选** |
| 诊断 | `-Xlog:gc*:stdout:...`、`-XX:+HeapDumpOnOutOfMemoryError`（配 emptyDir）、`-XX:NativeMemoryTracking=summary`（仅诊断） | 日志必选 |
| 系统 | `-Duser.timezone`、`-Dfile.encoding=UTF-8` | 推荐 |

> **Maven / Gradle 里改，不要改镜像**：参数放 `JAVA_OPTS` 或 Deployment 的 env，构建产物与参数解耦，方便灰度调参。

---

## 7. 验证基线的三个实验（压测验收）

1. **基线确认**：部署后抓 `jvm.memory.max{area="heap"}` 与容器 limit 对比（应 ≈ 75%）；`jcmd VM.flags` 确认 `UseContainerSupport=true`、参数生效。
2. **内存压力**：用工具（如 `stress-ng --vm`、或直接用大对象/HashMap 缓存）把堆推到接近 max，观察 GC 日志与是否 OOMKilled；把容器 limit 调小 25% 再看会不会 137。
3. **发布演练**：滚动发布期间持续打满流量，确认 `preStop` + `graceful shutdown` 期间**零 5xx**（readiness 正确摘流、在途请求排空）。

---

## 8. 自检问题

1. 容器 limit 2 GiB，没设 `-Xmx`，`jvm.memory.max` 是多少？为什么？
2. `-XX:MinRAMPercentage` 和 `-XX:MaxRAMPercentage` 分别是什么语义？名字为什么坑？
3. 容器进程 exitCode=137，日志里没有任何 `OutOfMemoryError`，最可能是什么？“堆太大”和“堆外泄漏”怎么区分？
4. 1 GiB 容器、200 个 Tomcat 平台线程，非堆内存里哪几项会吃掉多少？如果换虚拟线程，预算怎么变？
5. G1 与 ZGC 的取舍是什么？为什么“堆 2 GiB + ZGC”通常不是好选择？
6. jlink 裁出来的 runtime，启动报 `NoClassDefFoundError` 或 `Provider not found`，怎么定位是哪个模块漏了？
7. `/actuator/health/liveness` 里包含 DB 检查，下游抖动会发生什么？正确做法？
8. 你说“改了 Pod 内存 limit 但应用没反应”，为什么？什么时候必须重启？

---

## 相关笔记

- [17-oracle-jdk-vs-openjdk.md](17-oracle-jdk-vs-openjdk.md)：JDK 25 版本坐标、发行版选型与 NFTC 许可
- [15-spring-ecosystem-stack.md](15-spring-ecosystem-stack.md)：Spring Boot 4 / Framework 7 / Spring AI 2.x
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：探针、requests/limits、Jib、GraalVM Native 的 K8s 视角
- [10-os-research-map.md](../os/10-os-research-map.md)：cgroup、namespace、虚拟内存与页缓存底层
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：生产级代码的约束与闸门（基线参数同样属于“约定文件”）
