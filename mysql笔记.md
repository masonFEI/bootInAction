索引是帮助mysql高效获取数据的排好序的数据结构

B+Tree

- 非叶子节点不存储data，只存储索引，可以放更多的索引
- 叶子节点包含所有索引字段
- 叶子节点用指针俩姐，提高区间访问的性能

innodb索引，使用这种索引的表一般要建个主键

explain，查看执行计划

索引最左前缀原则

# 表关联

禁止超过三张表关联查询

# 内部核心组件

词法分析，语法分析 --> 优化器

## 一条sql是的底层是如何执行的？

整体链路：客户端 -> 连接器 -> 解析器(词法、语法、语义) -> 优化器 -> 执行器 -> 存储引擎(InnoDB) -> 组装结果返回

- 连接器：TCP握手，认证账号密码，校验权限，分配线程(连接)；后续每条SQL都复用这条连接
- 解析器：词法分析切token -> 语法分析生成解析树 -> 语义分析检查表名、列名是否存在
- 优化器：基于统计信息估算行数，比较各执行计划成本，选索引、选join顺序、决定是否索引下推，生成执行计划
- 执行器：按执行计划逐层调用存储引擎的handler接口取数据；没走上索引就是全表扫描
- 存储引擎(InnoDB)：
    - 走B+Tree定位数据页，先读buffer pool，命中直接返回，未命中读磁盘并回填缓存
    - 可见性判断：undo log串起版本链，配合read view判断该版本对当前事务是否可见
    - 写数据：先写redo log(先写日志再改数据，WAL)，再写binlog，最后改内存里的数据页
- 提交：redo log prepare -> 写binlog -> redo log commit，两阶段提交保证两个日志一致
- 返回：Server层把结果集缓存好，经网络写回客户端，由客户端解析展示

使用mysql自带的命令行工具查看bin.log

## 为什么有了binlog，还需要redo log?

两者层级和用途都不同，不是重复关系：

- binlog：MySQL Server层的逻辑日志，记录"做了什么"(ROW格式下是行的增删改事件)，所有存储引擎共用
    - 用途：主从复制(从库重放)、增量备份、基于时间点恢复(PITR)、审计
    - 特点：追加写，按文件轮转；事务提交时才刷盘(写文件、fsync、binlog cache)
- redo log：InnoDB存储引擎的物理日志，记录"某个数据页怎么改的"，只有InnoDB有
    - 用途：崩溃恢复(crash recovery)、事务持久性(ACID的D)
    - 特点：固定大小循环写(ib_logfile)，checkpoint推进后被覆盖，只保留最近未刷盘的修改

为什么不能互相替代：

- 只有redo log：物理日志且是本机循环覆盖的，既没法给从库复制，也没法做时间点恢复和长期归档，主从复制必须靠binlog
- 只有binlog：binlog是Server层的逻辑日志，InnoDB崩溃后内存中未落盘的脏页没法靠它把数据页还原回来
  (它记的是"做了什么"而不是"页的物理状态")，数据一致性保证不了
- 两者配合：redo log保证本机崩溃能恢复，binlog保证跨实例复制和时间点恢复；提交时用XA两阶段提交(redo prepare -> 写binlog ->
  redo commit)保证同一事务在两个日志中一致，避免主从或恢复时"一边有一边没有"

指定binlog位置，执行恢复命令,mysql会重新一次执行下

# 事务

MVCC 多版本并发控制，就可以做到读写不阻塞，且避免了类似脏读这样的问题，主要通过undo日志来实现

- undo log：记录每次修改前的旧值，既用于回滚(原子性)，也用来串起版本链
- read view：事务读数据时的快照视角(活跃事务列表+可见版本)，决定这次读能看到哪个版本
- 快照读：普通SELECT，按read view沿版本链找可见版本，不加行锁，不阻塞别人写
- 当前读：UPDATE、DELETE、SELECT ... FOR UPDATE，读最新版本并加行锁

事务的ACID特性：

- 原子性：由undo log 来保证
- 一致性：事务处理的最终结果
- 隔离性：
    - 读未提交(ru)：会脏读
    - 读已提交(rc)：不会脏读，但会不可重复读
    - 可重复读(rr，mysql默认的)：不会脏读、不会不可重复读，但会脏写，幻读(InnoDB靠间隙锁大部分解决)
    - 串行：上述问题全部避免
- 持久性：由redo log 保证。事务提交时先把redo log写入并fsync落盘(先写日志再改数据，WAL)，然后才改数据页；即使此刻断电崩溃，也能用redo
  log重放出未落盘的修改

查询操作需要使用事务嘛？

