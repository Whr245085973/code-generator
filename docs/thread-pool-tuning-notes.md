# Java 线程池参数优化笔记

## 1. 为什么需要线程池参数优化

线程池不是“配上就行”，它本质上是在 **吞吐、延迟、内存、稳定性** 之间做平衡。

如果参数不合理，常见后果有：

- **线程开太少**：CPU 利用率低，任务排队严重，请求响应慢。
- **线程开太多**：线程切换频繁，CPU 被上下文切换拖垮，GC 压力增大。
- **队列太大**：看起来系统没报错，但任务越堆越多，最终导致高延迟、内存膨胀，问题暴露更晚。
- **队列太小 + 拒绝策略不合适**：突发流量下直接大量拒绝，业务抖动明显。
- **默认线程池误用**：`Executors.newFixedThreadPool()` 和 `newSingleThreadExecutor()` 底层队列接近无界，`newCachedThreadPool()` 线程数几乎无上限，线上风险很高。

一句话总结：**线程池优化不是为了“更快”，而是为了“可控地快”和“稳定地扛住峰值”。**

---

## 2. 核心参数分别影响什么

`ThreadPoolExecutor` 关键参数：

- `corePoolSize`：核心线程数。常驻线程数，决定常态处理能力。
- `maximumPoolSize`：最大线程数。突发流量时的上限。
- `workQueue`：阻塞队列。决定任务是“排队”等待，还是“扩容线程”。
- `keepAliveTime`：非核心线程空闲多久回收。
- `RejectedExecutionHandler`：满载后的处理策略。
- `ThreadFactory`：线程名、是否守护线程、异常处理等。

要点：

- **核心线程数决定平时效率**
- **最大线程数决定峰值兜底能力**
- **队列长度决定系统是“削峰”还是“快速失败”**
- **拒绝策略决定满载时业务怎么退化**

---

## 3. 参数优化的实现思路

### 3.1 先分清任务类型

不要脱离业务谈参数，先判断线程池执行的是哪类任务：

#### CPU 密集型

例如：加密、压缩、复杂计算、规则引擎。

特点：线程大部分时间都在占用 CPU。

建议：

- `corePoolSize` 约等于 `CPU核数` 或 `CPU核数 + 1`
- `maximumPoolSize` 不要比核心线程数大太多
- 队列不宜过长，避免计算任务无限堆积

#### IO 密集型

例如：数据库查询、RPC 调用、HTTP 调用、文件读写。

特点：线程大量时间在等待外部资源返回。

建议：

- 线程数通常可以比 CPU 核数大
- 常见经验：`CPU核数 * 2` 起步，或用公式  
  `最佳线程数 ≈ CPU核数 * (1 + 等待时间 / 计算时间)`
- 必须结合压测，而不是只套公式

#### 混合型

例如：接口请求中既查库又做计算。

建议：

- **拆线程池**，不要所有任务混在一个池里
- 数据库访问、下游调用、异步计算最好分池隔离

这一步很关键：**线程池优化的第一原则不是调参，而是隔离。**

---

### 3.2 明确业务目标

需要先回答几个问题：

- 目标是提吞吐，还是压延迟？
- 请求峰值并发多少？
- 任务平均耗时、P95 耗时多少？
- 是否允许丢任务？
- 满载时是降级、阻塞调用方，还是快速失败？

如果这些问题没有答案，调参基本只能靠猜。

---

### 3.3 设计队列，不要迷信“大队列”

很多线上问题不是线程数不够，而是 **队列设计错误**。

#### 队列过大

- 优点：短期内不拒绝任务
- 缺点：延迟被隐藏，风险被后移，容易堆内存

#### 队列过小

- 优点：能快速暴露系统瓶颈
- 缺点：峰值期间容易触发拒绝

实战建议：

- 对实时任务：**小队列/有界队列**
- 对可缓冲任务：可以适当放大队列，但必须监控积压长度和等待时长
- 不建议无界队列

常见选择：

- `ArrayBlockingQueue`：有界、稳定、适合明确容量控制
- `LinkedBlockingQueue`：默认容量很大，使用时最好显式指定容量
- `SynchronousQueue`：不存任务，直接交给线程执行，适合快速扩容模型

