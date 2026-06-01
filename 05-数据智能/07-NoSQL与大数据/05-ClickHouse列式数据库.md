# ClickHouse列式数据库

> **高性能列式存储分析型数据库，专为OLAP场景设计**

> **文档版本**：v1.0
> **更新时间**：2026-04-30
> **官方文档**：[ClickHouse官网](https://clickhouse.com/)

---

## 一、项目概述

### 1.1 是什么

ClickHouse是俄罗斯搜索巨头Yandex开源的列式存储数据库，专为在线分析处理（OLAP）场景设计。它采用列式存储、向量化执行引擎和数据压缩技术，在分析型查询上拥有极致的性能。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 维护状态 |
|------|------|------|----------|
| ClickHouse | 最新版 | 列式数据库 | 活跃维护 |
| Zookeeper | 3.x | 协调服务 | 活跃维护 |
| HDFS | - | 文件系统（可选） | 活跃维护 |

> ⚠️ **时效性**：ClickHouse保持快速迭代，建议关注官方Release Notes获取最新特性。

### 1.3 核心特性

| 特性 | 说明 |
|------|------|
| 列式存储 | 相同列数据连续存储，压缩效率高 |
| 向量化执行 | 利用CPU向量化指令加速计算 |
| 数据压缩 | 支持多种压缩算法（LZ4、ZSTD等） |
| 分布式架构 | 支持水平扩展和数据分片 |
| 高写入吞吐 | 适合批量写入场景 |
| SQL支持 | 兼容标准SQL |

### 1.4 与其他数据库对比

| 特性 | ClickHouse | Hive | Elasticsearch |
|------|------------|------|---------------|
| 延迟 | 低（毫秒级） | 高（秒级） | 低（毫秒级） |
| 吞吐量 | 极高 | 高 | 中 |
| 写入性能 | 高 | 中 | 中 |
| SQL支持 | 良好 | 良好 | 有限 |
| 全文搜索 | 弱 | 无 | 强 |
| 实时性 | 好 | 差 | 好 |
| 成熟度 | 高 | 高 | 高 |

---

## 二、环境准备

### 2.1 安装ClickHouse（Linux）

```bash
sudo apt-get install -y apt-transport-https ca-certificates dirmngr
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 8919F6BD2B48D754

echo "deb https://packages.clickhouse.com/deb stable main" | sudo tee /etc/apt/sources.list.d/clickhouse.list
sudo apt-get update
sudo apt-get install -y clickhouse-server clickhouse-client
```

> **为什么这样做**：官方提供了Deb包和RPM包安装方式，简化了安装过程。

### 2.2 安装Docker方式

```bash
docker run -d --name clickhouse-server \
  -p 8123:8123 \
  -p 9000:9000 \
  clickhouse/clickhouse-server
```

### 2.3 启动服务

```bash
sudo service clickhouse-server start
```

### 2.4 连接ClickHouse

```bash
clickhouse-client
```

或使用HTTP接口：

```bash
curl http://localhost:8123/
```

---

## 三、项目搭建

### 3.1 创建数据库

```sql
CREATE DATABASE IF NOT EXISTS mydb;
```

### 3.2 创建表

```sql
CREATE TABLE mydb.users (
  id UInt32,
  name String,
  email String,
  age UInt8,
  created_at DateTime
) ENGINE = MergeTree()
ORDER BY id
PRIMARY KEY id;
```

> **为什么这样做**：ClickHouse使用MergeTree作为主表引擎，提供了数据排序、主键索引、分区等核心功能。

### 3.3 MergeTree系列表引擎

| 引擎 | 说明 |
|------|------|
| MergeTree | 基础表引擎，最常用 |
| ReplacingMergeTree | 去重表引擎 |
| SummingMergeTree | 自动求和表引擎 |
| AggregatingMergeTree | 聚合表引擎 |
| CollapsingMergeTree | 折叠表引擎 |
| VersionedCollapsingMergeTree | 版本折叠表引擎 |

### 3.4 数据导入

#### 插入数据

```sql
INSERT INTO mydb.users VALUES (1, '张三', 'zhangsan@example.com', 25, '2026-04-30 10:00:00');
```

#### 批量导入

```sql
INSERT INTO mydb.users SELECT * FROM external_table;
```

---

## 四、工具使用详解

### 4.1 数据类型

#### 数值类型

| 类型 | 说明 | 范围 |
|------|------|------|
| Int8/16/32/64 | 有符号整数 | -128 ~ 127 |
| UInt8/16/32/64 | 无符号整数 | 0 ~ 255 |
| Float32/64 | 浮点数 | - |
| Decimal | 高精度小数 | - |

#### 字符串类型

| 类型 | 说明 |
|------|------|
| String | 任意字符串 |
| FixedString(N) | 固定长度字符串 |
| UUID | UUID类型 |

#### 日期时间类型

| 类型 | 说明 |
|------|------|
| DateTime | 日期时间（秒级） |
| DateTime64 | 日期时间（高精度） |
| Date | 日期 |

#### 复杂类型

| 类型 | 说明 |
|------|------|
| Array(T) | 数组类型 |
| Tuple | 元组类型 |
| Map | 键值对类型 |
| Nested | 嵌套类型 |

### 4.2 SELECT查询

#### 基本查询

```sql
SELECT id, name, email
FROM mydb.users
WHERE age > 20
ORDER BY id DESC
LIMIT 10;
```

#### 聚合查询

```sql
SELECT
  toDate(created_at) as date,
  COUNT(*) as cnt,
  AVG(age) as avg_age,
  SUM(age) as sum_age
FROM mydb.users
GROUP BY date
HAVING cnt > 10;
```

#### 多表JOIN

```sql
SELECT
  o.id as order_id,
  u.name as user_name,
  o.amount
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.status = 'completed';
```

> ⚠️ **注意**：ClickHouse对JOIN类型有限制，建议使用GLOBAL JOIN或小表放在右侧。

### 4.3 物化视图

```sql
CREATE MATERIALIZED VIEW mv_users_daily
ENGINE = SummingMergeTree()
ORDER BY (date, city)
AS
SELECT
  toDate(created_at) as date,
  city,
  COUNT(*) as cnt
FROM users
GROUP BY date, city;
```

> **为什么这样做**：物化视图预计算并存储查询结果，大幅提升查询性能。

### 4.4 分区和采样

#### 分区

```sql
CREATE TABLE mydb.logs (
  id UInt64,
  message String,
  created_at DateTime
) ENGINE = MergeTree()
ORDER BY id
PARTITION BY toYYYYMM(created_at);
```

#### 采样

```sql
SELECT * FROM mydb.users SAMPLE 0.1;
SELECT * FROM mydb.users SAMPLE 10000;
```

### 4.5 字典

```sql
CREATE DICTIONARY countries (
  code String,
  name String
)
PRIMARY KEY code
SOURCE(CLICKHOUSE(host 'localhost' port 9000 table 'countries'))
LIFETIME(3600);
```

---

## 五、运行与验证

### 5.1 启动服务

```bash
sudo service clickhouse-server start
clickhouse-client
```

### 5.2 执行查询

```sql
SELECT COUNT(*) FROM system.tables;
```

### 5.3 查看系统表

```sql
SELECT * FROM system.databases;
SELECT * FROM system.tables WHERE database = 'mydb';
SELECT * FROM system.parts WHERE database = 'mydb';
```

### 5.4 验证清单

- [ ] ClickHouse安装成功
- [ ] 服务启动成功
- [ ] 客户端连接成功
- [ ] 数据库创建成功
- [ ] 表创建成功
- [ ] 数据写入成功
- [ ] 查询执行成功

---

## 六、常见问题

### Q1: 查询报错"Syntax error"

ClickHouse SQL与标准SQL有差异，如LIMIT语法：
```sql
SELECT * FROM users LIMIT 10 OFFSET 0;
```

### Q2: 数据重复问题

MergeTree表引擎不会自动去重，使用ReplacingMergeTree：
```sql
CREATE TABLE users (
  id UInt32,
  name String,
  version UInt8
) ENGINE = ReplacingMergeTree(version)
ORDER BY id;
```

### Q3: JOIN性能差

ClickHouse JOIN优化建议：
- 使用GLOBAL JOIN
- 小表放右侧
- 使用字典替代JOIN

### Q4: 如何处理NULL值

```sql
SELECT ifNull(column, 'default') FROM table;
SELECT coalesce(col1, col2, 'default') FROM table;
```

### Q5: UPDATE/DELETE操作

ClickHouse支持轻量级DELETE/UPDATE：
```sql
ALTER TABLE users DELETE WHERE id = 1;
ALTER TABLE users UPDATE name = 'new' WHERE id = 1;
```

### Q6: 集群部署复杂吗

使用ClickHouse Keeper（原ZooKeeper）或ClickHouse Cloud简化集群管理。

---

## 七、学习要点总结

| 技术点 | 掌握程度 | 说明 |
|--------|----------|------|
| 表引擎 | 必学 | MergeTree系列是核心 |
| 数据类型 | 必学 | ClickHouse特有类型 |
| SELECT查询 | 必学 | 与标准SQL的差异 |
| 分区采样 | 进阶 | 性能优化关键 |
| 物化视图 | 进阶 | 预计算加速查询 |
| 字典 | 进阶 | 高效关联查询 |
| 集群部署 | 高级 | 水平扩展 |

### 官方文档链接

- [ClickHouse官网](https://clickhouse.com/)
- [ClickHouse文档](https://clickhouse.com/docs/)
- [ClickHouse中文文档](https://clickhouse.com/docs/zh/)
- [GitHub仓库](https://github.com/ClickHouse/ClickHouse)

### 学习路径

1. 基础：安装部署 → 数据类型 → MergeTree表 → SELECT查询
2. 进阶：分区采样 → 物化视图 → 字典 → JOIN优化
3. 高级：集群部署 → 副本分片 → 性能调优 → 运维监控

---

[← 上一篇](04-Hive大数据存储.md) | [返回目录](../README.md) | [下一篇 →](06-Supabase平台.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
