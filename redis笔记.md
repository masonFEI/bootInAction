# NoSQL

非关系型数据库，Not Only SQL

bitmaps,节省存储空间

# 内存淘汰策略

## 触发前提

`used_memory` 达到 `maxmemory` 时 Redis 才会启动淘汰，发生在每次写命令执行前（`performEvictions()`）。

> 术语区分：这里是**淘汰策略**（eviction policy），不是**过期**。
>
> - 过期删除：key 的 TTL 到期被删 —— 惰性删除（访问时检查）+ 主动删除（`activeExpireCycle`，每 100ms 随机采样 20 个）
> - 内存淘汰：内存不够时主动牺牲 key —— 统计在 `evicted_keys`

## 8 种 maxmemory-policy

| 策略 | 淘汰范围 | 淘汰依据 | 典型场景 |
| --- | --- | --- | --- |
| `noeviction`（默认） | 不淘汰 | 写命令直接返回 OOM | Redis 同时当 DB 用，数据不能丢 |
| `allkeys-lru` | 所有 key | 最久未使用 | 通用缓存 |
| `allkeys-lfu` | 所有 key | 最不经常使用（Redis 4.0+） | 热点稳定的缓存，抗扫描 |
| `allkeys-random` | 所有 key | 随机 | 性能测试用 |
| `volatile-lru` | 仅带 TTL 的 key | 最久未使用 | 希望旧数据先走 |
| `volatile-lfu` | 仅带 TTL 的 key | 最不经常使用 | 同上 + 抗扫描 |
| `volatile-random` | 仅带 TTL 的 key | 随机 | — |
| `volatile-ttl` | 仅带 TTL 的 key | 剩余 TTL 最短的 | 希望快过期的先走 |

选型速查：

- 纯缓存、数据可丢 → `allkeys-lfu`（热点稳定）/ `allkeys-lru`（热点波动大）
- 数据不能丢 → `noeviction`，靠监控告警 + 扩容
- 想让旧数据先走 → `volatile-*`

## 坑：volatile-* 容易直接 OOM

`volatile-*` 只从**设置了 TTL 的 key** 里淘汰。内存满了但库里有大量没设 TTL 的 key → 一个都不可淘汰 →
写命令直接报 `OOM command not allowed when used memory > 'maxmemory'`。

所以用 `volatile-*` 必须保证**所有 key 都有 TTL**。混合场景（部分 key 无 TTL）用 `volatile-lru` 更危险：
无 TTL 的 key 会永久占着内存且永不被淘汰。

## 底层：近似 LRU，不是严格 LRU

严格 LRU 要给每个对象维护双向链表，每对象多 2 个指针（16 字节），1 亿 key 就是 1.6 GB 额外内存，
而且每次访问都要改指针。Redis 走**近似 LRU**：只复用 `robj` 里已有的 24 bit `lru` 字段，
零额外内存、零指针操作。

`robj.lru` 字段拆解：

```text
┌────────────┬─────────────────────────┐
│  8 bits    │        16 bits          │
│ LRU 时钟 ID│ 最后访问时间戳低 16 位  │
└────────────┴─────────────────────────┘
```

- 低 8 bit：对象所在的 LRU 队列编号，全局共 16 个队列
- 高 16 bit：最后访问时间的 `UNIXTIME` 低 16 位（秒级），约 18.2 小时回绕一次

维护 16 个固定大小为 16 的队列。队列满了就按时间排序，**只把最旧的 1 个移出**——这就是"近似"的来源：
被移出的只是"本队列最旧"，全局可能还有更旧的对象没进这个队列。

淘汰时随机采样 `maxmemory-samples`（默认 5）个 key，每个采样 key 对应的队列里取最旧的，
得到最多 5 × 16 = 80 个候选，再淘汰其中最久未使用的。

| maxmemory-samples | 效果 | 代价 |
| --- | --- | --- |
| 调大（如 50） | 更接近严格 LRU | 每次淘汰扫描更多候选，CPU 开销上升 |
| 调小（如 1） | 快 | 容易淘汰掉本该保留的热门 key |

## 坑：只有读命令会刷新 LRU/LFU 元数据

写路径 `lookupKeyWrite()` 带 `LOOKUP_NOTOUCH` 标记，**故意不更新**元数据；
只有读路径 `lookupKeyRead()` 才会调用 `updateLRU()` / `updateLFU()`。

所以一个持续被写但很少被读的 key，在 LRU 视角下会显得"非常久没使用"，容易被优先淘汰。

## 底层：LFU = 频率 + 时间衰减

纯计数有"历史包袱"：一个曾经爆火的 key 会一直霸占缓存。所以 LFU 用带衰减的 8 bit 计数器（0~255）。

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `lfu-log-factor` | 10 | 对数因子，每 10 次访问计数器才 +1；越大越难被判定为高频 |
| `lfu-decay-time` | 1 分钟 | 衰减周期，超过这个时间没访问就开始衰减 |

衰减公式：

```text
num_adds = (now - last_decay_time) / (lfu_decay_time * lfu_log_factor)
counter  = max(0, counter - num_adds)
```

即每经过 `lfu_decay_time × lfu_log_factor`（默认 10 分钟），计数器 -1。
超过 **1 天**（`LFU_RESET_TIME`）完全没访问 → 计数器直接清零重来。

