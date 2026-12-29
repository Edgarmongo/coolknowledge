# 19 · JVM 内存模型与对象布局（Java 的物理地基）

> 一句话：**Java 的一切——对象、字符串、锁、线程、GC——都建立在一个「受管的内存世界」上**。要理解 Java 为什么这么设计、为什么会有 `OutOfMemoryError`、为什么「对象对齐」会影响性能，都得先看懂两块：**运行时数据区**（内存分哪些区、各装什么）和**对象在堆里的真实布局**（一个对象到底占多少字节）。

> 价值定位（对应 README 时效性三问）：这是 **🟢 长期** 知识——遮掉版本号、换成「下一代语言」，它照样成立。它是原理（不是配方）、是物理硬约束（内存是实的）、且可迁移（C++/Go/任何运行时语言的底层都是同一套问题）。这是 `java/` 专题里真正的「内功」，和 `os/10.2 虚拟内存`、`10.4 存储 I/O` 直接同源。

---

## 0. 先建立一张总地图：JVM 运行时数据区

JVM 规范把内存划成几块「运行时数据区」（Runtime Data Areas）。先记住**哪些是线程私有、哪些是线程共享**——这是理解「为什么并发会出问题」的第一块拼图：

```
┌────────────────────────────── JVM 进程（线程共享） ──────────────────────────────┐
│  堆 Heap        方法区 Method Area（元空间 Metaspace）   运行时常量池            │
│  ├ 对象实例      类元数据 / 方法字节码 / 静态变量 / 常量   字符串常量池等         │
│  └ GC 主战场      （JDK8+ 移到本地内存，即 Metaspace）                           │
└────────────────────────────────────────────────────────────────────────────────┘
┌──────────── 每个线程私有（随线程生灭） ────────────┐
│  虚拟机栈 VM Stack     本地方法栈     程序计数器 PC   │
│  ├ 栈帧 Frame（局部变量表/操作数栈/动态链接/返回地址） │
│  └ 线程执行字节码的「工作台」                         │
└─────────────────────────────────────────────────────┘
```

| 区域 | 归属 | 装什么 | 与谁相关 |
|---|---|---|---|
| **堆 Heap** | 共享 | 对象实例、数组（几乎一切 `new` 出来的东西） | GC 的主战场；`-Xmx` 控的就是它 |
| **方法区/元空间 Metaspace** | 共享 | 类元数据、方法字节码、静态变量、运行时常量池 | JDK8 前叫 PermGen（永久代），JDK8 起移到**本地内存**，默认不设上限 |
| **运行时常量池** | 共享 | 编译期生成的字面量、符号引用 | 字符串常量池（String interning）的逻辑位置 |
| **虚拟机栈** | **线程私有** | 一个个「栈帧」，每个方法调用压入一个帧 | 局部变量、操作数栈；`StackOverflowError` 就是这里溢出 |
| **本地方法栈** | 线程私有 | `native` 方法的调用 | JNI、`sun.misc.Unsafe` 相关 |
| **程序计数器 PC** | 线程私有 | 当前线程执行到的字节码指令地址 | 线程切换后恢复现场的依据 |

> **一句话抓住「线程私有 vs 共享」**：栈是私有的（所以局部变量天然线程安全），堆和方法区是共享的（所以「对象字段」才是并发的战场）。这是理解 `volatile`、`synchronized`、Java 内存模型（JMM）的起点——下一篇笔记（20 · JMM 与并发）就建立在这张地图上。

---

## 1. 堆：对象的一生都在这

### 1.1 堆为什么要「分代」

堆不是一整块平铺内存，而是按对象「年龄」分代——**绝大多数对象都是「朝生夕死」的**（这是分代假设，Generational Hypothesis）。分代让 GC 能用不同策略对待不同区域：

```
┌──────────────────── 堆（年轻代 + 老年代）────────────────────┐
│  年轻代 Young Gen                    老年代 Old Gen          │
│  ├ Eden（新对象出生地）                ├ 长期存活对象           │
│  ├ Survivor 0（S0）                   └ Major/Full GC 主战场  │
│  └ Survivor 1（S1）  ← Minor GC 在 S0/S1 之间来回倒腾        │
└─────────────────────────────────────────────────────────────┘
```

