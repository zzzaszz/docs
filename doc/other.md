# 其他
## OS相关
### Linux 相关
-x表示短命令，--xxx表示长的
```bash
cd ~/.openclaw    # 快速进入目录
pwd               # 打印当前完整路径
docker logs -f --tail 100 -t svc-mg-ultra  #查看最近100条
docker logs --since 10m  #查看最近10分钟
```
### 端口杀查

```bash
# 端口查看
netstat -ano | findstr :8080

# PID 查看
tasklist | findstr 12345

# 结束进程
taskkill /F /PID 12345
```

> `Shift + 空格` = 全半角切换

---
## DB相关
###  EXISTS 说明
判断子查询是否存在至少一条符合条件的记录。
 ``` sql
SELECT * FROM Person
WHERE EXISTS (
    SELECT 1
    FROM Person2
    WHERE Person2.id = Person.id
);
 ```
- `EXISTS`：存在则返回 `TRUE`，不存在则返回 `FALSE`。
- `SELECT 1`：表示只需要判断记录是否存在，不关心具体查询结果。
- `WHERE EXISTS`：只保留满足存在条件的外层记录。
EXISTS 与 NOT EXISTS 

| 写法                 | 含义         |
| ------------------ | ---------- |
| `EXISTS (...)`     | 存在符合条件的记录  |
| `NOT EXISTS (...)` | 不存在符合条件的记录 |
比如删除重复数据sql
```sql
DELETE FROM Person
WHERE EXISTS (
    SELECT 1
    FROM Person AS Person2
    WHERE Person2.email = Person.email
      AND Person2.id < Person.id
);
```

### MySQL 递归查询（WITH RECURSIVE）

```sql
WITH RECURSIVE GroupTree AS (
  SELECT id
  FROM Mat_Group
  WHERE id = '1763115194269040640'
  UNION ALL
  SELECT Mat_Group.id
  FROM Mat_Group
  INNER JOIN GroupTree ON Mat_Group.Parentid = GroupTree.id
)

SELECT Mat_Goods.id
FROM Mat_Goods
  LEFT JOIN Mat_Storage ON Mat_Goods.Storeid = Mat_Storage.id
  LEFT JOIN App_Workgroup ON Mat_Goods.Groupid = App_Workgroup.id
  LEFT JOIN Mat_Group ON Mat_Goods.UidGroupGuid = Mat_Group.id
WHERE 1 = 1
  AND Mat_Goods.Tenantid = 'b842c7ca-a02b-4dc6-af43-e4d3e84af592'
  AND Mat_Goods.VirtualItem = 0
  AND Mat_Goods.UidGroupGuid IN (SELECT id FROM GroupTree)
ORDER BY Mat_Goods.CreateDate DESC
LIMIT 20
```

---


### MySQL IFNULL / COALESCE / NULLIF

| 函数 | 说明 |
|:---|:---|
| `IFNULL(expr1, expr2)` | 如果 expr1 为 NULL，返回 expr2 |
| `NULLIF(expr1, expr2)` | 如果 expr1 = expr2 返回 NULL，用于除数不为 0，`''` 也会返回 null |
| `COALESCE(v1, v2, ...)` | 返回第一个不为 NULL 的值，SQL 标准 |

```sql
-- 组合判断空字符串
COALESCE(NULLIF(Crm_Leads.Principalid, ''), '未分配') AS Principalid

-- 多默认值
SELECT COALESCE(phone, mobile, '无') FROM user;
```

---

### MySQL 判断日期在今天

```sql
-- CURDATE() → 今天 00:00:00
-- < 明天 00:00:00
-- 覆盖：今天 00:00:00 ～ 23:59:59.999
-- 索引可用，线上首选
AND Crm_Leads.CreateDate >= CURDATE()
AND Crm_Leads.CreateDate < DATE_ADD(CURDATE(), INTERVAL 1 DAY)
```

---

### MySQL 将数字转为字符

