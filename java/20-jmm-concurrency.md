# 20 · Java 内存模型（JMM）与并发底层机制

> 一句话：**Java 并发的所有「诡异现象」——可见性、重排序、竞态——根源都只有一件事：每个线程有自己的一块「工作内存」，而对象字段在主内存里，两者不同步时就会读到旧值。** Java 内存模型（JMM）就是规定「在什么条件下，一个线程对字段的修改能被另一个线程看到」的一套规则。

> 价值定位：这是 **🟢 长期 + P0/P1 边界** 的知识——它是**原理**（`happens-before` 是数学般的规则，不是配方）、是**物理硬约束**（CPU 多级缓存 + 指令重排序是硬件行为，AI 也绕不过）、且**可迁移到一切并发场景**（Go 的 channel、Rust 的所有权、数据库的隔离级别，都是「同一个并发正确性问题」的不同答案）。这是你作为 Java 工程师最值钱的底层内功，直接接 `distributed/` 里的并发方案。

---

## 0. 先建立心智：并发的「三大难题」与「一个根源」

并发编程只有三个问题，而且它们都源于「多线程 + 共享内存 + 编译器/CPU 优化」：

| 难题 | 含义 | 典型后果 | 对应 Java 手段 |
|---|---|---|---|
| **可见性** Visibility | 一个线程改了变量，另一个线程**看不到** | 读到旧值、`while(flag)` 死循环 | `volatile`、`synchronized`、锁 |
| **原子性** Atomicity | 一个操作「做到一半」被切走 | `count++` 丢更新（读-改-写三步被打断） | `synchronized`、`AtomicInteger`（CAS） |
| **有序性** Ordering | 编译器/CPU **重排序**指令 | 双重检查锁拿到「半初始化」对象 | `volatile`、`happens-before`、锁 |

**根源**：这三者都来自两个「优化」——**① CPU 多级缓存**（每个核有自己的 L1/L2 缓存，导致可见性问题）和 **② 指令重排序**（编译器和 CPU 为了提高吞吐打乱指令顺序，导致有序性问题）。这两个优化对单线程是透明的，对多线程就成了 bug 来源。

> **关键洞察（迁移性）**：这不是 Java 独有的问题，而是**「多核 CPU + 共享内存」这个物理现实**带来的。所以 `volatile`、CAS、内存屏障这些概念，在 C/C++（内存序）、Go（channel 的 happens-before）、甚至数据库（隔离级别）里都有对应物。**理解了 Java 的 JMM，你就理解了并发这一整个学科。**

---

## 1. JMM：主内存 vs 工作内存

JMM 用「主内存 / 工作内存」抽象来描述可见性：

```
┌── 线程 A ──┐        ┌── 线程 B ──┐
│ 工作内存     │        │ 工作内存     │
│ 变量副本     │        │ 变量副本     │   ← 线程只操作自己的副本
└────┬────────┘        └────────┬────┘
     │  读写                   │
     ▼                         ▼
┌─────────────────────────────────────┐
│         主内存（所有变量共享）          │   ← 变量的「权威」存储
└─────────────────────────────────────┘
```

- **主内存**：所有线程共享，变量的「权威」存储（对应堆/方法区）。
- **工作内存**：每个线程私有，变量的一份**副本**（对应 CPU 缓存/寄存器，不完全等于虚拟机栈）。

**问题**：线程 A 改了工作内存里的副本，如果不「刷回主内存」，线程 B 永远看到旧值。这就是可见性问题。

> **注意**：这个「主内存/工作内存」是**抽象模型**，不一定物理上真实存在——它对应的是真实的 CPU 多级缓存（L1/L2/LLC）和寄存器。JMM 把这个物理现实抽象成一套规则，让程序员能推理「改动的可见性」。

---

## 2. volatile：解决「可见性 + 有序性」的最小工具

`volatile` 是 JMM 里最基础、也最容易被误解的关键字。它的语义是**两条保证**：

