# 24 · JDK 7 → 21 版本演进历程（每一代解决了什么问题）

> 一句话：**Java 从 JDK 7 到 21 走过了三次「范式革命」——Java 8 的函数式、Java 9 的模块化、Java 21 的并发模型。** 中间每个版本都不是「加几个 API」那么简单，而是在解决上一代留下的真实痛点。理解了「每一代为什么变」，你就能判断「自己该升到哪一版、升级会踩什么坑」。

> 价值定位：**🟡 中期 / P2** 知识（方法论层：演进脉络、选型策略、升级避坑）叠加 **🔴 快照**（具体版本号与特性对应关系，需随新版本发布定期核对）。版本号会过时，但「**函数式 → 模块化 → 轻量并发 → 云原生**」这条演进逻辑，以及「**LTS vs 非 LTS 的选择策略**」，是可以迁移到任何语言/平台的判断力。

---

## 0. 一张总图：18 个版本的「主航道」

```
JDK 7 ──→ 8 ──→ 9 ──→ 10 ──→ 11 ──→ ... ──→ 17 ──→ ... ──→ 21
 (2011)  (2014) (2017) (2018) (2018)           (2021)           (2023)
   │       │      │      │      │                 │               │
   │       │      │      │      │                 │               │
   │    函数式   模块化  var   现代化LTS          类型系统收紧      并发革命
   │    革命     革命          (拆包袱)           (SpringBoot3底线)  (虚拟线程)
   │
 try-with-resources、NIO.2、钻石运算符……
```

**关键认知：LTS 是「主航道」，非 LTS 是「实验车道」。**

- **LTS（Long-Term Support，长期支持）**：8 / 11 / 17 / 21 / 25。获得多年安全补丁，生产系统**只认 LTS**。
- **非 LTS**：9 / 10 / 12~16 / 18~20…… 每 6 个月一个，只有 6 个月支持，是「特性预览 + 快速试错」的通道。
- **发布节奏**：2017 年 Oracle 宣布「6 个月一个功能版 + 每 2 年一个 LTS」（17 之后 LTS 周期从 3 年缩短到 2 年）。

> **为什么理解 LTS 很重要**：Java 的「大特性」通常先在非 LTS 版本里 preview（预览）几轮，成熟后才「转正」进某个 LTS。所以你会看到「Records 在 14 预览、16 转正」「虚拟线程在 19 预览、21 转正」——**非 LTS 是 LTS 的「孵化器」**。

---

## 1. 三次范式革命（Java 演进的「骨架」）

| 革命 | 版本 | 解决的问题 | 一句话 |
|---|---|---|---|
| **函数式** | Java 8 | 面向对象太啰嗦，集合处理要写一堆循环/匿名内部类 | 「也能写函数式」 |
| **模块化** | Java 9 | JDK 巨大且耦合，无法按需裁剪、无法强封装 | 「把 JDK 拆成乐高」 |
| **并发模型** | Java 21 | 一请求一线程的模式，面对百万并发时线程栈 + 上下文切换成本爆炸 | 「同步写法跑出协程吞吐」 |

这三场革命之间，还有一条**隐藏主线**：**「类型系统收紧 + 代码更短」**（switch 表达式 → text blocks → record → sealed → pattern matching），这条线让 Java 从「样板代码之王」走向「更少、更安全的表达」。

---

## 2. 逐版本拆解：每一代「解决了什么问题」

### 2.1 JDK 7（2011）——「现代化前夜」

虽不在你问的「7→21」起点之外，但它是 Java 8 大爆发前的「铺垫」：

- **try-with-resources**：自动关闭资源（替代手写 finally 关闭流的样板）。
- **NIO.2（`java.nio.file`）**：现代文件 API，替代老旧的 `File`。
- **钻石运算符 `<>`**：`new ArrayList<>()` 不用重复写泛型。
- **switch 支持 String**、多异常捕获 `catch (A | B e)`。

> **定位**：JDK 7 是「减少样板代码」的预热，真正的大变在 8。

### 2.2 JDK 8（2014，LTS）——「函数式革命」

**解决的问题**：Java 被诟病「太啰嗦」——处理一个集合要写 `for` 循环 + `if` + 临时变量，写一个回调要写匿名内部类。Java 8 把函数式编程带进来：