观察：`OBJECT FREQ mykey` 返回当前计数和上次衰减的时间基准。

## LRU vs LFU 怎么选

| 维度 | LRU | LFU |
| --- | --- | --- |
| 抗扫描攻击 | 差：一次 `KEYS *` 刷新所有 key 的时间戳，把真热点挤出去 | 好：扫描只给每个 key 加一点点计数，热点计数远高于它们 |
| 适应热点漂移 | 好：热点转移后新热点立刻上位 | 慢：新热点要累积到足够高的计数才能翻身 |
| 历史包袱 | 无 | 曾热过的 key 衰减后计数仍偏高，可能挤掉新热点 → 调小 `lfu-decay-time` |
| CPU 开销 | 略高（维护时间戳 + 队列） | 略低（整数运算） |

LFU 翻车案例：运营把商品推上热门 → 计数瞬间打满 255 → 运营撤下热点 →
但它靠衰减前的存量还能霸占缓存好几个小时，新商品上不了热门位。解法就是调小 `lfu-decay-time`。

## 相关配置

```conf
maxmemory 0                       # 0 = 不限制（默认）
maxmemory-policy noeviction
maxmemory-samples 5               # LRU/LFU 采样数
maxmemory-ttl 0                   # key 的 TTL 上限，0 = 无限制
maxmemory-eviction-tenacity 10    # Redis 7.0+：淘汰的"狠心程度"，越大越急于释放内存
```

## 监控

```bash
INFO memory | grep evicted_keys   # 淘汰数，持续增长 = 内存不够，雪崩前兆
INFO stats  | grep expired_keys  # 过期删除数，和淘汰是两回事
CONFIG GET maxmemory*
```

常用配置模板：

```conf
# 纯缓存，允许丢
maxmemory 8gb
maxmemory-policy allkeys-lfu
maxmemory-samples 10

# 数据不能丢
maxmemory-policy noeviction
```

通过乐观锁，来避免商品的超卖；监视库存，放在事务中执行。或者放在lua脚本中

## 乐观锁防超卖：WATCH + MULTI/EXEC

「监视库存」用的就是 Redis 的 **WATCH** 命令——把库存 key 挂上监视，事务提交前只要它被别人改过，整个事务就被作废（`EXEC` 返回 `nil`），需要重读重试。

### 1. 原生命令（redis-cli 交互模式）

```text
WATCH stock:1001          # 1. 监视库存 key
GET stock:1001            # 2. 读出当前库存（必须在 MULTI 之前，才是"先读后算"）
MULTI                     # 3. 开启事务
DECR stock:1001           # 4. 扣减
EXEC                      # 5. 提交
```

- `EXEC` 返回 `nil` → WATCH 期间 key 被别人改过 → 事务作废，重新 WATCH 重来
- `UNWATCH` 取消监视；`DISCARD` 放弃已开启的事务
- 只能监视同一个 key（Cluster 模式还要求同一 slot，key 写成 `stock:{1001}`）
- 注意：`DECR` 本身不防超卖（会扣成负数），"判断库存 + 扣减"必须原子化，这才是 WATCH 的意义

### 2. Spring Data Redis（Spring Boot 2.4 + Lettuce）

```java
@Service
public class StockService {

    private static final String KEY_PREFIX = "stock:";
    private static final int MAX_RETRY = 3;

    @Autowired
    private StringRedisTemplate redisTemplate;

    /**
     * WATCH + MULTI/EXEC 乐观锁扣减库存；EXEC 被中止时重试。
     */
    public boolean deduct(String sku, int count) {
        String key = KEY_PREFIX + sku;
        for (int i = 0; i < MAX_RETRY; i++) {
            Boolean result = redisTemplate.execute((RedisCallback<Boolean>) connection -> {
                byte[] k = key.getBytes(StandardCharsets.UTF_8);
                connection.watch(k);                                   // 1. 监视库存
                byte[] raw = connection.get(k);                        // 2. 读库存
                int stock = raw == null ? 0
                        : Integer.parseInt(new String(raw, StandardCharsets.UTF_8));
                if (stock < count) {
                    connection.unwatch();                             // 库存不足，直接放弃
                    return false;
                }
                connection.multi();                                    // 3. 开事务
                connection.set(k, String.valueOf(stock - count)
                        .getBytes(StandardCharsets.UTF_8));
                List<Object> exec = connection.exec();                 // 4. 提交；被改过则返回 null
                return exec != null;                                  // null = 事务被中止 → 要重试
            });
            if (Boolean.TRUE.equals(result)) {
                return true;
            }
            if (Boolean.FALSE.equals(result)) {
                return false;            // 库存不足，不用重试
            }
            // result == null：WATCH 失效，进入下一轮重试
        }
        return false;
    }
}
```

坑：

- WATCH/MULTI 是**连接级**状态，必须保证这几条命令走**同一条连接**。用 `RedisTemplate.execute(RedisCallback)`
  时框架会绑定连接；Lettuce 默认共享连接，必要时把 `LettuceConnectionFactory.setShareNativeConnection(false)`，
  或用独立连接池，避免 WATCH 状态被其他线程串味。
