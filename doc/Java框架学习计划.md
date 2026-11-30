# Java 框架学习计划

> 目标：不按框架名死记 API，每个知识点按「会使用 → 理解原理 → 能排查问题 → 能按业务选型」四层标准学习。
> 现状：从零开始，学完一项勾一项。当前技术栈 Java 8 + Spring Boot 2.7.18 + MyBatis XML + Redis + Nacos + Feign，学习内容以此为主线。
> 并发编程（JUC / AQS / 线程池）已单独成篇，见 [[Java并发编程学习计划]]，本文不重复展开。

## 四层学习法

以 `@Transactional` 为例，其余框架照此标准执行：

| 层次       | 标准                    |
| -------- | --------------------- |
| 第一层：会使用  | 知道如何添加 @Transactional |
| 第二层：理解原理 | 理解 AOP、代理对象、事务管理器     |
| 第三层：排查问题 | 能定位事务失效、异常回滚问题        |
| 第四层：业务应用 | 能解决跨服务事务、分布式事务问题      |

## 推荐学习顺序

完整知识地图见下方各阶段，实际推进按下表顺序，不要求全部学完才实战：

| 顺序 | 主题 | 重要程度 |
| --- | --- | --- |
| 01 | Java 集合、反射、注解、动态代理 | 必学 |
| 02 | Java 并发、JUC、AQS、线程池 | 必学 |
| 03 | Spring IoC、DI、AOP、事务 | 必学 |
| 04 | Spring Boot 自动配置与启动流程 | 必学 |
| 05 | MyBatis 执行原理与插件机制 | 必学 |
| 06 | Redis、Redisson、分布式锁 | 必学 |
| 07 | RabbitMQ、消息可靠性、幂等 | 必学 |
| 08 | Spring Cloud、Nacos、Feign、Gateway | 必学 |
| 09 | Spring Security、JWT、权限体系 | 高 |
| 10 | JVM 调优、性能分析、GC | 高 |
| 11 | 分布式事务、高可用、系统架构 | 高 |
| 12 | Docker、K8s、CI/CD | 高 |
| 13 | LangChain4j、RAG、Agent | 拓展 |

---

## 第一阶段：Java 基础进阶 `必学，框架的地基`

> Spring 的底层原理（IoC、AOP、事务）离不开这一阶段，优先补齐反射、注解、动态代理三块。

- [ ] JVM：内存结构、类加载、双亲委派 `高`
- [ ] JVM：GC、垃圾回收器、内存溢出排查 `高`
- [ ] 集合：HashMap、ConcurrentHashMap `高`
- [ ] 反射：Class、Field、Method、动态调用 `高`
- [ ] 注解：自定义注解、元注解、运行时解析 `高`
- [ ] 动态代理：JDK 动态代理、CGLIB `高`
- [ ] 泛型：泛型擦除、泛型上下限 `中`
- [ ] IO：BIO、NIO、AIO `中`
- [ ] 并发编程（JUC、AQS、线程池）`必学` —— 见 [[Java并发编程学习计划]]，学完勾此项即可
  - [ ] 后续进阶补充项：LongAdder、StampedLock（已在并发计划第五、六阶段覆盖）

---

## 第二阶段：Spring Framework 核心 `必学，投入最多时间`

> Java 后端最重要的框架之一。以下重点问题每条都对应实际排查过的 @Resource 注入、Bean 创建异常、事务问题，能独立回答再勾选。

- [ ] IoC：控制反转、Bean 管理
- [ ] DI：构造器注入、Setter 注入、字段注入
- [ ] Bean：Bean 生命周期、作用域
- [ ] 容器：BeanFactory、ApplicationContext
- [ ] 配置：XML 配置、Java Config、@Configuration
- [ ] 注解：@Component、@Service、@Repository
- [ ] 自动装配：@Autowired、@Resource、@Qualifier
- [ ] AOP：切面、切点、通知、代理对象
- [ ] 事务：@Transactional、事务传播机制
- [ ] 事务：隔离级别、事务失效场景
- [ ] 事件：ApplicationEvent、监听器
- [ ] 扩展机制：BeanPostProcessor、FactoryBean

重点研究问题（能独立回答才算过）：

- [ ] Spring 是如何创建 Bean 的
- [ ] @Autowired 是如何完成依赖注入的
- [ ] @Transactional 为什么有时候会失效
- [ ] Spring AOP 为什么需要动态代理
- [ ] Spring 是如何解决循环依赖的
- [ ] Spring 如何管理事务

---

## 第三阶段：Spring Boot `必学`

> 以当前项目使用的 2.7.18 为主，理解原理后再研究 3.x 差异。

- [ ] 启动流程：SpringApplication.run() `高`
- [ ] 自动配置：@EnableAutoConfiguration `高`
- [ ] 条件装配：@Conditional 系列 `高`
- [ ] 配置管理：application.yml、@ConfigurationProperties `高`
- [ ] Web：Spring MVC、Controller `高`
- [ ] 异常处理：@ControllerAdvice `高`
- [ ] 拦截器：HandlerInterceptor `高`
- [ ] 过滤器：Filter、OncePerRequestFilter `高`
- [ ] 日志：Logback、SLF4J `高`
- [ ] Starter：自定义 Starter `中`
- [ ] 参数校验：Validation、BindingResult `中`
- [ ] 监控：Actuator、健康检查 `中`

特别建议理解：

- [ ] Spring Boot 自动配置原理
- [ ] Spring Boot 如何整合 MyBatis
- [ ] Spring Boot 如何整合 Redis
- [ ] Starter 的加载机制
- [ ] 配置文件如何绑定到 Java 对象

---

