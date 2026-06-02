# Apache Flink流处理

> **Apache Flink流处理**：实时流处理引擎，2.0+ 支持 AI 集成，有状态计算的工业级选择

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Apache Flink](https://flink.apache.org/)

---

## 一、Apache Flink是什么

### 1.1 定义
Apache Flink是一个分布式流处理引擎，支持有状态计算和精确一次语义。Flink以事件驱动为核心，将批处理视为流处理的特例（有限流），统一了实时和离线数据处理。Flink 2.0+版本引入ML_PREDICT、VECTOR_SEARCH等AI集成函数，将流处理与机器学习推理深度融合。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 事件驱动 | 以事件为处理单元，支持事件时间和处理时间 |
| 有状态计算 | 内置状态后端，支持增量Checkpoint和状态迁移 |
| 精确一次语义 | 端到端Exactly-Once保证，数据不丢不重 |
| 流批统一 | 批处理是有限流的特例，同一套API处理流和批 |
| AI集成 | Flink 2.0+支持ML_PREDICT、VECTOR_SEARCH函数 |
| 高可用 | 支持Checkpoint/Savepoint，故障自动恢复 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 实时数仓 | Kafka+Flink构建实时数据管道，秒级数据刷新 |
| 实时推荐 | 用户行为流实时处理，在线特征计算与推荐 |
| 风控反欺诈 | 交易流实时检测异常模式，毫秒级告警 |
| IoT数据处理 | 设备传感器流实时聚合与规则引擎 |
| 实时AI推理 | 流数据直接调用ML模型，端到端实时预测 |

---

## 二、核心概念

### 2.1 流处理模型
Flink将一切数据视为流：无界流（Unbounded Stream）持续产生，有界流（Bounded Stream）有明确起止。批处理是有界流的特例。

| 概念 | 说明 |
|------|------|
| 无界流 | 持续产生的数据流，需窗口聚合输出结果 |
| 有界流 | 有限数据集，处理完毕即结束 |
| 事件时间 | 事件实际发生的时间 |
| 处理时间 | 系统处理事件的时间 |
| 摄取时间 | 数据进入Flink的时间 |

### 2.2 窗口
窗口将无界流切割为有限数据集进行聚合计算：

| 窗口类型 | 说明 | 适用场景 |
|----------|------|----------|
| 滚动窗口 | 固定大小，不重叠 | 每分钟UV统计 |
| 滑动窗口 | 固定大小，可重叠 | 最近5分钟每1分钟计算 |
| 会话窗口 | 按活动间隔动态划分 | 用户会话分析 |
| 全局窗口 | 所有数据归入同一窗口 | 自定义触发器场景 |

```java
DataStream<Event> events = env.addSource(kafkaSource);

events
    .keyBy(event -> event.userId)
    .window(TumblingEventTimeWindows.of(Time.minutes(5)))
    .aggregate(new CountAggregator());
```

### 2.3 状态管理
Flink支持丰富的状态管理机制，是区别于其他流处理框架的核心能力：

| 状态类型 | 说明 | 适用场景 |
|----------|------|----------|
| Keyed State | 绑定到每个Key的状态 | 每用户累计消费金额 |
| Operator State | 绑定到算子并行度的状态 | Kafka分区Offset |
| Broadcast State | 广播到所有并行实例 | 规则分发与动态更新 |

```java
public class CountFunction extends KeyedProcessFunction<String, Event, Result> {
    private ValueState<Long> countState;

    @Override
    public void open(Configuration parameters) {
        ValueStateDescriptor<Long> descriptor = new ValueStateDescriptor<>(
            "count", Long.class
        );
        countState = getRuntimeContext().getState(descriptor);
    }

    @Override
    public void processElement(Event event, Context ctx, Collector<Result> out) throws Exception {
        Long count = countState.value();
        if (count == null) count = 0L;
        countState.update(count + 1);
        out.collect(new Result(event.userId, count + 1));
    }
}
```

### 2.4 Checkpoint
Checkpoint是Flink容错的核心机制，基于Chandy-Lamport算法的分布式快照：

| 特性 | 说明 |
|------|------|
| 增量Checkpoint | 只保存状态变化部分，减少I/O开销 |
| 对齐Checkpoint | 保证Exactly-Once，可能引入反压 |
| 非对齐Checkpoint | Flink 1.11+，降低延迟，保证Exactly-Once |
| Savepoint | 手动触发的Checkpoint，用于版本升级和迁移 |

```yaml
flink-conf.yaml:
  state.backend: rocksdb
  state.checkpoints.dir: hdfs:///flink/checkpoints
  state.savepoints.dir: hdfs:///flink/savepoints
  execution.checkpointing.interval: 60s
  execution.checkpointing.mode: EXACTLY_ONCE
  state.backend.incremental: true
```

### 2.5 AI集成
Flink 2.0+引入AI函数，支持在SQL中直接调用模型推理：

| 函数 | 说明 |
|------|------|
| ML_PREDICT | 调用注册的ML模型进行推理 |
| VECTOR_SEARCH | 在向量索引中搜索相似向量 |
| ML_REGISTER | 注册外部模型服务 |

```sql
CREATE TABLE user_events (
    user_id STRING,
    event_type STRING,
    features ARRAY<FLOAT>,
    event_time TIMESTAMP(3)
) WITH (
    'connector' = 'kafka',
    'topic' = 'user-events',
    'properties.bootstrap.servers' = 'localhost:9092'
);

SELECT
    user_id,
    ML_PREDICT('fraud_model', features) AS fraud_score,
    VECTOR_SEARCH('user_embeddings', features, 10) AS similar_users
FROM user_events
WHERE event_time > NOW() - INTERVAL '5' MINUTE;
```

---

## 三、安装与使用

### 3.1 安装
```bash
curl -O https://archive.apache.org/dist/flink/flink-2.0.0/flink-2.0.0-bin-scala_2.12.tgz
tar -xzf flink-2.0.0-bin-scala_2.12.tgz
export FLINK_HOME=~/flink-2.0.0
export PATH=$FLINK_HOME/bin:$PATH
```

### 3.2 启动集群
```bash
start-cluster.sh
```

### 3.3 PyFlink开发
```bash
pip install apache-flink
```

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(4)

t_env = StreamTableEnvironment.create(env)

t_env.execute_sql("""
    CREATE TABLE orders (
        order_id STRING,
        user_id STRING,
        amount DOUBLE,
        order_time TIMESTAMP(3),
        WATERMARK FOR order_time AS order_time - INTERVAL '5' SECOND
    ) WITH (
        'connector' = 'kafka',
        'topic' = 'orders',
        'properties.bootstrap.servers' = 'localhost:9092',
        'format' = 'json'
    )
""")

result = t_env.sql_query("""
    SELECT
        user_id,
        TUMBLE_START(order_time, INTERVAL '1' HOUR) AS window_start,
        COUNT(*) AS order_count,
        SUM(amount) AS total_amount
    FROM orders
    GROUP BY
        user_id,
        TUMBLE(order_time, INTERVAL '1' HOUR)
""")

result.execute().print()
```

### 3.4 DataStream API
```java
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();

KafkaSource<String> source = KafkaSource.<String>builder()
    .setBootstrapServers("localhost:9092")
    .setTopics("events")
    .setGroupId("flink-consumer")
    .setStartingOffsets(OffsetsInitializer.earliest())
    .setValueOnlyDeserializer(new SimpleStringSchema())
    .build();

DataStream<String> stream = env.fromSource(
    source, WatermarkStrategy.noWatermarks(), "Kafka Source"
);

stream
    .map(event -> parseEvent(event))
    .keyBy(event -> event.userId)
    .window(TumblingEventTimeWindows.of(Time.minutes(5)))
    .process(new AlertFunction())
    .sinkTo(alertSink);

env.execute("Real-time Alert Pipeline");
```

---

## 四、与Spark Streaming对比

| 特性 | Apache Flink | Spark Streaming |
|------|-------------|-----------------|
| 处理模型 | 事件驱动，真正的流处理 | 微批处理（Micro-batch） |
| 延迟 | 毫秒级 | 秒级（取决于批间隔） |
| 事件时间支持 | 原生支持，完善 | Structured Streaming支持 |
| 状态管理 | 内置丰富状态API | 需借助外部存储 |
| 精确一次语义 | 端到端支持 | 需配合幂等Sink |
| 窗口类型 | 滚动/滑动/会话/全局 | 滚动/滑动/会话 |
| AI集成 | 2.0+原生ML函数 | MLlib生态成熟 |
| 生态 | 流处理为主 | 批处理+SQL+ML统一 |
| 语言支持 | Java/Scala/Python | Scala/Python/Java/R |
| 适用场景 | 低延迟实时处理 | 批流统一/ML场景 |

---

## 五、适用场景

| 场景 | 说明 | 架构模式 |
|------|------|----------|
| 实时数仓 | Kafka+Flink+ClickHouse构建秒级数据管道 | Lambda/Kappa架构 |
| 实时风控 | 交易流实时规则匹配与模型推理 | CEP+状态+AI |
| 实时推荐 | 用户行为流实时特征计算 | Keyed State+窗口 |
| IoT监控 | 设备数据流实时聚合与异常检测 | 窗口+CEP |
| 日志分析 | 实时日志流ETL与指标计算 | SQL+窗口函数 |
| 数据同步 | 实时CDC数据同步与转换 | Flink CDC |

---

## 六、学习资源

- [Apache Flink官方文档](https://flink.apache.org/docs/stable/)
- [Flink SQL文档](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/overview/)
- [PyFlink文档](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/python/)
- [Flink GitHub仓库](https://github.com/apache/flink)
- [Flink Forward大会](https://www.flink-forward.org/)
- [Flink CDC项目](https://github.com/apache/flink-cdc)

---

[← 上一篇](07-Polars数据处理.md) | [返回目录](../README.md)