1. **可见性**：对 `volatile` 变量的写，会立即刷回主内存；读会从主内存读最新值。
2. **禁止重排序**：对 `volatile` 变量的读写周围，会插入「内存屏障」，禁止编译器/CPU 把相关指令重排。

| 能力 | volatile 能不能保证 | 说明 |
|---|---|---|
| 可见性 | ✅ 能 | 写立即可见 |
| 有序性 | ✅ 能 | 禁止重排序 |
| **原子性** | ❌ **不能** | `volatile int count; count++` 仍然不是原子的！ |

> **最常见的误解**：以为 `volatile` 能解决 `count++` 的并发问题。**不能**——`count++` 是「读-改-写」三步，`volatile` 只保证每次读到的都是最新值，但「读到最新值 → +1 → 写回」这三步之间，别的线程可能插进来，照样丢更新。**原子性要靠 CAS 或锁。**

**经典应用场景**：
- 状态标志位：`volatile boolean running = true`（一个线程改，其他线程读）。
- **双重检查锁（DCL）单例**：`private volatile static Singleton instance`——`volatile` 防止「对象还没初始化完，引用就被发布出去」的重排序问题。

---

## 3. happens-before：JMM 的「顺序规则」

`happens-before`（先行发生）是 JMM 的核心规则——它是**判断「两个操作之间是否存在顺序/可见性保证」的依据**。如果操作 A happens-before 操作 B，那么 A 的结果对 B 可见，且 A 在 B 之前执行。

**八条核心 happens-before 规则**（记住前几条就够用）：

| 规则 | 含义 |
|---|---|
| **程序顺序规则** | 同一线程内，前面的操作 happens-before 后面的操作 |
| **锁规则** | 一个锁的 unlock happens-before 后续对这个锁的 lock |
| **volatile 规则** | 对 volatile 的写 happens-before 后续对该 volatile 的读 |
| **传递性** | 若 A hb B，B hb C，则 A hb C |
| **线程启动/终止** | `start()` hb 线程内所有操作；线程内所有操作 hb `join()` 返回 |
| **中断规则** | 对线程的 `interrupt()` hb 被中断线程检测到中断 |

> **怎么用这条规则**：当你怀疑「线程 B 能不能看到线程 A 的修改」时，问一句「A 和 B 之间有没有一条 happens-before 链」。有，就可见；没有，就不保证（可能可见也可能不可见，取决于运气——这就是并发 bug「偶发难复现」的原因）。

---

## 4. 从 synchronized 到 CAS 到 AQS：并发工具的三层地基

Java 的所有并发工具，底层都建立在「三层」上。理解这三层，`java.util.concurrent` 里的东西就不再是「要背的 API」，而是「能推理的设计」：

### 4.1 第一层：synchronized（Monitor 管程）

`synchronized` 是 Java 最古老、也最「重」的锁，基于 **Monitor（管程）** 实现。它和 19 号笔记的 **Mark Word 锁升级**直接对应：

```
无锁 → 偏向锁（单线程反复加锁）→ 轻量级锁（CAS 自旋）→ 重量级锁（OS 互斥量）
```

- 底层是 `monitorenter` / `monitorexit` 字节码指令。
- **从 JDK 6 起做了大量优化**（锁升级、自旋、锁消除、锁粗化），所以「synchronized 很慢」是过时观念——现代 JVM 里它和 ReentrantLock 性能接近。

### 4.2 第二层：CAS（Compare-And-Swap，比较并交换）

CAS 是**无锁（lock-free）编程的基石**——`AtomicInteger`、`ConcurrentHashMap`、AQS 全都靠它：

```java
// AtomicInteger.incrementAndGet() 的底层逻辑
// 乐观地读当前值，比较是否没被改过，没改过才写入；失败就重试
while (true) {
    int old = value;              // 读旧值
    int newVal = old + 1;
    if (compareAndSet(old, newVal)) // 原子地「比较并交换」
        return newVal;
    // 被别人改了，重新循环
}
```

