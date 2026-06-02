# Apache Iceberg数据湖

> **Apache Iceberg数据湖**：开放数据湖表格式，Netflix开源，ACID事务+Schema演进+时间旅行

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Apache Iceberg](https://iceberg.apache.org/)

---

## 一、Apache Iceberg是什么

### 1.1 定义
Apache Iceberg是一种开放的表格式（Table Format），专为大规模数据湖设计，最初由Netflix开发并开源。Iceberg在数据文件之上增加了一层表元数据抽象，为数据湖带来ACID事务、Schema演进、分区演进和时间旅行等数据库级能力。Iceberg 1.8+版本进一步完善了行级更新、分支管理和与AI场景的集成。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| ACID事务 | 支持并发读写，保证数据一致性 |
| Schema演进 | 增删列无需重写数据，向前向后兼容 |
| 分区演进 | 修改分区策略无需迁移数据 |
| 时间旅行 | 查询历史任意时刻的数据快照 |
| 开放格式 | 基于Parquet/ORC/Avro，不绑定引擎 |
| 增量读取 | 支持增量查询，适配流处理场景 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 数据湖治理 | 为S3/HDFS数据湖添加表管理能力 |
| 流批一体 | 同一Iceberg表支持批量和流式读写 |
| 数据回溯 | 时间旅行查询历史数据，支持审计与回滚 |
| 增量处理 | CDC数据增量写入与消费 |
| 多引擎协作 | Spark/Flink/Trino/Doris共享同一表 |

---

## 二、核心概念

### 2.1 表格式架构
Iceberg的表格式在数据文件之上增加了多层元数据：

| 层级 | 说明 |
|------|------|
| 元数据文件 | 表的全局元信息：Schema/分区/排序/快照列表 |
| 清单列表 | 快照对应的Manifest文件列表 |
| 清单文件 | 数据文件列表，包含分区值和统计信息 |
| 数据文件 | 实际存储的数据文件（Parquet/ORC/Avro） |

```
table/
├── metadata/
│   ├── v1.metadata.json
│   ├── v2.metadata.json
│   ├── snap-123456.avro          (Manifest List)
│   ├── manifest-abc.avro         (Manifest File)
│   └── manifest-xyz.avro
└── data/
    ├── partition_key=2024-01/
    │   ├── file-001.parquet
    │   └── file-002.parquet
    └── partition_key=2024-02/
        └── file-003.parquet
```

### 2.2 ACID事务
Iceberg通过快照隔离实现ACID事务：

| 特性 | 说明 |
|------|------|
| 原子性 | 写操作要么全部可见，要么不可见 |
| 一致性 | 表约束和Schema始终一致 |
| 隔离性 | 读写互不阻塞，快照隔离 |
| 持久性 | 提交后数据持久化，支持回滚 |

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .config("spark.sql.catalog.warehouse", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.warehouse.type", "hadoop") \
    .config("spark.sql.catalog.warehouse.warehouse", "s3a://data-lake/warehouse") \
    .getOrCreate()

spark.sql("""
    INSERT INTO warehouse.analytics.orders
    SELECT * FROM staging_orders
    WHERE order_date = '2026-06-01'
""")

spark.sql("""
    DELETE FROM warehouse.analytics.orders
    WHERE status = 'cancelled' AND order_date < '2025-01-01'
""")

spark.sql("""
    UPDATE warehouse.analytics.orders
    SET status = 'refunded'
    WHERE order_id IN (SELECT order_id FROM refund_requests)
""")
```

### 2.3 Schema演进
Iceberg支持无需重写数据的Schema变更：

| 操作 | 说明 | 是否重写数据 |
|------|------|-------------|
| 添加列 | 新增列，旧数据该列为NULL | 否 |
| 删除列 | 删除列，旧数据忽略该列 | 否 |
| 重命名列 | 修改列名，通过ID映射 | 否 |
| 修改列类型 | 安全类型提升（int→long） | 否 |
| 重排列顺序 | 修改列的显示顺序 | 否 |

```python
spark.sql("ALTER TABLE warehouse.analytics.orders ADD COLUMN shipping_address STRING")
spark.sql("ALTER TABLE warehouse.analytics.orders DROP COLUMN temp_flag")
spark.sql("ALTER TABLE warehouse.analytics.orders RENAME COLUMN amt TO amount")
spark.sql("ALTER TABLE warehouse.analytics.orders ALTER COLUMN price TYPE DOUBLE")
```

### 2.4 分区演进
Iceberg支持修改分区策略而不需要重写已有数据：

| 特性 | 说明 |
|------|------|
| 隐式分区 | 查询无需指定分区列，引擎自动过滤 |
| 分区变更 | 修改分区策略后，新数据按新策略写入 |
| 无需迁移 | 旧数据保持原分区，新数据新分区 |
| 分区类型 | 支持Identity/Bucket/Truncate/时间分区 |

```python
spark.sql("""
    CREATE TABLE warehouse.analytics.events (
        event_id STRING,
        user_id STRING,
        event_type STRING,
        event_time TIMESTAMP,
        payload STRING
    )
    USING iceberg
    PARTITIONED BY (days(event_time))
""")

spark.sql("""
    ALTER TABLE warehouse.analytics.events
    REPLACE PARTITION FIELD days(event_time) WITH hours(event_time)
""")
```

### 2.5 时间旅行
Iceberg保留历史快照，支持查询任意历史时刻的数据：

| 操作 | 说明 |
|------|------|
| 快照查询 | 查询指定快照ID的数据 |
| 时间戳查询 | 查询指定时间点的数据 |
| 版本回滚 | 将表回滚到指定快照 |
| 增量读取 | 读取两个快照之间的增量数据 |
| 分支 | 1.8+支持创建分支进行实验性写入 |

```python
spark.sql("SELECT * FROM warehouse.analytics.orders VERSION AS OF 123456789")

spark.sql("SELECT * FROM warehouse.analytics.orders TIMESTAMP AS OF '2026-05-01 00:00:00'")

spark.sql("CALL warehouse.system.rollback_to_snapshot('analytics.orders', 123456789)")

spark.sql("""
    CALL warehouse.system.incremental_scan(
        table => 'analytics.orders',
        start_snapshot_id => 111111111,
        end_snapshot_id => 222222222
    )
""")

spark.sql("""
    CALL warehouse.system.create_branch(
        table => 'analytics.orders',
        branch => 'experiment'
    )
""")
```

---

## 三、安装与使用

### 3.1 Spark集成
```bash
pip install pyspark
```

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("iceberg_example") \
    .config("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions") \
    .config("spark.sql.catalog.warehouse", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.warehouse.type", "hadoop") \
    .config("spark.sql.catalog.warehouse.warehouse", "s3a://data-lake/warehouse") \
    .config("spark.sql.defaultCatalog", "warehouse") \
    .getOrCreate()
```

### 3.2 创建Iceberg表
```python
spark.sql("""
    CREATE TABLE warehouse.analytics.orders (
        order_id STRING,
        user_id STRING,
        product_id STRING,
        amount DECIMAL(10, 2),
        status STRING,
        order_time TIMESTAMP,
        region STRING
    )
    USING iceberg
    PARTITIONED BY (bucket(16, user_id), days(order_time))
    TBLPROPERTIES (
        'write.format.default' = 'parquet',
        'write.parquet.compression-codec' = 'zstd',
        'read.split.target-size' = '134217728'
    )
""")
```

### 3.3 数据读写
```python
spark.sql("""
    INSERT INTO warehouse.analytics.orders
    VALUES
        ('ORD001', 'U001', 'P001', 299.00, 'completed', TIMESTAMP '2026-06-01 10:00:00', 'north'),
        ('ORD002', 'U002', 'P002', 599.00, 'pending', TIMESTAMP '2026-06-01 11:00:00', 'south'),
        ('ORD003', 'U001', 'P003', 199.00, 'completed', TIMESTAMP '2026-06-01 12:00:00', 'north')
""")

df = spark.sql("""
    SELECT
        region,
        status,
        COUNT(*) AS order_count,
        SUM(amount) AS total_amount
    FROM warehouse.analytics.orders
    WHERE order_time >= TIMESTAMP '2026-06-01 00:00:00'
    GROUP BY region, status
    ORDER BY total_amount DESC
""")

df.show()
```

### 3.4 Flink集成
```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment

env = StreamExecutionEnvironment.get_execution_environment()
t_env = StreamTableEnvironment.create(env)

t_env.execute_sql("""
    CREATE CATALOG iceberg WITH (
        'type' = 'iceberg',
        'catalog-type' = 'hadoop',
        'warehouse' = 's3a://data-lake/warehouse'
    )
""")

t_env.execute_sql("""
    INSERT INTO iceberg.analytics.orders
    SELECT * FROM kafka_orders
""")
```

---

## 四、与Delta Lake/Hudi对比

| 特性 | Apache Iceberg | Delta Lake | Apache Hudi |
|------|---------------|------------|-------------|
| 开源组织 | Apache | Linux Foundation/Databricks | Apache |
| 设计理念 | 开放表格式，引擎无关 | Spark深度集成 | 增量处理优先 |
| ACID事务 | 快照隔离 | 乐观并发+快照隔离 | MVCC |
| Schema演进 | 完整支持，无需重写 | 支持，部分需重写 | 支持 |
| 分区演进 | 原生支持 | 不支持 | 部分支持 |
| 时间旅行 | 完整支持 | 支持 | 支持 |
| 行级更新 | Position/Delete文件 | 基于Copy-on-Write/Merge-on-Read | 原生支持，核心能力 |
| 增量读取 | 增量扫描 | Change Data Feed | 原生增量查询 |
| 引擎兼容 | Spark/Flink/Trino/Doris/Presto | 主要Spark | Spark/Flink/Presto |
| 社区活跃度 | 高（Netflix/Apple/腾讯） | 高（Databricks） | 高（Uber/阿里） |
| 适用场景 | 多引擎数据湖/开放架构 | Spark生态/数据湖仓 | 增量处理/CDC场景 |

---

## 五、适用场景

| 场景 | 说明 | 推荐架构 |
|------|------|----------|
| 数据湖仓 | S3/HDFS上构建湖仓一体 | Iceberg+Spark+Trino |
| 多引擎协作 | Spark批处理+Flink流处理+Trino查询 | Iceberg作为统一表格式 |
| 数据治理 | ACID事务+Schema演进+审计 | Iceberg+数据目录 |
| 增量管道 | CDC数据增量写入与消费 | Iceberg+Flink CDC |
| 数据回溯 | 时间旅行查询历史数据 | 快照管理+分支 |
| 近实时分析 | 行级更新+增量读取 | Iceberg+Trino/Doris |

---

## 六、学习资源

- [Apache Iceberg官方文档](https://iceberg.apache.org/docs/latest/)
- [Iceberg Spark集成](https://iceberg.apache.org/docs/latest/spark-getting-started/)
- [Iceberg Flink集成](https://iceberg.apache.org/docs/latest/flink/)
- [Iceberg GitHub仓库](https://github.com/apache/iceberg)
- [Tabular Iceberg教程](https://tabular.io/blog/)
- [Iceberg社区](https://iceberg.apache.org/community/)

---

[← 上一篇](13-DuckDB分析数据库.md) | [返回目录](../README.md)