| 特性 | 解决什么 | 例子 |
|---|---|---|
| **Lambda 表达式** | 匿名内部类退场 | `people.stream().filter(p -> p.age() > 18)` |
| **Stream API** | 声明式集合处理（filter/map/reduce） | 链式操作替代循环 |
| **接口默认方法** | **向后兼容地**给接口加方法（否则 Collection 加 stream() 会炸掉所有实现） | `interface A { default void m(){} }` |
| **`Optional`** | 显式表达「可能为空」，告别隐式 NPE | `Optional.ofNullable(x)` |
| **`java.time`（JSR 310）** | 替代线程不安全、API 混乱的 `Date`/`Calendar` | `LocalDate.now().plusDays(30)` |
| **`CompletableFuture`** | 组合式异步编程 | 异步任务链式编排 |

> **为什么「接口默认方法」是隐藏的关键**：没有它，Stream API 就无法「加进 Collection 接口」而不破坏海量第三方实现。**默认方法是「让 API 能向后演进」的机制**——这也是后来「sealed/record/pattern」能不断加进语言的地基思维。

> **一句话**：Java 8 让 Java 从「面向对象老炮」变成「也能写函数式」的语言，至今仍是存量代码的绝对主力（很多企业还停在 8）。

### 2.3 JDK 9（2017，非 LTS）——「模块化革命（Project Jigsaw）」

**解决的问题**：JDK 本体巨大（`rt.jar` 几十 MB）、且所有类都在一个「大杂烩」里，**无法按需裁剪**（跑个小程序也要加载整个 JDK）、**无法强封装**（内部 API 谁都能反射调用）。

- **JPMS 模块系统（JSR 376）**：JDK 被拆成 `java.base`、`java.sql` 等模块，应用可用 `module-info.java` 声明依赖。
- **JShell**：官方 REPL，交互式测试 API。
- **不可变集合工厂**：`List.of()`、`Map.of()`。
- **默认 GC 从 Parallel 换成 G1**。

> **代价**：模块化是「破坏性」的——大量依赖反射 `sun.*` 内部 API 的老库，在 9 之后开始「变脆」（11/17 逐步收紧，见下文）。

### 2.4 JDK 10（2018，非 LTS）——「var 局部变量类型推断」

- **`var`（JEP 286）**：`var list = new ArrayList<String>()`，编译器推断类型，减少冗余。
- G1 的 Full GC 改为并行。

> **一句注意**：`var` 只用于**局部变量**（字段、参数、返回值不能用），不是「动态类型」（Java 仍是强静态类型，只是省略显式书写）。

### 2.5 JDK 11（2018，LTS）——「拆包袱 + 补现代基础设施」

**解决的问题**：把 9、10 的积累「固化」成第一个现代 LTS，同时**拆掉历史包袱**：

| 特性 | 解决什么 |
|---|---|
| **标准 HTTP Client（JEP 321）** | `java.net.http` 正式转正，支持 HTTP/2、WebSocket，替代老旧的 `HttpURLConnection` |
| **单文件源码直接运行（JEP 330）** | `java Hello.java` 不用先 `javac`，写脚本/小工具方便 |
| **String 新方法** | `isBlank`/`strip`/`lines`/`repeat` |
| **`var` 用于 lambda 参数（JEP 323）** | lambda 参数可写 `(var x, var y)`（可加注解） |
| **移除 Java EE / CORBA 模块（JEP 320）** | JAXB/JAX-WS 等交棒 Jakarta EE——**这是 8→11 升级最大的坑** |
| **Flight Recorder 开源、TLS 1.3** | 诊断与安全现代化 |
| **ZGC / Shenandoah 实验形态登场** | 低延迟 GC 的第一批「试验田」 |

> **一句话**：Java 11 是「拆掉历史包袱 + 补齐现代网络/诊断工具」的 LTS。**升级 8→11 的主要成本在「移除的 Java EE API」和「模块化导致的反射受限」**。

### 2.6 JDK 12~16（2019~2021，非 LTS）——「语法糖批量孵化期」

这一段是「语言现代化」的集中孵化期，最终成果都汇入 16/17：

