# EMQX部署详解

> **EMQX部署详解**：企业级MQTT Broker

> **官方文档**：[EMQX官网](https://www.emqx.io/) · [EMQX文档](https://www.emqx.io/docs/)
> **GitHub**：[emqx/emqx](https://github.com/emqx/emqx)
> **最新版本**：v6.2.0（2026-04发布）
> **GitHub Stars**：15k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- EMQX v6.x 配置方式与 v5.x 有较大变化，建议参考[迁移指南](https://www.emqx.io/docs/zh/latest/changes/)
- EMQX 6.2 新增了原生 Agent 发现和治理功能，支持 AI 和 IoT 系统集成
- Dashboard 默认密码已从 `public` 改为随机生成，首次登录需查看日志获取
- API 接口在 v6.x 中有所调整，请参考[API文档](https://www.emqx.io/docs/zh/latest/admin/api.html)

📌 **版本要求**：
- Docker >= 20.10
- EMQX >= 5.0（推荐 6.2.0+）
- Python >= 3.8（如使用Python客户端）
- paho-mqtt >= 2.0.0（如使用Python客户端）

EMQX（开源）是开源的企业级MQTT消息代理，支持大规模设备连接，是构建物联网应用的核心组件。

---

## 一、是什么

EMQX（开源）是开源的企业级MQTT消息代理，专为物联网设计，支持百万级设备连接，提供高性能、高可用的消息服务。

### 应用场景

| 场景 | 说明 |
|------|------|
| 智能家居 | 智能设备通信 |
| 工业物联网 | 设备监控和数据采集 |
| 车联网 | 车辆数据上报和控制 |
| 智慧城市 | 城市设备互联 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 高性能 | 支持百万级并发连接 |
| 高可用 | 支持集群部署 |
| 协议支持 | MQTT 3.1、3.1.1、5.0 |
| 开源免费 | 完全开源，可商用 |
| 管理界面 | 内置Dashboard |
| 规则引擎 | 支持数据流转 |

---

## 三、安装部署

### 3.1 Docker部署

```bash
docker run -d \
  --name emqx \
  -p 1883:1883 \
  -p 8083:8083 \
  -p 8084:8084 \
  -p 8883:8883 \
  -p 18083:18083 \
  emqx/emqx:latest
```

### 3.2 Docker Compose部署

```yaml
version: '3.8'
services:
  emqx:
    image: emqx/emqx:latest
    ports:
      - "1883:1883"
      - "8083:8083"
      - "8084:8084"
      - "8883:8883"
      - "18083:18083"
    environment:
      - EMQX_NAME=emqx
      - EMQX_HOST=0.0.0.0
    volumes:
      - emqx_data:/opt/emqx/data
      - emqx_log:/opt/emqx/log
    restart: always

volumes:
  emqx_data:
  emqx_log:
```

### 3.3 访问管理界面

部署后访问 http://localhost:18083

默认账号：admin / public

---

## 四、快速开始

### 4.1 端口说明

| 端口 | 说明 |
|------|------|
| 1883 | MQTT TCP端口 |
| 8083 | WebSocket端口 |
| 8084 | WebSocket SSL端口 |
| 8883 | MQTT SSL端口 |
| 18083 | Dashboard端口 |

### 4.2 Python客户端连接

```python
import paho.mqtt.client as mqtt

def on_connect(client, userdata, flags, rc):
    print(f"连接成功，返回码: {rc}")
    client.subscribe("test/topic")

def on_message(client, userdata, msg):
    print(f"收到消息: {msg.topic} - {msg.payload.decode()}")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)

client.loop_start()

client.publish("test/topic", "Hello EMQX")

import time
time.sleep(2)

client.loop_stop()
```

### 4.3 认证配置

**用户名密码认证**：

1. 登录Dashboard
2. 进入"认证" → "认证管理"
3. 创建认证器，选择"Password-Based"
4. 添加用户

**代码创建用户**：

```python
import requests

url = "http://localhost:18083/api/v5/authentication/password_based:built_in_database/users"
headers = {
    "Content-Type": "application/json"
}
auth = ("admin", "public")

data = {
    "user_id": "user1",
    "password": "password123",
    "is_superuser": False
}

response = requests.post(url, json=data, headers=headers, auth=auth)
print(response.json())
```

---

## 五、核心功能详解

### 5.1 ACL权限控制

```python
import requests

url = "http://localhost:18083/api/v5/acl"
auth = ("admin", "public")

data = {
    "clientid": "client1",
    "topic": "test/#",
    "action": "pubsub",
    "access": "allow"
}

response = requests.post(url, json=data, auth=auth)
print(response.json())
```

### 5.2 规则引擎

**数据转发到Web服务**：

```python
import requests

url = "http://localhost:18083/api/v5/rules"
auth = ("admin", "public")

data = {
    "enable": True,
    "sql": "SELECT * FROM \"test/#\"",
    "actions": [
        {
            "name": "webhook",
            "params": {
                "url": "http://localhost:8000/webhook",
                "method": "POST"
            }
        }
    ]
}

response = requests.post(url, json=data, auth=auth)
print(response.json())
```

### 5.3 WebSocket连接

```javascript
const client = new Paho.MQTT.Client("localhost", 8083, "client_id");

client.onConnectionLost = function(responseObject) {
    console.log("连接断开: " + responseObject.errorMessage);
};

client.onMessageArrived = function(message) {
    console.log("收到消息: " + message.payloadString);
};

client.connect({
    onSuccess: function() {
        console.log("连接成功");
        client.subscribe("test/topic");
        client.send("test/topic", "Hello from WebSocket");
    }
});
```

### 5.4 集群部署

```yaml
version: '3.8'
services:
  emqx1:
    image: emqx/emqx:latest
    environment:
      - EMQX_NAME=emqx1
      - EMQX_HOST=0.0.0.0
      - EMQX_CLUSTER__DISCOVERY_STRATEGY=static
      - EMQX_CLUSTER__STATIC__SEEDS=[emqx1,emqx2]
    ports:
      - "1883:1883"
      - "18083:18083"

  emqx2:
    image: emqx/emqx:latest
    environment:
      - EMQX_NAME=emqx2
      - EMQX_HOST=0.0.0.0
      - EMQX_CLUSTER__DISCOVERY_STRATEGY=static
      - EMQX_CLUSTER__STATIC__SEEDS=[emqx1,emqx2]
```

### 5.5 TLS/SSL配置

```bash
docker run -d \
  --name emqx \
  -p 8883:8883 \
  -v /path/to/certs:/opt/emqx/etc/certs \
  -e EMQX_LISTENERS__SSL__DEFAULT__ENABLE=true \
  -e EMQX_LISTENERS__SSL__DEFAULT__CERTFILE=/opt/emqx/etc/certs/server.crt \
  -e EMQX_LISTENERS__SSL__DEFAULT__KEYFILE=/opt/emqx/etc/certs/server.key \
  emqx/emqx:latest
```

---

## 六、监控与管理

### 6.1 API管理

```python
import requests

base_url = "http://localhost:18083/api/v5"
auth = ("admin", "public")

response = requests.get(f"{base_url}/brokers", auth=auth)
print(response.json())

response = requests.get(f"{base_url}/clients", auth=auth)
print(f"连接数: {len(response.json()['data'])}")

response = requests.get(f"{base_url}/metrics", auth=auth)
print(response.json())
```

### 6.2 告警配置

在Dashboard中配置告警规则：
1. 进入"告警" → "告警管理"
2. 创建告警规则
3. 配置通知方式（邮件、Webhook等）

---

## 七、与Mosquitto对比

| 对比项 | EMQX | Mosquitto |
|--------|------|-----------|
| 定位 | 企业级 | 轻量级 |
| 并发连接 | 百万级 | 万级 |
| 集群支持 | 完善 | 有限 |
| 管理界面 | 有 | 无 |
| 规则引擎 | 有 | 无 |
| 适用场景 | 大型项目 | 小型项目 |

---

## 八、学习资源

- [EMQX官网](https://www.emqx.io/)
- [EMQX文档](https://www.emqx.io/docs/)
- [EMQX GitHub](https://github.com/emqx/emqx)
- [MQTT协议](https://mqtt.org/)

---

[← 上一篇](01-Mosquitto部署.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