把 BigDecimal / 数值转成可控格式，防止 `0E-8`、科学计数法、小数位丢失：

```sql
CAST(Crm_Business.BillTaxAmount AS DECIMAL(18, 2)) AS BillTaxAmount
```

---

### MySQL 常用命令
```sql
-- 查看表结构
SHOW CREATE TABLE App_Workgroup;
SHOW CREATE DATABASE inkssaas;
SHOW INDEX FROM App_Workgroup;
DESC App_Workgroup;

-- 查看表状态
SHOW TABLE STATUS LIKE 'App_Workgroup';

-- 查看列编码
SELECT COLUMN_NAME, CHARACTER_SET_NAME, COLLATION_NAME
FROM information_schema.COLUMNS
WHERE TABLE_NAME = 'App_Workgroup';

-- 查看连接线程
SHOW PROCESSLIST;
SHOW FULL PROCESSLIST;

-- 查看变量
SHOW VARIABLES;
```

---

### MySQL 字段格式不统一导致索引失效

> 比如主外键格式不同，一个是 `utf8mb4` 一个是 `utf8mb3`。

**解决方案：** 全部改为 `utf8mb4`

> **推荐：** id 使用 `BIGINT` 主键，占用 8 字节，B+Tree 极小。

---
### MySQL EXPLAIN 查看 SQL 性能

```sql
EXPLAIN SELECT
  Mat_Goods.id,
  App_Workgroup.GroupName
FROM Mat_Goods
  LEFT JOIN Mat_Storage ON Mat_Goods.Storeid = Mat_Storage.id
  LEFT JOIN App_Workgroup ON Mat_Goods.Groupid = App_Workgroup.id
WHERE 1 = 1
  AND Mat_Goods.Tenantid = 'b842c7ca-a02b-4dc6-af43-e4d3e84af592'
  AND Mat_Goods.VirtualItem = 0
  AND Mat_Goods.EnabledMark = 1
  AND (Mat_Goods.Specid = '' OR Mat_Goods.Specid IS NULL)
  AND Mat_Goods.GoodsState IN ('成品')
ORDER BY Mat_Goods.goodsuid ASC
LIMIT 10
```

### EXPLAIN 字段详解

**1️⃣ id**

| 值 | 含义 |
|:---|:---|
| 1 | 最外层查询 |
| 2 | 子查询 |
| 数字越大 | 越先执行 |

**2️⃣ select_type**

| 值 | 含义 |
|:---|:---|
| SIMPLE | 普通查询 |
| PRIMARY | 主查询 |
| SUBQUERY | 子查询 |
| DERIVED | 临时表子查询 |
| UNION | UNION 中的查询 |

**3️⃣ table** — 当前访问的表。

**4️⃣ type（性能排行）**

| type | 性能 | 含义 |
|:---:|:---:|:---|
| system | ★★★★★ | 系统表，仅1行 |
| const | ★★★★★ | 主键唯一查找 |
| eq_ref | ★★★★☆ | 主键关联 |
| ref | ★★★★ | 普通索引等值查询 |
| range | ★★★☆ | 范围扫描 |
| index | ★★ | 全索引扫描 |
| ALL | ★ | 全表扫描 |

**5️⃣ possible_keys** — 可能使用的索引。

**6️⃣ key** — 实际使用的索引。

**7️⃣ key_len** — 使用索引长度，排查联合索引时很有用。

**8️⃣ ref** — 索引匹配来源。

**9️⃣ rows（预计扫描行数）**

| rows | 含义 |
|:---|:---|
| 1 | 极好 |
| 10 | 很好 |
| 100 | 正常 |
| 10000+ | 要关注 |
| 100000+ | 容易慢 |

**🔟 filtered** — 过滤率。`rows × filtered% ≈ 最终参与下一步的数据量`

**⓫ Extra**