## 第四阶段：数据库与持久层框架 `必学，日常使用频率最高`

> OMS、MES 开发中每天接触的部分。原则：MyBatis 原理优先，MyBatis-Plus 使用其次。

### 4.1 MyBatis

- [ ] 基础：SqlSession、Mapper、XML
- [ ] 映射：ResultMap、association、collection
- [ ] 动态 SQL：if、choose、foreach、where
- [ ] 参数：@Param、parameterType
- [ ] 缓存：一级缓存、二级缓存
- [ ] 执行流程：Executor、StatementHandler
- [ ] 插件：Interceptor、Plugin
- [ ] 分页：PageHelper
- [ ] 事务：SqlSession 与 Spring 事务整合
- [ ] 批处理：ExecutorType.BATCH
- [ ] 性能：SQL 优化、索引、慢查询

重点研究问题：

- [ ] Mapper 接口与 XML 是如何绑定的
- [ ] MyBatis 如何执行一条 SQL
- [ ] 为什么会出现 Mapper 重复注册
- [ ] MyBatis 一级缓存为什么会失效
- [ ] MyBatis 插件是如何拦截 SQL 的
- [ ] Spring 事务如何管理 SqlSession

### 4.2 MyBatis-Plus（使用层面）

- [ ] BaseMapper
- [ ] IService、ServiceImpl
- [ ] LambdaQueryWrapper
- [ ] QueryWrapper、UpdateWrapper
- [ ] 自定义 SQL
- [ ] 分页插件
- [ ] 自动填充
- [ ] 逻辑删除
- [ ] 多租户插件

### 4.3 数据库连接池

- [ ] Druid、HikariCP
- [ ] 数据库连接生命周期
- [ ] 连接池参数
- [ ] 连接泄漏排查
- [ ] 慢 SQL 定位
- [ ] 数据库连接数管理

---

## 第五阶段：Java 中间件 `必学，解决单体之外的问题`

### 5.1 Redis `最高优先级`

- [ ] 五大数据类型及底层结构
- [ ] 缓存穿透、击穿、雪崩
- [ ] 缓存一致性
- [ ] 分布式锁、Redisson
- [ ] Lua 脚本
- [ ] Redis 持久化
- [ ] Redis 集群、哨兵
- [ ] Stream、消息队列

### 5.2 RabbitMQ `最高优先级`

- [ ] Exchange、Queue、Binding
- [ ] Direct、Topic、Fanout
- [ ] RabbitTemplate
- [ ] @RabbitListener
- [ ] ACK、NACK
- [ ] 消息确认机制
- [ ] 消息重试、死信队列
- [ ] 消息幂等
- [ ] 消息可靠性

### 5.3 Kafka

- [ ] Topic、Partition、Offset
- [ ] Producer、Consumer
- [ ] Consumer Group
- [ ] 消息顺序性
- [ ] 消费位移
- [ ] 消息重复与丢失
- [ ] 高吞吐量原理

### 5.4 定时任务

- [ ] Spring Task
- [ ] Quartz
- [ ] XXL-JOB
- [ ] 定时任务集群
- [ ] 任务并发控制
- [ ] 任务失败重试

### 5.5 其他了解即可

- [ ] Elasticsearch：搜索引擎、倒排索引
- [ ] MinIO：对象存储
- [ ] MQTT：消息推送和设备通信

---

## 第六阶段：Spring Cloud 微服务 `必学`

> OMS 已涉及多个微服务、多个前端子应用，这一阶段结合现有架构深入收益最大。

- [ ] Nacos：注册中心、配置中心、服务发现
- [ ] OpenFeign：服务间 HTTP 调用
- [ ] Gateway：网关、路由、过滤器
- [ ] LoadBalancer：负载均衡
- [ ] Sentinel：限流、熔断、降级
- [ ] Spring Security：身份认证、权限控制
- [ ] JWT：Token 认证机制
- [ ] Seata：分布式事务
- [ ] Sleuth / Micrometer Tracing：链路追踪

微服务核心问题（能独立回答才算过）：

- [ ] 服务如何注册到 Nacos
- [ ] Feign 如何找到远程服务
- [ ] 服务不可用如何处理
- [ ] 如何防止重复请求
- [ ] 如何实现分布式事务
- [ ] 如何统一认证和权限管理
- [ ] 如何实现服务限流和熔断
- [ ] 如何追踪跨服务调用异常

---

## 第七阶段：高级架构与工程化 `高，结合实际业务逐步学`

> 不要求一开始全部深入，结合公司项目逐步补齐。

- [ ] 设计模式：单例、工厂、策略、模板、责任链、代理
- [ ] 架构模式：MVC、DDD、六边形架构
- [ ] 分布式：分布式锁、分布式事务、幂等
- [ ] 高并发：限流、削峰、异步处理
- [ ] 安全：Spring Security、RBAC、数据权限
- [ ] 容器：Docker、Docker Compose
- [ ] 编排：Kubernetes、Pod、Service、Ingress
- [ ] CI/CD：Jenkins、Maven、多模块构建
- [ ] 监控：Prometheus、Grafana、SkyWalking
- [ ] 稳定性：熔断、降级、重试、故障恢复

---

## 第八阶段：AI 与 Java 框架 `拓展，后续方向`

> 结合 BizLens 项目逐步拓展。

- [ ] LangChain4j：Java AI 应用开发
- [ ] Embedding：文本向量化
- [ ] RAG：检索增强生成
- [ ] Qdrant：向量数据库
- [ ] pgvector：PostgreSQL 向量检索
- [ ] Agent：AI 智能体
- [ ] MCP：模型上下文协议
- [ ] Function Calling：工具调用
- [ ] SSE：AI 流式响应
