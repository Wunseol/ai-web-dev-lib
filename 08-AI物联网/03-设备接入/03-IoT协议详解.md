# IoT协议详解

> **IoT协议详解**：MQTT、CoAP、HTTP等物联网通信协议

> **官方文档**：[MQTT v5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/) · [CoAP RFC7252](https://datatracker.ietf.org/doc/html/rfc7252) · [HTTP/2](https://httpwg.org/specs/rfc9113.html)
> **文档版本**：v1.0
> **更新时间**：2026-05-06

📌 **版本要求**：
- Python >= 3.8
- paho-mqtt >= 1.6.0（MQTT客户端）
- aiocoap >= 0.4.0（CoAP客户端）
- requests >= 2.28.0（HTTP客户端）

---

## 一、IoT协议概览

### 1.1 协议分类

| 类别 | 协议 | 特点 | 适用场景 |
|------|------|------|----------|
| 消息队列 | MQTT | 轻量、发布订阅 | 传感器数据上报 |
| 受限应用 | CoAP | 超轻量、RESTful | 资源受限设备 |
| 通用 | HTTP/HTTPS | 通用、丰富生态 | 设备管理、API调用 |
| 流数据 | WebSocket | 全双工、实时 | 实时监控 |
| 近场 | BLE / Zigbee | 低功耗、短距离 | 智能家居 |

### 1.2 协议选择决策

```
设备资源是否受限？
├── 是 → 需要实时推送？
│   ├── 是 → MQTT
│   └── 否 → CoAP
└── 否 → 需要双向通信？
    ├── 是 → WebSocket
    └── 否 → HTTP/HTTPS
```

---

## 二、MQTT协议

### 2.1 核心概念

| 概念 | 说明 |
|------|------|
| Broker | 消息代理服务器 |
| Publisher | 消息发布者 |
| Subscriber | 消息订阅者 |
| Topic | 消息主题（层级结构） |
| QoS | 服务质量等级 |

### 2.2 QoS等级

| QoS | 说明 | 适用场景 |
|-----|------|----------|
| 0 | 最多一次 | 传感器高频数据 |
| 1 | 至少一次 | 告警通知 |
| 2 | 恰好一次 | 关键指令 |

### 2.3 Topic设计

```
home/          ← 根主题
├── living/    ← 客厅
│   ├── temperature
│   ├── humidity
│   └── light
├── bedroom/   ← 卧室
│   ├── temperature
│   └── ac/control
└── alert/     ← 告警
    ├── fire
    └── intrusion
```

**通配符**：
- `+`：单层匹配，如 `home/+/temperature`
- `#`：多层匹配，如 `home/bedroom/#`

### 2.4 Python客户端

**发布消息**：

```python
import paho.mqtt.client as mqtt
import json
import time

client = mqtt.Client(client_id="sensor_001")
client.connect("broker.emqx.io", 1883, 60)

while True:
    payload = json.dumps({
        "device_id": "sensor_001",
        "timestamp": int(time.time()),
        "temperature": 25.5,
        "humidity": 60.2
    })
    client.publish("home/living/temperature", payload, qos=1)
    time.sleep(10)
```

**订阅消息**：

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    print(f"连接结果: {rc}")
    client.subscribe("home/+/temperature", qos=1)

def on_message(client, userdata, msg):
    print(f"主题: {msg.topic}")
    print(f"消息: {msg.payload.decode()}")

client = mqtt.Client(client_id="subscriber_001")
client.on_connect = on_connect
client.on_message = on_message
client.connect("broker.emqx.io", 1883, 60)

client.loop_forever()
```

### 2.5 MQTT v5.0新特性

| 特性 | 说明 |
|------|------|
| 共享订阅 | 负载均衡 |
| 消息过期 | 避免过期消息处理 |
| 主题别名 | 减少带宽 |
| 流控 | 限制消息速率 |
| 用户属性 | 自定义元数据 |

---

## 三、CoAP协议

### 3.1 核心概念

| 概念 | 说明 |
|------|------|
| Method | GET/POST/PUT/DELETE |
| URI | 资源标识 |
| Confirmable | 需要确认的消息 |
| Non-confirmable | 不需要确认的消息 |
| Observe | 资源观察（类似订阅） |

### 3.2 与HTTP对比

| 对比项 | CoAP | HTTP |
|--------|------|------|
| 传输层 | UDP | TCP |
| 头部大小 | 4字节 | 数百字节 |
| 方法 | GET/POST/PUT/DELETE | 相同 |
| 数据格式 | CBOR/JSON | JSON/XML |
| 适用设备 | 受限设备 | 通用设备 |

### 3.3 Python客户端

```python
import asyncio
import aiocoap

async def coap_get():
    protocol = await aiocoap.Context.create_client_context()
    request = aiocoap.Message(code=aiocoap.GET, uri="coap://localhost/sensors/temperature")
    response = await protocol.request(request).response
    print(f"响应: {response.payload.decode()}")

async def coap_observe():
    protocol = await aiocoap.Context.create_client_context()
    request = aiocoap.Message(code=aiocoap.GET, uri="coap://localhost/sensors/temperature", observe=0)
    observation = await protocol.request(request).observation
    async for response in observation:
        print(f"观察数据: {response.payload.decode()}")

asyncio.run(coap_get())
```

---

## 四、HTTP/HTTPS协议

### 4.1 IoT中的HTTP使用

| 场景 | 方法 | 说明 |
|------|------|------|
| 数据上报 | POST | 传感器数据批量上报 |
| 设备管理 | GET/PUT | 设备状态查询与配置 |
| 固件升级 | GET/POST | OTA固件下载与通知 |
| API集成 | 全部 | 与云平台API交互 |

### 4.2 Python客户端

```python
import requests
import json
import time

API_URL = "https://api.iot-platform.com/v1"

headers = {
    "Authorization": "Bearer your_token",
    "Content-Type": "application/json"
}

def report_data(device_id, data):
    payload = {
        "device_id": device_id,
        "timestamp": int(time.time()),
        "data": data
    }
    response = requests.post(
        f"{API_URL}/devices/{device_id}/data",
        json=payload,
        headers=headers
    )
    return response.json()

def get_device_status(device_id):
    response = requests.get(
        f"{API_URL}/devices/{device_id}/status",
        headers=headers
    )
    return response.json()
```

### 4.3 SSE（Server-Sent Events）

```python
import sseclient
import requests

response = requests.get(
    f"{API_URL}/devices/sensor_001/events",
    headers=headers,
    stream=True
)

client = sseclient.SSEClient(response)
for event in client.events():
    print(f"事件: {event.data}")
```

---

## 五、WebSocket协议

### 5.1 适用场景

- 实时监控仪表盘
- 远程设备控制
- 双向数据流

### 5.2 Python客户端

```python
import asyncio
import websockets
import json

async def websocket_client():
    uri = "ws://broker.example.com/ws"
    async with websockets.connect(uri) as ws:
        await ws.send(json.dumps({"action": "subscribe", "topic": "home/+/alert"}))
        while True:
            message = await ws.recv()
            data = json.loads(message)
            print(f"收到: {data}")

asyncio.run(websocket_client())
```

---

## 六、协议对比总结

| 对比项 | MQTT | CoAP | HTTP | WebSocket |
|--------|------|------|------|-----------|
| 传输层 | TCP | UDP | TCP | TCP |
| 模式 | 发布/订阅 | 请求/响应 | 请求/响应 | 全双工 |
| 头部开销 | 2字节 | 4字节 | 数百字节 | 2-14字节 |
| 实时性 | 高 | 中 | 低 | 高 |
| 功耗 | 低 | 极低 | 高 | 中 |
| 适用设备 | 中等 | 受限 | 通用 | 通用 |
| 安全性 | TLS | DTLS | TLS | TLS/WSS |

---

## 七、学习资源

- [MQTT v5.0规范](https://docs.oasis-open.org/mqtt/mqtt/v5.0/)
- [CoAP RFC7252](https://datatracker.ietf.org/doc/html/rfc7252)
- [Eclipse Paho文档](https://www.eclipse.org/paho/)
- [EMQX文档](https://www.emqx.io/docs/)

---

> **详细学习请参考**: [MQTT通信协议](../01-IoT基础/02-MQTT通信协议.md) · [Mosquitto部署](../04-通信部署/01-Mosquitto部署.md) · [EMQX部署详解](../04-通信部署/02-EMQX部署详解.md)

[← 上一篇](02-IoT云平台集成.md) | [返回目录](../README.md) | [下一篇 →](04-IoT数据采集与处理.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