- 不用显式开启：MySQL默认autocommit=1，单条SELECT本身就是隐式事务，查完自动提交
- 但查询一定运行在事务里：InnoDB每条语句都在事务中执行，隔离级别决定它能读到哪个版本
- 要显式开事务(BEGIN...COMMIT)的场景：
    - 多条语句要原子性：转账的"扣款+入账"必须同成同败，中间失败不能只扣不转
    - 要保持同一份快照：RR下显式开事务，多条查询共用一个read view，前后结果一致
    - 要加锁读占坑：SELECT ... FOR UPDATE / LOCK IN SHARE MODE，防止"查完到改之间"被别人改掉
    - 要控制事务范围：长事务会拖住undo log不释放、撑大回滚段、阻塞purge，事务尽量做短
- 注意：
    - 普通SELECT不加行锁(靠MVCC)，但FOR UPDATE、UPDATE、DELETE会加行锁
    - RR下没走索引的更新可能锁全表(间隙锁)，并发写入容易被堵

## 事务的使用与优化

应用侧保证一致：单库/单机靠数据库事务保证
ACID；跨服务、跨库时一个本地事务覆盖不了全局，只能靠应用层设计保证最终一致（本地事务 + 消息表/MQ + 幂等消费 + 定时补偿对账），而不是硬上
XA（性能差、故障恢复复杂）

### 什么时候开事务

- 能一条 SQL 搞定的绝不显式开事务，autocommit=1 下单条语句本身就是隐式事务
- 只读：只有需要"多张表读同一份快照"时才 BEGIN（RR 下多条查询共用一个 read view）
- 写：涉及多表、多行、多语句必须开，保证原子性
- 跨服务调用不要放进同一个本地事务：本地事务只管本地库，远程调用失败时回滚不了对方，要靠应用侧最终一致（事务消息 / TCC /
  Saga）

### Spring 声明式事务

```java
@Transactional(rollbackFor = Exception.class, propagation = Propagation.REQUIRED, timeout = 30)
public void transfer(String from, String to, BigDecimal amount) {
    // ...
}
```

常用参数：

- rollbackFor：默认只对 RuntimeException 和 Error 回滚，受检异常不回滚，统一写 rollbackFor = Exception.class
- propagation：REQUIRED(默认，有则加入无则新建) / REQUIRES_NEW(挂起当前事务另起一个，常用于"失败也不影响主流程"的日志) /
  NESTED(基于 savepoint 局部回滚) / SUPPORTS / NEVER
- timeout：超时抛异常回滚；isolation：指定隔离级别；readOnly：只读标记

@Transactional 失效的经典场景（面试高频）：

- 自调用：同类内部方法互调不走代理，注解不生效 → 拆到别的 Bean、注入自己、AopContext.currentProxy()
- 方法不是 public：Spring 5.x 只支持 public（protected/private 无效），Spring 6 起才放开
- final 方法：CGLIB 无法重写（Boot 2.x 默认 CGLIB 代理）
- 异常被吞：try-catch 吞掉不抛出，事务不回滚
- 抛的是受检异常：默认不回滚，要配 rollbackFor
- 表引擎不支持：MyISAM 没有事务
- 多线程：事务绑定在 ThreadLocal，子线程看不到父线程事务，异步任务要自己重新开
- 传播行为用错：REQUIRES_NEW 频繁使用会额外占用数据库连接，注意连接池大小

### 大事务问题

危害：

- 长时间持锁，阻塞其他事务，锁等待甚至死锁
- undo log 无法 purge，history list 变长，回滚段膨胀
- 主从延迟：大事务的 binlog 在从库重放更久
- 连接被长期占用，连接池耗尽
- 崩溃后回滚慢，恢复时间长

优化：

- 拆成多个小事务分批提交（如每批 500 条）
- 事务内不做 RPC / HTTP 调用、文件读写、发消息（发消息用本地消息表保证最终一致）
- 大批量 UPDATE / DELETE 分批执行，WHERE 条件务必走索引，否则会锁住大量行
- 只读多、并发高的场景用 RC 缩小锁范围，需要一致性快照时再用 RR

### 锁与并发控制

- UPDATE / DELETE / SELECT ... FOR UPDATE 必须命中索引，否则锁的是扫描到的每一行（RR 下还加间隙锁，可能锁全表）
- RR 间隙锁范围大，能用 RC 就用 RC（RC 下除唯一键、外键检查外基本不用间隙锁）
- 减少加锁行数：分批处理、按主键更新、避免大范围条件
- 多表加锁顺序保持一致，降低死锁概率
- 死锁排查：SHOW ENGINE INNODB STATUS\G 看 "LATEST DETECTED DEADLOCK"，MySQL 8.0 用 performance_schema.data_locks /
  data_lock_waits

### 排查长事务

```sql
-- 当前运行中的事务
SELECT trx_id, trx_state, trx_started, trx_rows_locked, trx_query
FROM information_schema.innodb_trx;

-- 锁等待关系（MySQL 8.0）
SELECT *
FROM performance_schema.data_lock_waits;
```

