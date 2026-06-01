# MQTT通信协议

> **MQTT通信协议**：物联网消息传输协议

> **官方文档**：[MQTT官网](https://mqtt.org/) · [MQTT 5.0规范](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html)
> **GitHub**：[Eclipse Paho](https://github.com/eclipse/paho.mqtt.python) · [EMQX](https://github.com/emqx/emqx) · [Mosquitto](https://github.com/eclipse/mosquitto)
> **最新版本**：MQTT 5.0（协议）· paho-mqtt v2.1.0 · EMQX v6.2.0 · Mosquitto v2.1.0
> **GitHub Stars**：EMQX 15k+ · Mosquitto 9k+ · paho-mqtt 2k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- `paho-mqtt` 库已于2024年被Eclipse基金会归档停止维护，推荐使用 `aiomqtt` 作为异步替代
- MQTT 5.0 相比 MQTT 3.1.1 新增了共享订阅、消息过期、主题别名等特性
- EMQX v6.x 配置方式与 v5.x 有较大变化，请参考[迁移指南](https://www.emqx.io/docs/zh/latest/changes/)

📌 **版本要求**：
- Python >= 3.8
- paho-mqtt >= 2.0.0（如使用）
- MQTT Broker 支持 MQTT 3.1.1 或 5.0

---

## 一、MQTT是什么

### 1.1 定义

MQTT（Message Queuing Telemetry Transport）是一种轻量级的发布/订阅消息传输协议，专为物联网设备设计，具有低带宽、低功耗、高可靠的特点。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 轻量级 | 协议头部最小2字节 |
| 发布/订阅 | 解耦消息发布者和订阅者 |
| 可靠传输 | 支持QoS服务质量等级 |
| 持久会话 | 支持离线消息 |

### 1.3 适用场景

- 物联网设备通信
- 移动应用推送
- 实时数据传输
- 传感器数据上报

---

## 二、协议原理

### 2.1 发布/订阅模式

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│  Publisher  │ ──────> │    Broker   │ ──────> │ Subscriber  │
│  (发布者)   │         │  (消息代理)  │         │  (订阅者)   │
└─────────────┘         └─────────────┘         └─────────────┘
                              │
                              │ Topic (主题)
                              ▼
                        ┌─────────────┐
                        │  Message    │
                        │  (消息)     │
                        └─────────────┘
```

### 2.2 核心概念

| 概念 | 说明 |
|------|------|
| Broker | 消息代理服务器 |
| Topic | 消息主题，消息路由依据 |
| Publisher | 消息发布者 |
| Subscriber | 消息订阅者 |
| QoS | 服务质量等级 |

### 2.3 QoS等级

| QoS等级 | 说明 | 适用场景 |
|---------|------|----------|
| QoS 0 | 最多一次，不保证送达 | 传感器数据 |
| QoS 1 | 至少一次，保证送达 | 一般消息 |
| QoS 2 | 恰好一次，保证不重复 | 重要消息 |

---

## 三、主流Broker

### 3.1 产品对比

| 产品 | 特点 | 价格 | 推荐指数 |
|------|------|------|----------|
| EMQX（开源） | 高性能、企业级 | 开源免费 | ★★★★★ |
| Mosquitto（开源） | 轻量级、易部署 | 开源免费 | ★★★★★ |
| HiveMQ | 企业级、高可用 | 商业服务 | ★★★★☆ |

### 3.2 EMQX（开源）详解

**是什么**：EMQX是开源的高性能MQTT消息服务器，支持百万级设备连接。

**特点**：

| 特点 | 说明 |
|------|------|
| 高性能 | 支持百万级并发连接 |
| 开源免费 | 完全开源，可商用 |
| 协议支持 | MQTT 5.0、MQTT-SN |
| 易扩展 | 支持插件扩展 |

**安装部署**：

```bash
# Docker部署
docker run -d --name emqx \
  -p 1883:1883 \
  -p 8083:8083 \
  -p 8084:8084 \
  -p 8883:8883 \
  -p 18083:18083 \
  emqx/emqx:latest
```

**管理界面**：http://localhost:18083

**官方文档**：https://www.emqx.io/docs/

### 3.3 Mosquitto（开源）详解

**是什么**：Mosquitto是轻量级的开源MQTT Broker，适合小型项目和开发测试。

**特点**：

| 特点 | 说明 |
|------|------|
| 轻量级 | 资源占用低 |
| 易部署 | 安装配置简单 |
| 开源免费 | Eclipse开源项目 |

**安装部署**：

```bash
# Ubuntu/Debian
sudo apt-get install mosquitto mosquitto-clients

# 启动服务
sudo systemctl start mosquitto
```

**官方文档**：https://mosquitto.org/

---

## 四、客户端开发

### 4.1 Python客户端

**安装**：

```bash
pip install paho-mqtt
```

> ⚠️ **注意**：`paho-mqtt` 已于2024年被Eclipse基金会归档停止维护。推荐迁移到 `paho-mqtt` v2.x（仍可用但不再更新）或 `aiomqtt`（基于 `gmqtt` 的异步替代）。下方示例仍使用 `paho-mqtt`，但请注意此库未来可能不再接收安全更新。

**发布消息**：

```python
import paho.mqtt.client as mqtt

client = mqtt.Client()
client.connect("localhost", 1883, 60)

# 发布消息
client.publish("sensor/temperature", "25.5")
```

**订阅消息**：

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    print(f"Connected with result code {rc}")
    client.subscribe("sensor/#")

def on_message(client, userdata, msg):
    print(f"Topic: {msg.topic}, Message: {msg.payload.decode()}")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)
client.loop_forever()
```

### 4.2 Topic设计规范

| 规范 | 示例 | 说明 |
|------|------|------|
| 层级分隔 | sensor/temperature | 使用/分隔层级 |
| 通配符+ | sensor/+ | 匹配单层 |
| 通配符# | sensor/# | 匹配多层 |
| 避免中文 | sensor/temp | 使用英文 |

### 4.3 消息格式

**JSON格式（推荐）**：

```json
{
    "device_id": "sensor_001",
    "timestamp": 1617181723,
    "temperature": 25.5,
    "humidity": 60
}
```

---

## 五、实战案例

### 5.1 温湿度传感器数据上报

**场景**：温湿度传感器定时上报数据到云平台

**架构**：
```
传感器 → MQTT客户端 → Broker → 云平台
```

**代码示例**：

```python
import paho.mqtt.client as mqtt
import json
import time
import random

client = mqtt.Client()
client.connect("broker.emqx.io", 1883, 60)

while True:
    data = {
        "device_id": "sensor_001",
        "temperature": round(random.uniform(20, 30), 1),
        "humidity": round(random.uniform(40, 60), 1),
        "timestamp": int(time.time())
    }
    
    client.publish("sensor/environment", json.dumps(data))
    print(f"Published: {data}")
    
    time.sleep(5)
```

### 5.2 远程设备控制

**场景**：通过MQTT下发控制指令

**控制端代码**：

```python
import paho.mqtt.client as mqtt
import json

client = mqtt.Client()
client.connect("broker.emqx.io", 1883, 60)

# 下发控制指令
command = {
    "device_id": "light_001",
    "action": "turn_on",
    "brightness": 80
}

client.publish("device/control", json.dumps(command))
```

**设备端代码**：

```python
import paho.mqtt.client as mqtt
import json

def on_message(client, userdata, msg):
    command = json.loads(msg.payload)
    print(f"Received command: {command}")
    
    # 执行控制动作
    if command["action"] == "turn_on":
        print(f"Turning on light with brightness {command['brightness']}")

client = mqtt.Client()
client.on_message = on_message
client.connect("broker.emqx.io", 1883, 60)
client.subscribe("device/control")
client.loop_forever()
```

---

## 六、学习资源

### 6.1 官方文档

| 资源 | 链接 |
|------|------|
| MQTT官网 | https://mqtt.org/ |
| MQTT规范 | https://mqtt.org/mqtt-specification/ |
| EMQX文档 | https://www.emqx.io/docs/ |
| Mosquitto文档 | https://mosquitto.org/man/ |

### 6.2 学习路径

1. **第一步**：理解MQTT协议原理
2. **第二步**：部署MQTT Broker（EMQX或Mosquitto）
3. **第三步**：开发MQTT客户端
4. **第四步**：实践设备数据上报
5. **第五步**：实践远程设备控制

---

[← 上一篇](01-物联网基础概念.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