- CAS 是**CPU 指令级原子操作**（`cmpxchg`），由硬件保证「比较 + 交换」两步不可分割。
- **三大问题**：
  1. **ABA 问题**：值从 A 变 B 又变回 A，CAS 误以为没变（用版本号 `AtomicStampedReference` 解决）。
  2. **自旋开销**：竞争激烈时 CAS 会一直空转（所以竞争激烈时用锁反而更好）。
  3. **只能保证一个变量的原子性**（多变量用 `AtomicReference` 或锁）。

### 4.3 第三层：AQS（AbstractQueuedSynchronizer，抽象队列同步器）

AQS 是 **`ReentrantLock`、`Semaphore`、`CountDownLatch`、`ReentrantReadWriteLock` 等几乎所有 JUC 锁的公共父类**。它用一个 `volatile int state`（同步状态）+ 一个 FIFO 等待队列，实现了「锁」的通用骨架：

```
  volatile int state        ← 同步状态（0=未锁，1=已锁，>1=重入次数）
  + FIFO 双向队列           ← 拿不到锁的线程排队等待
  = 一个可复用的「锁框架」
```

- **为什么重要**：`ReentrantLock` 只是 AQS 的一个「填了 `tryAcquire/tryRelease` 具体逻辑」的子类。理解了 AQS，你就理解了**所有 JUC 锁的共同骨架**——「一个状态变量 + 一个队列 + CAS 抢锁」。

> **可迁移性检验**：Go 的 `sync.Mutex`（也是「状态 + 等待队列 + 原子 CAS」）、Rust 的 `std::sync::Mutex`、数据库的「行锁 + 锁等待队列」，底层都是**「一个状态 + 一个等待队列 + 一个原子操作」**这同一套骨架。AQS 是这个原则在 Java 里的集大成实现。

### 4.4 源码印证：`synchronized` 的锁升级在 `synchronizer.cpp` 里

> 前面说「锁是逐步升级的」，这在 HotSpot 源码里有明确的函数调用链。核心文件是 `src/hotspot/share/runtime/synchronizer.cpp`：

```cpp
// ① 快速加锁入口（src/hotspot/share/runtime/synchronizer.cpp）
void ObjectSynchronizer::fast_enter(Handle obj, BasicLock* lock,
                                    bool attempt_rebias, TRAPS) {
  if (UseBiasedLocking) {                       // 偏向锁开启时
    if (!SafepointSynchronize::is_at_safepoint()) {
      BiasedLocking::Condition cond =
          BiasedLocking::revoke_and_rebias(obj, attempt_rebias, THREAD);
      if (cond == BiasedLocking::BIAS_REVOKED_AND_REBIASED) {
        return;                                 // 偏向成功，直接返回（零原子操作）
      }
    }
  }
  slow_enter(obj, lock, THREAD);               // 偏向失败 → 走慢路径（CAS 轻量级锁）
}

// ② 慢路径：先尝试 CAS 上「轻量级锁」（栈锁 stack-locking）
void ObjectSynchronizer::slow_enter(Handle obj, BasicLock* lock, TRAPS) {
  markWord mark = obj->mark();
  if (mark.is_neutral()) {                     // 无锁状态
    lock->set_displaced_header(mark);          // 把原 markWord 存进线程栈的锁记录
    if (mark == obj->cas_set_mark(markWord::from_pointer(lock), mark)) {
      return;                                  // CAS 成功 → 轻量级锁，无阻塞
    }
    // CAS 失败（有竞争）→ 落到下面的 inflate
  }
  // 竞争激烈 → 膨胀成重量级锁（ObjectMonitor）
  ObjectMonitor* m = inflate(THREAD, obj(), inflate_cause_monitor_enter);
  m->enter(THREAD);                            // 进入 monitor（可能阻塞）
}

// ③ inflate：把对象从「轻量级锁」升级成「重量级锁」
// 关键：把对象头的 markWord 换成「指向 ObjectMonitor 的指针 + monitor 标记」
//（对应 19 号笔记 markWord.hpp 里的 encode(ObjectMonitor*)）
```

