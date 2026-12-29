# 21 · 字节码、类加载与垃圾回收（JVM 的「执行引擎」三层）

> 一句话：**Java 为什么能「一次编译、到处运行」？为什么能热部署、能做 AOP、能被那么多语言（Kotlin/Scala/Groovy）寄生在上面？——答案都在「字节码 + 类加载 + JIT/GC」这条「执行引擎」链路上。** 理解了这三层，你就理解了 Java 不是「一门语言」，而是一个「语言无关的运行时平台」。

> 价值定位：**🟢 长期 / P1** 知识。字节码结构和类加载机制是 JVM 规范级的硬约束，数十年稳定；GC 的「可达性分析 + 分代 + 增量回收」思想可迁移到一切「自动内存管理」场景（甚至 Go、Rust 的 arena 都借鉴它）。这一篇把 `java/` 专题和 `os/`（进程/内存）、`container/`（JVM 部署）彻底打通。

---

## 0. 一张总图：Java 代码从「源码」到「执行」的完整链路

```
源码 .java ──javac 编译──→ 字节码 .class ──类加载器加载──→ JVM 运行时
                                                        │
                                          ┌─────────────┼─────────────┐
                                          ▼                           ▼
                                    解释器 / JIT 编译         GC 自动内存管理
                                    （字节码 → 机器码）       （回收不再用的对象）
```

- **`javac` 只做「前端」**：把 `.java` 编译成 `.class` 字节码，**不做优化**（优化交给运行时的 JIT）。
- **`.class` 是「平台无关的中间表示」**：任何平台上的 JVM 都能执行同一份 `.class`——这就是「一次编译，到处运行」的本质。
- **JVM 是「语言无关」的**：只要能把你的语言编译成 `.class`（Kotlin、Scala、Groovy、Clojure、甚至 JRuby、Jython），就能跑在 JVM 上。**JVM 是一台「字节码虚拟机」，Java 只是它最常用的「前端语言」。**

---

## 1. 字节码：JVM 的「汇编语言」

字节码是 JVM 的指令集，每条指令**一个字节的操作码**（所以叫 byte-code）+ 可选的操作数。理解字节码，能让你**看懂反编译、定位性能问题、理解 AOP/字节码增强的原理**。

### 1.1 一个 `.class` 文件的结构

一个 class 文件是一段**严格格式的二进制**（不是纯文本）：

| 部分 | 装什么 |
|---|---|
| **魔数 Magic** | `CAFEBABE`——标识「这是一个 class 文件」 |
| 版本号 | 编译它的 JDK 版本（决定能被哪个 JVM 加载） |
| **常量池 Constant Pool** | 所有字面量、符号引用（类名、方法名、字段名、字符串）的「字典」 |
| 访问标志 | `public`/`final`/`interface` 等 |
| 类/父类/接口 | 类的继承关系 |
| **字段表、方法表** | 字段和方法（每个方法带一个 `Code` 属性，装字节码指令） |

### 1.2 一段代码的字节码长什么样

```java
public int add(int a, int b) {
    int c = a + b;
    return c;
}
```

对应的字节码（用 `javap -c` 反编译）：

```
0: iload_1      // 把局部变量 1（参数 a）压入操作数栈
1: iload_2      // 把局部变量 2（参数 b）压入操作数栈
2: iadd         // 弹出栈顶两个 int 相加，结果压回栈
3: istore_3     // 把栈顶结果存到局部变量 3（c）
4: iload_3      // 把 c 压入栈（作为返回值）
5: ireturn      // 返回栈顶 int
```

> **关键观察**：字节码是基于**「操作数栈」**的——它没有寄存器，数据在「局部变量表」和「操作数栈」之间来回倒。这就是「栈式虚拟机」的特征（对比 x86 是「寄存器式」的）。

### 1.3 为什么理解字节码重要

| 作用 | 说明 |
|---|---|
| **看懂反编译** | `javap -c -v`、ASM、ByteBuddy 的操作对象都是字节码 |
| **理解 AOP/字节码增强** | Spring AOP、`@Transactional`、Lombok、很多监控 agent，都是**在编译期或运行期改写字节码** |
| **理解动态代理** | JDK 动态代理、CGLIB 都是「运行时生成新的字节码」 |
| **性能定位** | 看懂 JIT 编译产物、字节码级的瓶颈 |

> **关联 `08-ai-production-code`**：AI 生成代码时，AOP 自调用失效（`@Transactional` 不生效）、Lombok 与 AOP 冲突、动态代理导致 `this` 指向错误——这些坑的根源都在「字节码/代理改写」这一层。

---

