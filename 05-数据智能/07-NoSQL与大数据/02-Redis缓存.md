# Redis缓存

> **高性能内存数据库**

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[Redis官网](https://redis.io/)

Redis是高性能的内存数据库，常用于缓存、会话存储、消息队列等场景。

---

## 一、是什么

Redis是一个开源的内存数据结构存储系统，可以用作数据库、缓存和消息中间件。

### 版本信息

> ⚠️ **时效性说明**：以下版本信息截至2026年04月

| 版本 | 发布时间 | 说明 |
|------|----------|------|
| Redis 8.6 | 2026-02 | 最新稳定版，包含30多项性能改进 |
| Redis 8.0 | 2025-08 | LTS长期支持版本 |
| Redis 7.x | 2023-2024 | 成熟稳定版本 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 缓存 | 热点数据缓存 |
| 会话存储 | 分布式Session |
| 排行榜 | 实时排名 |
| 计数器 | 点赞、浏览量 |
| 分布式锁 | 并发控制 |
| 消息队列 | 简单消息系统 |

---

## 二、安装方法

### 2.1 Windows安装

**方法一：使用WSL（推荐）**

```bash
# 启用WSL
wsl --install

# 在WSL中安装Redis
sudo apt update
sudo apt install redis-server

# 启动Redis
sudo service redis-server start

# 验证安装
redis-cli ping
```

**方法二：使用Memurai（Windows原生）**

```powershell
# 使用Chocolatey安装
choco install memurai

# 或下载MSI安装包
# https://www.memurai.com/get-memurai
```

### 2.2 macOS安装

```bash
# 使用Homebrew安装
brew install redis

# 启动服务
brew services start redis

# 手动启动
redis-server /usr/local/etc/redis.conf

# 验证安装
redis-cli ping
```

### 2.3 Linux安装

**Ubuntu/Debian:**

```bash
# 添加Redis仓库
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

# 安装Redis
sudo apt update
sudo apt install redis

# 启动服务
sudo systemctl start redis-server
sudo systemctl enable redis-server

# 验证安装
redis-cli ping
```

**CentOS/RHEL:**

```bash
# 安装EPEL源
sudo yum install epel-release

# 安装Redis
sudo yum install redis

# 启动服务
sudo systemctl start redis
sudo systemctl enable redis

# 验证安装
redis-cli ping
```

### 2.4 Docker安装（推荐）

```bash
# 拉取Redis镜像
docker pull redis:8.0

# 启动Redis容器（无密码）
docker run -d --name redis -p 6379:6379 redis:8.0

# 启动Redis容器（带密码）
docker run -d --name redis -p 6379:6379 redis:8.0 --requirepass yourpassword

# 启动Redis容器（带持久化）
docker run -d --name redis \
  -p 6379:6379 \
  -v /data/redis:/data \
  redis:8.0 \
  --appendonly yes

# 使用自定义配置文件启动
docker run -d --name redis \
  -p 6379:6379 \
  -v /path/to/redis.conf:/usr/local/etc/redis/redis.conf \
  redis:8.0 \
  redis-server /usr/local/etc/redis/redis.conf

# 连接容器中的Redis
docker exec -it redis redis-cli
```

### 2.5 源码编译安装

```bash
# 下载源码
wget https://github.com/redis/redis/archive/refs/tags/8.0.0.tar.gz
tar xzf 8.0.0.tar.gz
cd redis-8.0.0

# 编译
make

# 安装（可选）
make install PREFIX=/usr/local/redis

# 启动
./src/redis-server

# 使用配置文件启动
./src/redis-server redis.conf
```

---

## 三、redis-cli命令行工具

### 3.1 连接Redis

```bash
# 本地连接（默认端口6379）
redis-cli

# 指定主机和端口
redis-cli -h 127.0.0.1 -p 6379

# 带密码连接
redis-cli -h 127.0.0.1 -p 6379 -a yourpassword

# 使用URI连接
redis-cli -u redis://user:password@127.0.0.1:6379/0

# 连接Unix Socket
redis-cli -s /var/run/redis/redis.sock
```

### 3.2 常用命令

```bash
# 测试连接
redis-cli ping
# 输出: PONG

# 查看服务器信息
redis-cli info

# 查看统计信息
redis-cli info stats

# 查看内存使用
redis-cli info memory

# 查看所有key
redis-cli keys "*"

# 清空数据库
redis-cli flushdb        # 清空当前数据库
redis-cli flushall       # 清空所有数据库

# 查看数据库大小
redis-cli dbsize

# 监控实时命令
redis-cli monitor

# 查看慢查询日志
redis-cli slowlog get 10

# 查看客户端连接
redis-cli client list

# 保存RDB快照
redis-cli bgsave

# 查看配置
redis-cli config get "*"

# 修改配置（运行时）
redis-cli config set maxmemory 256mb
```

### 3.3 批量操作

```bash
# 批量删除key
redis-cli --scan --pattern "session:*" | xargs redis-cli del

# 导出数据
redis-cli --rdb /backup/dump.rdb

# 批量执行命令
redis-cli < commands.txt

# 管道模式
cat commands.txt | redis-cli --pipe
```

### 3.4 交互模式常用命令

```redis
# 切换数据库（0-15）
SELECT 0

# 查看当前数据库key数量
DBSIZE

# 查看key类型
TYPE mykey

# 查看key是否存在
EXISTS mykey

# 设置key过期时间（秒）
EXPIRE mykey 60

# 查看key剩余过期时间
TTL mykey

# 删除key
DEL mykey

# 重命名key
RENAME oldkey newkey

# 查看key的编码方式
OBJECT ENCODING mykey
```

---

## 四、数据结构详细使用

### 4.1 String（字符串）

String是Redis最基本的数据类型，可以存储字符串、整数、浮点数、二进制数据。

**常用命令：**

| 命令 | 语法 | 说明 |
|------|------|------|
| SET | SET key value [EX seconds] [PX ms] [NX\|XX] | 设置值 |
| GET | GET key | 获取值 |
| MSET | MSET key1 value1 key2 value2 | 批量设置 |
| MGET | MGET key1 key2 | 批量获取 |
| SETEX | SETEX key seconds value | 设置值和过期时间 |
| SETNX | SETNX key value | 仅当key不存在时设置 |
| INCR | INCR key | 自增1 |
| INCRBY | INCRBY key increment | 自增指定值 |
| DECR | DECR key | 自减1 |
| DECRBY | DECRBY key decrement | 自减指定值 |
| APPEND | APPEND key value | 追加字符串 |
| STRLEN | STRLEN key | 获取字符串长度 |
| GETRANGE | GETRANGE key start end | 获取子串 |
| SETRANGE | SETRANGE key offset value | 替换子串 |

**代码示例：**

```redis
# 基本操作
SET user:1:name "张三"
GET user:1:name
# 输出: "张三"

# 设置过期时间（秒）
SET session:abc123 "user_data" EX 3600

# 仅当key不存在时设置
SETNX lock:order:123 "locked"
# 输出: 1 (成功) 或 0 (已存在)

# 批量操作
MSET user:1:name "张三" user:1:age "25" user:1:city "北京"
MGET user:1:name user:1:age user:1:city
# 输出: 1) "张三" 2) "25" 3) "北京"

# 数值操作
SET counter:page_views 0
INCR counter:page_views
# 输出: 1
INCRBY counter:page_views 10
# 输出: 11
DECR counter:page_views
# 输出: 10

# 字符串操作
SET message "Hello"
APPEND message " World"
# 输出: 11
GET message
# 输出: "Hello World"

STRLEN message
# 输出: 11

GETRANGE message 0 4
# 输出: "Hello"

SETRANGE message 6 "Redis"
GET message
# 输出: "Hello Redis"
```

**应用场景示例：**

```redis
# 计数器
SET article:1001:views 0
INCR article:1001:views

# 分布式ID生成
SET global:order_id 10000
INCR global:order_id
# 输出: 10001

# 缓存对象（JSON）
SET user:1001 '{"name":"张三","age":25,"city":"北京"}'

# 分布式锁
SET lock:product:123 "uuid-xxx-xxx" NX EX 30
```

### 4.2 Hash（哈希表）

Hash适合存储对象，比String更节省内存。

**常用命令：**

| 命令 | 语法 | 说明 |
|------|------|------|
| HSET | HSET key field value | 设置字段值 |
| HGET | HGET key field | 获取字段值 |
| HMSET | HMSET key field1 value1 field2 value2 | 设置多个字段 |
| HMGET | HMGET key field1 field2 | 获取多个字段 |
| HGETALL | HGETALL key | 获取所有字段和值 |
| HDEL | HDEL key field1 field2 | 删除字段 |
| HEXISTS | HEXISTS key field | 判断字段是否存在 |
| HKEYS | HKEYS key | 获取所有字段名 |
| HVALS | HVALS key | 获取所有值 |
| HLEN | HLEN key | 获取字段数量 |
| HINCRBY | HINCRBY key field increment | 字段值自增 |
| HSETNX | HSETNX key field value | 仅当字段不存在时设置 |

**代码示例：**

```redis
# 存储用户信息
HSET user:1001 name "张三" age 25 city "北京"

# 获取单个字段
HGET user:1001 name
# 输出: "张三"

# 获取多个字段
HMGET user:1001 name age city
# 输出: 1) "张三" 2) "25" 3) "北京"

# 获取所有字段
HGETALL user:1001
# 输出:
# 1) "name"
# 2) "张三"
# 3) "age"
# 4) "25"
# 5) "city"
# 6) "北京"

# 修改字段
HSET user:1001 age 26

# 删除字段
HDEL user:1001 city

# 判断字段是否存在
HEXISTS user:1001 name
# 输出: 1 (存在)

# 获取所有字段名
HKEYS user:1001
# 输出: 1) "name" 2) "age"

# 获取所有值
HVALS user:1001
# 输出: 1) "张三" 2) "26"

# 获取字段数量
HLEN user:1001
# 输出: 2

# 数值字段自增
HINCRBY user:1001 age 1
# 输出: 27

# 购物车示例
HSET cart:user:1001 product:101 2 product:102 1
HINCRBY cart:user:1001 product:101 1
HDEL cart:user:1001 product:102
```

### 4.3 List（列表）

List是双向链表，支持从两端插入和弹出。

**常用命令：**

| 命令 | 语法 | 说明 |
|------|------|------|
| LPUSH | LPUSH key value1 value2 | 左侧插入 |
| RPUSH | RPUSH key value1 value2 | 右侧插入 |
| LPOP | LPOP key | 左侧弹出 |
| RPOP | RPOP key | 右侧弹出 |
| BLPOP | BLPOP key1 key2 timeout | 阻塞左侧弹出 |
| BRPOP | BRPOP key1 key2 timeout | 阻塞右侧弹出 |
| LRANGE | LRANGE key start stop | 获取范围元素 |
| LINDEX | LINDEX key index | 获取指定索引元素 |
| LLEN | LLEN key | 获取列表长度 |
| LREM | LREM key count value | 删除指定元素 |
| LTRIM | LTRIM key start stop | 保留范围元素 |
| LSET | LSET key index value | 设置指定索引元素 |
| LINSERT | LINSERT key BEFORE\|AFTER pivot value | 在元素前后插入 |

**代码示例：**

```redis
# 添加元素
LPUSH mylist "world"
LPUSH mylist "hello"
# 列表: ["hello", "world"]

RPUSH mylist "redis"
# 列表: ["hello", "world", "redis"]

# 获取列表元素
LRANGE mylist 0 -1
# 输出: 1) "hello" 2) "world" 3) "redis"

LRANGE mylist 0 1
# 输出: 1) "hello" 2) "world"

# 获取列表长度
LLEN mylist
# 输出: 3

# 弹出元素
LPOP mylist
# 输出: "hello"

RPOP mylist
# 输出: "redis"

# 获取指定索引元素
LPUSH mylist a b c d e
LINDEX mylist 0
# 输出: "e"

LINDEX mylist -1
# 输出: "a"

# 消息队列示例
RPUSH queue:emails '{"to":"user@example.com","subject":"欢迎"}'
RPUSH queue:emails '{"to":"admin@example.com","subject":"报告"}'
LPOP queue:emails
# 输出: '{"to":"user@example.com","subject":"欢迎"}'

# 最新消息列表
LPUSH news:latest "news_id_100"
LTRIM news:latest 0 99
# 只保留最新100条

# 阻塞弹出（消息队列消费）
BLPOP queue:emails 0
# 0表示无限等待，返回: 1) "queue:emails" 2) "消息内容"
```

### 4.4 Set（无序集合）

Set是无序、不重复的元素集合。

**常用命令：**

| 命令 | 语法 | 说明 |
|------|------|------|
| SADD | SADD key member1 member2 | 添加元素 |
| SREM | SREM key member1 member2 | 删除元素 |
| SMEMBERS | SMEMBERS key | 获取所有元素 |
| SISMEMBER | SISMEMBER key member | 判断元素是否存在 |
| SCARD | SCARD key | 获取元素数量 |
| SPOP | SPOP key [count] | 随机弹出元素 |
| SRANDMEMBER | SRANDMEMBER key [count] | 随机获取元素 |
| SINTER | SINTER key1 key2 | 交集 |
| SINTERSTORE | SINTERSTORE dest key1 key2 | 交集存入新集合 |
| SUNION | SUNION key1 key2 | 并集 |
| SUNIONSTORE | SUNIONSTORE dest key1 key2 | 并集存入新集合 |
| SDIFF | SDIFF key1 key2 | 差集 |
| SDIFFSTORE | SDIFFSTORE dest key1 key2 | 差集存入新集合 |

**代码示例：**

```redis
# 添加元素
SADD tags:article:1001 "redis" "database" "cache"

# 获取所有元素
SMEMBERS tags:article:1001
# 输出: 1) "redis" 2) "database" 3) "cache"

# 判断元素是否存在
SISMEMBER tags:article:1001 "redis"
# 输出: 1 (存在)

SISMEMBER tags:article:1001 "mysql"
# 输出: 0 (不存在)

# 获取元素数量
SCARD tags:article:1001
# 输出: 3

# 删除元素
SREM tags:article:1001 "cache"

# 随机获取元素
SRANDMEMBER tags:article:1001
# 输出: 随机一个元素

# 随机弹出元素
SPOP tags:article:1001

# 集合运算
SADD set:a 1 2 3 4
SADD set:b 3 4 5 6

# 交集
SINTER set:a set:b
# 输出: 1) "3" 2) "4"

# 并集
SUNION set:a set:b
# 输出: 1) "1" 2) "2" 3) "3" 4) "4" 5) "5" 6) "6"

# 差集（在a中但不在b中）
SDIFF set:a set:b
# 输出: 1) "1" 2) "2"

# 社交关系示例
SADD user:1001:following 1002 1003 1004
SADD user:1002:following 1003 1004 1005

# 共同关注
SINTER user:1001:following user:1002:following
# 输出: 1) "1003" 2) "1004"

# 我关注的人也关注了他
SADD user:1003:following 1005
SISMEMBER user:1002:following 1005
# 输出: 1

# 抽奖系统
SADD lottery:2026 users:1001 users:1002 users:1003 users:1004
SPOP lottery:2026
# 随机抽出一个中奖者
```

### 4.5 ZSet（有序集合）

ZSet是有序、不重复的元素集合，每个元素关联一个分数。

**常用命令：**

| 命令 | 语法 | 说明 |
|------|------|------|
| ZADD | ZADD key score1 member1 score2 member2 | 添加元素 |
| ZREM | ZREM key member | 删除元素 |
| ZSCORE | ZSCORE key member | 获取元素分数 |
| ZINCRBY | ZINCRBY key increment member | 增加元素分数 |
| ZCARD | ZCARD key | 获取元素数量 |
| ZCOUNT | ZCOUNT key min max | 统计分数范围内元素数 |
| ZRANGE | ZRANGE key start stop [WITHSCORES] | 按排名范围获取 |
| ZREVRANGE | ZREVRANGE key start stop [WITHSCORES] | 按排名倒序获取 |
| ZRANGEBYSCORE | ZRANGEBYSCORE key min max | 按分数范围获取 |
| ZRANK | ZRANK key member | 获取元素排名（升序） |
| ZREVRANK | ZREVRANK key member | 获取元素排名（降序） |
| ZREMRANGEBYRANK | ZREMRANGEBYRANK key start stop | 按排名删除 |
| ZREMRANGEBYSCORE | ZREMRANGEBYSCORE key min max | 按分数删除 |

**代码示例：**

```redis
# 添加元素
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"

# 获取元素分数
ZSCORE leaderboard "player1"
# 输出: "100"

# 增加分数
ZINCRBY leaderboard 50 "player1"
# 输出: "150"

# 获取元素数量
ZCARD leaderboard
# 输出: 3

# 按排名获取（升序，分数从低到高）
ZRANGE leaderboard 0 -1 WITHSCORES
# 输出: 1) "player1" 2) "150" 3) "player3" 4) "150" 5) "player2" 6) "200"

# 按排名获取（降序，分数从高到低）
ZREVRANGE leaderboard 0 -1 WITHSCORES
# 输出: 1) "player2" 2) "200" 3) "player3" 4) "150" 5) "player1" 6) "150"

# 获取前3名
ZREVRANGE leaderboard 0 2 WITHSCORES
# 输出: 1) "player2" 2) "200" 3) "player3" 4) "150" 5) "player1" 6) "150"

# 获取排名（从0开始）
ZRANK leaderboard "player2"
# 输出: 2（升序排名）

ZREVRANK leaderboard "player2"
# 输出: 0（降序排名，第一名）

# 按分数范围获取
ZRANGEBYSCORE leaderboard 100 200 WITHSCORES
# 输出: 所有分数在100-200之间的元素

# 统计分数范围内元素数量
ZCOUNT leaderboard 100 200
# 输出: 3

# 排行榜示例
ZADD game:ranking 1000 "user:1001" 2350 "user:1002" 1800 "user:1003"
ZINCRBY game:ranking 100 "user:1001"
ZREVRANGE game:ranking 0 9 WITHSCORES

# 延迟队列示例（使用时间戳作为分数）
ZADD delay:queue 1714400000 "task:1"
ZADD delay:queue 1714400100 "task:2"
ZADD delay:queue 1714400200 "task:3"

# 获取已到期的任务
ZRANGEBYSCORE delay:queue 0 1714400150
# 输出: 1) "task:1" 2) "task:2"

# 删除已处理的任务
ZREM delay:queue "task:1"

# 热搜榜示例
ZINCRBY hot:search 1 "Redis教程"
ZINCRBY hot:search 1 "Redis教程"
ZINCRBY hot:search 1 "MySQL优化"
ZREVRANGE hot:search 0 9 WITHSCORES
```

---

## 五、持久化配置

### 5.1 RDB持久化

RDB（Redis Database）是Redis的快照持久化方式，将内存中的数据保存到磁盘的二进制文件。

**配置方法（redis.conf）：**

```conf
# RDB文件名
dbfilename dump.rdb

# RDB文件存储目录
dir /var/lib/redis

# 自动保存策略（秒 变更数）
save 900 1      # 900秒内至少1个key变更
save 300 10     # 300秒内至少10个key变更
save 60 10000   # 60秒内至少10000个key变更

# 禁用RDB（删除所有save配置或设置为空）
# save ""

# RDB压缩
rdbcompression yes

# RDB校验
rdbchecksum yes

# 后台保存失败时停止写入
stop-writes-on-bgsave-error yes
```

**手动触发RDB：**

```redis
# 同步保存（阻塞）
SAVE

# 异步保存（推荐）
BGSAVE

# 查看最后保存时间
LASTSAVE
```

**优缺点：**

| 优点 | 缺点 |
|------|------|
| 文件紧凑，适合备份 | 可能丢失最近的数据 |
| 恢复速度快 | 大数据集保存时可能阻塞 |
| 适合灾难恢复 | 不适合实时持久化 |

### 5.2 AOF持久化

AOF（Append Only File）记录所有写操作命令，恢复时重新执行这些命令。

**配置方法（redis.conf）：**

```conf
# 启用AOF
appendonly yes

# AOF文件名
appendfilename "appendonly.aof"

# AOF同步策略
# always: 每个写命令都同步（最安全，最慢）
# everysec: 每秒同步一次（推荐，平衡性能和安全）
# no: 由操作系统决定（最快，可能丢失数据）
appendfsync everysec

# AOF重写时不进行fsync
no-appendfsync-on-rewrite no

# AOF重写触发条件
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# AOF文件损坏时继续加载
aof-load-truncated yes

# 使用RDB前缀（混合持久化）
aof-use-rdb-preamble yes
```

**手动触发AOF重写：**

```redis
# 异步重写AOF
BGREWRITEAOF
```

**优缺点：**

| 优点 | 缺点 |
|------|------|
| 数据更安全，最多丢失1秒 | 文件体积大 |
| 可读性好，便于分析 | 恢复速度比RDB慢 |
| 支持重写压缩 | 写入性能略低 |

### 5.3 混合持久化

> ⚠️ Redis 4.0+ 支持混合持久化，结合RDB和AOF的优点

**配置方法：**

```conf
# 启用AOF
appendonly yes

# 启用混合持久化
aof-use-rdb-preamble yes
```

**工作原理：**
1. AOF重写时，先写入RDB格式的数据
2. 然后追加增量AOF数据
3. 恢复时先加载RDB部分，再执行AOF命令

### 5.4 持久化策略选择

| 场景 | 推荐配置 |
|------|----------|
| 允许分钟级数据丢失 | 仅RDB |
| 允许秒级数据丢失 | AOF (everysec) |
| 数据不能丢失 | AOF (always) + RDB |
| 大数据集，快速恢复 | 混合持久化 |

---

## 六、主从复制配置

### 6.1 主从复制架构

主从复制实现读写分离，提高读性能和数据冗余。

```
        ┌─────────┐
        │ Master  │ (写操作)
        │  6379   │
        └────┬────┘
             │
     ┌───────┼───────┐
     │       │       │
┌────┴───┐ ┌────┴───┐ ┌────┴───┐
│ Slave1 │ │ Slave2 │ │ Slave3 │ (读操作)
│  6380  │ │  6381  │ │  6382  │
└────────┘ └────────┘ └────────┘
```

### 6.2 配置方法

**Master配置（redis-6379.conf）：**

```conf
port 6379
bind 0.0.0.0
daemonize yes
pidfile /var/run/redis/redis-6379.pid
logfile /var/log/redis/redis-6379.log
dbfilename dump-6379.rdb

# 可选：设置密码
requirepass yourpassword
```

**Slave配置（redis-6380.conf）：**

```conf
port 6380
bind 0.0.0.0
daemonize yes
pidfile /var/run/redis/redis-6380.pid
logfile /var/log/redis/redis-6380.log
dbfilename dump-6380.rdb

# 指定主节点
replicaof 127.0.0.1 6379

# 主节点有密码时
masterauth yourpassword

# 从节点只读
replica-read-only yes

# 从节点优先级（哨兵选举用）
replica-priority 100
```

### 6.3 启动和验证

```bash
# 启动主节点
redis-server /etc/redis/redis-6379.conf

# 启动从节点
redis-server /etc/redis/redis-6380.conf
redis-server /etc/redis/redis-6381.conf

# 验证主从关系
redis-cli -p 6379 INFO replication
# 输出:
# role:master
# connected_slaves:2

redis-cli -p 6380 INFO replication
# 输出:
# role:slave
# master_host:127.0.0.1
# master_port:6379
```

### 6.4 运行时配置

```redis
# 在从节点上执行，建立复制关系
REPLICAOF 127.0.0.1 6379

# 取消复制
REPLICAOF NO ONE

# 查看复制状态
INFO replication
```

### 6.5 Docker Compose示例

```yaml
version: '3.8'

services:
  redis-master:
    image: redis:8.0
    container_name: redis-master
    ports:
      - "6379:6379"
    command: redis-server --requirepass yourpassword

  redis-slave1:
    image: redis:8.0
    container_name: redis-slave1
    ports:
      - "6380:6379"
    command: redis-server --replicaof redis-master 6379 --masterauth yourpassword --requirepass yourpassword
    depends_on:
      - redis-master

  redis-slave2:
    image: redis:8.0
    container_name: redis-slave2
    ports:
      - "6381:6379"
    command: redis-server --replicaof redis-master 6379 --masterauth yourpassword --requirepass yourpassword
    depends_on:
      - redis-master
```

---

## 七、Redis Cluster集群配置

### 7.1 集群架构

Redis Cluster是Redis的分布式解决方案，支持自动分片和故障转移。

```
┌─────────────────────────────────────────────────────┐
│                   Redis Cluster                      │
│                                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐       │
│  │ Master 1 │    │ Master 2 │    │ Master 3 │       │
│  │ 槽 0-5460│    │槽 5461-10922│ │槽 10923-16383│   │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘       │
│       │               │               │              │
│  ┌────┴─────┐    ┌────┴─────┐    ┌────┴─────┐       │
│  │ Slave 1  │    │ Slave 2  │    │ Slave 3  │       │
│  └──────────┘    └──────────┘    └──────────┘       │
└─────────────────────────────────────────────────────┘
```

### 7.2 集群配置

**节点配置（redis-7001.conf）：**

```conf
port 7001
cluster-enabled yes
cluster-config-file nodes-7001.conf
cluster-node-timeout 5000
cluster-announce-ip 192.168.1.100
cluster-announce-port 7001
cluster-announce-bus-port 17001
appendonly yes
daemonize yes
pidfile /var/run/redis/redis-7001.pid
logfile /var/log/redis/redis-7001.log
dbfilename dump-7001.rdb
```

**创建6个节点配置文件：**

```bash
# 创建配置目录
mkdir -p /etc/redis/cluster
cd /etc/redis/cluster

# 创建配置文件
for port in 7001 7002 7003 7004 7005 7006; do
cat > redis-${port}.conf << EOF
port ${port}
cluster-enabled yes
cluster-config-file nodes-${port}.conf
cluster-node-timeout 5000
appendonly yes
daemonize yes
pidfile /var/run/redis/redis-${port}.pid
logfile /var/log/redis/redis-${port}.log
dbfilename dump-${port}.rdb
EOF
done
```

### 7.3 启动集群

```bash
# 启动所有节点
for port in 7001 7002 7003 7004 7005 7006; do
    redis-server /etc/redis/cluster/redis-${port}.conf
done

# 创建集群（Redis 5.0+）
redis-cli --cluster create \
  127.0.0.1:7001 \
  127.0.0.1:7002 \
  127.0.0.1:7003 \
  127.0.0.1:7004 \
  127.0.0.1:7005 \
  127.0.0.1:7006 \
  --cluster-replicas 1

# 输入yes确认集群配置
```

### 7.4 集群操作

```bash
# 连接集群
redis-cli -c -p 7001

# 查看集群信息
CLUSTER INFO

# 查看集群节点
CLUSTER NODES

# 查看槽位分配
CLUSTER SLOTS

# 添加节点
redis-cli --cluster add-node 127.0.0.1:7007 127.0.0.1:7001

# 重新分配槽位
redis-cli --cluster reshard 127.0.0.1:7001

# 删除节点
redis-cli --cluster del-node 127.0.0.1:7001 <node-id>
```

### 7.5 Docker Compose集群示例

```yaml
version: '3.8'

services:
  redis-node-1:
    image: redis:8.0
    container_name: redis-node-1
    ports:
      - "7001:7001"
      - "17001:17001"
    command: redis-server --port 7001 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-1 --cluster-announce-port 7001 --cluster-announce-bus-port 17001 --appendonly yes

  redis-node-2:
    image: redis:8.0
    container_name: redis-node-2
    ports:
      - "7002:7002"
      - "17002:17002"
    command: redis-server --port 7002 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-2 --cluster-announce-port 7002 --cluster-announce-bus-port 17002 --appendonly yes

  redis-node-3:
    image: redis:8.0
    container_name: redis-node-3
    ports:
      - "7003:7003"
      - "17003:17003"
    command: redis-server --port 7003 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-3 --cluster-announce-port 7003 --cluster-announce-bus-port 17003 --appendonly yes

  redis-node-4:
    image: redis:8.0
    container_name: redis-node-4
    ports:
      - "7004:7004"
      - "17004:17004"
    command: redis-server --port 7004 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-4 --cluster-announce-port 7004 --cluster-announce-bus-port 17004 --appendonly yes

  redis-node-5:
    image: redis:8.0
    container_name: redis-node-5
    ports:
      - "7005:7005"
      - "17005:17005"
    command: redis-server --port 7005 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-5 --cluster-announce-port 7005 --cluster-announce-bus-port 17005 --appendonly yes

  redis-node-6:
    image: redis:8.0
    container_name: redis-node-6
    ports:
      - "7006:7006"
      - "17006:17006"
    command: redis-server --port 7006 --cluster-enabled yes --cluster-config-file nodes.conf --cluster-node-timeout 5000 --cluster-announce-ip redis-node-6 --cluster-announce-port 7006 --cluster-announce-bus-port 17006 --appendonly yes

  cluster-init:
    image: redis:8.0
    container_name: cluster-init
    depends_on:
      - redis-node-1
      - redis-node-2
      - redis-node-3
      - redis-node-4
      - redis-node-5
      - redis-node-6
    command: >
      redis-cli --cluster create
      redis-node-1:7001
      redis-node-2:7002
      redis-node-3:7003
      redis-node-4:7004
      redis-node-5:7005
      redis-node-6:7006
      --cluster-replicas 1 --cluster-yes
```

---

## 八、应用场景实现

### 8.1 缓存实现

**缓存策略：**

```redis
# 1. 缓存预热
SET cache:user:1001 '{"name":"张三","age":25}' EX 3600

# 2. 缓存更新
SET cache:user:1001 '{"name":"张三","age":26}' EX 3600

# 3. 缓存删除
DEL cache:user:1001

# 4. 设置过期时间
EXPIRE cache:user:1001 3600

# 5. 查看剩余时间
TTL cache:user:1001
```

**Python缓存示例：**

```python
import redis
import json

class RedisCache:
    def __init__(self, host='localhost', port=6379, db=0, password=None):
        self.client = redis.Redis(
            host=host,
            port=port,
            db=db,
            password=password,
            decode_responses=True
        )
    
    def get(self, key):
        value = self.client.get(key)
        if value:
            return json.loads(value)
        return None
    
    def set(self, key, value, expire=3600):
        self.client.set(key, json.dumps(value), ex=expire)
    
    def delete(self, key):
        self.client.delete(key)
    
    def get_or_set(self, key, callback, expire=3600):
        value = self.get(key)
        if value is not None:
            return value
        value = callback()
        self.set(key, value, expire)
        return value

cache = RedisCache()

def get_user(user_id):
    return cache.get_or_set(
        f'cache:user:{user_id}',
        lambda: fetch_user_from_db(user_id),
        expire=3600
    )
```

**Java缓存示例：**

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import com.fasterxml.jackson.databind.ObjectMapper;

public class RedisCache {
    private final JedisPool jedisPool;
    private final ObjectMapper objectMapper;
    
    public RedisCache(String host, int port) {
        this.jedisPool = new JedisPool(host, port);
        this.objectMapper = new ObjectMapper();
    }
    
    public <T> T get(String key, Class<T> clazz) {
        try (Jedis jedis = jedisPool.getResource()) {
            String value = jedis.get(key);
            if (value != null) {
                return objectMapper.readValue(value, clazz);
            }
            return null;
        } catch (Exception e) {
            throw new RuntimeException("Cache get failed", e);
        }
    }
    
    public void set(String key, Object value, int expireSeconds) {
        try (Jedis jedis = jedisPool.getResource()) {
            String json = objectMapper.writeValueAsString(value);
            jedis.setex(key, expireSeconds, json);
        } catch (Exception e) {
            throw new RuntimeException("Cache set failed", e);
        }
    }
    
    public void delete(String key) {
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.del(key);
        }
    }
}
```

### 8.2 分布式锁实现

**Redis分布式锁原理：**

```redis
# 加锁
SET lock:resource:123 "uuid-xxx" NX EX 30