- 官方文档的等价写法是 `SessionCallback`：`operations.watch(key)` → `operations.multi()` → `operations.exec()`。

### 3. 更推荐的写法：Lua 脚本（原子，无需重试）

```java
private static final DefaultRedisScript<Long> DEDUCT_SCRIPT = new DefaultRedisScript<>(
        "local stock = tonumber(redis.call('GET', KEYS[1])) " +
        "if not stock or stock <= 0 then return 0 end " +
        "redis.call('DECR', KEYS[1]) " +
        "return stock - 1",
        Long.class);

public long deductWithLua(String sku) {
    Long left = redisTemplate.execute(DEDUCT_SCRIPT,
            Collections.singletonList(KEY_PREFIX + sku));
    return left == null ? 0 : left;   // 0 表示库存不足
}
```

- Redis 执行脚本期间不穿插其它命令，天然原子，不用 WATCH、不用重试，没有"读-算-写"的竞态窗口
- 脚本要短；Cluster 模式下 KEYS 里的 key 必须同一 slot（`stock:{1001}`）
- 防超卖经典配套是"Redis 预扣减 + 异步落库"，Lua 里同时写库存和下单流水

### 4. 三种方案对比

| 方案 | 原子粒度 | 是否重试 | 适用 |
| --- | --- | --- | --- |
| WATCH + MULTI/EXEC | 事务级 | 需要 | 乐观锁，实现简单，有竞态重试开销 |
| Lua 脚本 | 单命令级 | 不需要 | 原子性最强，生产首选 |
| SETNX 分布式锁 | 互斥级 | 看业务 | 悲观锁，见下半部分「分布式锁」，适合复杂扣减逻辑 |


redis 持久化技术

RDB与AOF

# 主从复制

一主多从，主节点写，从节点读为主；

好处

1. 读写分离，性能扩展
2. 容灾快速恢复

## 哨兵模式

反客为主的自动版，发现主节点有故障，从节点们立马投票选一个从节点为主节点；
选出优先级配置（slave-priority）最小的,runId最小的（启动时生成的随机UUID）

# 集群模式

无中心化集群

无中心化集群，节点之间通过 Gossip 协议通信，数据分片存储。
实现了对数据的水平扩容。每个节点存储1/n的数据。

### 数据分片

Redis Cluster 将键空间划分为 16384 个哈希槽，每个主节点负责一部分槽。客户端通过 CRC16(key) % 16384
计算键所属槽位；存在哈希标签时，只对标签内容计算，例如 `{user:1}`。

### 故障转移

集群节点之间相互通信并通过 Consensus 协议达成一致。当主节点故障

# 缓存穿透

1. 对空值缓存
2. 布隆过滤器，bitmaps

# 缓存雪崩

将缓存失效时间分散开

# 分布式锁

开启锁：SETEX命令
上锁的时候，设置过期时间

释放锁：del命令

a上锁后，服务器卡顿，然后自动释放；等反应过来后，会有释放b锁的问题，需要加上UUID避免释放错锁

redis6依然是单线程（执行命令的部分）+ 多路IO复用

# Redis CPU 飙高排查

CPU 飙高本质上是"单线程执行命令"被塞满，或者后台线程 / 系统调用抢了资源。排查按下面的顺序走：

## 第 0 步：确认是 Redis 自身的 CPU，还是宿主机 / 容器的问题

```bash
top -H -p $(pgrep -f redis-server)          # 线程级 CPU，看是不是 io-threads
pidstat -p $(pgrep -f redis-server) -t 1 5   # 同上，看 r/s 上下文切换
vmstat 1 5                                  # si/so 换页、wa 等待
```

- 容器场景先看是否被 CPU limit 节流（表现为 throttling，而不是真 100%）
- Redis 6+ 开 `io-threads` 后，CPU 会摊到多个 IO 线程上，`top` 里看到多条 redis 线程是正常的

## 第 1 步：取 Redis 内部数据（看增量，不看绝对值）

```bash
redis-cli INFO cpu
redis-cli INFO stats
```

`INFO cpu` 的字段是**进程启动以来的累计秒数**，必须采两次做差才算出当前谁在烧：

| 字段 | 含义 | 判读 |
| --- | --- | --- |
| used_cpu_user | 用户态累计秒数 | 命令执行、脚本、哈希计算 |
| used_cpu_sys | 内核态累计秒数 | 网络收发、磁盘 IO、fork |
| used_cpu_sys_children / used_cpu_user_children | fork 出的子进程（RDB / AOF / 复制）耗时 | 持续上涨 → 持久化或复制在烧 CPU |

`INFO stats` 关键字段：

| 字段 | 判读 |
| --- | --- |
| instantaneous_ops_per_sec | 当前 QPS，看有没有流量尖峰 |
| total_commands_processed | 累计命令数 |
| rejected_connections | 连接被拒 → 连接风暴 |
| expired_keys | 过期删除量，突增 → 过期清理洪峰 |
| evicted_keys | 淘汰量，持续涨 → 内存不够在疯狂淘汰 |
| sync_full / sync_partial | 全量 / 部分同步次数 |

**分叉判断**：QPS 高 → 大概率是命令本身太重或量太大；QPS 不高但 CPU 高 → 大大概率是后台任务（持久化、过期清理、淘汰、复制），或者大量慢客户端。