## 解决offset深度分页性能差的问题

用上一页最后一条的排序键做书签，代替 offset：

-- 第一页
SELECT id, name, status FROM product WHERE status = 1 ORDER BY id LIMIT 20;
-- 下一页：带上上一页最后一条的 id
SELECT id, name, status FROM product WHERE status = 1 AND id > 12345 ORDER BY id LIMIT 20;

# 慢 SQL 排查

> 版本口径：以 MySQL **8.0** 为主，8.4 基本一致；涉及 5.7 差异的地方单独标注。
> 结论均按官方手册核对（见文末参考来源）。

## 一、先分清：慢的三类根因

排查前必须先定性，否则容易在错的方向上死磕：

| 类型 | 现象 | 典型原因 | 该看什么 |
| --- | --- | --- | --- |
| **执行慢** | 单条 SQL 自己跑很久 | 索引失效、全表扫描、排序落盘、大分页 | 慢日志 + EXPLAIN |
| **等待慢** | SQL 本身不慢，但调用方等很久 | 行锁等待、元数据锁、MDL 阻塞 | processlist + 锁视图 |
| **不是 DB 的锅** | 接口慢，但 DB 很空闲 | 应用层循环、连接池等待、网络、序列化 | 应用侧埋点 + 连接池监控 |

关键认知：**慢日志只记录"执行慢"**。一条被锁等待 30 秒的 SQL，可能根本没进慢日志（取决于版本和判定口径，见下文"坑"）。等待类问题要用 processlist / 锁视图单独看。

---

## 二、第 1 步：确认慢查询日志真的在工作

### 2.1 配置项

```ini
[mysqld]
slow_query_log = 1                                          # 总开关，默认 OFF
slow_query_log_file = /var/log/mysql/slow.log               # 默认在数据目录下 host_name-slow.log
long_query_time = 1                                         # 秒，默认 10，可精确到微秒
min_examined_row_limit = 100                                # 扫描行数下限，默认 0（不限制）
log_output = FILE                                           # FILE / TABLE / FILE,TABLE / NONE，默认 FILE
log_slow_extra = 1                                          # 8.0.14+，多打一批诊断字段
log_queries_not_using_indexes = 1                          # 记录未走索引的查询，默认 OFF
log_throttle_queries_not_using_indexes = 60                # 上一项每分钟限流条数，默认 0（不限）
log_slow_admin_statements = 1                              # 记录 ALTER/ANALYZE 等管理语句，默认 OFF
```

运行时动态改（不必重启）：

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
SET GLOBAL min_examined_row_limit = 100;
SET GLOBAL log_slow_extra = 1;
```

8.0 持久化到配置文件（重启仍生效）：

```sql
SET PERSIST long_query_time = 1;
```

### 2.2 必须验证，而不是相信配置

```sql
SHOW VARIABLES WHERE Variable_name IN
  ('slow_query_log','slow_query_log_file','long_query_time',
   'min_examined_row_limit','log_output','log_queries_not_using_indexes');

