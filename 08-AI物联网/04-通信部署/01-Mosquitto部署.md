# Mosquitto部署

> **Mosquitto部署**：轻量级MQTT Broker

> **官方文档**：[Mosquitto官网](https://mosquitto.org/) · [Mosquitto文档](https://mosquitto.org/documentation/)
> **GitHub**：[eclipse-mosquitto/mosquitto](https://github.com/eclipse/mosquitto)
> **最新版本**：v2.1.0（2026-01-29发布）
> **GitHub Stars**：9k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- Mosquitto 2.1.0 新增了 Web UI 管理界面（由Cedalo提供）
- Mosquitto 2.0 后默认不再监听所有网络接口，需要显式配置 `listener`
- 配置文件格式在不同版本间可能有变化，请参考官方文档

📌 **版本要求**：
- Mosquitto >= 2.0（推荐 2.1.0+）
- Python >= 3.8
- paho-mqtt >= 2.0.0（如使用Python客户端）

Mosquitto（开源）是开源的轻量级MQTT消息代理，易于部署和使用，适合小型IoT项目。

---

## 一、是什么

Mosquitto（开源）是一个开源的MQTT消息代理（Broker），实现MQTT协议，轻量级、易部署，适合小型到中型IoT项目。

### 应用场景

| 场景 | 说明 |
|------|------|
| 智能家居 | 智能设备通信 |
| 物联网项目 | 传感器数据上报 |
| 消息推送 | 实时消息推送 |
| 测试开发 | MQTT协议测试 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 轻量级 | 资源占用低 |
| 易部署 | 安装配置简单 |
| 开源免费 | 完全开源，可商用 |
| 协议支持 | MQTT 3.1、3.1.1、5.0 |
| 安全性 | 支持TLS/SSL加密 |
| 跨平台 | 支持Linux、Windows、macOS |

---

## 三、安装部署

### 3.1 Windows安装

1. 下载安装包：https://mosquitto.org/download/
2. 运行安装程序
3. 安装完成后，Mosquitto会作为Windows服务运行

### 3.2 Linux安装

```bash
sudo apt-get update
sudo apt-get install mosquitto mosquitto-clients

sudo systemctl start mosquitto
sudo systemctl enable mosquitto
```

### 3.3 Docker部署

```bash
docker run -d --name mosquitto \
  -p 1883:1883 \
  -p 9001:9001 \
  -v /mosquitto/config:/mosquitto/config \
  -v /mosquitto/data:/mosquitto/data \
  -v /mosquitto/log:/mosquitto/log \
  eclipse-mosquitto
```

### 3.4 Docker Compose部署

```yaml
version: '3.8'
services:
  mosquitto:
    image: eclipse-mosquitto
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./config:/mosquitto/config
      - ./data:/mosquitto/data
      - ./log:/mosquitto/log
    restart: always
```

---

## 四、配置详解

### 4.1 基本配置文件

创建 `mosquitto.conf`：

```
listener 1883
allow_anonymous true

persistence true
persistence_location /mosquitto/data/

log_dest file /mosquitto/log/mosquitto.log
log_dest stdout
```

### 4.2 启用认证

```
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwd

persistence true
persistence_location /mosquitto/data/
```

创建用户密码文件：

```bash
mosquitto_passwd -c /mosquitto/config/passwd admin
```

### 4.3 启用TLS/SSL

```
listener 8883
cafile /mosquitto/certs/ca.crt
certfile /mosquitto/certs/server.crt
keyfile /mosquitto/certs/server.key
require_certificate false
```

### 4.4 WebSocket支持

```
listener 9001
protocol websockets
```

---

## 五、快速开始

### 5.1 命令行发布消息

```bash
mosquitto_pub -h localhost -t "test/topic" -m "Hello MQTT"
```

### 5.2 命令行订阅消息

```bash
mosquitto_sub -h localhost -t "test/topic"
```

### 5.3 带认证的发布

```bash
mosquitto_pub -h localhost -t "test/topic" -m "Hello" -u admin -P password
```

---

## 六、Python客户端开发

### 6.1 安装客户端库

```bash
pip install paho-mqtt
```

### 6.2 发布消息

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()
client.connect("localhost", 1883, 60)

client.publish("test/topic", "Hello from Python")

client.disconnect()
```

### 6.3 订阅消息

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("test/topic")

def on_message(client, userdata, msg):
    print(f"Topic: {msg.topic}")
    print(f"Message: {msg.payload.decode()}")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)

client.loop_forever()
```

### 6.4 带认证的连接

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()
client.username_pw_set("admin", "password")

client.connect("localhost", 1883, 60)
```

### 6.5 TLS连接

```python
import paho.mqtt.client as mqtt
import ssl

client = mqtt.Client()
client.tls_set(
    ca_certs="/path/to/ca.crt",
    cert_reqs=ssl.CERT_REQUIRED,
    tls_version=ssl.PROTOCOL_TLS
)

client.connect("localhost", 8883, 60)
```

---

## 七、实战案例

### 7.1 IoT传感器数据上报

**传感器端**：

```python
import paho.mqtt.client as mqtt
import random
import time
import json

client = mqtt.Client()
client.connect("localhost", 1883, 60)

while True:
    data = {
        "sensor_id": "sensor_001",
        "temperature": round(random.uniform(20, 30), 2),
        "humidity": round(random.uniform(40, 60), 2),
        "timestamp": time.time()
    }
    
    client.publish("sensors/data", json.dumps(data))
    print(f"Published: {data}")
    
    time.sleep(5)
```

**服务端**：

```python
import paho.mqtt.client as mqtt
import json

def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("sensors/data")

def on_message(client, userdata, msg):
    data = json.loads(msg.payload.decode())
    print(f"Received from {data['sensor_id']}:")
    print(f"  Temperature: {data['temperature']}°C")
    print(f"  Humidity: {data['humidity']}%")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)
client.loop_forever()
```

### 7.2 智能家居控制

**设备控制端**：

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()
client.connect("localhost", 1883, 60)

def turn_on_light(room):
    client.publish(f"home/{room}/light", "ON")
    print(f"Light turned ON in {room}")

def turn_off_light(room):
    client.publish(f"home/{room}/light", "OFF")
    print(f"Light turned OFF in {room}")

turn_on_light("living_room")
```

**设备端**：

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    client.subscribe("home/+/light")

def on_message(client, userdata, msg):
    topic = msg.topic
    payload = msg.payload.decode()
    
    room = topic.split('/')[1]
    
    if payload == "ON":
        print(f"Turning ON light in {room}")
    elif payload == "OFF":
        print(f"Turning OFF light in {room}")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)