## 第 2 步：定位到具体命令

```bash
redis-cli INFO commandstats | sort -t'=' -k3 -rn | head -20
redis-cli SLOWLOG GET 20
redis-cli LATENCY LATEST
redis-cli LATENCY DOCTOR
```

- `INFO commandstats` 里 `cmdstat_xxx:calls=... ,usec=... ,usec_per_call=...`，`usec_per_call` 大的命令是重点
- SLOWLOG 只记录**命令执行时间**超过 `slowlog-log-slower-than`（默认 10000 微秒 = 10ms）的命令，**不含网络等待时间**
- 临时调低阈值：`CONFIG SET slowlog-log-slower-than 1000`（单位微秒）；`CONFIG GET slowlog-max-len`（默认 128 条）
- LATENCY 监控要先 `CONFIG SET latency-monitor-threshold 5`（毫秒）打开
- 命令统计同样是累计值，要连续采两次做差

## 第 3 步：按原因分类定位

### 3.1 大 key / 大集合

```bash
redis-cli --bigkeys -i 0.1      # 元素最多的 key
redis-cli --memkeys -i 0.1      # 占用内存最多的 key
redis-cli --hotkeys             # 最热 key，要求 maxmemory-policy 为 LFU
redis-cli MEMORY USAGE <key>
redis-cli OBJECT ENCODING <key>
```

典型触发命令：

| 命令 | 危险原因 |
| --- | --- |
| `KEYS *` | 全库遍历，O(N) 且阻塞主线程 |
| `HGETALL` / `SMEMBERS` / `LRANGE key 0 -1` / `ZRANGE key 0 -1` | 一次拉出整个大集合 |
| `SORT ... BY ... GET` | 带外部排序 / 取值的 SORT 极重 |
| `SINTERSTORE` / `ZUNIONSTORE` 多 key | 数据量随 key 数平方增长 |
| `SCAN` COUNT 过大 | COUNT 太大会退化成大扫描 |

### 3.2 Lua 脚本阻塞

- 脚本执行期间 Redis **完全不处理其他命令**，脚本里 `KEYS *` 或遍历大集合就是灾难
- 用 `SLOWLOG GET 20` 找 `eval`；脚本必须短、快、不遍历大 key

### 3.3 过期删除洪峰

- `expired_keys` 短时间暴增 → 大量 key 同时到期，`activeExpireCycle` 疯狂采样删除
- 典型场景：批量写入统一 TTL、缓存集中失效
- 相关：`CONFIG GET hz`（默认 10）、`CONFIG GET active-expire-effort`

### 3.4 淘汰风暴

- `evicted_keys` 持续增长 + `used_memory` 贴着 `maxmemory`
- 每次淘汰要采样 `maxmemory-samples` 个候选（默认 5），key 越多淘汰越频繁，开销越大
- 相关：`CONFIG GET maxmemory-samples`、`maxmemory-eviction-tenacity`（Redis 7，调大更急于腾内存 → 更耗 CPU）

### 3.5 持久化 fork / COW

```bash
redis-cli INFO persistence
```

| 字段 | 判读 |
| --- | --- |
| rdb_bgsave_in_progress / aof_rewrite_in_progress | 是否正在后台写盘 |
| current_cow_size | fork 后写时复制的内存量，很大说明数据集大 |
| rdb_last_bgsave_status / aof_last_write_status | 写盘是否出错 |

- fork 瞬间会短暂阻塞主线程；数据量大时 fork + COW 是**周期性 CPU 尖刺**最常见的原因
- 配套：`vm.overcommit_memory` 建议设为 1；**关闭 THP**（`transparent_hugepage=0`）能明显降低延迟抖动
- 排查周期性尖刺时，用 `INFO persistence` 配合时间戳对齐

### 3.6 主从复制 / 全量同步

```bash
redis-cli INFO replication
```

- `sync_full` 次数多、`master_link_status` 反复 down/up → 复制反复重建，每次都是 fork + 全量传输
- 从节点 `rdb_bgsave_in_progress` 也在烧 CPU
- 同机部署时 `repl-diskless-sync` 的 IO 争抢更明显

### 3.7 集群模式

```bash
redis-cli CLUSTER INFO
redis-cli CLUSTER NODES
```

- `cluster_enabled` 为 1 时，每个节点还要跑 cluster bus（gossip）开销
- 大 key 的 slot 迁移（`CLUSTER SETSLOT ... MIGRATING`）期间源节点和目标节点 CPU 一起飙
- 客户端没缓存槽位映射、不断收到 `MOVED` / `ASK` 重定向 → 大量无效往返

### 3.8 客户端与网络

```bash
redis-cli INFO clients
redis-cli CLIENT LIST
```

- `connected_clients` 异常多、`blocked_clients` 不为 0
- `client_longest_output_list` / `client_recent_max_output_buffer` 大 → 慢客户端把 Redis 卡在写 socket 上
- `client-unblock-on-timeout no` 时，客户端已超时但连接不释放，Redis 还在给它写数据
- 相关：`CONFIG GET client-output-buffer-limit`

### 3.9 流量尖峰