| 版本 | 关键特性 | 状态 |
|---|---|---|
| **12** | Switch 表达式（预览）、Shenandoah GC | 预览 |
| **13** | Text Blocks（预览）、`yield` | 预览 |
| **14** | **Switch 表达式正式**（JEP 361）、Records（预览）、有用的 NPE | 转正+预览 |
| **15** | **Text Blocks 正式**（JEP 378）、Sealed（预览）、ZGC/Shenandoah 正式 | 转正+预览 |
| **16** | **Records 正式**（JEP 395）、**Pattern Matching for instanceof 正式**（JEP 394）、jpackage | 转正 |

> **关键观察**：`record`、`pattern instanceof` 这些「现代 Java 语法」其实是 **16 转正**的，但因为人们习惯「跟着 LTS 走」，常被误记为「17 的特性」。**记版本要分「预览版」和「转正版」**——这正是本篇的严谨之处。

### 2.7 JDK 17（2021，LTS）——「类型系统收紧 + Spring Boot 3 底线」

**解决的问题**：把 12~16 的语法糖「固化」为长期基线，同时**收紧类型安全 + 强封装**：

- **Sealed Classes 正式（JEP 409）**：`sealed class A permits B, C`——编译期限制继承关系，让「模式匹配」能穷尽所有子类。
- **强封装 JDK 内部 API（JEP 403）**：`--illegal-access` 默认 deny，`sun.misc.Unsafe` 反射受限——**老框架升级的主要雷区**（要 `--add-opens` 或升级库）。
- **增强随机数（JEP 356）**、移除 RMI Activation、弃用 Security Manager。
- ZGC 正式可用、G1 持续优化。

> **为什么 17 是企业新基线**：Spring Boot 3.x **强制要求 Java 17+**。加上 `record`/`sealed`/`switch 表达式`/`text blocks` 已齐，17 是「现代 Java 语法」的**完整收口点**。一句话：**17 把「类型更安全 + 代码更短 + 反射黑魔法受限」钉死。**

### 2.8 JDK 18~20（2022~2023，非 LTS）——「并发革命的前夜」

- **18**：默认字符集改为 **UTF-8**（JEP 400，跨平台编码坑从此统一）、简易 Web Server。
- **19**：**虚拟线程第一轮预览**、Structured Concurrency（孵化）。
- **20**：Scoped Values（孵化）、虚拟线程第二轮预览。

> **关键观察**：虚拟线程不是「21 突然冒出来」的，它在 19/20 预览了两轮才在 21 转正。**这是理解 Java「预览 → 转正」节奏的典型例子。**

### 2.9 JDK 21（2023，LTS）——「并发范式革命（Project Loom 落地）」

**解决的问题**：传统「一请求一线程」模型下，每个平台线程占用约 **1MB 栈 + OS 线程**，百万并发意味着百万 OS 线程——内存和上下文切换成本爆炸。虚拟线程把「线程」从「OS 资源」变成「JVM 管理的轻量对象」。

| 特性 | 解决什么 |
|---|---|
| **虚拟线程正式（JEP 444）** | 轻量线程，初始栈仅几 KB，阻塞时**自动让出载体线程**（carrier thread），百万并发不再是梦。**阻塞式代码写出协程的吞吐** |
| **Record Patterns（JEP 440）** | `if (o instanceof Point(int x, int y))` 直接解构 record |
| **Pattern Matching for switch（JEP 441）** | `case Integer i when i > 0 -> ...`，配合 sealed 做穷尽匹配 |
| **Sequenced Collections（JEP 431）** | 统一的 `getFirst()`/`getLast()`/`reversed()` |
| **分代 ZGC（JEP 439）** | ZGC 加世代分区，吞吐再提升 |
| **KEM API（JEP 452）** | 为后量子加密铺路 |
| Scoped Values / Structured Concurrency（预览） | 虚拟线程的配套（线程本地值、结构化生命周期） |

> **虚拟线程的「边界」**（避免误解）：它**只对「大量等待 I/O」的场景有效**（HTTP 后端、数据库交互），**不会让 CPU 密集计算变快**，也不能无限制加并发（仍受内存、连接池、下游容量限制）。

> **一句话**：Java 21 让「高并发 I/O 代码写起来像同步阻塞、跑起来像协程」成为现实。这是继 8 之后最重磅的一版。

---

