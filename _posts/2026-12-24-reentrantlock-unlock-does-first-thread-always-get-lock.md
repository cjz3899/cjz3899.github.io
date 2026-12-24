---
title: Java 并发面试：ReentrantLock 解锁后，排第一的线程一定能拿到锁吗？
date: 2026-12-24 23:00:00 +0800
categories: [JDK]
tags: [Java, ReentrantLock, AQS]
description: 从 AQS 的 state、持有者记录和等待队列讲起，说清 ReentrantLock 解锁唤醒后为什么还要重新抢锁、非公平锁为何能插队，以及公平锁与 tryLock 的例外。
mermaid: true
comments: true
toc: true
---

线程 A 正拿着锁，B 已经排在队首等了半天，A 完全释放了锁，B 还没重新拿到它，线程 C 就来了。谁能先进入临界区？

如果用的是默认的 `new ReentrantLock()`，**C 有机会抢在 B 前面**。想讲清楚原因，得把“唤醒 B”和“B 拿到锁”拆开看。

## 1. AQS 管哪部分？

想象你在等一间只有一把钥匙的会议室。前一个人归还钥匙，前台叫到你的号，你听见叫号后走到前台，这中间有一段时间间隔。假如前台允许新来的人直接取走空闲的钥匙，你就可能还得等。（被插队了😡）

Java 里的 [AQS（AbstractQueuedSynchronizer，抽象队列同步器）](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html) 负责管理等待队列，安排线程在获取失败后等待，并在有机会时唤醒它们。至于谁能取走钥匙，由具体同步器定规则。

`ReentrantLock` 内部有个继承 AQS 的 `Sync` 。理解它，先分清三件事：

| 看哪里                      | 回答什么问题         | A 持锁两次、B 等待时 |
| --------------------------- | -------------------- | -------------------- |
| AQS 的 `volatile int state` | 这把锁被持有了几次？ | 2                    |
| `exclusiveOwnerThread`      | 谁持有锁？           | A                    |
| AQS 同步队列                | 谁在等锁？           | B 是第一个等待者     |

为什么要单独记录持有者？因为看到 `state==2`，你知道锁被拿了两次，要判断当前线程能不能再次进入，还得知道它是不是 A。

## 2. 从 A 加锁到 B 被唤醒

### A 第一次加锁，为什么要用 CAS？

假设 A 和 B 同时看到 `state==0`，如果各自直接写入1，两个线程都可能以为自己拿到了锁。即使字段加了 `volatile`，分开的读取和写入仍然可能交错执行。

默认非公平锁可以用 `compareAndSetState(0, 1)` 尝试占用空闲的锁，CAS 把比较和更新合成一次原子操作。只要中间没人释放锁，这一轮就只有一个线程能成功，假设 A 赢了，它会把持有者记为自己。

> **说明：为什么默认使用非公平锁？**
>
> 线程 A 刚释放锁，等待队列中的线程 B 虽然被唤醒，但还没有获得 CPU 调度，而线程 D 此时正在 CPU 上运行。
>
> 公平锁必须等待 B 获取锁，而非公平锁允许 D 直接竞争锁，从而减少锁的空闲时间，在一些场景下减少线程切换开销，提高系统吞吐量。
>
> ```java
> // 默认使用非公平锁
> ReentrantLock lock = new ReentrantLock();
>
> // 公平锁
> ReentrantLock lock = new ReentrantLock(true);
>
> // 非公平锁
> ReentrantLock lock = new ReentrantLock(false);
> ```

### B 抢锁失败，会一直占着 CPU 吗？