- `instantaneous_ops_per_sec` 曲线出现尖峰 → 多半是**缓存失效雪崩**或**定时任务批量请求**
- 排查应用侧定时任务、批量预热、上游突发重试

## 第 4 步：确认到底是谁在执行命令（终极定位）

```bash
# 火焰图，最直接
perf record -F 99 -g -p $(pgrep -f redis-server) -- sleep 30
perf script -i perf.data > perf.out

# 轻量替代：直接看线程栈
gdb -p $(pgrep -f redis-server) -batch -ex "thread apply all bt"
```

火焰图里重点看这些符号：

| 符号 | 指向的问题 |
| --- | --- |
| `call` / `executeCommand` | 命令执行太重 → 回到 3.1 / 3.2 |
| `activeExpireCycle` | 过期洪峰 → 3.3 |
| `performEvictions` | 淘汰风暴 → 3.4 |
| `rdbSave` / `rewriteAppendOnlyFile` | 持久化 → 3.5 |
| `writeToClient` / `sendReply` | 慢客户端 / 输出缓冲 → 3.8 |
| `readQueryFromClient` / `connRead` | 网络 IO |

> Redis 6+ 的 io-threads **只处理网络读写，命令执行仍在主线程**，命令重的话 IO 线程救不了。

## 排查速查表

| 现象 | 首要怀疑 | 下一步 |
| --- | --- | --- |
| CPU 高 + QPS 高 | 慢命令 / 大 key / 脚本 | `INFO commandstats` + SLOWLOG + `--bigkeys` |
| CPU 高 + QPS 低 | 后台任务 | `INFO persistence` / `replication` / `expired_keys` / `evicted_keys` |
| CPU 周期性尖刺 | fork / AOF rewrite / 定时任务 | `INFO persistence` 对齐时间戳 |
| CPU 高 + used_cpu_sys 占比高 | 网络 / IO / COW | `CLIENT LIST` + `current_cow_size` |
| 延迟尖刺但 CPU 不高 | swap / GC / THP / 宿主机争抢 | vmstat、THP、容器 limit |

## 应急处置

- 先止血再定位：限流、关掉非核心功能、必要时 `CONFIG SET appendonly no` 暂停 AOF 重写
- 慢日志定位到命令后，先在应用侧禁掉（如 `KEYS *`），比改 Redis 更快

## 长期优化

1. 禁用危险命令：`rename-command KEYS ""`、`rename-command FLUSHALL ""`
2. 业务侧全部改用 `SCAN`（带合理 COUNT）替代 `KEYS *`
3. 拆大 key：大 hash 拆成多个小 hash，大集合分片
4. Lua 脚本禁止遍历大集合，严格控制执行时间
5. TTL 加随机抖动避免集中失效；删除大 key 用 `UNLINK`（或开启 `lazyfree-lazy-*`）
6. 调优 `hz`、`maxmemory-samples`、`maxmemory-eviction-tenacity`
7. 持久化：避开高峰、关 THP、`vm.overcommit_memory=1`
8. 复制：避免同机部署从节点，排查 `master_link_status` 抖动
9. 监控告警：`used_cpu_sys` / `used_cpu_user` 增量、QPS、`rejected_connections`、SLOWLOG 条数、`evicted_keys`、`expired_keys`

# 序列化坑（面试高频）

Spring Boot 2.x 的 `RedisTemplate` 默认用 `JdkSerializationRedisSerializer` 序列化 key/value，写进 Redis 的 key 是
带前缀的二进制乱码（`\xac\xed\x00\x05...`）。标准解法：

- key 用 `StringRedisSerializer`
- value 按类型选：纯字符串用 `StringRedisSerializer`，对象用 `GenericJackson2JsonRedisSerializer`（能写 class 信息）
- 或者干脆用 `StringRedisTemplate`，手动 JSON 序列化

另外：`RedisTemplate` 的泛型只是编译期约束，跨类型 `get` 出来会 `ClassCastException`，别指望运行期兜底。

# 五大数据类型总览

| 类型 | 底层结构 | 关键特征 | 典型场景 |
| --- | --- | --- | --- |
| String | sds（int / embstr / raw 编码） | 值为字符串，最大 512MB；自增原子 | 缓存、计数器、分布式锁、token、签到位图 |
| Hash | listpack（小）/ hashtable（大） | field-value 映射，适合对象 | 对象属性、购物车、用户 session |
| List | quicklist（节点内是 listpack） | 有序、可重复、双端操作 | 简易消息队列、栈、最近 N 条 |
| Set | intset / listpack / hashtable | 无序、不可重复 | 去重、标签、共同好友、抽奖 |
| ZSet | listpack（小）/ skiplist + hashtable（大） | member 唯一 + score 排序 | 排行榜、延迟/优先队列、范围统计 |

## 1. String

底层：Redis 3.2 起统一用 **SDS**（Simple Dynamic String），不再是 C 的裸字符串。三种编码：

| 编码 | 条件 | 长度 |
| --- | --- | --- |
| int | 能解析成整数 | 整型直接存 `long long` |
| embstr | 长度 ≤ 44 | SDS + 分配器合并，一次 malloc |
| raw | 长度 > 44 | 单独分配 |

常用命令：