> **这段源码印证了什么**：
> - `fast_enter` 里 `UseBiasedLocking` 分支 → 偏向锁（注意：**JDK 15 起 `UseBiasedLocking` 默认关闭**，所以现代 JVM 上来就跳过这步，直接 CAS 轻量级锁）。
> - `slow_enter` 里 `is_neutral()` + `cas_set_mark()` → 轻量级锁（CAS 自旋，无 OS 阻塞）。
> - `inflate()` → 重量级锁（升级到 OS 级 ObjectMonitor）。
> - 这就是「无锁 → 偏向锁 → 轻量级锁（CAS）→ 重量级锁（Monitor）」的**完整源码证据链**。

### 4.5 源码印证：AQS 的「一个 state + 一个队列 + 一个 CAS」

> AQS 是 `java.util.concurrent.locks.AbstractQueuedSynchronizer`，源码在 `src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java`。它只有三个核心成员：

```java
// AbstractQueuedSynchronizer.java（Doug Lea 编写）
public abstract class AbstractQueuedSynchronizer
    extends AbstractOwnableSynchronizer {

    private transient volatile Node head;   // 等待队列头（FIFO 双向链表）
    private transient volatile Node tail;   // 等待队列尾

    private volatile int state;             // 同步状态（volatile，语义同可见性）

    // 原子地「比较并交换」state（CAS 的核心）
    protected final boolean compareAndSetState(int expect, int update) {
        return STATE.compareAndSet(this, expect, update);  // VarHandle CAS
    }

    // 获取锁的顶层模板（final，不可覆盖）
    public final void acquire(int arg) {
        if (!tryAcquire(arg) &&                        // ① 先乐观地试一次
            acquireQueued(addWaiter(Node.EXCLUSIVE), arg))  // ② 失败则入队等待
            selfInterrupt();
    }
}
```

**Doug Lea 在类注释里写的「使用方式」**（最精炼的 AQS 心法）：

```java
// 摘自 AbstractQueuedSynchronizer 的 Javadoc 注释（官方给出的 Mutex 示例）
class Mutex {
    private static class Sync extends AbstractQueuedSynchronizer {
        // 获取锁：state 从 0 → 1（CAS）
        protected boolean tryAcquire(int acquires) {
            assert acquires == 1;
            if (compareAndSetState(0, 1)) {
                setExclusiveOwnerThread(Thread.currentThread());
                return true;
            }
            return false;
        }
        // 释放锁：state 从 1 → 0
        protected boolean tryRelease(int releases) {
            setExclusiveOwnerThread(null);
            setState(0);
            return true;
        }
    }
    private final Sync sync = new Sync();
    public void lock()   { sync.acquire(1); }   // 全部委托给 AQS
    public void unlock() { sync.release(1); }
}
```

> **关键洞察**：`ReentrantLock` 的 `lock()`/`unlock()` 最终只是「实现 `tryAcquire`/`tryRelease` 两个方法，其余排队、阻塞、唤醒全交给 AQS 的 `acquire`/`release`」。**理解了这几十行，你就理解了所有 JUC 锁的共同骨架。**

### 4.6 源码印证：CAS 到底「原子」在哪——从 Unsafe 到 CPU 指令

> CAS 的「原子性」不是 Java 代码保证的，而是一路下沉到 **CPU 指令**。调用链是：

```
AtomicInteger.incrementAndGet()
  → Unsafe.compareAndSwapInt(...)          // jdk.internal.misc.Unsafe（native）
    → HotSpot 的 atomic_linux_x86.cpp       // src/hotspot/os_cpu/linux_x86/
      → 内联汇编：lock cmpxchg 指令          // CPU 的「锁总线/锁缓存行」原子指令
```

```cpp
// src/hotspot/os_cpu/linux_x86/atomic_linux_x86.cpp（概念示意）
// 最终的 CAS 落到一条带 LOCK 前缀的 cmpxchg 指令：
//   lock cmpxchgl %reg, (mem)
// LOCK 前缀保证「读-比较-写」三步在 CPU 缓存一致性协议层面原子完成
```