## 2. 类加载：双亲委派与「为什么能热部署/隔离」

类加载器（ClassLoader）负责把 `.class` 字节码加载成 JVM 里的 `Class` 对象。它的核心机制是**双亲委派模型（Parent Delegation）**。

### 2.1 双亲委派模型

```
        启动类加载器 Bootstrap（加载 JDK 核心 rt 类，C++ 实现）
              ▲
        平台类加载器 Platform（加载 JDK 扩展/模块，Java 实现）
              ▲
        应用类加载器 Application（加载你的 classpath 上的类）
              ▲
        自定义类加载器（Web 容器、热部署框架都会自定义）
```

**加载流程（关键）**：当一个类加载器收到「加载某类」的请求，它**先委派给父加载器**，父加载器加载不了，自己才尝试加载。

```
自己收到请求 → 问父加载器能不能加载 → 能，父来加载 → 不能，才自己加载
```

### 2.2 为什么需要双亲委派

1. **避免类的重复加载 + 保证核心类安全**：`java.lang.String` 这种核心类，必须由最顶层的 Bootstrap 加载，确保全 JVM 只有一份、且没被篡改（防止有人自定义一个恶意的 `String` 类）。
2. **类的唯一性 = 「类加载器 + 全限定名」**：同一个类，被**不同的类加载器**加载，就是**两个不同的 Class**——这是「类隔离」的基础。

### 2.3 破坏双亲委派的例子（理解它，就理解了框架设计）

| 场景 | 为什么破坏双亲委派 |
|---|---|
| **Tomcat** | 每个 Web 应用有独立的类加载器，实现「应用间类隔离」——两个应用各自用自己的 `String` 无关，但各自用的三方库版本可以不同 |
| **OSGi / 模块化** | 精确控制「谁加载谁」，实现模块级的依赖隔离 |
| **热部署/热加载** | 用自定义类加载器加载新版本，旧加载器整个丢弃，实现「不停机更新」 |
| **SPI（JDBC 驱动）** | `ServiceLoader` 需要「父加载器反向调用子加载器加载的类」，用「线程上下文类加载器」打破委派 |

> **迁移性**：Python 的 import 系统、Node.js 的模块解析、Go 的包管理，都要解决「同名类/模块怎么隔离、怎么避免重复加载」这同一个问题。双亲委派是 Java 对这个问题的「经典答案」。

### 2.4 类的生命周期

```
加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载
```

- **加载**：读字节码，生成 `Class` 对象。
- **验证**：检查字节码合法性（魔数、版本、格式）。
- **准备**：给静态变量分配内存、赋**零值**（不是程序员写的初值）。
- **解析**：把符号引用替换成直接引用。
- **初始化**：执行 `<clinit>`（静态代码块 + 静态变量赋**程序员写的初值**）——**这是「类真正可用」的时刻**。

> **经典面试/实战点**：`准备` 阶段静态变量是零值，`初始化` 阶段才是你写的初值。这也是「静态变量 + 静态代码块」执行顺序、以及「类什么时候被初始化（首次主动使用）」的根源。

### 2.5 源码印证：双亲委派在 `ClassLoader.loadClass` 里

> 双亲委派不是「文档约定」，而是**写在 JDK 源码的 `loadClass` 方法里**（`src/java.base/share/classes/java/lang/ClassLoader.java`）：

```java
// java.lang.ClassLoader.java 的 loadClass（JDK 源码，节选+注释）
protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {
        // ① 先检查「这个类是不是已经被加载过了」
        Class<?> c = findLoadedClass(name);
        if (c == null) {
            try {
                // ② 委派给父加载器（双亲委派的「委派」动作就在这一行）
                if (parent != null) {
                    c = parent.loadClass(name, false);
                } else {
                    // 没有父加载器 → 交给 Bootstrap（启动类加载器，C++ 实现）
                    c = findBootstrapClassOrNull(name);
                }
            } catch (ClassNotFoundException e) {
                // 父加载器也加载不了，忽略异常，继续
            }

            if (c == null) {
                // ③ 父加载器加载不了，才自己加载（findClass）
                c = findClass(name);
            }
        }
        if (resolve) {
            resolveClass(c);
        }
        return c;
    }
}
```

**逐行对应「双亲委派」的三个动作**：
1. `findLoadedClass(name)` —— 缓存里有没有（避免重复加载）。
2. `parent.loadClass(name, false)` —— **先问父加载器**（这就是「委派」）。
3. `findClass(name)` —— 父加载不了，**才自己加载**（`findClass` 通常被 Tomcat 等框架重写，实现「打破委派」）。