| 值 | 含义 |
|:---|:---|
| `Using where` | 需要额外判断 WHERE 条件，正常 |
| `Using index` | ✅ 覆盖索引，最好，不用回表 |
| `Using filesort` | ⚠️ 额外排序，危险（通常来自 ORDER BY 没利用索引） |
| `Using temporary` | ⚠️ 临时表，危险（通常来自 GROUP BY、DISTINCT） |
| `Range checked for each record` | 逐行判断是否可使用索引，性能一般 |

---

### 索引相关index

#### 联合索引最左前缀原则

1. 从左到右连续匹配
2. 中间不能断
3. 遇到范围查询基本停止继续匹配

> 范围查询会截断索引：范围查询那个字段本身可用到索引，后面的被截断。

#### 示例

假设索引：`(Tenantid, VirtualItem, EnabledMark, GoodsState)`

| SQL 条件                                            | 是否充分利用索引               |
| :------------------------------------------------ | :--------------------- |
| Tenantid                                          | ✅                      |
| Tenantid + VirtualItem                            | ✅                      |
| Tenantid + VirtualItem + EnabledMark              | ✅                      |
| Tenantid + VirtualItem + EnabledMark + GoodsState | ✅                      |
| Tenantid + EnabledMark                            | ❌ 只能用 Tenantid         |
| VirtualItem                                       | ❌                      |
| GoodsState                                        | ❌                      |
| Tenantid + VirtualItem>0 + EnabledMark            | ⚠️ 只能用到 VirtualItem（含） |
| Tenantid + VirtualItem + ORDER BY GoodsState      | ✅                      |
| GoodsName（无索引）                                    | ❌ 全表扫描，不走索引            |

#### 单列索引 vs 联合索引

| 维度       | 单列索引 | 联合索引    |
| :------- | :--- | :------ |
| WHERE 过滤 | 一般   | **优秀**  |
| ORDER BY | 差    | **优秀**  |
| LIMIT    | 一般   | **优秀**  |
| filesort | 容易出现 | **可避免** |
| 回表次数     | 多    | **少**   |
| 扫描行数     | 多    | **少**   |
#### 聚簇索引、覆盖索引
##### 聚簇索引（主键索引）Clustered Index
索引的叶子节点直接存放完整的数据行、索引结构 = 数据本身
在 InnoDB 中：
- 主键（PRIMARY KEY）默认就是聚簇索引
- 如果没有主键：
    - 找唯一非空索引作为聚簇索引
    - 如果没有，MySQL 自动生成隐藏字段作为聚簇索引
##### 非聚簇索引（二级索引）Secondary Index
只保存索引字段 + 主键值，查询数据使用回表机制，查询id在查询出表，返回信息，查询变两次 B+Tree 查询
##### 覆盖索引（Covering Index）
查询字段全部存在于索引中，不需要回表，比如查询的内容索引值都包含就是覆盖索引
![](static/Snipaste_2026-08-03_10-03-09.png)

| 类型    | 叶子节点存什么  | 是否包含数据 | 是否需要回表 |
| ----- | -------- | ------ | ------ |
| 聚簇索引  | 完整数据行    | 是      | 否      |
| 非聚簇索引 | 索引字段+主键  | 否      | 通常需要   |
| 覆盖索引  | 查询字段全部包含 | 部分数据   | 否      |
![索引类型结构图](./static/Snipaste_2026-08-03_09-37-11.png)

#### redis索引
MySQL：
> 索引 = 为了快速定位数据，MySQL额外维护的一棵数据结构（B+Tree）

Redis：
> 索引 = 通常指通过 **Key 的组织方式、数据结构、额外建立的数据结构** 来实现快速查询。
Redis 本身没有像 MySQL 那样自动维护二级索引。
---
### MySQL 排查线程、锁、索引

#### 查看所有线程（SHOW FULL PROCESSLIST）