---

### 3.4 拒绝策略要和业务退化方案绑定

线程池满了不是异常情况，而是容量边界被打满的正常现象，所以一定要提前定义“满了怎么办”。

#### 常见策略

- `AbortPolicy`：直接抛异常。适合必须显式感知失败的场景。
- `CallerRunsPolicy`：由提交任务的线程自己执行。适合给上游施加反压。
- `DiscardPolicy`：直接丢弃。只适合允许丢数据的低价值任务。
- `DiscardOldestPolicy`：丢弃队列中最旧任务。使用要谨慎。

实战建议：

- 核心业务：优先 `AbortPolicy` 或自定义拒绝策略，记录日志和监控
- 非核心异步任务：可以考虑 `CallerRunsPolicy` 或有限度丢弃
- 最好自定义 `RejectedExecutionHandler`，把任务类型、队列长度、活跃线程数、调用链信息打到日志/监控里

---

### 3.5 监控先行，再做二次优化

没有监控，就没有真正的调优。

至少要监控这些指标：

- 当前线程池大小 `poolSize`
- 活跃线程数 `activeCount`
- 队列积压数 `queue.size()`
- 任务总数 `taskCount`
- 已完成任务数 `completedTaskCount`
- 拒绝次数
- 任务等待时间
- 任务执行时间

重点看两个信号：

1. **活跃线程长期打满 + 队列持续增长**  
   说明处理能力不足，要么加线程，要么拆池，要么优化下游耗时。

2. **线程数很大但 CPU 不高，响应依然慢**  
   通常说明线程都卡在 IO/锁竞争/下游依赖上，不是简单加线程能解决。

---

## 4. 一个可落地的实现示例

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

public final class BizThreadPools {

    public static ThreadPoolExecutor orderExecutor() {
        int cores = Runtime.getRuntime().availableProcessors();

        ThreadFactory factory = new ThreadFactory() {
            private final AtomicInteger seq = new AtomicInteger(1);

            @Override
            public Thread newThread(Runnable r) {
                Thread thread = new Thread(r);
                thread.setName("order-pool-" + seq.getAndIncrement());
                thread.setUncaughtExceptionHandler((t, e) ->
                        System.err.println("Thread " + t.getName() + " error: " + e.getMessage()));
                return thread;
            }
        };

        return new ThreadPoolExecutor(
                cores,
                cores * 2,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(200),
                factory,
                new ThreadPoolExecutor.CallerRunsPolicy()
        );
    }
}
```

这个示例背后的思路是：

- 常态线程数按 CPU 核数设置
- 峰值时允许扩到 2 倍
- 队列限制为 200，避免无限堆积
- 用 `CallerRunsPolicy` 给上游施加反压，防止系统悄悄打爆
- 自定义线程名，方便排查问题

这不是通用最优值，但这是一个 **比默认线程池安全得多** 的起点。

---

## 5. 常见误区

- **误区 1：线程越多越快**  
  错。线程多到一定程度后，性能会因为切换、锁竞争、内存占用而下降。

- **误区 2：队列越大越稳**  
  错。很多时候只是把故障从“立即失败”变成“延迟雪崩”。

- **误区 3：所有异步任务共用一个线程池**  
  错。慢任务会拖垮快任务，必须按业务隔离。

- **误区 4：只看平均耗时调线程池**  
  错。应该重点关注峰值并发和 P95/P99 延迟。

- **误区 5：参数调一次就结束**  
  错。线程池参数本质上和流量模型、机器规格、下游性能强相关，需要持续观察和迭代。

---

## 6. 实战结论

线程池调优可以按下面的顺序落地：

1. **先分类**：CPU 密集、IO 密集、混合任务分开看
2. **先隔离**：不同业务、不同下游尽量分池
3. **先限流**：队列必须有界，拒绝策略必须明确
4. **先监控**：线程数、队列长度、拒绝次数、等待时长必须可观测
5. **再压测**：用压测数据修正 `corePoolSize / maximumPoolSize / queueCapacity`

最终目标不是把线程池调到“理论最优”，而是让系统在正常流量下高效，在峰值流量下可控，在异常情况下可退化。