client.loop_forever()
```

### 7.3 与AI应用集成

```python
import paho.mqtt.client as mqtt
from openai import OpenAI

client = mqtt.Client()
ai_client = OpenAI(api_key="your-api-key")

def on_connect(client, userdata, flags, rc):
    client.subscribe("ai/question")

def on_message(client, userdata, msg):
    question = msg.payload.decode()
    
    response = ai_client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "user", "content": question}
        ]
    )
    
    answer = response.choices[0].message.content
    client.publish("ai/answer", answer)
    print(f"Q: {question}")
    print(f"A: {answer}")

client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)
client.loop_forever()
```

---

## 八、与EMQX对比

| 对比项 | Mosquitto | EMQX |
|--------|-----------|------|
| 定位 | 轻量级 | 企业级 |
| 并发连接 | 万级 | 百万级 |
| 集群支持 | 有限 | 完善 |
| 管理界面 | 无 | 有 |
| 插件生态 | 有限 | 丰富 |
| 适用场景 | 小型项目 | 大型项目 |

---

## 九、学习资源

- [Mosquitto官网](https://mosquitto.org/)
- [Mosquitto文档](https://mosquitto.org/documentation/)
- [Paho MQTT Python](https://www.eclipse.org/paho/python.html)
- [MQTT协议规范](https://mqtt.org/mqtt-specification/)

---

[返回目录](../README.md) | [下一篇 →](02-EMQX部署详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