```bash
SET key value [EX 秒] [PX 毫秒] [NX|XX]
GET key / GETSET key value / APPEND key value
INCR key / DECR key / INCRBY key n / INCRBYFLOAT key 0.5
SETNX key value / MSET k1 v1 k2 v2 / MGET k1 k2
SETEX key 10 value / PSETEX key 10000 value
GETRANGE key 0 -1 / SETRANGE key 0 "xx"
```

用法：

- **缓存对象**：value 存 JSON 字符串
- **计数器**：`INCR` 是原子的，比"读出来 +1 + 写回去"安全；配合 `EXPIRE` 做限时计数
- **分布式锁**：`SET lock:xx NX PX 30000` + Lua 脚本校验 UUID 释放（见 redis笔记.md 的分布式锁章节）
- **限流**：`INCR` + `EXPIRE`，或 Lua 令牌桶
- **签到 / 布尔标记**：底层是 String，用 `SETBIT` / `BITCOUNT` 实现位图，比 Hash 省内存
- **共享 session**：`SETSESSID` 存登录态

坑：

- `INCR` 作用在非数字 value 上会报错，不是返回 0
- `SET key v EX 10` 和 `SETEX` 都能设 TTL，但 `SET` 多值能一次带上过期参数，`SETEX` 不能设 NX
- 大 value（几百 KB）会成为大 key，读写都慢

## 2. Hash

底层：Redis 3.2 起小 Hash 用 **listpack**（连续内存），大 Hash 用 **hashtable**。切换阈值
`hash-max-listpack-entries`（默认 128）、`hash-max-listpack-value`（默认 64）。

常用命令：

```bash
HSET key field value [field value ...]     # 6.2 前是 HMSET，已废弃
HGET key field / HGETALL key / HDEL key field
HEXISTS key field / HLEN key
HINCRBY key field n / HSTRLEN key field
HSCAN key cursor [MATCH pattern] [COUNT n]
```

用法：

- **对象存储**：field=属性名，value=属性值，比整个对象 JSON 序列化更省内存、改单字段不用重写全部
- **购物车**：field=skuId，value=数量/规格；加购 `HINCRBY`，删除 `HDEL`
- **用户信息 / session 详情**

坑：

- **`HGETALL` 会一次拉出全部 field**，大 Hash 上是阻塞命令（O(N)）→ 大 Hash 用 `HSCAN` 游标分批取
- Hash 只能给**整个 key** 设 TTL，不能给单个 field 设（Redis 7.4 才有 `HEXPIRE` 字段级过期）
- Hash 内部无序，`HGETALL` 返回顺序不保证，要有序用 ZSet

## 3. List

底层：Redis 3.2 起是 **quicklist**（链表节点 + 节点内部用 listpack 存元素，兼顾内存与操作效率），
早期是 ziplist。

常用命令：

```bash
LPUSH key v [v ...] / RPUSH key v [v ...]
LPOP key [count] / RPOP key [count]
LRANGE key start stop / LLEN key
LTRIM key start stop / LREM key count value
LINSERT key BEFORE|AFTER pivot value
BRPOP key timeout / BLMOVE src dst LEFT RIGHT timeout
```

用法：

- **简易消息队列**：`LPUSH` 生产 + `BRPOP` 消费（`BRPOP` 阻塞且天然 FIFO）
- **栈**：`LPUSH` + `LPOP`
- **最近 N 条 / 时间线**：`LPUSH` + `LTRIM key 0 99` 固定长度
- **任务队列**：Redis 6.2+ 可用 `BLMOVE`/`BLMPOP` 做更可靠的转移

坑：

- List 里每个元素是独立字符串，**改一个元素要重写整个 list**
- 元素多或单元素大 → 大 key，`LRANGE key 0 -1` 直接阻塞（redis笔记.md 的"大 key"排查表里点名了）
- `LREM` / `LPOS` 是 O(N)，别在长列表上频繁调用
- 只有 List 能做阻塞队列，Hash/Set/ZSet 的元素取出都是非阻塞的

## 4. Set

底层三种：

| 编码 | 条件 |
| --- | --- |
| intset | 全部元素是整数、个数 ≤ `set-max-intset-entries`（默认 512）、值在 int64 范围内 |
| listpack | Redis 7.2+：非整数但元素少且短（`set-max-listpack-entries` 默认 128） |
| hashtable | 其余情况（Redis 7.2 之前非整数集合直接是 hashtable） |

常用命令：

```bash
SADD key member [member ...] / SREM key member
SISMEMBER key member / SCARD key / SMEMBERS key
SINTER key1 key2 / SUNION key1 key2 / SDIFF key1 key2
SINTERSTORE dest key1 key2 / SRANDMEMBER key [count] / SPOP key [count]
```

用法：

- **去重**：`SADD` 天然幂等
- **共同好友 / 共同关注**：`SINTER`，社交场景标配
- **标签**：给用户打标，`SADD user:1:tags 音乐 运动`
- **抽奖**：`SPOP key` 随机弹出并删除成员
- **已读用户集合**：`SADD msg:1:read u1 u2`，`SCARD` 就是已读人数（但用户重复读多条消息会重复计数）

坑：