# 解锁（Lua脚本保证原子性）
EVAL "
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
" 1 lock:resource:123 "uuid-xxx"
```

**Python分布式锁示例：**

```python
import redis
import uuid
import time

class DistributedLock:
    def __init__(self, redis_client, lock_name, expire=30):
        self.redis = redis_client
        self.lock_name = f'lock:{lock_name}'
        self.expire = expire
        self.identifier = str(uuid.uuid4())
    
    def acquire(self, timeout=10):
        end_time = time.time() + timeout
        while time.time() < end_time:
            if self.redis.set(self.lock_name, self.identifier, nx=True, ex=self.expire):
                return True
            time.sleep(0.001)
        return False
    
    def release(self):
        lua_script = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('del', KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval(lua_script, 1, self.lock_name, self.identifier)
    
    def __enter__(self):
        self.acquire()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.release()

redis_client = redis.Redis(host='localhost', port=6379)

with DistributedLock(redis_client, 'order:123', expire=30):
    print("执行业务逻辑")
```

**Java分布式锁示例：**

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import redis.clients.jedis.params.SetParams;
import java.util.UUID;

public class DistributedLock {
    private final JedisPool jedisPool;
    private final String lockKey;
    private final int expireSeconds;
    private final String identifier;
    
    private static final String UNLOCK_SCRIPT = 
        "if redis.call('get', KEYS[1]) == ARGV[1] then " +
        "    return redis.call('del', KEYS[1]) " +
        "else " +
        "    return 0 " +
        "end";
    
    public DistributedLock(JedisPool jedisPool, String lockKey, int expireSeconds) {
        this.jedisPool = jedisPool;
        this.lockKey = "lock:" + lockKey;
        this.expireSeconds = expireSeconds;
        this.identifier = UUID.randomUUID().toString();
    }
    
    public boolean acquire(int timeoutMs) {
        long endTime = System.currentTimeMillis() + timeoutMs;
        try (Jedis jedis = jedisPool.getResource()) {
            while (System.currentTimeMillis() < endTime) {
                SetParams params = SetParams.setParams().nx().ex(expireSeconds);
                String result = jedis.set(lockKey, identifier, params);
                if ("OK".equals(result)) {
                    return true;
                }
                Thread.sleep(1);
            }
        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
        return false;
    }
    
    public void release() {
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.eval(UNLOCK_SCRIPT, 1, lockKey, identifier);
        }
    }
}

JedisPool pool = new JedisPool("localhost", 6379);
DistributedLock lock = new DistributedLock(pool, "order:123", 30);
if (lock.acquire(5000)) {
    try {
        System.out.println("执行业务逻辑");
    } finally {
        lock.release();
    }
}
```

### 8.3 消息队列实现

**List实现简单队列：**

```redis
# 生产者
RPUSH queue:tasks '{"type":"email","to":"user@example.com"}'

# 消费者
BLPOP queue:tasks 0
```

**Python消息队列示例：**

```python
import redis
import json
import threading

class RedisQueue:
    def __init__(self, redis_client, queue_name):
        self.redis = redis_client
        self.queue_name = queue_name
    
    def push(self, data):
        self.redis.rpush(self.queue_name, json.dumps(data))
    
    def pop(self, timeout=0):
        result = self.redis.blpop(self.queue_name, timeout)
        if result:
            return json.loads(result[1])
        return None
    
    def size(self):
        return self.redis.llen(self.queue_name)

redis_client = redis.Redis(host='localhost', port=6379)
queue = RedisQueue(redis_client, 'queue:tasks')

def producer():
    for i in range(10):
        queue.push({'id': i, 'task': f'task_{i}'})
        print(f'Produced: {i}')

def consumer():
    while True:
        task = queue.pop(timeout=5)
        if task:
            print(f'Consumed: {task}')
        else:
            break

threading.Thread(target=producer).start()
threading.Thread(target=consumer).start()
```

**延迟队列实现（ZSet）：**

```python
import redis
import json
import time

class DelayQueue:
    def __init__(self, redis_client, queue_name):
        self.redis = redis_client
        self.queue_name = queue_name
    
    def push(self, data, delay_seconds):
        execute_time = int(time.time()) + delay_seconds
        self.redis.zadd(self.queue_name, {json.dumps(data): execute_time})
    
    def pop(self):
        now = int(time.time())
        items = self.redis.zrangebyscore(self.queue_name, 0, now, start=0, num=1)
        if items:
            item = items[0]
            if self.redis.zrem(self.queue_name, item):
                return json.loads(item)
        return None

redis_client = redis.Redis(host='localhost', port=6379)
delay_queue = DelayQueue(redis_client, 'delay:queue')

delay_queue.push({'task': 'cancel_order', 'order_id': '123'}, delay_seconds=60)

while True:
    task = delay_queue.pop()
    if task:
        print(f'Execute: {task}')
    time.sleep(1)
```

### 8.4 排行榜实现

```redis
# 添加/更新分数
ZADD leaderboard 100 "player:1001"
ZINCRBY leaderboard 50 "player:1001"

# 获取前10名
ZREVRANGE leaderboard 0 9 WITHSCORES

# 获取用户排名
ZREVRANK leaderboard "player:1001"

# 获取用户分数
ZSCORE leaderboard "player:1001"

# 获取用户周围排名（前后各5名）
ZREVRANGE leaderboard 5 15 WITHSCORES
```

**Python排行榜示例：**

```python
import redis

class Leaderboard:
    def __init__(self, redis_client, name):
        self.redis = redis_client
        self.name = f'leaderboard:{name}'
    
    def update_score(self, user_id, score):
        self.redis.zadd(self.name, {user_id: score})
    
    def get_rank(self, user_id):
        rank = self.redis.zrevrank(self.name, user_id)
        return rank + 1 if rank is not None else None
    
    def get_score(self, user_id):
        return self.redis.zscore(self.name, user_id)
    
    def get_top_n(self, n=10):
        return self.redis.zrevrange(self.name, 0, n - 1, withscores=True)
    
    def get_user_around(self, user_id, radius=5):
        rank = self.redis.zrevrank(self.name, user_id)
        if rank is None:
            return []
        start = max(0, rank - radius)
        end = rank + radius
        return self.redis.zrevrange(self.name, start, end, withscores=True)

redis_client = redis.Redis(host='localhost', port=6379)
leaderboard = Leaderboard(redis_client, 'game')

leaderboard.update_score('player:1001', 1500)
leaderboard.update_score('player:1002', 2000)
leaderboard.update_score('player:1003', 1800)

print("Top 10:", leaderboard.get_top_n(10))
print("Player 1001 rank:", leaderboard.get_rank('player:1001'))
```

---

## 九、性能优化

### 9.1 内存优化

```conf
# 设置最大内存
maxmemory 4gb

# 内存淘汰策略
# volatile-lru: 淘汰设置了过期时间的最近最少使用的key
# allkeys-lru: 淘汰所有最近最少使用的key
# volatile-lfu: 淘汰设置了过期时间的最不经常使用的key
# allkeys-lfu: 淘汰所有最不经常使用的key
# volatile-random: 随机淘汰设置了过期时间的key
# allkeys-random: 随机淘汰所有key
# volatile-ttl: 淘汰即将过期的key
# noeviction: 不淘汰，内存满时返回错误
maxmemory-policy allkeys-lru

# 样本数量（LRU/LFU算法）
maxmemory-samples 5
```

### 9.2 网络优化

```conf
# 最大客户端连接数
maxclients 10000

# TCP backlog
tcp-backlog 511

# TCP keepalive
tcp-keepalive 300

# 绑定多个IP
bind 127.0.0.1 192.168.1.100

# 保护模式
protected-mode yes
```

### 9.3 慢查询优化

```conf
# 慢查询日志阈值（微秒）
slowlog-log-slower-than 10000

# 慢查询日志最大长度
slowlog-max-len 128
```

```redis
# 查看慢查询日志
SLOWLOG GET 10

# 查看慢查询日志长度
SLOWLOG LEN

# 清空慢查询日志
SLOWLOG RESET
```

---

## 十、监控与运维

### 10.1 INFO命令

```redis
# 服务器信息
INFO server

# 客户端信息
INFO clients

# 内存信息
INFO memory

# 持久化信息
INFO persistence

# 统计信息
INFO stats

# 复制信息
INFO replication

# CPU信息
INFO cpu

# 集群信息
INFO cluster

# 所有信息
INFO
```

### 10.2 关键监控指标

| 指标 | 说明 | 警戒值 |
|------|------|--------|
| used_memory | 已使用内存 | > 80% maxmemory |
| used_memory_peak | 内存使用峰值 | 接近maxmemory |
| connected_clients | 连接客户端数 | 接近maxclients |
| blocked_clients | 阻塞客户端数 | 持续增长 |
| instantaneous_ops_per_sec | 每秒操作数 | 根据业务评估 |
| expired_keys | 过期key总数 | 持续快速增长 |
| evicted_keys | 被淘汰key数 | > 0表示内存不足 |
| keyspace_hits | 缓存命中数 | - |
| keyspace_misses | 缓存未命中数 | - |
| rdb_last_bgsave_status | RDB保存状态 | err |
| aof_last_bgrewrite_status | AOF重写状态 | err |

### 10.3 健康检查脚本

```bash
#!/bin/bash

REDIS_CLI="redis-cli -h 127.0.0.1 -p 6379"

# 检查Redis是否响应
if ! $REDIS_CLI ping | grep -q "PONG"; then
    echo "ERROR: Redis not responding"
    exit 1
fi

# 检查内存使用
MEMORY_USED=$($REDIS_CLI INFO memory | grep used_memory: | cut -d: -f2 | tr -d '\r')
MEMORY_MAX=$($REDIS_CLI CONFIG GET maxmemory | tail -1)

if [ "$MEMORY_MAX" -gt 0 ]; then
    MEMORY_PERCENT=$((MEMORY_USED * 100 / MEMORY_MAX))
    if [ $MEMORY_PERCENT -gt 80 ]; then
        echo "WARNING: Memory usage at ${MEMORY_PERCENT}%"
    fi
fi

# 检查持久化状态
RDB_STATUS=$($REDIS_CLI INFO persistence | grep rdb_last_bgsave_status | cut -d: -f2 | tr -d '\r')
if [ "$RDB_STATUS" != "ok" ]; then
    echo "ERROR: RDB save failed"
fi

echo "Redis health check passed"
```

---

## 十一、学习路径

```
数据结构 → 基本命令 → 持久化 → 高可用 → 应用场景 → 实战项目
```

### 11.1 数据结构

**学习内容**：
- 五种基本数据结构
- 高级数据结构
- 使用场景

**实践项目**：使用不同数据结构存储数据

### 11.2 基本命令

**学习内容**：
- String命令
- Hash命令
- List/Set/ZSet命令

**实践项目**：实现数据操作

### 11.3 持久化

**学习内容**：
- RDB配置
- AOF配置
- 持久化策略

**实践项目**：配置持久化

### 11.4 高可用

**学习内容**：
- 主从复制
- 哨兵模式
- 集群部署

**实践项目**：搭建高可用架构

### 11.5 应用场景

**学习内容**：
- 缓存策略
- 分布式锁
- 消息队列

**实践项目**：实现缓存和分布式锁

---

## 十二、学习资源

- [Redis官网](https://redis.io/)
- [Redis命令参考](https://redis.io/commands)
- [Redis中文文档](http://redis.cn/)
- [Redis设计实现](http://redisbook.com/)

---

## 十三、版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v2.0 | 2026-04-29 | 添加详细工具使用方法、代码示例、时效性标注 |
| v1.0 | 2026-04-28 | 初始版本 |

---

**维护者**：互联网开发科技树项目组

**更新时间**：2026-04-29

[← 上一篇](01-MongoDB数据库.md) | [返回目录](../README.md) | [下一篇 →](03-Elasticsearch.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
