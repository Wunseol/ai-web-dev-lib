# IoT数据采集与处理

> **IoT数据采集与处理**：传感器数据采集、清洗与实时处理

> **官方文档**：[Apache Kafka](https://kafka.apache.org/documentation/) · [Apache Flink](https://flink.apache.org/docs/) · [TimescaleDB](https://docs.timescale.com/)
> **GitHub**：[apache/kafka](https://github.com/apache/kafka) · [apache/flink](https://github.com/apache/flink) · [timescale/timescaledb](https://github.com/timescale/timescaledb)
> **最新版本**：Kafka v3.9 · Flink v1.20 · TimescaleDB v2.17
> **文档版本**：v1.0
> **更新时间**：2026-05-06

⚠️ **版本变更警告**：
- Kafka 3.x 移除了对旧版消费者API的支持
- Flink 1.20 对Python API有较大改进
- TimescaleDB 2.17 新增了更多连续聚合功能

📌 **版本要求**：
- Python >= 3.8
- kafka-python >= 2.0.0
- influxdb-client >= 1.30.0
- pandas >= 2.0.0

---

## 一、数据采集架构

### 1.1 整体流程

```
传感器 → 边缘网关 → 消息队列 → 流处理 → 存储 → 分析/展示
```

### 1.2 架构模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| 直连模式 | 传感器直连云平台 | 设备少、数据量小 |
| 网关模式 | 边缘网关汇聚后上报 | 设备多、协议多样 |
| 云边协同 | 边缘预处理+云端深度分析 | 实时性要求高 |

---

## 二、数据采集

### 2.1 串口数据采集

```python
import serial
import json
import time

ser = serial.Serial('/dev/ttyUSB0', 9600, timeout=1)

def read_sensor_data():
    line = ser.readline().decode('utf-8').strip()
    if line:
        try:
            data = json.loads(line)
            data['timestamp'] = int(time.time())
            return data
        except json.JSONDecodeError:
            return None
    return None

while True:
    data = read_sensor_data()
    if data:
        print(f"采集数据: {data}")
    time.sleep(0.1)
```

### 2.2 MQTT数据采集

```python
import paho.mqtt.client as mqtt
import json
from collections import deque

data_buffer = deque(maxlen=1000)

def on_message(client, userdata, msg):
    try:
        payload = json.loads(msg.payload.decode())
        payload['topic'] = msg.topic
        payload['received_at'] = int(time.time())
        data_buffer.append(payload)
    except Exception as e:
        print(f"解析错误: {e}")

client = mqtt.Client()
client.on_message = on_message
client.connect("broker.emqx.io", 1883)
client.subscribe("home/#", qos=1)
client.loop_start()
```

### 2.3 HTTP批量上报

```python
import requests
import json
import time
from collections import deque

class DataReporter:
    def __init__(self, api_url, batch_size=100, interval=30):
        self.api_url = api_url
        self.batch_size = batch_size
        self.interval = interval
        self.buffer = deque()

    def add(self, data):
        self.buffer.append(data)
        if len(self.buffer) >= self.batch_size:
            self.flush()

    def flush(self):
        if not self.buffer:
            return
        batch = list(self.buffer)
        self.buffer.clear()
        try:
            response = requests.post(
                self.api_url,
                json={"data": batch},
                headers={"Content-Type": "application/json"}
            )
            print(f"上报 {len(batch)} 条数据, 状态: {response.status_code}")
        except Exception as e:
            print(f"上报失败: {e}")
            self.buffer.extendleft(reversed(batch))

reporter = DataReporter("https://api.example.com/iot/data")
```

---

## 三、数据清洗

### 3.1 常见数据质量问题

| 问题 | 说明 | 处理方式 |
|------|------|----------|
| 缺失值 | 传感器断连 | 插值/丢弃 |
| 异常值 | 传感器故障 | 统计检测/规则过滤 |
| 重复值 | 网络重传 | 去重 |
| 时间偏移 | 设备时钟不准 | 时间同步/校正 |
| 格式不一致 | 多种设备 | 统一格式转换 |

### 3.2 数据清洗实现

```python
import pandas as pd
import numpy as np

class DataCleaner:
    def __init__(self, rules=None):
        self.rules = rules or {}

    def clean(self, df):
        df = self.remove_duplicates(df)
        df = self.handle_missing(df)
        df = self.remove_outliers(df)
        df = self.normalize_format(df)
        return df

    def remove_duplicates(self, df):
        return df.drop_duplicates(subset=['device_id', 'timestamp'])

    def handle_missing(self, df):
        numeric_cols = df.select_dtypes(include=[np.number]).columns
        df[numeric_cols] = df[numeric_cols].interpolate(method='linear')
        return df

    def remove_outliers(self, df):
        for col, rule in self.rules.items():
            if col in df.columns:
                if 'min' in rule:
                    df = df[df[col] >= rule['min']]
                if 'max' in rule:
                    df = df[df[col] <= rule['max']]
        return df

    def normalize_format(self, df):
        if 'timestamp' in df.columns:
            df['timestamp'] = pd.to_datetime(df['timestamp'], unit='s')
        return df

rules = {
    'temperature': {'min': -40, 'max': 80},
    'humidity': {'min': 0, 'max': 100},
    'pressure': {'min': 800, 'max': 1200}
}

cleaner = DataCleaner(rules)
```

---

## 四、实时流处理

### 4.1 Kafka数据管道

```python
from kafka import KafkaProducer, KafkaConsumer
import json

producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

def send_to_kafka(topic, data):
    producer.send(topic, value=data)
    producer.flush()

consumer = KafkaConsumer(
    'sensor-data',
    bootstrap_servers=['localhost:9092'],
    value_deserializer=lambda m: json.loads(m.decode('utf-8')),
    auto_offset_reset='latest'
)

for message in consumer:
    data = message.value
    print(f"消费数据: {data}")
```

### 4.2 滑动窗口聚合

```python
from collections import deque
import time
import statistics

class SlidingWindow:
    def __init__(self, window_size=60):
        self.window_size = window_size
        self.data = deque()

    def add(self, value):
        now = time.time()
        self.data.append((now, value))
        self._cleanup(now)

    def _cleanup(self, now):
        cutoff = now - self.window_size
        while self.data and self.data[0][0] < cutoff:
            self.data.popleft()

    def stats(self):
        if not self.data:
            return None
        values = [v for _, v in self.data]
        return {
            'count': len(values),
            'mean': statistics.mean(values),
            'min': min(values),
            'max': max(values),
            'stdev': statistics.stdev(values) if len(values) > 1 else 0
        }

window = SlidingWindow(window_size=60)
window.add(25.5)
print(window.stats())
```

### 4.3 异常检测

```python
class AnomalyDetector:
    def __init__(self, window_size=100, threshold=3.0):
        self.window_size = window_size
        self.threshold = threshold
        self.values = deque(maxlen=window_size)

    def check(self, value):
        self.values.append(value)
        if len(self.values) < 10:
            return False, 0

        mean = statistics.mean(self.values)
        stdev = statistics.stdev(self.values) if len(self.values) > 1 else 1

        z_score = abs(value - mean) / stdev if stdev > 0 else 0
        is_anomaly = z_score > self.threshold

        return is_anomaly, z_score

detector = AnomalyDetector()
is_anomaly, score = detector.check(100.0)
if is_anomaly:
    print(f"检测到异常! Z-score: {score:.2f}")
```

---

## 五、时序数据存储

### 5.1 InfluxDB存储

```python
from influxdb_client import InfluxDBClient, Point, WritePrecision
from influxdb_client.client.write_api import SYNCHRONOUS

client = InfluxDBClient(url="http://localhost:8086", token="your_token", org="your_org")
write_api = client.write_api(write_options=SYNCHRONOUS)

def write_sensor_data(device_id, measurements):
    point = Point("sensor_data") \
        .tag("device_id", device_id) \
        .field("temperature", measurements.get('temperature', 0)) \
        .field("humidity", measurements.get('humidity', 0)) \
        .time(datetime.utcnow(), WritePrecision.MS)

    write_api.write(bucket="iot_bucket", record=point)

def query_sensor_data(device_id, time_range="-1h"):
    query_api = client.query_api()
    query = f'''
    from(bucket: "iot_bucket")
      |> range(start: {time_range})
      |> filter(fn: (r) => r["device_id"] == "{device_id}")
    '''
    result = query_api.query(query)
    return result
```

### 5.2 TimescaleDB存储

```python
import psycopg2

conn = psycopg2.connect(
    host="localhost", port=5432,
    dbname="iot_db", user="postgres", password="password"
)

cur = conn.cursor()

cur.execute("""
    CREATE TABLE IF NOT EXISTS sensor_data (
        time TIMESTAMPTZ NOT NULL,
        device_id TEXT NOT NULL,
        temperature DOUBLE PRECISION,
        humidity DOUBLE PRECISION,
        pressure DOUBLE PRECISION
    );
    SELECT create_hypertable('sensor_data', 'time', if_not_exists => TRUE);
""")

def insert_batch(data_list):
    args_str = ','.join(cur.mogrify(
        "(%s, %s, %s, %s, %s)", d
    ).decode("utf-8") for d in data_list)
    cur.execute(f"INSERT INTO sensor_data VALUES {args_str}")
    conn.commit()
```

---

## 六、学习资源

- [Apache Kafka文档](https://kafka.apache.org/documentation/)
- [InfluxDB文档](https://docs.influxdata.com/)
- [TimescaleDB文档](https://docs.timescale.com/)
- [Paho MQTT文档](https://www.eclipse.org/paho/)

---

> **详细学习请参考**: [传感器与数据采集](./01-传感器与数据采集.md) · [IoT云平台集成](./02-IoT云平台集成.md) · [MQTT通信协议](../01-IoT基础/02-MQTT通信协议.md)

[← 上一篇](03-IoT协议详解.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