- `SMEMBERS` / `SINTER` 在大集合上是 O(N) 甚至 O(N×M) 阻塞命令 → 生产用 `SSCAN` 或改用 ZSet 范围查询
- Set 无序无分页位置概念，排序统计要靠 ZSet
- 集合运算要求同 slot（Cluster 下 `SINTER` 多 key 必须用 hash tag）

## 5. ZSet（Sorted Set）

底层：小 ZSet 用 **listpack**（`zset-max-listpack-entries` 默认 128、`zset-max-listpack-value` 默认 64）；
大 ZSet 用 **skiplist（跳表，负责排序）+ hashtable（按 member 查 score）双结构**。

> **版本沿革（已核对官方源码，不是 3.0 才开始，也从不是红黑树）**
>
> | 版本 | 实际情况 |
> | --- | --- |
> | 1.2 / 1.3 | 引入 zset 起就是「跳表 + 哈希表」。1.3.10 的 `redis.c` 里 `zset` 已是 `dict *dict; zskiplist *zsl;` |
> | 2.0 | 同上，代码仍在单个 `redis.c` 里 |
> | 2.2 | 跳表代码拆到独立文件 `t_zset.c` |
> | 2.4 | 引入 ziplist 小编码（阈值 `zset-max-ziplist-entries/value`） |
> | 7.0 | ziplist 全面改名为 listpack（Hash/Set/ZSet 一起） |
>
> 跳表本身是 William Pugh《Skip Lists: A Probabilistic Alternative to Balanced Trees》
> 的 C 翻译版，Redis 从没为 zset 写过红黑树。

常用命令：

```bash
ZADD key [NX|XX] [GT|LT] [CH] [INCR] score member [score member ...]
ZSCORE key member / ZINCRBY key n member / ZMSCORE key m1 m2      # ZMSCORE 需 6.2+
ZRANGE key start stop [WITHSCORES] / ZREVRANGE key start stop WITHSCORES
ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]
ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]
ZCOUNT key min max / ZRANK key member / ZREVRANK key member
ZPOPMIN key [count] / ZPOPMAX key [count] / BZPOPMIN key timeout
ZREMRANGEBYSCORE key min max / ZUNIONSTORE dest numkeys key ... [WEIGHTS ...]
```

用法：

- **排行榜**：`ZADD rank:score score userId` + `ZREVRANGE rank:score 0 9 WITHSCORES`（Redis 官方排行榜教程就是这个）
- **延迟队列 / 优先队列**：score = 到期时间戳或 `优先级 × 1e12 + 入队序号`；取出要用 Lua 脚本做"查到期 + 删除"的原子操作
- **范围统计**：`ZCOUNT key 120 +inf` 一条命令算出"分数 ≥ 120 的人数"
- **已读/未读统计**：`im:grp:read:{groupId}` 一个 ZSet（member=用户ID，score=已读到的最大消息序号），
  未读数 = `最新seq - ZSCORE`，已读人数 = `ZCOUNT`，用 `ZADD GT` 保证乱序回执不回退

坑：

- **score 是 double，整数精确到 2^53**（约 9.007e15）：毫秒时间戳（1.8e12）安全，**雪花 ID（1e18）不安全**，
  排序会错乱 → 要用"群内自增序号"这类小整数
- `ZRANGEBYSCORE` 是**闭区间**，开区间得分值写成 `(100`；区间上限 `+inf`、下限 `-inf`
- `ZPOPMIN` 是 **pop 语义（取出并删除）**，不是 peek；`ZPOPMAX` 取最大
- 同 score 时按 member 字典序排 → 需要稳定顺序就把序号编进 score
- `ZPOPMIN` 取出后消息就丢了，要可靠性得配 `processing` / `dead` 两段式或改用 Stream
- 大 ZSet 上 `ZRANGE key 0 -1` 同样是阻塞命令

### 跳表是怎么实现的（对照 `t_zset.c` / `server.h` 源码）

**1. 数据结构（server.h）**

```c
#define ZSKIPLIST_MAXLEVEL 32   /* 够放 2^64 个元素 */
#define ZSKIPLIST_P 0.25        /* 每层晋升概率 1/4 */
#define ZSKIPLIST_MAX_SEARCH 10 /* 范围查询时小 offset 走逐节点跳的界限 */

typedef struct zskiplistNode {
    sds ele;                       // member 字符串
    double score;                  // 分值
    struct zskiplistNode *backward; // 仅 level 0 有：前驱指针（支持 ZREVRANGE）
    struct zskiplistLevel {
        struct zskiplistNode *forward; // 本层后继
        unsigned long span;            // 本跳跨过了多少个 level0 节点
    } level[];                     // 柔性数组，节点各有几层就有几项
} zskiplistNode;

typedef struct zskiplist {
    struct zskiplistNode *header, *tail;
    unsigned long length;
    int level;
} zskiplist;

typedef struct zset {
    dict *dict;        // member -> score，O(1) 精确查
    zskiplist *zsl;    // (score, member) 有序，O(log N) 范围查
} zset;
```

关键点：

- **`level[0]` 是底层完整链表**，上层是"快速车道"索引；`header` 是哨兵节点（ele=NULL、score=0、
  持有全部 32 层的 forward/span），`tail` 指向最后一个节点。
- **span 是 Redis 跳表的灵魂**：每个 forward 指针记着"这一跳跨过多少个底层节点"，
  于是 **排名（ZRANK）不用逐个数节点**，累加 span 即可 → O(log N)。