> **破坏委派的源码入口**：Tomcat 的 `WebappClassLoaderBase` 会**重写 `loadClass`**（不先委派给父，而是「先自己加载、加载不了再委派父」），这正是 §2.3 里「类隔离」的源码级实现。理解了 `loadClass` 的这三步，你就理解了「为什么重写 `loadClass` 能破坏双亲委派」。

---

## 3. 垃圾回收（GC）：JVM 的「自动内存管理」

GC 是 JVM 最核心、也最「值钱」的一块。理解 GC，不是背参数，而是理解**「怎么判断对象死了 → 怎么回收」**这条原理线。

### 3.1 怎么判断「对象死了」：可达性分析

GC 判断「一个对象能不能回收」，用的是**可达性分析（Reachability Analysis）**：

```
从「GC Roots」出发，能被引用链到达的对象 = 存活；到达不了的 = 可回收。

GC Roots 有哪些？
  ├ 虚拟机栈（栈帧里的局部变量）引用的对象
  ├ 静态变量引用的对象
  ├ 常量引用的对象
  ├ 本地方法栈（JNI）引用的对象
  └ 被 synchronized 持有的对象
```

> **为什么是「可达性」而不是「引用计数」？** 引用计数（Python 早期用的方式）解决不了**循环引用**（A 引用 B，B 引用 A，计数都不为 0，永远回收不了）。可达性分析从「根」出发遍历引用链，循环引用里谁都到达不了根，自然都被回收。

### 3.1.1 源码印证：GC Roots 在 HotSpot 里是怎么「枚举」的

> 「可达性分析」的 GC Roots 不是抽象概念，HotSpot 在 GC 时**真的要去枚举这些根**。核心在 `src/hotspot/share/gc/shared/` 下的 root 枚举代码。GC Roots 在源码里的对应物（以 G1/ZGC 通用的 `GCIdMark`、`RootScanner` 体系为例）：

| GC Root（概念） | HotSpot 源码里的实际来源 |
|---|---|
| 虚拟机栈（栈帧局部变量） | **栈扫描（stack scanning）**：遍历每个线程的 `JavaThread`，读它的栈帧 `Frame`，把栈上的 oop 当根 |
| 静态变量 | **类元数据扫描**：遍历方法区里的 `Klass`，找 `static` 字段的引用 |
| 常量 | 运行时常量池里的引用 |
| JNI 引用 | **JNI handles**：`JNIHandles` 表里的全局引用/局部引用 |
| synchronized 持有的对象 | **monitor 持有者**：`ObjectMonitor` 里 `_owner` 指向的对象 |

```cpp
// 概念示意（HotSpot root 枚举的骨架，实际分散在多个文件）
// GC 时，VM 线程会触发所有 Java 线程到达 safepoint（STW），然后：
//   1. 扫描所有线程的栈（thread stacks）      → 栈上的引用
//   2. 扫描 JNI handles                       → JNI 引用
//   3. 扫描类加载器、方法区静态字段             → 类静态引用
//   4. 扫描 ObjectMonitor 的 _owner            → 锁持有的对象
// 这些「根」就是可达性分析的起点。
```

> **关键洞察**：这就是为什么 **GC 需要 STW（Stop-The-World）**——枚举 GC Roots 时，**必须保证所有线程「冻结」在一致的状态**，否则一个线程正在「往栈里压一个新的局部变量引用」，GC 就会漏掉这个根，导致「活对象被误回收」。这也是 §3.4 要讲的「STW 不可避免」的根源之一。

### 3.2 怎么「回收」：四种 GC 算法

| 算法 | 思路 | 优点 | 缺点 |
|---|---|---|---|
| **标记-清除** Mark-Sweep | 标记存活对象 → 清除未标记的 | 简单 | 产生**内存碎片** |
| **标记-复制** Mark-Copy | 标记存活 → 复制到另一块区域 → 整块清空 | 无碎片、快 | **浪费一半空间**（需要双倍区域） |
| **标记-整理** Mark-Compact | 标记存活 → 移动到一端 → 清理边界外 | 无碎片 | 移动对象有开销、STW 长 |
| **分代收集** Generational | 按对象年龄分代，年轻代用复制、老年代用整理 | 兼顾各代特征 | 需要维护分代、跨代引用 |

> **现代 JVM 全是「分代」或「分区」**：年轻代（朝生夕死 → 用标记-复制，快）、老年代（长期存活 → 用标记-整理）。G1/ZGC 更进一步，把堆切成「区域（Region）」，增量回收，减少停顿。