- **Minor GC（年轻代 GC）**：快、频繁，回收 Eden + Survivor。
- **Major/Full GC（老年代 GC）**：慢、尽量少发生；G1/ZGC 时代这个概念被「增量式」取代了（见 21 号笔记）。
- **对象晋升（Promotion）**：对象在 Survivor 里每熬过一次 GC，年龄 +1，到阈值（默认 15）就晋升老年代。

### 1.2 大对象、TLAB、逃逸分析

三个「细节但能解释线上现象」的机制：

| 机制 | 是什么 | 为什么重要 |
|---|---|---|
| **TLAB**（线程本地分配缓冲） | 每个线程在 Eden 里分一小块私有缓冲，`new` 对象优先在这分配，不用抢全局锁 | 解释「对象分配为什么这么快」；`-XX:-UseTLAB` 关掉会明显变慢 |
| **大对象直接进老年代** | 超过阈值（`-XX:PretenureSizeThreshold`）的对象跳过年轻代直接进老年代 | 避免大对象在 Survivor 之间反复拷贝（拷贝成本高） |
| **逃逸分析**（Escape Analysis） | 编译期判断「对象会不会逃出方法」，逃不掉就能栈上分配、甚至标量替换（拆成几个标量） | 解释「为什么有些对象『根本不在堆上』」；是 JIT 的重要优化 |

> **关联 `os/10.2 虚拟内存`**：TLAB、栈上分配、对象晋升，本质都是在**用「局部性 + 分而治之」对抗「堆是一大块共享内存」这个物理现实**——和操作系统里 CPU 缓存分级、TLB、页表分层的思路完全同构。这就是第 7 条元原则「技术框架 = OS + 网络上的封装」在 JVM 里的实例。

---

## 2. 对象在堆里的真实布局：一个对象到底占多少字节

这是最能体现「原理 vs 配方」的部分——**对象的内存布局是 JVM 规范级的硬约束，换任何发行版、任何 GC 都成立**。

### 2.1 一个普通 Java 对象的三个组成部分

```
┌──────────────────────────── 一个对象（堆里） ────────────────────────────┐
│  ① 对象头 Mark Word       ② 类型指针 Klass Pointer     ③ 实例数据       │
│  ├ 哈希码、GC 年龄、锁状态  指向方法区的 Class 元数据      字段的真实值     │
│  ├ 偏向锁/轻量锁标志位      （开启压缩指针时 4 字节）      按字段顺序排列    │
│  └ 8 字节（64 位 JVM）                                       + 对齐填充   │
└────────────────────────────────────────────────────────────────────────┘
```

| 部分 | 大小（64 位 JVM） | 装什么 | 关键点 |
|---|---|---|---|
| **Mark Word**（对象头） | 8 字节 | 哈希码、GC 分代年龄、锁状态标志、偏向锁线程 ID | 同一块内存被「复用」：无锁时存 hashCode，有锁时存锁信息（见 §3） |
| **Klass Pointer**（类型指针） | 4 字节（压缩）／8 字节（不压缩） | 指向方法区里这个类的 `Klass` 元数据 | `-XX:+UseCompressedClassPointers`（默认开）压到 4 字节 |
| **实例数据** | 取决于字段 | 非 static 字段的真实值 | 字段排列顺序会影响填充（见 §2.3） |
| **对齐填充 Padding** | 补齐用 | 把对象大小对齐到 8 的倍数 | 64 位 JVM 默认 8 字节对齐 |

> **为什么要有对齐填充？** 因为 CPU 按「对齐地址」访问内存更快；对象对齐到 8 字节，既能提升访问效率，也方便 GC 遍历。这是「物理硬约束」的又一个体现。

### 2.2 OOP-Klass 二分模型：为什么「类型信息」和「实例」要分开

JVM 内部把「对象」拆成两个东西：

- **OOP**（Ordinary Object Pointer，普通对象指针）：堆里的对象实例，只装数据 + 一个指向 Klass 的指针。
- **Klass**：方法区里的类元数据（这个类有什么方法、字段、继承关系、虚方法表 vtable），**全局只有一份**，所有同类型实例共享。