- **backward 只在 level 0 存在**，所以底层其实是双向链表，ZREVRANGE / ZREVRANGEBYSCORE
  能从 tail 往回走，不用每次从头定位。
- **dict 的 value 不是 score 的拷贝，而是 `&znode->score`**（指向跳表节点里的那个 double），
  两边共享同一份分值，不会出现"改了一处另一处没改"的不一致。
- **member 的 SDS 字符串也是共享的**（dict 的 key 和跳表的 ele 指向同一块 sds），
  源码注释明确说：字典没有 value 释放函数，SDS 只在 `zslFreeNode()` 里释放，
  所以删除顺序固定为「先从 dict 删，再从 skiplist 删」。
- **比较规则**：先比 score，score 相同时比 member 的字典序（`sdscmp`），
  这就是"同分按 member 字典序"这条规则的代码出处。

**2. 随机层高：不用平衡树的原因**

```c
int zslRandomLevel(void) {
    static const int threshold = ZSKIPLIST_P * RAND_MAX;
    int level = 1;
    while (random() < threshold) level += 1;   // 以 1/4 概率再升一层
    return level;                                // 上限 32
}
```

层数**插入时一次随机决定，之后永不改变** → 不需要旋转/变色/rebalance，
这是跳表比红黑树好维护的根本原因；期望查找/插入/删除 O(log N)。
（老版本 1.3.x 是 `while ((random()&0xFFFF) < (ZSKIPLIST_P * 0xFFFF)) level += 1;`，
另外 1.x 的节点用 `forward[]`/`span[]` 两个独立数组，2.x 之后改成 `level[]` 柔性数组。）

**3. 插入 `zslInsert()` 四步走**

1. 从最高层往下找插入位置，用 `update[ZSKIPLIST_MAXLEVEL]` 数组记录**每一层的前驱节点**，
   同时用 `rank[]` 累加 span 记住每层跨过的排名；
2. 随机出新节点的层数 `level`，若超过当前跳表最大高度就扩层（新增层的前驱指向 header，
   span 设为当前长度）；
3. 逐层接入：`x->level[i].forward = update[i]->level[i].forward;`
   `update[i]->level[i].forward = x;` 并按 `rank[0]-rank[i]` 重新计算双方的 span；
4. 维护 `backward` 和 `tail`，`length++`。

删除 `zslDeleteNode()` 是逆操作：同样按层修正 span（指向被删节点的那层 `span += x->span - 1`，
其他层 `span -= 1`），并修 backward/tail，最后收缩跳表高度。

**4. 为什么 ZADD/ZINCRBY 改分值时不重建节点**

`zslUpdateScore()` 先判断新分值是否仍落在原位（前驱 score < newscore < 后继 score）：
- **还在原位** → 直接改 `x->score`，一个节点都不用动；
- **位置变了** → 才 `zslDeleteNode()` + `zslInsert()` 重新插一次（Redis 7 用的是这条路径）。

**5. 排行榜命令怎么落到这两个结构上**

| 命令 | 走哪个结构 | 复杂度 |
| --- | --- | --- |
| `ZSCORE` | dict 直接查 | O(1) |
| `ZADD` / `ZINCRBY` | dict 判存在 + 跳表插/改 | O(log N) |
| `ZRANGE` 按下标 | 跳表 + span 定位起点，再沿 level0 走 | O(log N + M) |
| `ZRANK` / `ZREVRANK` | dict 拿 score，再 `zslGetRank()` 累加 span | O(log N) |
| `ZRANGEBYSCORE` | 跳表按 score 定位区间首尾，再遍历 | O(log N + M) |
| `ZCOUNT` | 跳表定位后只数不返回 | O(log N) |

**6. 内存代价**

每个节点 = SDS 头 + score(8B) + backward(8B) + 每层 (forward 8B + span 8B)。
平均层数 = 1/(1-P) = 1.33（P=0.25），即每节点平均约 1.33×16B ≈ 21B 的指针开销，
再加上 dict 那份 entry —— 这就是"用内存换查询复杂度"的账，
也是小 ZSet 宁可走 listpack 也不开跳表的原因。

## 编码切换参数速查

Redis 7.0 起把 `ziplist` 相关配置改名为 `listpack`，旧名仍兼容：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `hash-max-listpack-entries` / `-value` | 128 / 64 | Hash 从 listpack 转 hashtable 的阈值 |
| `set-max-listpack-entries` / `-value` | 128 / 64 | Set 小集合用 listpack 的阈值（7.2+） |
| `set-max-intset-entries` | 512 | 整数集合用 intset 的上限 |
| `zset-max-listpack-entries` / `-value` | 128 / 64 | ZSet 从 listpack 转 skiplist 的阈值 |
| `list-max-listpack-size` | 128 | quicklist 每个节点最多存多少元素 |

## 选型一句话

- 存一个值 → String；存一个对象的多个字段 → Hash
- 要顺序、要重复、要能阻塞弹出 → List
- 要去重、要集合运算 → Set
- 要排序/要按分数范围查/要做队列优先级 → ZSet
- 要可靠消费（ack、消费组、回放）→ Redis Stream，而不是 List/ZSet 手搓