B 走到 AQS 的获取流程后，还有机会重试，持续获取失败时，AQS 会把 B 包装成节点，加入一个基于 CLH 锁思想改造的 FIFO（先进先出）双向队列，满足阻塞条件后，B 会通过 `LockSupport.park()` 暂停执行。

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 218" width="100%" role="img" aria-label="A 持锁，B 位于头节点之后。A 完全释放锁后，B 被唤醒，与新来的 C 竞争空闲的锁">
<rect width="720" height="218" rx="12" fill="#f4f7fb"/>
<g font-family="system-ui,sans-serif" font-size="16" text-anchor="middle" fill="#183450">
<rect x="20" y="22" width="214" height="54" rx="8" fill="#dbeafe" stroke="#2563eb"/>
<text x="127" y="55">A 持锁 · state = 1</text>
<rect x="284" y="22" width="160" height="54" rx="8" fill="#fff" stroke="#64748b"/>
<text x="364" y="55">head 头节点</text>
<text x="480" y="56" font-size="26">⇄</text>
<rect x="516" y="22" width="184" height="54" rx="8" fill="#fff1d6" stroke="#b45309"/>
<text x="608" y="55">B 等待 · tail</text>
<text x="127" y="112">↓ A 完全释放</text>
<text x="608" y="112">↓ B 被唤醒</text>
<rect x="20" y="137" width="214" height="56" rx="8" fill="#ccfbf1" stroke="#0f766e"/>
<text x="127" y="171">锁空闲 · state = 0</text>
<path d="M520 150 H250 l10 -6 m-10 6 10 6 M520 185 H250 l10 -6 m-10 6 10 6" fill="none" stroke="#355472" stroke-width="2"/>
<text x="608" y="156">B 重新尝试</text>
<text x="608" y="191">C 直接尝试</text>
</g></svg>

图中有个容易看错的地方，**B 排在等待者的第一位，对应的节点却在 head 后面。** 这里的 head 是队列的起点，不能靠它判断谁持锁。A 在无竞争时就能拿到锁，甚至不需要创建队列节点。

### A 解锁，为什么 B 还要再抢？

假设 A 只加过一次锁，A 调用 `unlock()`，释放逻辑会校验持有者，清除持有者记录，把 `state` 写回 0。AQS 随后按需调用 `LockSupport.unpark(B)`，让 B 有机会继续运行。

接下来，默认非公平锁允许出现这样的顺序：

| 时刻 | 发生了什么                                | state |
| ---- | ----------------------------------------- | ----- |
| ①    | A 完全释放锁，唤醒 B                      | 0     |
| ②    | B 还没执行到获取逻辑，C 先用 CAS 成功加锁 | 1     |
| ③    | B 恢复执行，发现持有者是 C，只能继续等    | 1     |
| ④    | C 完全释放锁                              | 0     |
| ⑤    | B 再次尝试并成功                          | 1     |

B 成功后，AQS 才会把 B 所在的节点设为新的 head，并清掉节点里的等待线程引用。

这就解释了开头的问题：**唤醒让 B 可以继续执行，获取成功才让 B 有权进入临界区。**

## 3. 写段 Java 验证重入和释放

把场景稍微改一下，A 在外层方法里加锁，又调用了一个使用同一把锁的内层方法，内层方法执行完一次 `unlock()` ，B 能进来吗？

把下面的代码保存为 `AqsDemo.java`，运行 `java AqsDemo.java`。主线程扮演 A，B 在两个明确的时间点尝试拿锁。

```java
public class AqsDemo {
    private static final ReentrantLock lock = new ReentrantLock();

    static void probe() throws InterruptedException {
        Thread b = new Thread(() -> {
            // 立即返回，避免 A 等 B 结束、B 又等 A 解锁
            boolean acquired = lock.tryLock();
            try {
                System.out.println("B 获取成功 = " + acquired);
            } finally {
                if (acquired) lock.unlock();
            }
        }, "B");
        b.start();
        b.join(); // 等这次探测结束，A 再执行下一步
    }

    public static void main(String[] args) throws InterruptedException {
        lock.lock();
        try {
            lock.lock(); // 同一线程再次获取同一把锁
            try {
                System.out.println("A 持有次数 = " + lock.getHoldCount());
            } finally {
                lock.unlock();
            }
            System.out.println("A 持有次数 = " + lock.getHoldCount());
            probe();
        } finally {
            lock.unlock();
        }
        System.out.println("A 持有次数 = " + lock.getHoldCount());
        probe();
    }
}
```

运行结果：

```
A 持有次数 = 2
A 持有次数 = 1
B 获取成功 = false
A 持有次数 = 0
B 获取成功 = true
```

示意图：