-- 累计的慢查询条数
SHOW STATUS LIKE 'Slow_queries';
```

### 2.3 写入判定：四个条件同时满足

一条语句要进慢日志，必须同时满足（官方口径）：

1. 不是管理语句（除非开了 `log_slow_admin_statements`）
2. 执行时间超过 `long_query_time`
3. 扫描行数达到 `min_examined_row_limit`
4. 没被 `log_throttle_queries_not_using_indexes` 限流掉

### 2.4 日志长什么样

```
# Time: 2026-12-08T14:23:45.123456Z
# User@Host: root[root] @ localhost []  Id: 123
# Query_time: 2.345678  Lock_time: 0.000123 Rows_sent: 1  Rows_examined: 100000
SET timestamp=1765182225;
SELECT * FROM big_table WHERE unindexed_col = 'x';
```

| 字段 | 含义 | 怎么用 |
| --- | --- | --- |
| `Query_time` | 语句执行耗时（秒） | 主指标 |
| `Lock_time` | 等待锁的时间（秒） | 占比大 → 锁等待问题，不是执行问题 |
| `Rows_sent` | 返回给客户端的行数 | 结果集大小 |
| `Rows_examined` | 服务端扫描的行数 | **和 Rows_sent 的比值是核心信号** |

**Rows_examined / Rows_sent 比值判读**：

| 比值 | 判读 | 处理方向 |
| --- | --- | --- |
| ≈ 1 | 扫描多少给多少，很健康 | 无 |
| 10 ~ 100 | 过滤效率偏低 | 索引不够好，补复合索引 |
| > 1000 | 基本是全表扫描 | 缺索引 / 索引失效 / 统计信息失真 |

开了 `log_slow_extra=1` 还能拿到 `Created_tmp_disk_tables`（磁盘临时表）、`Sort_merge_passes`（排序归并次数）、`Read_rnd_next`（全表扫描次数）、`Bytes_sent`、`Thread_id` 等，对定位"排序落盘 / 临时表"非常有用。

---

## 三、第 2 步：把"最贵的 SQL"从日志里捞出来

**排序原则：按"总耗时 = 次数 × 单次耗时"排，不要只按单次最慢排。**
一条 5ms 的 SQL 跑 10 万次，比一条 3 秒只跑一次的 SQL 更值得优化。

### 3.1 mysqldumpslow（官方自带）

```bash
# 按总耗时排前 10
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
# 按执行次数排前 10
mysqldumpslow -s c -t 10 /var/log/mysql/slow.log
# 按平均耗时排
mysqldumpslow -s at -t 10 /var/log/mysql/slow.log
```

| 参数 | 含义 |
| --- | --- |
| `-s t / at` | 按总耗时 / 平均耗时排序（默认 `at`） |
| `-s l / al` | 按锁耗时 / 平均锁耗时排序 |
| `-s r / ar` | 按返回行数 / 平均返回行数排序 |
| `-s c` | 按执行次数排序 |
| `-t N` | 只显示前 N 条 |
| `-g pattern` | 只看匹配指定模式的语句 |
| `-n N` | 抽象掉长度 ≥ N 位的数字 |

### 3.2 pt-query-digest（Percona Toolkit，报告更细）

```bash
pt-query-digest /var/log/mysql/slow.log > slow_report.txt
# 只看某时间段
pt-query-digest --since '2026-12-08 00:00:00' /var/log/mysql/slow.log
# 直接分析 processlist 输出
pt-query-digest --processlist h=127.0.0.1
```

比 mysqldumpslow 强的地方：给出每类语句的次数、总耗时、占比、涉及表、指纹（fingerprint），还能输出图表化报告。

### 3.3 直接查表（不想碰文件时）

`log_output` 含 `TABLE` 时，慢日志进 `mysql.slow_log` 表：

```sql
SELECT start_time, time_taken, lock_time, rows_sent, rows_examined, sql_text
FROM mysql.slow_log
ORDER BY time_taken DESC
LIMIT 20;
```

### 坑：慢日志的四个坑

1. **`log_output=NONE` 就不写**：即使 `slow_query_log=1`，目的地是 `NONE` 就不落盘；只设了文件名但 `log_output` 不含 `FILE` 也不写文件。
2. **会话级变量**：，`long_query_time`、`min_examined_row_limit` 同时有全局和会话作用域，**全局值只是新连接的默认值**；已建立的连接可能仍是旧值。
3. **日志是"执行完 + 释放锁之后"才写的**，所以日志里的顺序 ≠ 语句开始顺序；获取初始锁的时间不算执行时间。
4. **8.0.14 起 `SET timestamp` 前的时间戳表示"语句开始执行的时间"**；8.0.14 之前表示"写入日志的时间"。8.0.29 起，语法错误等无法解析的语句不再写入慢日志。

---

## 四、第 3 步：Performance Schema / sys —— 不依赖慢日志的实时视角

慢日志是"事后 + 完成才写"，Performance Schema 是"实时 + 累计"，两者互补。

### 4.1 sys schema：最省事的入口

8.0 自带 `sys` 库，把 Performance Schema 的原始数据翻译成人话，**优先用这些视图**：

```sql
-- 按总耗时排前 10 的 SQL
SELECT query, exec_count, total_latency, avg_latency,
       rows_examined_avg, rows_sent_avg, full_scan
FROM sys.statement_analysis
ORDER BY total_latency DESC
LIMIT 10;

-- 出现全表扫描的语句
SELECT query, db, exec_count, no_index_used_count,
       total_latency, rows_sent_avg, rows_examined_avg
FROM sys.statements_with_full_table_scans
ORDER BY no_index_used_count DESC
LIMIT 10;

-- 排序开销大的语句
SELECT query, exec_count, tmp_tables, tmp_disk_tables, sort_merge_passes
FROM sys.statements_with_sorting
ORDER BY sort_merge_passes DESC
LIMIT 10;

-- 临时表落磁盘的语句
SELECT query, exec_count, tmp_tables, tmp_disk_tables
FROM sys.statements_with_temp_tables
ORDER BY tmp_disk_tables DESC
LIMIT 10;

-- 哪张表在被全表扫描
SELECT object_schema, object_name, rows_full_scanned, latency
FROM sys.schema_tables_with_full_table_scans
ORDER BY rows_full_scanned DESC
LIMIT 10;

-- 没被用到的索引（删索引前必看）
SELECT object_schema, object_name, index_name
FROM sys.schema_unused_indexes;

-- 冗余索引（被别的索引包含）
SELECT * FROM sys.schema_redundant_indexes;