| 字段 | 说明 |
|:---|:---|
| Id | 线程 ID，可用于 KILL |
| User | 登录用户 |
| Host | 客户端 IP 及端口 |
| db | 当前数据库 |
| Command | Sleep（空闲）、Query（执行中）、Connect（建立连接）、Binlog Dump（主从复制）、Daemon（后台） |
| Time | 当前状态持续时间（秒） |
| State | Sending data（扫描中）、updating（执行中）、Waiting for table metadata lock（等待 DDL 阻塞）… |
| Info | 正在执行的 SQL |

```sql
SHOW FULL PROCESSLIST;
```

> 如果查询为空（`Empty set`），说明当前没有活动事务。

#### 查看 InnoDB 事务

| 字段 | 说明 |
|:---|:---|
| trx_mysql_thread_id | 对应 ProcessList 的线程 ID |
| trx_started | 事务开始时间 |
| trx_state | 事务状态（RUNNING、LOCK WAIT 等） |
| trx_query | 当前执行 SQL |

```sql
SELECT trx_mysql_thread_id, trx_started, trx_state, trx_query
FROM information_schema.innodb_trx;
```

#### 查看 InnoDB 锁信息

```sql
SHOW ENGINE INNODB STATUS\G
```

**重点查看 TRANSACTIONS 段：**

> 例如：`ACTIVE 1570 sec`，`965842 row lock(s)`

| 关注项 | 说明 |
|:---|:---|
| ACTIVE 时间 | 是否过长（如 1570 秒） |
| row lock 数 | 是否异常大（如 96 万行锁） |
| LOCK WAIT | 是否存在等待 |
| DEADLOCK | 是否发生死锁 |

#### 结束线程

```sql
-- 仅终止当前 SQL（连接保留）
KILL QUERY 316017;

-- 断开整个连接（事务自动回滚，锁立即释放）
KILL 316017;
```

#### 查看索引

```sql
-- 查看表的索引
SHOW INDEX FROM Buy_AccountItem;

-- 建表语句
SHOW CREATE TABLE Bus_AccountItem;

-- 查看是否走索引
EXPLAIN DELETE FROM Bus_AccountItem WHERE Tenantid = 'xxx';

-- 索引刷新
ANALYZE TABLE Bus_MachiningItem;
ANALYZE TABLE Bus_Machining;
```

**重点关注 EXPLAIN 字段：**

| 字段 | 理想值 | 说明 |
|:---|:---|:---|
| type | ref / range / const | 使用索引 |
| key | idx_xxx | 实际使用的索引 |
| rows | 越小越好 | 预计扫描行数 |
| Extra | Using index | 覆盖索引更优 |

**如果出现以下情况，说明没有使用索引：**
- `type = ALL`
- `key = NULL`
- `rows` 行数巨大（如 366296）

> 意味着：全表扫描，大表容易导致长事务、锁等待、死锁。

---
## GIT相关
### Git 重新关联仓库

```bash
git remote set-url origin https://github.com/新用户名/docs.git
```
### Git将文件移出暂存区
```git
git restore --staged 文件名

//移入暂存区
git restore --tracked 文件名
```
### Git撤销本地提交、撤销推送
```git
//撤销本地提交
git reset --soft HEAD~1
//撤销远程，代码回滚
git revert HEAD

```
### Git单独代理
```bash
git config --local http.https://github.com.proxy http://127.0.0.1:7890

git config --local --unset http.proxy
git config --local --unset https.proxy
// 查看配置位置
git config --show-origin --get-regexp ".*proxy.*"
```
### 设置gitlab不走代理，cmd的http代理查看
```bash
//设置不代理inksdev
git config --global http.http://git.inksdev.com.proxy ""
//检查
git config --global --list --show-origin | findstr /i proxy
//测试
git ls-remote http://git.inksdev.com/omssvc/inks-service-manu-master.git
//查看http的代理
set | findstr /i proxy
```