```
堆里（很多个实例）                      方法区（每个类只有一份）
  ┌──────┐                              ┌──────────────┐
  │ OOP │──── Klass Pointer ──────────→│ Klass（元数据）│
  │ 字段 │                              │ 方法表 vtable  │
  └──────┘                              │ 字段描述符      │
  ┌──────┐──── 同一个 Klass ───────────→│ 常量池        │
  │ OOP │                              └──────────────┘
  └──────┘
```

**这样设计的好处**：每个对象实例只存「数据 + 4 字节指针」，类型信息（方法表、继承链）全共享，省内存；`instanceof`、虚方法分派、反射都靠这个 Klass 指针。

> **可迁移性检验**：C++ 的虚函数表（vtable）、Python 的 `PyObject` + `PyTypeObject`、JavaScript 的「对象 + 原型（prototype）」，全都是「实例数据」与「类型信息」分离的**同一原则的实例**。理解了 OOP-Klass，你就理解了几乎所有动态语言的对象模型。

### 2.3 一个具体例子：`new Integer(1)` 到底占多少字节

```
对象头 Mark Word      8 字节
类型指针 Klass Pointer  4 字节（压缩后）
实例数据 int value     4 字节
对齐填充 Padding       0 字节（8+4+4 = 16，正好是 8 的倍数）
─────────────────────────────
合计                   16 字节
```

**对比**：一个原生 `int` 只要 4 字节，装箱成 `Integer` 却要 16 字节（4 倍）。这就是「为什么别用 `List<Integer>` 存百万级整数、要用 `int[]` 或 `IntStream`」的根本原因——**装箱是有真实内存代价的**。

> 这也是「原理」的威力：知道了对象布局，你不需要背「Integer 占几字节」，而是能自己算——对象头 8 + 指针 4 + 字段 N + 对齐。遮掉任何版本号、换任何语言，这个「算内存」的能力都还在。

---

## 2.4 源码印证：HotSpot 的 `markWord.hpp`（对象头的「位布局真身」）

> 上面讲的「对象头分 Mark Word / Klass Pointer」不是空谈，它在 HotSpot 源码里是**精确到位**的。核心文件是 `src/hotspot/share/oops/markWord.hpp`（历史版本叫 `markOop.hpp`）。文件头注释直接给出了 64 位对象头的**位布局图**：

```cpp
// src/hotspot/share/oops/markWord.hpp 文件头注释（节选）
// Bit-format of an object header (most significant first, big endian layout below):
//  64 bits:
//  --------
//  unused:25 hash:31 -->| unused_gap:1 age:4 biased_lock:1 lock:2 (normal object)
//  JavaThread*:54 epoch:2 unused_gap:1 age:4 biased_lock:1 lock:2 (biased object)
```

**逐字段解读**（这是理解「Mark Word 复用」的钥匙）：

| 字段 | 位数 | 含义 |
|---|---|---|
| `lock` | 2 | **最低 2 位**，锁状态标志（`00`锁/`01`无锁/`10`monitor/`11`GC标记） |
| `biased_lock` | 1 | 是否偏向锁 |
| `age` | 4 | GC 分代年龄（最大 15，这就是「晋升阈值默认 15」的出处） |
| `unused_gap` | 1 | 对齐填充位 |
| `hash` | 31 | 身份哈希码（`identityHashCode`） |
| `unused` | 25 | 未用 |
| （偏向锁态） | 54 | `JavaThread*`：偏向锁持有的线程指针 |

**锁状态值**在源码里是几个枚举常量：

```cpp
enum { locked_value = 0,    // 00 重量级锁/轻量级锁（指向锁记录或 monitor）
       unlocked_value = 1,  // 01 无锁
       monitor_value = 2,   // 10 指向 ObjectMonitor（重量级）
       marked_value = 3,    // 11 GC 标记
       biased_lock_pattern = 5 };  // 101 偏向锁模式
```