-- 当前的连接与正在跑的语句
SELECT conn_id, user, command, time, state, info
FROM sys.processlist
ORDER BY time DESC;
```

> `sys.schema_unused_indexes` 的官方提醒：**只有当服务器已经运行足够久、负载有代表性时，这个视图才有意义**。刚重启的实例上"没被用过"是假象。

### 4.2 原始 Performance Schema

需要自己算指标时用底层表：

```sql
-- digest 聚合：次数、总耗时、平均耗时、扫描行数
SELECT LEFT(DIGEST_TEXT, 80) AS sql_tpl,
       COUNT_STAR        AS calls,
       ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_seconds,
       ROUND(AVG_TIMER_WAIT / 1e9, 2) AS avg_ms,
       SUM_ROWS_EXAMINED AS rows_examined,
       SUM_ROWS_SENT     AS rows_sent,
       SUM_NO_INDEX_USED AS no_index_used
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME IS NOT NULL
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 20;
```

- `TIMER_WAIT` 单位是**皮秒**（1e-12 s），除以 1e12 得秒、1e9 得毫秒
- `SUM_NO_INDEX_USED > 0` 表示这条语句**没有走索引**
- digest 把参数归一化后按模板聚合，等价于"这条 SQL 长什么样"

其它常用的表：

| 表 | 用途 |
| --- | --- |
| `events_statements_history_long` | 最近 N 条语句的明细（环形缓冲），适合抓"当前正在跑的" |
| `events_waits_summary_by_xxx` | 等待事件汇总（锁、IO），找等待瓶颈 |
| `data_locks` / `data_lock_waits` | 8.0 的行锁与锁等待关系（替代 5.7 的 `information_schema.innodb_locks`） |
| `metadata_locks` | 元数据锁（MDL），DDL 卡死排查必备 |
| `setup_consumers` / `setup_instruments` | 控制采集开关 |

### 4.3 开采集开关

Performance Schema 默认开着，但可以按需调：

```sql
SELECT NAME, ENABLED FROM performance_schema.setup_consumers
WHERE NAME LIKE 'events_statements%';

-- 打开语句历史采集
UPDATE performance_schema.setup_consumers
SET ENABLED = 'YES' WHERE NAME = 'events_statements_history_long';
```

---

## 五、第 4 步：EXPLAIN 读执行计划

### 5.1 关键列判读

```sql
EXPLAIN SELECT * FROM product WHERE status = 1 AND name LIKE '%phone%' ORDER BY created_at LIMIT 20;
```

| 列 | 看什么 | 危险信号 |
| --- | --- | --- |
| `type` | 访问类型 | `ALL`（全表扫描）、`index`（索引全扫）最差；理想是 `const`/`eq_ref`/`ref`/`range` |
| `possible_keys` / `key` | 候选索引 / 实际用的索引 | `key=NULL` → 没走索引 |
| `key_len` | 用了索引的前几列 | 与预期不符 → 最左前缀失效 |
| `rows` | 预估扫描行数 | 远大于实际 → 统计信息失真 |
| `filtered` | 过滤后剩余百分比 | 很低说明扫描完还要大量丢弃 |
| `Extra` | 额外信息 | `Using filesort`、`Using temporary`、`Using join buffer`、`Using index condition` |

**type 从优到劣**：`system` > `const` > `eq_ref` > `ref` > `fulltext` > `ref_or_null` > `index_merge` > `unique_subquery` > `index_subquery` > `range` > `index` > `ALL`。

### 5.2 Extra 常见值

| Extra | 含义 | 优化方向 |
| --- | --- | --- |
| `Using index` | 覆盖索引，不回表 | 好 |
| `Using where` | 服务端还要再过滤 | 正常 |
| `Using index condition` | 索引条件下推（ICP） | 正常，8.0 默认开 |
| `Using filesort` | 需要额外排序 | 加索引让排序走索引，或改设计 |
| `Using temporary` | 需要临时表（常见于 GROUP BY/DISTINCT） | 改写 SQL 或加索引 |
| `Using join buffer (hash join)` | 8.0.18+ 的 hash join | 确认连接列有索引 |
| `Using MRR` | 多范围读优化 | 正常 |
| `Impossible WHERE` | 条件恒假 | 检查 SQL 拼接是否出错 |

### 5.3 FORMAT=JSON / TREE

```sql
EXPLAIN FORMAT=JSON SELECT ...;   -- 有 cost_info、rows_produced_per_join 等细节
EXPLAIN FORMAT=TREE SELECT ...;   -- 8.0.16+，树形结构，最直观
```

`FORMAT=TREE` 是 8.0.16 引入的；`explain_format` 系统变量（8.0.32 引入）可以改默认输出格式。

### 5.4 EXPLAIN ANALYZE：真正跑一遍（8.0.18+）

这是 8.0.18 引入的最强工具：**它会真的执行语句**，给出每个迭代器的实际耗时和实际行数，能直接暴露"优化器估错了"。

```sql
EXPLAIN ANALYZE SELECT * FROM t3 WHERE pk > 17\G
```

```
EXPLAIN: -> Filter: (t3.pk > 17)  (cost=1.26 rows=5)
(actual time=0.013..0.016 rows=5 loops=1)
    -> Index range scan on t3 using PRIMARY  (cost=1.26 rows=5)
    (actual time=0.012..0.014 rows=5 loops=1)