## 3. GC 的「隐藏主线」：默认收集器一路换

版本演进里，**GC 是另一条平行主线**（详细机制见 [22-garbage-collectors.md](22-garbage-collectors.md)）：

| 版本 | 默认 GC | 意义 |
|---|---|---|
| JDK 8 | **Parallel** | 吞吐优先，批量/后台 |
| JDK 9 | **G1** | 平衡吞吐与停顿，分区可控 |
| JDK 11 | G1 | ZGC/Shenandoah 实验登场 |
| JDK 15 | G1 | ZGC/Shenandoah 转正 |
| JDK 21 | **分代 ZGC 可选** | 亚毫秒停顿 + 更高吞吐 |
| JDK 27 | G1 全环境默认（更彻底） | 见 [18 号笔记](18-jdk25-container-runtime-baseline.md) |

> **规律**：默认 GC 从「吞吐优先」逐步走向「停顿可控」，和「Java 越来越多跑在线服务（而非批处理）」的用武之地变化一致。

---

## 4. 一张「LTS 断层对照表」

| 维度 | 8 | 11 | 17 | 21 |
|---|---|---|---|---|
| 函数式 | Lambda/Stream | +var | +Record/密封类 | +模式 switch |
| 并发 | OS 线程 | OS 线程 | OS 线程 | **虚拟线程 GA** |
| 网络 | HttpURLConnection | HttpClient | HttpClient | HttpClient |
| 默认 GC | Parallel | G1 | G1 | G1/分代 ZGC |
| 模块/封装 | 无 | JPMS | 强封装 | 强封装 |
| 生态基线 | 老 Spring | 过渡 | **Spring Boot 3** | 新项目首选 |

---

## 5. 升级避坑指南（从哪升到哪会踩什么）

| 升级路径 | 主要坑 |
|---|---|
| **8 → 11** | ① 移除 Java EE 模块（JAXB/JAX-WS 交棒 Jakarta）② 模块化导致 `sun.*` 反射受限 |
| **11 → 17** | **JEP 403 强封装**：`--illegal-access` 默认 deny，更多反射代码爆炸，要加 `--add-opens` 或升级库 |
| **17 → 21** | 相对平顺（前提是没乱用 deprecated API） |
| **21 → 25** | 移除 32 位 x86、Security Manager 永久关闭 |

**通用原则**：
1. **每次只跨一个 LTS**（8→11→17→21），用 `jdeprscan` 扫废弃 API。
2. **别被「最新 LTS」绑架**：升级前先核对框架/构建工具/部署平台/监控 agent 的支持矩阵。
3. **生产只认 LTS**，非 LTS 用来「尝鲜 + 验证新特性」。

---

## 6. 自检问题

1. Java 的「三次范式革命」分别是什么？各解决了什么问题？
2. LTS 和非 LTS 的区别是什么？为什么「非 LTS 是 LTS 的孵化器」？
3. 「接口默认方法」为什么是 Stream API 能加进 Collection 的关键？
4. 模块化（JPMS）解决了什么问题？它为什么是「破坏性」的？
5. record 和 pattern instanceof 是「哪一版转正」的？为什么常被误记为 17？
6. 虚拟线程解决的核心痛点是什么？它的「适用边界」是什么（什么场景无效）？
7. 默认 GC 从 8 到 21 经历了什么变化？背后反映了什么趋势？
8. 8→11 和 11→17 的升级，各自最大的坑是什么？

---

## 相关笔记

- [17-oracle-jdk-vs-openjdk.md](17-oracle-jdk-vs-openjdk.md)：各 JDK 发行版（Oracle/OpenJDK/Temurin/Corretto）的区别——本笔记的「横截面」
- [18-jdk25-container-runtime-baseline.md](18-jdk25-container-runtime-baseline.md)：容器里的 JDK 基线、GC 参数——本笔记的「落地」
- [22-garbage-collectors.md](22-garbage-collectors.md)：默认 GC 一路换的「机制细节」（G1/ZGC 原理）
- [20-jmm-concurrency.md](20-jmm-concurrency.md)：虚拟线程背后的并发底层（与 AQS/线程模型的关联）
- [16-python-java-ai-stack-map.md](16-python-java-ai-stack-map.md)：Java 在 AI 时代的技术栈定位