## 部署相关
### YAML部署docker配置信息
```yaml
networks:
  sa-network:
    external: true
    name: sa-network  # 引用同一个外部网络
    
services:
 # web主应用
  mf-omsweb-pms:
    image: hub.xxxx.com/inksdev/mf-omsweb:vue3-93
    container_name: mf-omsweb-pms
    restart: always
    ports:
      - "30011:80"
    environment:
      - BASE_URL=https://xxxx-pmsapi.vip.xxxx.com   # 后端API
      - SYSTEM_TITLE=项目管理系统
      - SYSTEM_EULA=xxx
      - SYSTEM_CODE=xxx-pms
      - DEPLOY_MODEL=standalone
      - DEPLOY_ENV=prod
      - H5_SITE=http://app.xxx.com
      - MQTT_URL=ws://dev.xxx.com/mqtt
      - MQTT_PORT=18083   
      - LOGIN_IMG=https://git.xxx.com/pool/team-image-bed/-/raw/main/xxx/2025/09/2_204037_xxx-login.png
    networks:
      - sa-network

  # 后端
  svc-mg-pms:
    image: hub.xxx.com/inksdev/svc-mg-pms:SNAPSHOT-45
    container_name: svc-mg-pms
    hostname: svcmgpms   # 网关中应用
    restart: always
    ports:
      - "30013:8080"
    environment:
      - TZ=Asia/Shanghai
      - JAVA_OPTS=-Duser.timezone=GMT+8
      - DATABASE_SER=mysql8:3306/xxx# 数据库名
      - FLOWABLE_ENABLED=false
      - DATABASE_USER=root
      - DATABASE_PD=xxxx
      - LICENSE_KEY=
      - REDIS_HOST=redis
      - REDIS_PORT=xxxx
      - REDIS_PD=xxxx@8123123
      - SVC_FEIGN=http://127.0.0.1:8080   
      - FAS_DEFAULT_BUCKET=xxx
      - FAS_ENABLED=true
      - FAS_BASE_URL=https://fas.vip.xxxx.com/
      - FAS_TOKEN=fas_1781512912_c2c8561e
    networks:
      - sa-network
      
   # pms聚合
  mg-stdweb-pms:
    image: hub.xxxx.com/inksdev/mg-stdweb-pms:SNAPSHOT-63
    container_name: mg-stdweb-pms
    hostname: mgstdwebpms
    restart: always
    ports:
      - "30012:80"
    environment:
      - BASE_URL=http://127.0.0.1:30003   # 后端API
      - SYSTEM_TITLE=xxx管理系统
      - SYSTEM_EULA=xxx
      - SYSTEM_CODE=xxx-pms
      - DEPLOY_MODEL=standalone
      - DEPLOY_ENV=prod
      - H5_SITE=http://app.xxx.com
      - MQTT_URL=ws://dev.xxx.com/mqtt
      - MQTT_PORT=18083
    networks:
      - sa-network               
```
## EN名词
```
shortage 短缺
lack 缺席
inactive 未激活
valid/invalid 有/无效
normal 正常
un/available 可用
pending 待处理
processing 处理中
cancelled 取消
approve 审批
audit 审核
review 复核
trigger 触发
flow 流程
category 分类
order 顺序
expireTime 过期时间
effectiveDate 生效日期
duration 持续时间
permission 、authority 权限
organization 组织
balance 余额
available 可用
freeze 冻结
in/outbound 出入库
manufacture 制造
schedule 排程
consume 消耗
purchase 采购
contract 合同
finance 财务
profit 利润
income 收入
expense 支出
calculate 计算
remain left 剩余
condition、criteria 条件
range 范围
exclude 排除
Turnover 营业额、周转
contributor 贡献者
collaborator 协作者
hardware 硬件
partition 分区
protocol 协议
authentication 认证
authorization 授权
endpoint 接口地址
interface 接口
payload 请求数据
schema 结构
serialize/deserialize 序列化/反序列化
constraint 约束
aggregate 聚合
fallback 降级
architecture 架构
extension 扩展
resolve conflict 解决冲突
Procedure、Program 程序



```
## 算法相关
### 链表
```






```