```

判读：`cost=... rows=5` 是优化器的**预估**，`actual time=... rows=...` 是**实际**。
两者数量级差得远 → 统计信息过期或数据倾斜 → 先 `ANALYZE TABLE`，再考虑 histogram。

坑：

- 它**真的执行语句**，对 UPDATE/DELETE 也要小心（多表 UPDATE/DELETE 支持，但会真的改数据）
- 8.0.20 起可以用 `KILL QUERY` 或 Ctrl-C 中断
- 不能和 `FOR CONNECTION` 一起用
- 只支持 `TREE` 格式；指定 `FORMAT=TRADITIONAL` 或 `FORMAT=JSON` 会直接报 `ERROR 1235`

### 5.5 EXPLAIN FOR CONNECTION

看某条**正在执行**的语句的计划：

```sql
SELECT id FROM information_schema.processlist WHERE info LIKE '%big_table%';
EXPLAIN FOR CONNECTION 12345;
```

需要 `PROCESS` 权限。

### 5.6 optimizer_trace：优化器为什么这么选

```sql
SET optimizer_trace = 'enabled=on';
SET optimizer_trace_max_mem_size = 1048576;
-- 执行目标 SQL
SELECT * FROM information_schema.OPTIMIZER_TRACE\G
SET optimizer_trace = 'enabled=off';
```

能看到优化器评估了哪些索引、为什么否掉了它们、为什么最终选了全表扫描。适合"明明有索引却不用"这类问题。

---

## 六、第 5 步：区分"慢在执行"还是"慢在等待"

### 6.1 看谁在跑

```sql
SHOW FULL PROCESSLIST;
-- 8.0 推荐直接查 Performance Schema
SELECT * FROM performance_schema.processlist WHERE command != 'Sleep';
-- 或用 sys 视图
SELECT * FROM sys.processlist WHERE command != 'Sleep';
```

`STATE` 字段是判断重点：

| STATE | 含义 |
| --- | --- |
| `Sending data` | 在读数据/发数据，不一定是慢，可能是结果集大 |
| `Sorting result` / `Creating sort index` | 在排序 |
| `Copying to tmp table` | 用了磁盘临时表 |
| `Waiting for table metadata lock` | **MDL 阻塞**，最常见的"谁都不动" |
| `Waiting for row lock` / `updating table` | 行锁等待 |
| `executing` | 正在执行 |

> 8.0.35 / 8.2.0 起 `information_schema.PROCESSLIST` 表被标记为弃用，改用 `performance_schema.processlist`。

### 6.2 锁等待

```sql
-- 行锁等待关系（8.0）
SELECT * FROM performance_schema.data_lock_waits;

-- 谁在等谁（sys 封装）
SELECT * FROM sys.innodb_lock_waits\G

-- 当前事务
SELECT trx_id, trx_state, trx_started, trx_wait_started, trx_rows_locked, trx_query
FROM information_schema.innodb_trx ORDER BY trx_started;

-- 元数据锁
SELECT * FROM performance_schema.metadata_locks WHERE OBJECT_NAME = 'xxx';
```

### 6.3 死锁

```sql
SHOW ENGINE INNODB STATUS\G   -- 看 "LATEST DETECTED DEADLOCK" 段
SET GLOBAL innodb_print_all_deadlocks = ON;   -- 每次死锁都写进错误日志
```

处理：捕获 `1213`（死锁）和 `1205`（锁等待超时）后回滚重试；多表加锁顺序保持一致。

---

## 七、第 4 步续：索引没走上的常见原因

按出现频率排序：

| 原因 | 例子 | 修法 |
| --- | --- | --- |
| 索引失效（列上套函数） | `WHERE DATE(created_at) = '2026-01-01'` | 改成范围 `>= ... AND < ...` |
| 隐式类型转换 | `WHERE phone = 138xxx`（phone 是 varchar） | 两侧类型统一 |
| 前导通配符 | `LIKE '%phone'` | 改后缀匹配或全文索引 |
| 最左前缀不满足 | 索引 `(a,b,c)`，只查 `c` | 调整索引顺序 |
| OR 条件部分无索引 | `a=1 OR b=2`（b 没索引） | 给 b 也加索引，或改写为 UNION |
| 统计信息失真 | 大批量导入后 | `ANALYZE TABLE t;` |
| 优化器判断"走索引更慢" | 过滤后要返回大部分行 | 加覆盖索引、减少返回列 |
| 数据分布倾斜 | 某个值占 90% | 用 histogram 引导优化器 |

```sql
-- 手动更新统计信息
ANALYZE TABLE product;