> **想看这四种算法的完整详解**（标记-清除/复制/整理的执行过程、碎片与分配指针、Cheney 复制、弱分代假设、Eden/Survivor 布局、跨代引用 Card Table、TLAB/PLAB）→ 见 [23-gc-algorithms.md](23-gc-algorithms.md)，这是「回收算法」的**专篇**，本笔记只点到为止。

### 3.3 现代 GC：G1 vs ZGC（怎么选）

> **想看每个收集器的完整详解**（Serial/Parallel/CMS/G1/ZGC/Shenandoah/Epsilon 的算法、并发阶段、三色标记、SATB、选型决策树）→ 见 [22-garbage-collectors.md](22-garbage-collectors.md)，这是 GC 收集器的**总纲**，本笔记只讲「可达性 + 回收算法」这层地基。

| | **G1**（JDK 27 起全环境默认） | **ZGC** |
|---|---|---|
| 定位 | 通用、平衡吞吐与停顿 | 追求**亚毫秒级停顿** |
| 堆大小 | < 8 GiB 最合适 | 8 GiB ~ 16 TiB 大堆 |
| 停顿 | 几十 ms（`-XX:MaxGCPauseMillis` 可设目标） | 亚毫秒级，几乎与堆大小无关 |
| 代价 | 适中 | **多耗 CPU、内存冗余要求高**（堆要留 15–20% 余量） |
| 算法 | 分 Region、标记-复制/整理混合 | 着色指针 + 读屏障 + 并发整理 |

> **选型口诀（与 18 号笔记 §2.3 呼应）**：**默认 G1 起手，堆 < 8 GiB 就 G1；只有「堆大 + P99 延迟敏感 + CPU 富余」才上 ZGC。** 别把 GC 当「性能开关」，先看 GC 日志和 JFR 再决定。

### 3.4 GC 的「停顿」为什么不可避免（关键原理）

GC 的很多阶段需要**「Stop-The-World（STW）」**——暂停所有业务线程，让 GC 安全地遍历和移动对象。原因：

- **「标记可达性」和「移动对象」必须在一个「一致的世界快照」里进行**——如果业务线程同时还在改引用，GC 就会标错、移错。
- **现代 GC 的目标就是「把 STW 压到最短」**：G1 用「增量标记 + 并行回收」，ZGC 用「着色指针 + 读屏障」把大部分工作移到「并发」（不暂停业务）阶段，STW 只留几个极短的阶段。

> **关联 `os/10.1 进程线程调度`**：GC 的 STW 就是 Java 世界里「尾延迟抖动」的最大来源之一——高并发下 GC 停顿会直接体现在 P99 延迟上。这也是为什么 18 号笔记要强调「ZGC 用 CPU 换低停顿」的权衡。

---

## 4. 自检问题

1. 「一次编译、到处运行」的本质是什么？为什么说 JVM 是「语言无关的运行时平台」？
2. 字节码是「栈式」还是「寄存器式」？用 `add(int a, int b)` 的字节码说明「操作数栈」怎么工作。
3. 双亲委派模型是什么？为什么需要它？Tomcat 为什么要「破坏」它？
4. 类的「准备」阶段和「初始化」阶段，静态变量的值分别是什么？为什么有区别？
5. GC 为什么用「可达性分析」而不是「引用计数」？循环引用在两种方法下各是什么结局？
6. 标记-复制和标记-整理的优缺点各是什么？年轻代为什么适合复制、老年代为什么适合整理？
7. G1 和 ZGC 各适合什么场景？ZGC 用「什么」换来了亚毫秒停顿？
8. GC 的 STW 为什么不可避免？它和「高并发尾延迟」有什么关系？

---

## 相关笔记

- [19-jvm-memory-object-layout.md](19-jvm-memory-object-layout.md)：堆/方法区/栈分区、对象布局——GC 的「战场」
- [20-jmm-concurrency.md](20-jmm-concurrency.md)：`monitorenter` 等字节码指令、锁与 Mark Word
- [18-jdk25-container-runtime-baseline.md](18-jdk25-container-runtime-baseline.md)：G1/ZGC 参数、容器内存、GC 日志
- [17-oracle-jdk-vs-openjdk.md](17-oracle-jdk-vs-openjdk.md)：HotSpot、JIT、GC 在各发行版的一致与差异
- [10.1-process-thread-scheduler.md](../os/10.1-process-thread-scheduler.md)：线程调度、STW 与尾延迟
- [10.2-virtual-memory.md](../os/10.2-virtual-memory.md)：内存分层——GC 分代的 OS 同源
- [11-kubernetes-ecosystem-stack.md](../container/11-kubernetes-ecosystem-stack.md)：JVM 在 K8s 里的部署与可观测
