# MySQL 隔离级别面经：RR 与 RC 的取舍

## 〇、先破题：前提要纠正

**问："InnoDB 为什么放弃 RR 选 RC？"**

这个问法隐含了一个错误前提，面试中先纠正它本身就是加分项：

- MySQL **并没有**放弃 RR。MySQL 5.7 / 8.0 / 8.4 的默认隔离级别**依然是 REPEATABLE READ**。
  官方依据：`mysqld --verbose --help` 的输出中 `transaction-isolation REPEATABLE-READ`；
  MySQL 8.0/8.4 手册《Transaction Isolation Levels》RC 章节里的对照示例也写作
  "When using the default `REPEATABLE READ` isolation level..."。
- 真正发生的是：**业界（尤其是高并发 OLTP 场景）主动把生产默认从 RR 调到 RC**，
  Oracle、PostgreSQL、SQL Server 的默认也一直都是 RC，MySQL 是主流数据库里唯一的例外。
- 官方之所以不改默认，是**向后兼容的考虑**（大量存量系统隐式依赖 RR 的事务级快照和间隙锁行为），
  而不是"RC 更好"。这是"默认策略"和"最佳实践"的区别。

所以这道题的标准答法是：

> InnoDB 本身没有放弃 RR，默认还是 RR。但 RR 的两件额外收益——**事务级快照**和**间隙锁防幻读**——
> 在高并发写场景下代价太大：间隙锁把锁范围撑大，UPDATE 会锁住扫描过但不匹配的行，
> 并发写互相阻塞、死锁概率高。而绝大多数业务并不依赖 RR 的额外语义。
> 于是互联网公司普遍在生产上把默认隔离级别改成 RC，代价是必须自己用
> `SELECT ... FOR UPDATE` / 乐观锁版本号 / 唯一约束把一致性补回来。

---

## 一、两种隔离级别的实现差异（底层原因）

RR 和 RC 用的是**同一套 MVCC 机制**，差别只有两点：**read view 的创建时机** 和 **加锁范围**。

### 1.1 read view 生命周期 → 决定能不能重复读

| | read view 创建时机 | 效果 |
|---|---|---|
| RC | **每条一致性读语句**都新建一个自己的 read view | 同一事务内两次 SELECT 可能读到不同数据（不可重复读） |
| RR | 事务内**第一次快照读**时创建，之后整个事务**复用**同一个 read view | 同一事务内多次读结果一致 |

注意 RR 的 read view 是**第一次快照读时**创建的，不是 `BEGIN` 时创建的（这是 MySQL 的 RR
与标准快照隔离的一个细微差别，也是"RR 不等于严格快照隔离"的原因之一）。

### 1.2 间隙锁 → 决定锁的范围和并发度

- **RR**：范围扫描（`UPDATE ... WHERE id > 100`、`SELECT ... FOR UPDATE`）会加 **next-key lock**
  （record lock + gap lock），锁住"记录本身 + 记录之间的间隙"，目的是防幻读。
  代价：间隙里本来不存在的行也锁住了，**并发 INSERT 会被阻塞**，锁范围容易失控。
- **RC**：官方手册明确写：*"InnoDB locks only index records, not the gaps before them, and thus
  permits the free insertion of new records next to locked records. Gap locking is only used for
  foreign-key constraint checking and duplicate-key checking."*
  即：**RC 下普通读写不锁间隙**，只有外键约束检查、唯一键冲突检查还会用间隙锁。

### 1.3 UPDATE 时的锁释放时机 → 决定死锁概率

官方手册给的对照（同一条 `UPDATE t SET b=5 WHERE b=3`，表无索引时走隐藏聚簇索引）：

```
-- RR：扫过的每一行都加 X 锁，且一直保留到事务结束
x-lock(1,2); retain x-lock
x-lock(2,3); update(2,3) to (2,5); retain x-lock
x-lock(3,2); retain x-lock
...

-- RC：扫过但不匹配的行，评估完 WHERE 后立刻释放锁
x-lock(1,2); unlock(1,2)
x-lock(2,3); update(2,3) to (2,5); retain x-lock
x-lock(3,2); unlock(3,2)
...
```

官方结论：RC 下 *"This greatly reduces the probability of deadlocks, but they can still happen."*
——**RC 不是没有死锁**，只是概率显著降低。

### 1.4 RC 下的"半一致读"（semi-consistent read）

RC 下 UPDATE 遇到已被别的事务锁住的行时，不会直接阻塞：

> InnoDB 做一次半一致读，把**最新已提交版本**返回给 MySQL 层，
> 让 MySQL 判断该行是否满足 WHERE 条件；
> 如果满足，MySQL 再读一次行，这次 InnoDB 就去加锁或等待锁。