**关键源码函数**（都在 `markWord.hpp`）：
- `prototype()`：返回初始 markWord（`no_hash | no_lock`），即对象刚 `new` 出来时的「无锁、无哈希」状态。
- `has_bias_pattern()`：判断是否偏向锁（`mask_bits(value(), biased_lock_mask) == biased_lock_pattern`）。
- `encode(ObjectMonitor* monitor)`：把对象头编码成「指向 monitor + monitor 标记」——这是重量级锁的形态。
- `age()` / `set_age()`：读写 GC 年龄。

> **为什么这印证了「Mark Word 多角色复用」**：注意 `unused:25 hash:31` 和 `JavaThread*:54` 是**同一块 8 字节内存的两种解释**——无锁时它存 hash，偏向锁时它存线程指针。这正是 §3 要讲的「一块内存反复改写语义」的源码级证据。

### 2.5 源码印证：`oopDesc` 与对象布局

对象本身的布局在 `src/hotspot/share/oops/oop.hpp` 的 `oopDesc` 类里定义。`oopDesc` 就是「堆里每个对象」的 C++ 表示：

```cpp
// src/hotspot/share/oops/oop.hpp（概念示意，字段顺序为：mark word → klass 指针 → 实例数据）
class oopDesc {
 private:
  volatile markWord _mark;   // ① 对象头 Mark Word（8 字节）
  union _metadata {
    Klass*      _klass;      // ② 类型指针（压缩后 4 字节）
    narrowKlass _compressed_klass;
  } _metadata;
  // ③ 实例数据紧随其后，由具体子类（instanceOopDesc / arrayOopDesc）定义
};
```

> `_mark` 就是 §2.1 里的「对象头」，`_klass` 就是「类型指针」，实例数据则是 `instanceOopDesc`（普通对象）或 `arrayOopDesc`（数组）在 `_metadata` 之后追加的字段。这和 §2.1 的三段式布局一一对应。

### 2.6 源码印证：Linux 缺页处理——为什么「对象分配」最终落到 OS

> 前面说过「TLAB 分配对象很快」，但对象真正「落到物理内存」，最终要经过 Linux 的**缺页处理**。这是 JVM 和 OS 的交界点。核心链路（`arch/x86/mm/fault.c` + `mm/memory.c`）：

```c
// ① x86 缺页入口（arch/x86/mm/fault.c）
void do_user_addr_fault(struct pt_regs *regs, ...) {
    // ... 找到发生缺页的虚拟地址 address
    fault = handle_mm_fault(vma, address, flags, regs);   // 交给通用层
}

// ② 通用缺页处理（mm/memory.c）
vm_fault_t handle_mm_fault(struct vm_area_struct *vma, unsigned long address, ...) {
    return __handle_mm_fault(vma, address, flags, regs);  // 逐层建页表
}

// ③ 真正分配页表项、处理缺页（mm/memory.c）
static vm_fault_t __handle_mm_fault(...) {
    // pgd → p4d → pud → pmd → pte 逐层找/建页表
    // ...
    return handle_pte_fault(&vmf);   // 最后一层：处理具体缺页类型
}

// ④ 按缺页类型分派（mm/memory.c）
static vm_fault_t handle_pte_fault(...) {
    // 调 do_fault()，里面再分三种：
    //   do_read_fault()   —— 只读缺页（映射文件/零页）
    //   do_cow_fault()    —— 写时复制（Copy-On-Write）
    //   do_shared_fault() —— 共享映射
}
```

> **关键洞察（可迁移性）**：JVM 的 `new` 对象，最终是「一次缺页 → Linux 分配物理页 → 建立虚拟地址到物理页的映射」。这就是 `os/10.2 虚拟内存` 里讲的「页表 + 缺页」在 JVM 场景的**真实落地**——JVM 的「堆」不是一块 OS 提前锁死的物理内存，而是一块「按需（缺页时）才真正分配物理页」的虚拟地址空间。

---

## 3. Mark Word 与锁：一块内存的「多角色复用」

Mark Word 是 Java 并发最精巧的设计之一——**它是一块会被「反复改写语义」的内存**：

