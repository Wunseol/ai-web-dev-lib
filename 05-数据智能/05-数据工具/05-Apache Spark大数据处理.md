# Apache Spark大数据处理

> **Apache Spark大数据处理**：统一大数据处理引擎，批处理+流处理+ML+SQL一体化，Spark 4.0全新架构

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Apache Spark](https://spark.apache.org/)

---

## 一、Apache Spark是什么

### 1.1 定义
Apache Spark是一个统一的大数据处理引擎，支持批处理、流处理、机器学习和图计算。Spark基于内存计算，相比MapReduce性能提升10-100倍。Spark 4.0引入Spark Connect架构，实现客户端与服务端解耦，PySpark成为一等公民，大幅提升Python开发体验。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 内存计算 | 中间结果缓存在内存，避免磁盘I/O瓶颈 |
| 统一引擎 | 批处理/流处理/ML/图计算统一API |
| Spark Connect | 4.0新架构，客户端与服务端解耦 |
| PySpark优先 | Python API与Scala API功能对等 |
| Spark SQL | ANSI SQL兼容，支持JDBC/ODBC |
| 丰富生态 | Delta Lake/MLlib/GraphX/Structured Streaming |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 大规模ETL | TB/PB级数据抽取、转换、加载 |
| 数据仓库计算 | 替代Hive MR，SQL交互分析 |
| 流批一体 | 同一套代码处理实时和离线数据 |
| 机器学习 | 分布式模型训练与特征工程 |
| 图计算 | 社交网络/知识图谱分析 |

---

## 二、核心概念

### 2.1 RDD
RDD（Resilient Distributed Dataset）是Spark最底层的抽象，是不可变的分布式对象集合：

| 特性 | 说明 |
|------|------|
| 不可变 | RDD创建后不可修改，转换产生新RDD |
| 分区 | 数据自动分布到集群节点 |
| 血缘 | 记录转换 lineage，支持故障恢复 |
| 惰性计算 | 转换操作延迟执行，行动操作触发计算 |

```python
from pyspark import SparkContext

sc = SparkContext("local", "rdd_example")

rdd = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

result = (
    rdd.filter(lambda x: x % 2 == 0)
    .map(lambda x: x * x)
    .reduce(lambda a, b: a + b)
)

print(result)
```

### 2.2 DataFrame
DataFrame是Spark SQL的核心抽象，类似于关系型数据库中的表：

| 特性 | 说明 |
|------|------|
| 结构化 | 具有Schema信息，列名和类型明确 |
| 优化执行 | Catalyst优化器自动优化查询计划 |
| SQL兼容 | 可直接使用SQL查询 |
| 多语言 | Python/Scala/Java/R统一API |

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("dataframe_example") \
    .master("local[*]") \
    .getOrCreate()

df = spark.createDataFrame([
    ("张三", 25, "北京", 15000),
    ("李四", 30, "上海", 22000),
    ("王五", 35, "广州", 18000),
    ("赵六", 28, "深圳", 25000),
], ["name", "age", "city", "salary"])

result = df.filter(df.age >= 28) \
    .withColumn("annual_salary", df.salary * 12) \
    .orderBy(df.salary.desc())

result.show()
```

### 2.3 Spark SQL
Spark SQL提供ANSI SQL兼容的查询能力，支持JDBC/ODBC连接：

```python
df.createOrReplaceTempView("employees")

result = spark.sql("""
    SELECT
        city,
        COUNT(*) AS employee_count,
        ROUND(AVG(salary), 2) AS avg_salary,
        MAX(salary) AS max_salary
    FROM employees
    WHERE age >= 25
    GROUP BY city
    HAVING COUNT(*) >= 1
    ORDER BY avg_salary DESC
""")

result.show()
```

| 功能 | 说明 |
|------|------|
| DDL/DML | 支持CREATE/INSERT/UPDATE/DELETE |
| 窗口函数 | ROW_NUMBER/RANK/LAG/LEAD等 |
| UDF | 自定义函数扩展SQL能力 |
| Catalog | 统一元数据管理 |
| JDBC Server | ThriftServer支持BI工具连接 |

### 2.4 Structured Streaming
Structured Streaming将流处理建模为无界DataFrame，提供与批处理一致的API：

| 特性 | 说明 |
|------|------|
| DataFrame API | 流处理使用与批处理相同的API |
| 事件时间 | 原生支持事件时间窗口 |
| 精确一次 | 端到端Exactly-Once保证 |
| 触发器 | 支持定时/连续/一次性触发 |
| 水位线 | 处理迟到数据 |

```python
from pyspark.sql.functions import *
from pyspark.sql.types import *

schema = StructType([
    StructField("user_id", StringType()),
    StructField("event_type", StringType()),
    StructField("amount", DoubleType()),
    StructField("event_time", TimestampType()),
])

stream_df = spark.readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "localhost:9092") \
    .option("subscribe", "events") \
    .load() \
    .select(from_json(col("value").cast("string"), schema).alias("data")) \
    .select("data.*") \
    .withWatermark("event_time", "5 minutes")