-- 8.0 支持直方图，优化器据此判断非索引列的分布
ANALYZE TABLE product UPDATE HISTOGRAM ON status WITH 32 BUCKETS;
ANALYZE TABLE product DROP HISTOGRAM ON status;
```

### 索引有没有被用上

```sql
-- 看看某条索引到底有没有被用过
SELECT * FROM sys.schema_unused_indexes;
```

删索引前更稳的做法：**先改成不可见索引**（优化器不再使用它，但还在维护），观察一段时间确认无影响再真删：

```sql
ALTER TABLE product ALTER INDEX idx_status INVISIBLE;
-- 观察没问题后
ALTER TABLE product DROP INDEX idx_status;
```

---

## 八、第 5 步续：常见"慢 SQL"形态速查

| 形态 | 症状 | 优化手段 |
| --- | --- | --- |
| `SELECT *` | 传输大、无法覆盖索引 | 只查需要的列，让 `Using index` 生效 |
| 深分页 `LIMIT 1000000, 20` | 扫描大量无效行 | 书签分页（见笔记末尾"offset 深度分页"一节） |
| `LIKE '%x'` | 全表扫描 | 后缀改 `LIKE 'x%'`，或用全文/倒排 |
| 大表 `COUNT(*)` | 越来越慢 | 维护计数表、缓存、或用近似统计 |
| `ORDER BY` + `LIMIT` | `Using filesort` | 联合索引把排序列放到合适位置 |
| `GROUP BY` | `Using temporary` | 索引顺序对齐 GROUP BY |
| `IN (子查询)` | 慢 | 改写为 JOIN，或走 semijoin（8.0.17+ 会自动转 antijoin/semijoin） |
| `UNION`（非 UNION ALL） | 去重开销 | 能用 UNION ALL 就别 UNION |
| 多表 JOIN > 3 张 | 计划复杂、笛卡尔风险 | 拆查询；JOIN 列务必有索引 |
| 无边界 `UPDATE`/`DELETE` | 长事务、锁全表 | 加 WHERE 走索引，分批执行 |

---

## 九、排查速查表

| 现象 | 首要怀疑 | 下一步 |
| --- | --- | --- |
| 接口超时但 DB 空闲 | 应用层 / 连接池 | 连接池监控、线程栈 |
| 慢日志里没有但接口慢 | 锁等待 / 应用层 | processlist + `data_lock_waits` |
| `Rows_examined` 远大于 `Rows_sent` | 索引缺失或失效 | EXPLAIN 看 type/key |
| `type=ALL` | 全表扫描 | 补索引、`ANALYZE TABLE` |
| `Using filesort` | 排序无法走索引 | 调整联合索引顺序 |
| `Using temporary` + `tmp_disk_tables` 高 | 临时表落盘 | 改写 GROUP BY/DISTINCT、加索引 |
| EXPLAIN 预估和实际差 10 倍以上 | 统计信息失真 | `ANALYZE TABLE`、加 histogram |
| 有索引却不走 | 优化器判断走索引更慢 | optimizer_trace 看原因 |
| `Waiting for table metadata lock` | 上一个 DDL 没结束 | 查 metadata_locks，杀掉长事务 |
| 大量 `Sleep` 连接 | 连接池配置不当 | 调小 minIdle / 加连接超时 |
| 刚重启后索引"没被用" | 采样窗口太短 | `sys.schema_unused_indexes` 需跑够时间才有意义 |

---

## 十、排查顺序（照着做）

1. **定性**：慢在执行、慢在等待、还是根本不在 DB？（查接口耗时 vs DB 耗时）
2. **开采集**：慢日志 + Performance Schema 都确认开着（`SHOW VARIABLES` 验证，不信配置文件）
3. **排序捞出 Top N**：优先按"总耗时"排序，而不是单次最慢
4. **看三个比值**：`Rows_examined/Rows_sent`、`Lock_time/Query_time`、`tmp_disk_tables`
5. **EXPLAIN**（必要时 `EXPLAIN ANALYZE`）定位到具体的表和索引
6. **改一处、验证一处**：先在测试环境改，重新看执行计划和耗时
7. **回归**：上线后重新采样对比，确认真的降下来了，而不是计划变好但数据分布没变

---

## 十一、应用侧配合（Spring Boot + Druid）

本项目引入了 `druid-spring-boot-starter`（1.1.17），它自带慢 SQL 统计和 SQL 监控台，适合开发/测试环境快速看：

```yaml
spring:
  datasource:
    druid:
      filter:
        stat:
          enabled: true
          log-slow-sql: true
          slow-sql-millis: 1000
          merge-sql: true       # 把参数归一化后合并统计
      stat-view-servlet:
        enabled: true
        url-pattern: /druid/*
        login-username: druid
        login-password: druid
        reset-enable: false
```

访问 `/druid/` 可以看到：SQL 执行统计（按耗时、次数）、慢 SQL 列表、活跃连接、事务监控。

要点：

- **Druid 的 `slow-sql-millis` 是应用侧统计，和 MySQL 的 `long_query_time` 是两套**；生产上应以 MySQL 慢日志为准，Druid 主要用于开发期自测
- `merge-sql=true` 把参数不同的同类 SQL 合并，统计更有意义
- 生产环境**不要开 stat-view-servlet**（未授权访问会暴露 SQL 与库结构）
- Druid 还能限制连接池大小、检测连接泄漏（`remove-abandoned`），排查"接口慢其实是等连接"很有用

另外，链路追踪场景（想知道一条慢 SQL 是被哪个接口触发的）需要在应用层打点：
MyBatis 拦截器 / Druid Filter 里记录 `URI + SQL + 耗时`，或直接用 APM（SkyWalking、Pinpoint）。

---

## 十二、几个高频错误说法

| 错误说法 | 事实 |
| --- | --- |
| "慢日志会记录所有慢的 SQL" | 只记录满足"超时长 + 达扫描行数下限"的语句；会话级阈值可能和全局不一致 |
| "慢日志里能看出是谁在等锁" | 不能，慢日志不记录等待关系，要用 `data_lock_waits` / `sys.innodb_lock_waits` |
| "调小 `long_query_time` 就能抓到所有慢 SQL" | 还受 `min_examined_row_limit` 约束，两者都过才记录 |
| "`EXPLAIN` 会执行语句" | 普通 EXPLAIN 不执行；**`EXPLAIN ANALYZE` 会真的执行**（8.0.18+） |
| "`EXPLAIN ANALYZE` 可以配 `FORMAT=JSON`" | 不行，只支持 `TREE`，否则报 `ERROR 1235` |
| "行数多了加索引就行" | 先 `ANALYZE TABLE`；统计信息失真时优化器会主动放弃索引 |
| "`sys.schema_unused_indexes` 里的索引可以直接删" | 服务器刚重启/低负载时不可信，要跑够时间、有代表性负载再看 |
| "8.0 的 `information_schema.PROCESSLIST` 还能用" | 8.0.35 / 8.2.0 起已弃用，用 `performance_schema.processlist` |
| "慢 SQL 就是索引问题" | 锁等待、元数据锁、连接池耗尽也会表现为接口超时，但 SQL 本身很快 |

---

## 参考来源

- MySQL 8.0 手册《7.4.5 The Slow Query Log》（判定条件、字段含义、`log_slow_extra` 8.0.14+、8.0.29 语法错误语句不入日志）
  https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html
- MySQL 8.0 手册《7.4.1 Selecting General Query Log and Slow Query Log Output Destinations》（`log_output` FILE/TABLE/NONE 语义）
  https://dev.mysql.com/doc/refman/8.0/en/log-destinations.html
- MySQL 8.0 手册《15.8.2 EXPLAIN Statement》（`EXPLAIN ANALYZE` 8.0.18 引入、`FORMAT=TREE` 8.0.16+、`explain_format` 8.0.32+、只用 TREE 格式的限制）
  https://dev.mysql.com/doc/refman/8.0/en/explain.html
- MySQL 8.0 手册《10.8.2 EXPLAIN Output Format》（type / Extra 各值含义）
  https://dev.mysql.com/doc/refman/8.0/en/explain-output.html
- MySQL 8.0 手册《30 MySQL sys Schema》《30.4.3.35 statement_analysis》《30.4.3.31 schema_tables_with_full_table_scans》《30.4.3.32 schema_unused_indexes》
  https://dev.mysql.com/doc/refman/8.0/en/sys-schema.html
- MySQL 8.0 手册《29.12.21.7 The processlist Table》（`performance_schema.processlist`；`information_schema.PROCESSLIST` 弃用）
  https://dev.mysql.com/doc/refman/8.0/en/performance-schema-processlist-table.html
- MySQL 8.0 手册《6.6.10 mysqldumpslow》（排序参数）
  https://dev.mysql.com/doc/refman/8.0/en/mysqldumpslow.html
- MySQL 8.0 手册《10.15 Tracing the Optimizer》（optimizer_trace）
  https://dev.mysql.com/doc/refman/8.0/en/optimizer-tracing.html
- MySQL 8.4 手册《1.4 What Is New in MySQL 8.4 since MySQL 8.0》（8.4 变化：histogram 自动更新、`SET PERSIST`、InnoDB 默认值调整）
  https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html