| 锁状态 | Mark Word 里存什么 | 什么时候进入 |
|---|---|---|
| **无锁** | hashCode、GC 年龄 | 对象刚创建、没人抢 |
| **偏向锁 Biased** | 持有线程 ID | 只有一个线程反复加锁（JDK 15 起默认关闭） |
| **轻量级锁** | 指向线程栈中锁记录（Lock Record）的指针 | 两个线程轻微竞争，用 CAS 自旋 |
| **重量级锁** | 指向 Monitor（管程）的指针 | 竞争激烈，升级到 OS 级互斥量 |
| **GC 标记** | GC 标记信息 | GC 过程中 |

> **核心思想：锁是「逐步升级」的**——一开始假设没人抢（无锁/偏向锁，几乎零开销），发现竞争才逐步升级到重量级锁。这是「乐观假设 + 失败再升级」的思路，和 CAS、乐观锁（`distributed/22 分布式锁`里讲到的乐观锁）同源。

> **关键关联（接 20 号笔记）**：`synchronized` 之所以「先轻后重」，就是因为它基于 Mark Word 的这几种状态。下一篇 JMM 与并发会把这里展开到 `volatile`、CAS、AQS 的完整图景。

---

## 4. 字符串与常量池：一个经典「原理」案例

字符串常量池（String Constant Pool）是理解「共享 vs 拷贝」的最佳案例：

| 写法 | 行为 | 内存 |
|---|---|---|
| `String s = "hello"` | 字面量，**直接入池**，同内容共享一个对象 | 只占一份 |
| `new String("hello")` | **强制新建**对象，不入池 | 多占一份 |
| `s.intern()` | 返回池中「内容相等」的那个引用 | 可用来去重 |

**原理**：JVM 用「内容相等」做去重（interning），让相同字符串字面量共享。这是「不可变对象 + 共享」的经典组合——因为 `String` 不可变，共享才安全。

> **迁移性**：Python 的字符串驻留（intern）、Go 的字符串常量、Java 的字符串池，都是「不可变 + 去重」同一原则。理解了它，你就理解了「为什么 String 要设计成不可变」——不可变是「能安全共享」的前提。

---

## 5. 自检问题

1. 堆、虚拟机栈、方法区（元空间）分别装什么？哪些是线程私有、哪些是共享？为什么这决定了「局部变量线程安全、对象字段不安全」？
2. 一个对象在 64 位 JVM 里的内存布局分哪几部分？`new Integer(1)` 为什么是 16 字节而不是 4 字节？
3. 什么是 OOP-Klass 二分模型？它和 C++ 的 vtable、Python 的对象模型有什么共同点？
4. 对象头 Mark Word 为什么能「多角色复用」？从无锁到重量级锁，中间经过哪些状态？
5. 分代假设（Generational Hypothesis）是什么？年轻代、老年代、TLAB 分别解决什么问题？
6. 逃逸分析是什么？为什么说「有些对象根本不在堆上」？
7. 字符串 `"hello"` 和 `new String("hello")` 在内存上的区别？为什么 String 要设计成不可变？
8. 这个笔记里的「局部性 + 分而治之」思想，和 `os/10.2 虚拟内存`（页表/TLB）有什么同构之处？

---

## 相关笔记

- [20-jmm-concurrency.md](20-jmm-concurrency.md)：Java 内存模型（JMM）、volatile、happens-before、CAS/AQS——建立在这篇的「线程私有/共享」地图上
- [21-jvm-bytecode-classload-gc.md](21-jvm-bytecode-classload-gc.md)：字节码、类加载双亲委派、GC 算法（G1/ZGC）
- [18-jdk25-container-runtime-baseline.md](18-jdk25-container-runtime-baseline.md)：堆、Metaspace、Direct Buffer 在容器里的参数基线
- [10.2-virtual-memory.md](../os/10.2-virtual-memory.md)：虚拟内存、页表、TLB——对象布局与内存分层的 OS 同源
- [10.4-storage-io.md](../os/10.4-storage-io.md)：页缓存、零拷贝——JVM 内存与 I/O 的接口
- [22-distributed-lock.md](../distributed/22-distributed-lock.md)：Mark Word 的「锁升级」与分布式乐观锁的同源思想