作用：避免为了判断一行是否匹配而白白阻塞在锁上。
MySQL 8.0.21 起，隔离级别弱于 RR 的**多表 UPDATE** 也支持半一致读了。

副作用（面试常追问）：**RC 下"先查后改"可能改到别人刚提交的行**。
所以 RC 下必须用 `SELECT ... FOR UPDATE` 把读和写放进同一个锁范畴。

---

## 二、业界为什么从 RR 转向 RC

### 2.1 主因：间隙锁把并发写堵死了

RR 下最典型的翻车现场：

```sql
-- 事务 A
UPDATE orders SET status = 1 WHERE id > 100;   -- 锁住 id > 100 的全部记录 + 中间所有间隙
-- 事务 B
INSERT INTO orders (id, status) VALUES (500, 0); -- 被 A 的间隙锁挡住，一直等
```

B 要等 A 提交才能插入。如果 A 是个长事务（事务里做了 RPC、调了下游），
B 就被拖死；A、B 互相等就形成死锁。

**间隙锁放大锁范围 → 阻塞无关的并发写 → 锁等待堆积 → 死锁 → 重试风暴。**
这是 RR 在高并发写场景下最大的痛点。

### 2.2 RC 把锁范围收窄到"真正要改的行"

- 间隙锁基本不用了（只在外键/唯一键冲突检查时保留）
- UPDATE 不匹配的行的记录锁评估完就释放
- 唯一索引等值查询本来就只锁命中行，两级一致；差别主要在**范围查询**上

结果：写并发能力提升，锁等待和死锁明显减少。

### 2.3 binlog 复制的老包袱已解除

这是**历史上 RR 成为默认的核心原因**：早期 MySQL 默认 `binlog_format=STATEMENT`，
语句复制要求主从执行顺序完全一致，RC 下同一事务内两次读可能看到不同数据，
从库重放就可能得出不同结果，所以必须用 RR。

现在：
- MySQL 5.7 起 `binlog_format` 默认已是 **ROW**
- 官方手册明确写：*"Only row-based binary logging is supported with the READ COMMITTED
  isolation level. If you use READ COMMITTED with binlog_format=MIXED, the server automatically
  uses row-based logging."*
  → **RC 本身强制要求 ROW 格式**（MIXED 会自动降级成 ROW），复制一致性天然有保障

历史包袱一解除，RR 剩下的好处就不足以抵偿它的代价了。

### 2.4 与业界口径统一，降低认知和运维成本

Oracle、PostgreSQL、SQL Server、DB2 默认都是 RC。MySQL 是唯一的例外，
导致"同一份业务代码换个库行为就变"、"从 Oracle 迁移过来踩坑"。
统一到 RC 后，DBA 和开发的心智模型一致，监控脚本、压测基线也不用维护两套。

### 2.5 业务上其实用不到 RR 的额外语义

绝大多数 OLTP 写操作是**按主键操作单行**（`UPDATE orders SET ... WHERE id = ?`）。
对单行操作来说：

- RR 的"不可重复读防护"没有意义（同一事务内 seldom 重复读同一行还要求值一样）
- RR 的"防幻读"也没意义（不依赖范围查询的中间态一致）
- 真正需要一致性保证的"读-改-写"，两种级别都得靠 `FOR UPDATE` 或乐观锁

**换句话说：绝大多数业务在 RR 下多付出的锁代价，买到的不是它需要的东西。**

---

## 三、选 RC 会失去什么（必须诚实回答）

面试只讲优点会被追问，所以这三条要主动说：

1. **不可重复读**：同一事务内两次读同一行可能不同 → 报表类/对账类需要自己处理
2. **幻读**：RC 下无间隙锁，范围查询可能看到新插入的行 → 依赖"范围内行数不变"的逻辑要改写
3. **写偏斜 / 丢失更新（lost update）不会自动被挡住**：
   - MySQL 的 RR **也不是**严格快照隔离（标准快照隔离要求提交时检测写冲突、回滚冲突事务）。
     InnoDB 的 RR 没有这个提交时冲突校验。
   - MariaDB 官方博客明确指出：InnoDB 默认 RR **不满足** Adya 定义下的 PL-2.99 Repeatable Read，
     最接近的是快照隔离（Snapshot Isolation），且存在 G2-item 写偏斜异常。
   - Jepsen 对 **MySQL 8.0.34** 的测试也复现出 lost update 和 non-repeatable read 异常。
   - **所以 RR 和 RC 都不防写偏斜**，这必须靠应用层解决。

### 3.1 切换到 RC 后，应用层必须补的课