> **可迁移性**：`lock cmpxchg` 这条指令是 x86 的硬件原子操作，**和语言无关**——Go 的 `atomic.CompareAndSwapInt32`、Rust 的 `AtomicUsize::compare_exchange`、C++ 的 `std::atomic::compare_exchange_strong`，最终都编译成**同一条 `lock cmpxchg`**。这就是为什么「CAS 是并发世界的公理」——它建立在 CPU 硬件之上，任何语言都绕不开。

---

## 5. 一张「并发工具怎么选」的速查

| 场景 | 首选 | 底层 |
|---|---|---|
| 简单互斥、代码块加锁 | `synchronized` | Monitor + 锁升级 |
| 需要「可中断、可超时、可公平」的锁 | `ReentrantLock` | AQS |
| 计数器、累加 | `AtomicInteger` / `LongAdder` | CAS（LongAdder 分片减少竞争） |
| 读写分离 | `ReentrantReadWriteLock` / `StampedLock` | AQS |
| 线程协作（等 N 个任务） | `CountDownLatch` / `CyclicBarrier` | AQS |
| 限流、信号量 | `Semaphore` | AQS |
| 并发容器 | `ConcurrentHashMap`、`CopyOnWriteArrayList` | CAS + 分段锁 |
| 生产者-消费者 | `BlockingQueue`（`ArrayBlockingQueue` 等） | 锁 + Condition |
| 异步编排 | `CompletableFuture` | 状态机 + 回调（非锁） |
| 海量并发（Java 21+） | **虚拟线程** `Thread.ofVirtual()` | 不占 OS 线程（见 18 号笔记 §1.4） |

> **一句话选型**：能 `synchronized` 就 `synchronized`（简单、JVM 已深度优化）；需要高级功能（超时/公平/可中断）再上 `ReentrantLock`；高频计数用 `LongAdder`；海量短任务用虚拟线程。

---

## 6. 自检问题

1. 并发的三大难题（可见性、原子性、有序性）分别由什么引起？各用什么 Java 手段解决？
2. `volatile` 能保证什么、不能保证什么？为什么 `volatile int count; count++` 仍然有竞态？
3. 什么是 happens-before？举一个「A 修改了变量，B 一定能看到」的例子，并说清这条 happens-before 链。
4. `synchronized` 从无锁到重量级锁，经过哪些状态？为什么「synchronized 很慢」是过时观念？
5. CAS 的三大问题是什么？ABA 问题怎么解决？
6. AQS 的核心是「一个什么 + 一个什么 + 一个什么」？为什么 `ReentrantLock` 只是 AQS 的一个子类？
7. AQS、Go 的 `sync.Mutex`、数据库的行锁等待队列，有什么共同骨架？
8. 竞争激烈时，为什么「CAS 自旋」反而不如「重量级锁」？什么时候该选 CAS、什么时候该选锁？

---

## 相关笔记

- [19-jvm-memory-object-layout.md](19-jvm-memory-object-layout.md)：线程私有/共享内存地图、Mark Word 锁状态——本笔记的物理前提
- [21-jvm-bytecode-classload-gc.md](21-jvm-bytecode-classload-gc.md)：字节码（`monitorenter` 等指令）、类加载
- [22-distributed-lock.md](../distributed/22-distributed-lock.md)：本笔记的 CAS/锁升级，在分布式层面的「同一原则」
- [41-idempotency-anti-fraud.md](../distributed/41-idempotency-anti-fraud.md)：并发下的幂等、防重（超时重试的配合）
- [10.1-process-thread-scheduler.md](../os/10.1-process-thread-scheduler.md)：线程调度、上下文切换——并发的 OS 前提
- [08-ai-production-code.md](../ai/08-ai-production-code.md)：AI 生成并发代码最容易错的地方（可见性/竞态是人审重点）