```mermaid
sequenceDiagram
    participant A as 主线程 A
    participant B as 线程 B
    A->>A: lock()，state = 1
    A->>A: lock()，state = 2
    A->>A: unlock()，state = 1
    A->>B: b.start()
    Note over A: b.join() 等待 B 结束
    B->>B: tryLock() 获取失败
    B-->>A: B 执行结束
    A->>A: unlock()，state = 0
    A->>B: 再次创建并启动 B
    Note over A: b.join() 等待 B 结束
    B->>B: tryLock() 获取成功
    B->>B: unlock()
    B-->>A: B 执行结束
```

第一次解锁后，计数从 2 降到 1，A 仍是持有者，只有最后一次解锁让计数归零，其他线程才有机会拿到锁。**每次成功的加锁都要配对一次解锁。**

这里每次探测都新建一个名叫 B 的线程。用另一个线程很关键，换成 A 自己调用 `tryLock()`，它会重入成功。这个实验只验证释放时机，立即返回的 `tryLock()` 不会演示排队或唤醒。

## 4. 面试追问

### 队列是 FIFO，为什么还能插队？

FIFO 描述已入队节点的排列顺序，新来的线程在入队前能否直接拿锁，取决于获取策略。

`new ReentrantLock(true)` 开启公平模式，普通 `lock()` 获取空闲锁时会考虑是否已有线程排在前面，相关检查可以看 `hasQueuedPredecessors()`，公平锁也允许持有者重入。

有个常考的例外。即使是公平锁，**无参 `tryLock()` 也允许插队**，如果你希望立即尝试且遵守公平策略，可以用 `tryLock(0, TimeUnit.SECONDS)`，同时处理 `InterruptedException`。

### 为什么说 AQS 用了模板方法模式？

看独占获取的分工就够了，AQS 的 `acquire(arg)` 负责组织尝试获取、失败排队和恢复后重试，子类通过 `tryAcquire(arg)` 定义什么情况下能成功。

释放也一样。子类的 `tryRelease(arg)` 告诉 AQS 是否已经完全释放，回想刚才的实验，计数从 2 降到 1 时，解锁操作正常完成，但 `tryRelease` 返回的是 `false`，这个返回值表示**还没完全释放**。

### CountDownLatch 也用 AQS，它锁住了谁？

拿发消息等响应的场景举例。主线程创建 `new CountDownLatch(1)`，发出请求后调用 `await()`，接收响应的回调线程调用 `countDown()` 把计数减到 0，主线程就可以继续了，即使回调先执行，后面的 `await()` 也能直接通过。

这里没有哪个线程需要归还锁。换一个同步器，`state` 的含义就变了。

| 同步器         | 模式 | state 的含义 | 什么时候能通过                 |
| -------------- | ---- | ------------ | ------------------------------ |
| ReentrantLock  | 独占 | 持有次数     | 成功取得空闲锁，或持有者重入   |
| Semaphore      | 共享 | 剩余许可数   | 按获取策略成功扣减所需许可     |
| CountDownLatch | 共享 | 剩余计数     | 计数为 0，所有等待者都可以通过 |

共享模式下，子类通过 `tryAcquireShared` 和 `tryReleaseShared` 定义规则。共享意味着一次状态变化可能让多个线程通过，具体能过几个，要看同步器的规则。

## 5. 面试时怎么回答“你了解 AQS 吗？”

> AQS 是 Java 用来实现同步器的抽象类。它维护一个 volatile int 类型的 state 和一个 FIFO 等待队列，子类定义状态的含义和获取、释放规则，AQS 处理排队、阻塞和唤醒。
>
> 以 ReentrantLock 为例，state 记录持有次数。线程可以用 CAS 尝试获取空闲锁，同一线程重入时计数加一，被唤醒的线程还要重新竞争，所以非公平锁下新来的线程也可能先拿到锁。

如果面试官继续追问共享模式，就用 CountDownLatch 解释为什么计数归零后多个线程都能通过。

## 参考资料

- [Java 21 · AbstractQueuedSynchronizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html) — 对照独占与共享模式的模板方法。
- [Java 21 · ReentrantLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html) — 重点看两个 tryLock 重载的公平性差异。
