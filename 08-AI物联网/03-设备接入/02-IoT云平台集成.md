# IoT云平台集成

> **IoT云平台集成**：设备接入与云端管理

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、IoT云平台是什么

### 1.1 定义

IoT云平台是提供设备接入、管理、数据存储、远程控制等能力的云端服务，是AIoT应用的核心基础设施。

### 1.2 核心功能

| 功能 | 说明 |
|------|------|
| 设备接入 | 支持多种协议接入 |
| 设备管理 | 设备注册、状态监控 |
| 数据存储 | 设备数据持久化 |
| 规则引擎 | 数据处理和转发 |
| 远程控制 | 设备指令下发 |

### 1.3 适用场景

- 智能家居
- 工业物联网
- 智慧城市
- 智慧农业

---

## 二、主流平台

### 2.1 平台对比

| 平台 | 提供商 | 特点 | 推荐指数 |
|------|--------|------|----------|
| 阿里云IoT | 阿里云 | 国内主流、生态完善 | ★★★★★ |
| 华为云IoT | 华为云 | 企业级、安全可靠 | ★★★★★ |
| AWS IoT | AWS | 全球化、功能强大 | ★★★★☆ |
| Azure IoT | Microsoft | 企业级、集成度高 | ★★★★☆ |
| 腾讯云IoT | 腾讯云 | 国内服务、易上手 | ★★★★☆ |

### 2.2 阿里云IoT详解

**是什么**：阿里云IoT平台提供设备接入、管理、数据分析等一站式物联网服务。

**核心功能**：

| 功能 | 说明 |
|------|------|
| 设备接入 | 支持MQTT、CoAP、HTTP等协议 |
| 设备管理 | 设备注册、状态监控、固件升级 |
| 数据处理 | 数据存储、规则引擎、数据分析 |
| 远程控制 | 设备指令下发、OTA升级 |

**官方文档**：https://iot.aliyun.com/

### 2.3 华为云IoT详解

**是什么**：华为云IoT平台提供海量设备连接、管理、数据采集和分析能力。

**核心功能**：

| 功能 | 说明 |
|------|------|
| 设备接入 | 支持MQTT、CoAP、LwM2M等协议 |
| 设备管理 | 设备影子、属性管理 |
| 数据分析 | 数据流转、时序数据存储 |
| 边云协同 | 边缘计算集成 |

**官方文档**：https://www.huaweicloud.com/product/iot.html

---

## 三、设备接入

### 3.1 接入流程

```
1. 创建产品 → 2. 定义物模型 → 3. 注册设备 → 4. 设备连接 → 5. 数据上报
```

### 3.2 阿里云IoT设备接入

**创建产品**：
1. 登录阿里云IoT控制台
2. 创建产品，选择设备类型
3. 定义物模型（属性、事件、服务）

**设备连接**：

```python
import paho.mqtt.client as mqtt
import time
import hmac
import hashlib

# 设备信息
product_key = "your_product_key"
device_name = "your_device_name"
device_secret = "your_device_secret"

# 计算签名
timestamp = str(int(time.time()))
sign_content = f"clientId{device_name}deviceName{device_name}productKey{product_key}timestamp{timestamp}"
sign = hmac.new(device_secret.encode(), sign_content.encode(), hashlib.sha256).hexdigest()

# MQTT连接
client_id = f"{device_name}|securemode=3,signmethod=hmacsha256,timestamp={timestamp}|"
username = f"{device_name}&{product_key}"
password = sign

broker = f"{product_key}.iot-as-mqtt.cn-shanghai.aliyuncs.com"
port = 1883

client = mqtt.Client(client_id)
client.username_pw_set(username, password)
client.connect(broker, port, 60)
```

### 3.3 数据上报

**属性上报**：

```python
import json

topic = f"/sys/{product_key}/{device_name}/thing/event/property/post"

payload = {
    "id": "123",
    "version": "1.0",
    "params": {
        "temperature": 25.5,
        "humidity": 60.2
    }
}

client.publish(topic, json.dumps(payload))
```

### 3.4 远程控制

**订阅控制指令**：

```python
def on_message(client, userdata, msg):
    print(f"Received: {msg.payload.decode()}")
    # 解析并执行控制指令

client.on_message = on_message
client.subscribe(f"/sys/{product_key}/{device_name}/thing/service/property/set")
```

---

## 四、规则引擎

### 4.1 是什么

规则引擎是IoT平台的数据处理中心，支持数据过滤、转换、转发等功能。

### 4.2 常见规则

| 规则类型 | 说明 |
|----------|------|
| 数据过滤 | 筛选符合条件的数据 |
| 数据转换 | 格式转换、字段映射 |
| 数据转发 | 转发到其他服务 |

### 4.3 SQL示例

```sql
SELECT 
    deviceName() as deviceName,
    timestamp() as timestamp,
    temperature,
    humidity
FROM "/productKey/+/thing/event/property/post"
WHERE temperature > 30
```

---

## 五、数据分析

### 5.1 时序数据存储

IoT平台通常提供时序数据库存储设备数据：

| 存储 | 说明 |
|------|------|
| 实时数据 | 最近数据，快速查询 |
| 历史数据 | 长期存储，趋势分析 |
| 归档数据 | 冷数据归档 |

### 5.2 数据可视化

**常见可视化工具**：

| 工具 | 说明 |
|------|------|
| Grafana | 开源可视化平台 |
| DataV | 阿里云数据可视化 |
| Tableau | 商业BI工具 |

---

## 六、实战案例

### 6.1 智能温控系统

**场景**：温度超过阈值自动开启空调

**架构**：
```
温度传感器 → IoT平台 → 规则引擎 → 空调控制
```

**规则引擎配置**：

```sql
SELECT 
    deviceName() as deviceName,
    temperature
FROM "/productKey/+/thing/event/property/post"
WHERE temperature > 28
```

**动作**：调用空调控制API

### 6.2 设备监控系统

**场景**：实时监控设备状态，异常告警

**功能**：
- 设备在线状态监控
- 数据异常检测
- 告警通知

---

## 七、学习资源

### 7.1 官方文档

| 资源 | 链接 |
|------|------|
| 阿里云IoT | https://iot.aliyun.com/ |
| 华为云IoT | https://www.huaweicloud.com/product/iot.html |
| AWS IoT | https://aws.amazon.com/iot/ |
| Azure IoT | https://azure.microsoft.com/services/iot-hub/ |

### 7.2 学习路径

1. **第一步**：了解IoT云平台功能
2. **第二步**：创建产品和设备
3. **第三步**：实现设备接入和数据上报
4. **第四步**：配置规则引擎
5. **第五步**：实现远程控制

---

[← 上一篇](01-传感器与数据采集.md) | [返回目录](../README.md) | [下一篇 →](03-IoT协议详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