| 场景 | RC 下的正确写法 |
|---|---|
| 读-改-写（查出来再改） | `SELECT ... FOR UPDATE`，把读和写放进同一锁范畴 |
| 计数器 / 余额累加 | 用一条原子 SQL：`UPDATE account SET balance = balance - 100 WHERE id = ? AND balance >= 100`，再判断 affected rows |
| 乐观锁 | 加版本号字段：`UPDATE t SET v = v + 1, col = ? WHERE id = ? AND v = ?` |
| 防重复插入 | 靠**唯一索引**兜底（间隙锁挡不住并发插入同值，唯一键才是硬约束） |
| 死锁 / 锁等待 | 必须有重试机制：捕获 `1213`（死锁）和 `1205`（锁等待超时）后回滚重试 |

### 3.2 RC 也不是完全无锁

三个必须知道的例外：

- **外键约束检查**仍会加间隙锁（有外键的表上，插入/删除可能互相阻塞）
- **唯一键冲突检查**仍会加间隙锁（两个事务同时插同值会互相等）
- 唯一索引等值查询命中时只锁该行；但**没走索引**的范围查询，在 RC 下依然会锁住扫描过的所有行
  → **索引该建还是要建，RC 并不能豁免"没走索引锁全表"的问题**

---

## 四、面试高频追问 & 标准答案

**Q1：RC 下 UPDATE 会不会读到脏数据？**
不会。RC 的 UPDATE 走的是**当前读**（读最新已提交版本 + 加行锁），不是快照读；
半一致读读的也是"最新已提交版本"，不是未提交数据。

**Q2：半一致读是什么时候引入的？解决什么问题？**
解决"为了判断一行是否满足 WHERE 就阻塞在锁上"的浪费。
读最新已提交版本给上层判断条件，命中了才真正去等锁/加锁。

**Q3：RR 是怎么防幻读的？**
靠 next-key lock（record lock + gap lock）在**当前读**（UPDATE/DELETE/FOR UPDATE）路径上锁住间隙；
快照读路径则是靠 read view 看不到后来插入的行。

**Q4：RC 下要防幻读怎么办？**
没有间隙锁，普通 SELECT 会看到新插入的行。
要防只能：改用 `SELECT ... FOR UPDATE`（但 RC 下 FOR UPDATE 也不锁间隙，
所以范围场景仍需 SERIALIZABLE，或用唯一索引约束），或者用唯一键、显式锁在应用层解决。

**Q5：RC 和 RR 在 binlog 上有什么区别？**
RC **只支持 ROW 格式**；配 MIXED 会自动转成 ROW。
这是官方文档的明确约束，也是 RC 能被推荐的前提。

**Q6：为什么 MySQL 官方不改默认？**
向后兼容。改默认会改变大量存量系统的行为（事务级快照、间隙锁），
可能在升级后出现难以预料的 bug，收益（并发）不足以覆盖风险（兼容性）。
官方文档措辞是"兼容性优先"，不是"RC 不好"。

**Q7：MariaDB 的 `innodb_snapshot_isolation` 是干什么的？是 MySQL 8.0.22 的新特性吗？**
**是 MariaDB 的特性，不是 MySQL 的**（MySQL 各版本都没有这个变量）。
它让 MariaDB 的 RR 真正满足快照隔离：提交时若发现行在快照之后被改过，
报 `ERROR 1020 (Record has changed since last read)` 回滚，从而阻止 lost update。
MariaDB 11.8 起默认 ON（旧版本默认 OFF）。MySQL 侧至今没有对应开关。

**Q8：怎么改隔离级别？**
三个作用域（见下节），注意 `SET GLOBAL` 不影响已建立连接、不跨重启。

---

## 五、配置与验证

### 5.1 查看

```sql
-- 8.0+ 用 transaction_isolation；5.7 及更早用 @@tx_isolation
SELECT @@transaction_isolation;        -- 当前会话
SELECT @@global.transaction_isolation;  -- 全局默认（决定新连接）

-- 跨版本最稳的写法
SHOW VARIABLES LIKE 'transaction_isolation';
SHOW GLOBAL VARIABLES LIKE 'transaction_isolation';
```

注意：`@@transaction_isolation` 反映的是**会话默认值**，不是"当前事务实际生效值"。
一个事务开始后再改隔离级别，对这个事务无效（且事务进行中执行 `SET TRANSACTION` 会报
`ERROR 1568: Transaction characteristics can't be changed while a transaction is in progress`）。

### 5.2 三种设置作用域（官方 SET TRANSACTION 语义）

| 语句 | 作用范围 |
|---|---|
| `SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED;` | 全局，影响**之后新建**的连接 |
| `SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;` | 当前会话的后续事务 |
| `SET TRANSACTION ISOLATION LEVEL READ COMMITTED;` | **仅下一个事务** |
| `SET GLOBAL transaction_isolation = 'READ-COMMITTED';` | 等价于上面的 GLOBAL（8.0 官方支持） |
| `SET PERSIST transaction_isolation = 'READ-COMMITTED';` | 全局 + 持久化到 mysqld-auto.cnf，跨重启生效 |

