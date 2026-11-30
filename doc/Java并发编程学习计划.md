# Java 并发编程学习计划

> 目标：不只是会用并发工具，而是吃透 JMM、AQS、线程池三条主线，能在 OMS / MES 项目中定位并发问题、落地并发控制方案。
> 用法：学完一项勾一项，阶段全部勾完更新总览表进度。

## 总览

| 阶段  | 主题        | 状态      | 进度  |
| --- | --------- | ------- | --- |
| 一   | Java 并发基础 | 已完成     | 8/8 |
| 二   | AQS 核心原理  | **进行中** | 0/8 |
| 三   | 线程协作工具    | 未开始     | 0/6 |
| 四   | 线程池       | 未开始     | 0/9 |
| 五   | 高级并发编程    | 未开始     | 0/8 |
| 六   | 并发问题与性能优化 | 未开始     | 0/7 |
| 七   | 实际项目应用    | 重点实践    | 0/8 |

推进方式：一 → 二 → 三 → 四 → 五 → 六 为主线；第七阶段（项目实践）从第四阶段开始穿插进行，每学完一块工具就回项目里找落点。

---

## 第一阶段：Java 并发基础 `已完成`

- [x] 线程与进程、线程生命周期
- [x] 线程安全与竞态条件
- [x] 原子操作、AtomicInteger、AtomicBoolean
- [x] synchronized、对象锁、类锁
- [x] ReentrantLock、公平锁、非公平锁
- [x] volatile、可见性、有序性
- [x] CAS、ABA 问题
- [x] JMM、happens-before

---

## 第二阶段：AQS 核心原理 `进行中，当前阶段`

> 目标：读懂 AQS「state + FIFO 队列」的设计，能独立讲清 ReentrantLock 加锁 / 释放锁的完整流程。这是 JUC 的地基，后面的 Semaphore、CountDownLatch、线程池都构建在它之上。

- [ ] AQS 是什么，为什么需要 AQS
- [ ] AQS 的核心结构：state、FIFO 等待队列
- [ ] 独占锁与共享锁
- [ ] 线程获取锁、释放锁的底层流程
- [ ] CLH 队列与同步队列
- [ ] Condition 条件队列与 await / signal
- [ ] ReentrantLock 如何基于 AQS 实现
- [ ] Semaphore、CountDownLatch 与 AQS 的关系

自测标准：不看资料画出「线程 A 持锁、线程 B/C 排队」时同步队列的状态变化。

---

## 第三阶段：Java 线程协作工具 `未开始`

> 目标：掌握 wait/notify 之外的全部 JUC 协作工具，知道什么场景选哪个。

- [ ] wait、notify、notifyAll
- [ ] Condition、await、signal、signalAll
- [ ] CountDownLatch：等待多个任务完成
- [ ] CyclicBarrier：多个线程相互等待
- [ ] Semaphore：控制并发访问数量
- [ ] Phaser：动态分阶段线程协调

---

## 第四阶段：线程池 `未开始`

> 目标：能按业务场景正确配置线程池参数，能讲清任务提交后的完整执行流程，能在 Spring Boot 里规范地托管线程池。

- [ ] 为什么需要线程池
- [ ] Executor、ExecutorService
- [ ] ThreadPoolExecutor 核心参数
- [ ] 核心线程、最大线程、空闲线程
- [ ] 任务队列 BlockingQueue
- [ ] 拒绝策略及其应用
- [ ] 线程池执行任务的完整流程
- [ ] 线程池参数配置与监控
- [ ] Spring Boot 中的线程池配置

---

## 第五阶段：高级并发编程 `未开始`

> 目标：掌握异步编排与并发容器，能改造项目里的串行逻辑为并行。

- [ ] ThreadLocal：线程本地变量
- [ ] InheritableThreadLocal
- [ ] CompletableFuture：异步任务编排
- [ ] ForkJoinPool：分治任务
- [ ] ConcurrentHashMap：并发集合
- [ ] CopyOnWriteArrayList
- [ ] BlockingQueue：阻塞队列
- [ ] 生产者消费者模型

---

## 第六阶段：并发问题与性能优化 `未开始`

> 目标：遇到并发 bug 有一套排查方法论，而不靠猜。

- [ ] 死锁：产生原因与排查
- [ ] 活锁与饥饿
- [ ] 锁升级与锁优化
- [ ] 锁粗化与锁消除
- [ ] 伪共享与缓存行
- [ ] 线程上下文切换
- [ ] JVM 线程问题排查：jstack、jcmd

---

## 第七阶段：实际项目应用 `重点实践`

> 目标：每一项都在公司项目里找一个真实落点，能落地、能讲清方案取舍。这一阶段不分先后，随主线学习穿插推进。

- [ ] 销售订单重复提交控制
- [ ] 库存并发扣减与超卖处理
- [ ] WIP 生产任务并发处理
- [ ] 定时任务并发控制
- [ ] MQ 消息重复消费与幂等
- [ ] Redis 分布式锁
- [ ] MySQL 乐观锁、悲观锁
- [ ] 多线程批量导入、数据同步