result = stream_df \
    .groupBy(
        window("event_time", "1 hour"),
        col("user_id")
    ) \
    .agg(
        count("*").alias("event_count"),
        sum("amount").alias("total_amount")
    )

query = result.writeStream \
    .outputMode("update") \
    .format("console") \
    .trigger(processingTime="10 seconds") \
    .start()

query.awaitTermination()
```

### 2.5 MLlib
MLlib是Spark的分布式机器学习库：

| 模块 | 说明 | 典型算法 |
|------|------|----------|
| 分类 | 二分类/多分类 | 逻辑回归/随机森林/GBDT |
| 回归 | 数值预测 | 线性回归/决策树回归 |
| 聚类 | 无监督分组 | K-Means/高斯混合/LDA |
| 协同过滤 | 推荐系统 | ALS |
| 特征工程 | 特征转换 | TF-IDF/StandardScaler/PCA |
| Pipeline | 工作流编排 | Pipeline/ParamGrid/CrossValidator |

```python
from pyspark.ml import Pipeline
from pyspark.ml.classification import RandomForestClassifier
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.evaluation import BinaryClassificationEvaluator

assembler = VectorAssembler(
    inputCols=["age", "income", "credit_score", "loan_amount"],
    outputCol="features_raw"
)

scaler = StandardScaler(
    inputCol="features_raw",
    outputCol="features"
)

rf = RandomForestClassifier(
    featuresCol="features",
    labelCol="label",
    numTrees=100
)

pipeline = Pipeline(stages=[assembler, scaler, rf])

model = pipeline.fit(train_df)
predictions = model.transform(test_df)

evaluator = BinaryClassificationEvaluator(
    labelCol="label",
    metricName="areaUnderROC"
)
auc = evaluator.evaluate(predictions)
print(f"AUC: {auc:.4f}")
```

---

## 三、安装与使用

### 3.1 安装PySpark
```bash
pip install pyspark
```

### 3.2 Spark Connect（Spark 4.0+）
```bash
$SPARK_HOME/sbin/start-connect-server.sh --packages org.apache.spark:spark-connect_2.12:4.0.0
```

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .remote("sc://localhost:15002") \
    .appName("connect_example") \
    .getOrCreate()
```

### 3.3 本地开发
```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("local_dev") \
    .master("local[*]") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .getOrCreate()

df = spark.read.parquet("hdfs:///data/orders/")

result = df.filter(df.status == "completed") \
    .groupBy("city") \
    .agg(
        count("*").alias("order_count"),
        round(avg("amount"), 2).alias("avg_amount"),
        sum("amount").alias("total_amount")
    ) \
    .orderBy(col("total_amount").desc())

result.show(20)

spark.stop()
```

### 3.4 提交集群任务
```bash
spark-submit \
    --master yarn \
    --deploy-mode cluster \
    --num-executors 10 \
    --executor-cores 4 \
    --executor-memory 8g \
    --conf spark.sql.adaptive.enabled=true \
    my_job.py
```

---

## 四、与Flink对比

| 特性 | Apache Spark | Apache Flink |
|------|-------------|-------------|
| 处理模型 | 微批处理（Structured Streaming） | 事件驱动流处理 |
| 延迟 | 秒级（默认微批间隔） | 毫秒级 |
| 批处理 | 核心能力，成熟稳定 | 流批统一，批处理是有限流 |
| 流处理 | Structured Streaming，易上手 | 原生流处理，功能丰富 |
| 状态管理 | 借助外部存储 | 内置状态后端，功能强大 |
| ML能力 | MLlib生态成熟，算法丰富 | 2.0+引入ML函数，起步阶段 |
| SQL能力 | Spark SQL成熟，生态丰富 | Flink SQL快速发展 |
| 部署模式 | Standalone/YARN/K8s | Standalone/YARN/K8s |
| 语言优先 | Scala核心，PySpark一等公民 | Java/Scala核心，PyFlink发展中 |
| 适用场景 | 批处理为主/ML/统一分析 | 流处理为主/低延迟实时场景 |

---

## 五、适用场景

| 场景 | 说明 | 推荐组件 |
|------|------|----------|
| 大规模ETL | TB/PB级数据清洗与转换 | Spark SQL+DataFrame |
| 数据仓库计算 | 替代Hive MR加速SQL查询 | Spark SQL+ThriftServer |
| 流批一体 | 同一逻辑处理实时和离线 | Structured Streaming |
| 机器学习 | 分布式特征工程与模型训练 | MLlib+Pipeline |
| 图计算 | 社交网络/知识图谱分析 | GraphFrames |
| 数据湖 | 统一查询Delta/Iceberg/Hudi | Spark+Delta Lake |

---

## 六、学习资源

- [Apache Spark官方文档](https://spark.apache.org/docs/latest/)
- [PySpark文档](https://spark.apache.org/docs/latest/api/python/)
- [Spark SQL指南](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Spark GitHub仓库](https://github.com/apache/spark)
- [Spark + Delta Lake教程](https://docs.delta.io/latest/quick-start.html)
- [Databricks Academy](https://www.databricks.com/learn/training)

---

[← 上一篇](04-Apache Superset数据可视化.md) | [返回目录](../README.md)