改全局需要 `CONNECTION_ADMIN`（或已废弃的 `SUPER`）权限。

### 5.3 持久化到配置文件（推荐生产做法）

```ini
[mysqld]
transaction-isolation = READ-COMMITTED
binlog_format = ROW
```

### 5.4 Spring 侧

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
```

注意：`@Transactional(isolation = ...)` 会在**开启事务前**执行 `SET TRANSACTION ISOLATION LEVEL`，
优先级高于连接池/服务端的会话级设置。
排查线上到底跑的哪个级别，要以**实际执行 SQL 的那个连接**为准
（连接池复用连接时，级别可能与配置文件里写的不一致）。

### 5.5 验证当前事务真正生效的级别

```sql
SELECT * FROM information_schema.innodb_trx;   -- 有 trx_isolation_level 列
```

---

## 六、几个高频错误说法（避坑）

| 错误说法 | 事实 |
|---|---|
| "MySQL 8.0 把默认隔离级别改成 RC 了" | **错**。5.7/8.0/8.4 默认仍是 RR，官方手册与 `mysqld --verbose --help` 均为证 |
| "InnoDB 官方放弃 RR 选了 RC" | **错**。官方为兼容性保留 RR 默认，是业界在生产上主动切 RC |
| "`innodb_snapshot_isolation` 是 MySQL 8.0.22 引入的" | **错**。这是 **MariaDB** 的变量（MDEV-35124，11.8 起默认 ON），MySQL 没有 |
| "RC 下完全没有间隙锁" | **错**。外键约束检查、唯一键冲突检查仍会加间隙锁 |
| "RC 没有死锁" | **错**。官方原文是"greatly reduces the probability"，仍会发生 |
| "8.0 里 `SET GLOBAL transaction_isolation` 会报只读错误" | **错**。8.0 官方文档明确列出 `SET GLOBAL var_name = value` 写法；只是它不影响已建立连接、且重启后失效（用 `SET PERSIST` 持久化） |
| "MySQL 的 RR 就是标准快照隔离" | **错**。MySQL 的 RR 不满足 Adya 的 PL-2.99，存在写偏斜；最接近的是快照隔离 |

---

## 七、一句话记忆版

> MySQL 默认还是 RR，没变；变的是业界在生产上主动切成了 RC。
> 原因是 RR 的间隙锁和"扫过的行全锁"把并发写堵死，而它多给的语义（事务级快照 + 防幻读）
> 绝大多数业务用不上、也不用得起；RC 下间隙锁基本不用、锁范围收窄、死锁更少，
> 复制靠 ROW 格式保底。但 RC 换来的代价（不可重复读、幻读、丢失更新不防）
> 必须用 `FOR UPDATE`、原子 SQL、乐观锁版本号、唯一索引在应用层补回来——
> 顺带一提，RR 也不防写偏斜，别指望换级别能解决所有并发问题。

---

## 参考来源

- MySQL 8.0 手册《17.7.2.1 Transaction Isolation Levels》（RC 的 read view、间隙锁、半一致读、仅支持 ROW binlog）
  https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html
- MySQL 8.4 手册同章节（确认 8.4 默认仍为 RR） https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html
- MySQL 8.0 手册《17.7.3 Locks Set by Different SQL Statements in InnoDB》
  https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html
- MySQL 8.0 手册《15.3.7 SET TRANSACTION Statement》（三种作用域与权限）
  https://dev.mysql.com/doc/refman/8.0/en/set-transaction.html
- MySQL 8.0 手册《7.1.1 Configuring the Server》（`mysqld --verbose --help` 输出中默认 REPEATABLE-READ）
  https://dev.mysql.com/doc/refman/8.0/en/server-configuration.html
- Percona Server 8.0《Removed in MySQL 8.0》（`innodb_locks_unsafe_for_binlog` 被移除，官方建议改用 RC）
  https://percona-server-docs-8-0.onrender.com/upgrade-changes-removed.html
- MariaDB 官方博客《Isolation level violation testing and debugging in MariaDB》
  （InnoDB 默认 RR 不满足 PL-2.99、最接近快照隔离、`innodb_snapshot_isolation` 的由来）
  https://mariadb.com/resources/blog/isolation-level-violation-testing-and-debugging-in-mariadb
- Percona《MariaDB's Snapshot Isolation: A Fix That Breaks More Than It Fixes》
  （Jepsen 对 MySQL 8.0.34 的分析结论；`innodb_snapshot_isolation` 属于 MariaDB）
  https://www.percona.com/blog/mariadabs-snapshot-isolation-a-fix-that-breaks-more-than-it-fixes
