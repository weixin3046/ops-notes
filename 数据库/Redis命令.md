# Redis 命令

## 连接与基础

| 命令 | 说明 |
| --- | --- |
| `redis-cli` | 本地连接 |
| `redis-cli -h 192.168.1.10 -p 6379 -a 密码` | 远程连接 |
| `redis-cli` 进入后 `AUTH 密码` | 认证 |
| `PING` | 测试连接，返回 PONG |
| `SELECT 0` | 切换数据库（默认 0~15 共 16 个） |
| `DBSIZE` | 当前库 key 数量 |
| `FLUSHDB` / `FLUSHALL` | 清空当前库 / 所有库（慎用） |
| `INFO` | 查看服务器信息（内存、连接、持久化等） |

## 通用 key 操作

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `KEYS` | 按模式查 key（生产慎用，用 SCAN 替代） | `KEYS user:*` |
| `SCAN` | 游标方式遍历 key | `SCAN 0 MATCH user:* COUNT 100` |
| `EXISTS` | 判断 key 是否存在 | `EXISTS name` |
| `DEL` | 删除 key | `DEL k1 k2` |
| `TYPE` | 查看 key 类型 | `TYPE name` |
| `EXPIRE` | 设置过期时间（秒） | `EXPIRE name 3600` |
| `TTL` | 查看剩余过期时间（-1 永不过期，-2 不存在） | `TTL name` |
| `PERSIST` | 移除过期时间 | `PERSIST name` |
| `RENAME` | 重命名 key | `RENAME old new` |

## String（字符串）

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `SET` / `GET` | 设置 / 获取 | `SET name tom`；`GET name` |
| `SET key val EX 60` | 设置并带过期时间 | `SET token abc EX 3600` |
| `SETNX` | key 不存在才设置（分布式锁） | `SETNX lock 1` |
| `MSET` / `MGET` | 批量设置 / 获取 | `MSET k1 v1 k2 v2` |
| `INCR` / `DECR` | 自增 / 自减（计数器） | `INCR views` |
| `INCRBY` | 按步长自增 | `INCRBY views 10` |
| `APPEND` | 追加内容 | `APPEND name "!":` |
| `STRLEN` | 字符串长度 | `STRLEN name` |

## Hash（哈希，适合存对象）

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `HSET` / `HGET` | 设置 / 获取字段 | `HSET user:1 name tom age 18`；`HGET user:1 name` |
| `HGETALL` | 获取所有字段 | `HGETALL user:1` |
| `HMGET` | 获取多个字段 | `HMGET user:1 name age` |
| `HDEL` | 删除字段 | `HDEL user:1 age` |
| `HEXISTS` | 字段是否存在 | `HEXISTS user:1 name` |
| `HKEYS` / `HVALS` | 所有字段名 / 所有值 | `HKEYS user:1` |
| `HINCRBY` | 字段自增 | `HINCRBY user:1 age 1` |

## List（列表，可做队列）

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `LPUSH` / `RPUSH` | 左 / 右插入 | `LPUSH queue a b c` |
| `LPOP` / `RPOP` | 左 / 右弹出 | `RPOP queue` |
| `LRANGE` | 查看范围（0 -1 为全部） | `LRANGE queue 0 -1` |
| `LLEN` | 列表长度 | `LLEN queue` |
| `LINDEX` | 按索引取值 | `LINDEX queue 0` |
| `BLPOP` | 阻塞式弹出（消息队列） | `BLPOP queue 30` |

## Set（集合，去重、交并差）

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `SADD` / `SREM` | 添加 / 删除成员 | `SADD tags java redis` |
| `SMEMBERS` | 查看所有成员 | `SMEMBERS tags` |
| `SISMEMBER` | 是否是成员 | `SISMEMBER tags java` |
| `SCARD` | 成员数量 | `SCARD tags` |
| `SINTER` / `SUNION` / `SDIFF` | 交集 / 并集 / 差集 | `SINTER tag1 tag2` |
| `SRANDMEMBER` | 随机取成员 | `SRANDMEMBER tags 2` |

## ZSet（有序集合，排行榜）

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `ZADD` | 添加成员和分数 | `ZADD rank 100 tom 80 jack` |
| `ZRANGE` | 按分数升序取（WITHSCORES 带分数） | `ZRANGE rank 0 -1 WITHSCORES` |
| `ZREVRANGE` | 降序取（排行榜 Top N） | `ZREVRANGE rank 0 9 WITHSCORES` |
| `ZSCORE` | 查看成员分数 | `ZSCORE rank tom` |
| `ZRANK` / `ZREVRANK` | 升序 / 降序排名 | `ZREVRANK rank tom` |
| `ZINCRBY` | 增加分数 | `ZINCRBY rank 10 tom` |
| `ZCARD` | 成员数量 | `ZCARD rank` |

## 发布订阅

| 命令 | 说明 |
| --- | --- |
| `SUBSCRIBE channel` | 订阅频道 |
| `PUBLISH channel message` | 发布消息 |
| `PSUBSCRIBE news.*` | 按模式订阅 |

## 持久化与运维

| 命令 | 说明 |
| --- | --- |
| `SAVE` | 同步生成 RDB 快照（会阻塞） |
| `BGSAVE` | 后台生成 RDB 快照 |
| `BGREWRITEAOF` | 重写 AOF 文件 |
| `CONFIG GET *` | 查看配置 |
| `CONFIG SET key value` | 动态改配置（如 `CONFIG SET maxmemory 1gb`） |
| `SLOWLOG GET 10` | 查看慢查询 |
| `MONITOR` | 实时监控所有命令（调试用，生产慎用） |

## Docker 中操作 Redis

```bash
# 进入容器中的 redis-cli
docker exec -it redis redis-cli

# 带密码
docker exec -it redis redis-cli -a 123456
```
