# LoRaWAN低功耗广域网

> **LoRaWAN低功耗广域网**：低功耗广域网协议，IoT远距离通信标准

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[LoRa Alliance](https://lora-alliance.org/)

---

## 一、LoRaWAN是什么

### 1.1 定义

LoRaWAN（Long Range Wide Area Network）是一种低功耗广域网（LPWAN）协议，构建在Semtech公司的LoRa调制技术之上，专为物联网设备远距离、低功耗通信设计。LoRaWAN 1.1规范定义了完整的网络架构和通信协议，支持Class A/B/C三种设备类别，实现城市级5km、郊区15km以上的通信覆盖，电池寿命可达10年。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 远距离通信 | 城市5km+，郊区15km+覆盖 |
| 低功耗 | 电池寿命可达10年 |
| 大容量 | 单网关支持数千设备 |
| 低成本 | 非授权频段，基础设施成本低 |
| 双向通信 | 支持上行和下行通信 |
| 自适应速率 | ADR自动优化传输参数 |
| 安全加密 | 端到端AES-128加密 |
| 标准化 | LoRa Alliance国际标准 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 智慧农业 | 土壤监测、灌溉控制、牲畜追踪 |
| 智慧城市 | 路灯控制、停车管理、环境监测 |
| 工业物联网 | 设备监控、资产追踪 |
| 智能建筑 | 能耗监测、空调控制 |
| 供应链 | 物流追踪、冷链监控 |
| 智能水务 | 水表抄读、管网监测 |

---

## 二、核心概念

### 2.1 LoRa调制

LoRa（Long Range）是Semtech开发的扩频调制技术，基于CSS（Chirp Spread Spectrum）调制方式。通过扩频因子（SF7~SF12）在传输距离和数据速率之间灵活权衡：SF7速率最高但距离短，SF12距离最远但速率最低。

| 扩频因子 | 数据速率 | 通信距离 | 抗干扰 |
|----------|----------|----------|--------|
| SF7 | 5.47 kbps | ~2km | 一般 |
| SF8 | 3.13 kbps | ~3km | 较好 |
| SF9 | 1.76 kbps | ~5km | 好 |
| SF10 | 0.98 kbps | ~7km | 很好 |
| SF11 | 0.54 kbps | ~10km | 极好 |
| SF12 | 0.29 kbps | ~15km | 极好 |

### 2.2 设备类别

LoRaWAN定义三种设备类别，满足不同应用场景的延迟和功耗需求。

| 类别 | 上行 | 下行 | 延迟 | 功耗 | 适用场景 |
|------|------|------|------|------|----------|
| Class A | 任意时刻 | 上行后两个接收窗口 | 最高 | 最低 | 传感器上报 |
| Class B | 任意时刻 | 固定时间信标窗口 | 中等 | 中等 | 需要定时下发 |
| Class C | 任意时刻 | 几乎随时 | 最低 | 最高 | 执行器控制 |

### 2.3 ADR（自适应数据速率）

ADR（Adaptive Data Rate）是LoRaWAN的核心优化机制。网络服务器根据设备上行信号质量（SNR），自动调整设备的扩频因子、发射功率和带宽，在保证通信可靠性的前提下最大化数据速率和电池寿命。

### 2.4 网关架构

```
┌─────────────────────────────────────────────────────────────────┐
│                     LoRaWAN 网络架构                             │
├─────────────────────────────────────────────────────────────────┤
│  终端设备（End Devices）                                         │
│  ├── Class A：传感器、水表                                       │
│  ├── Class B：定时控制设备                                       │
│  └── Class C：执行器、网关                                       │
├─────────────────────────────────────────────────────────────────┤
│  网关（Gateways）                                                │
│  ├── LoRa数据包转发                                              │
│  ├── 多通道并行接收                                              │
│  └── 通过IP回传连接网络服务器                                    │
├─────────────────────────────────────────────────────────────────┤
│  网络服务器（Network Server）                                    │
│  ├── 去重和ACK管理                                               │
│  ├── ADR速率控制                                                │
│  ├── MAC命令处理                                                │
│  └── 设备会话管理                                               │
├─────────────────────────────────────────────────────────────────┤
│  应用服务器（Application Server）                                │
│  ├── 应用数据解密                                                │
│  ├── 业务逻辑处理                                               │
│  └── 数据存储和API                                              │
├─────────────────────────────────────────────────────────────────┤
│  Join服务器（Join Server）                                       │
│  ├── OTAA入网认证                                               │
│  ├── 会话密钥生成                                               │
│  └── 根密钥管理                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、部署与使用

### 3.1 频段规划

| 地区 | 频段 | 信道数 | 最大功率 | 占空比 |
|------|------|--------|----------|--------|
| 欧盟 EU868 | 863-870MHz | 10+ | 25mW | 1% |
| 中国 CN470 | 470-510MHz | 96 | 50mW | 无限制 |
| 美国 US915 | 902-928MHz | 64+ | 1W | 无限制 |
| 澳大利亚 AU915 | 915-928MHz | 64+ | 1W | 无限制 |
| 亚洲 AS923 | 923MHz | 8+ | 25mW | 1% |

### 3.2 网关部署

```bash
# 使用Semtech UDP Packet Forwarder
git clone https://github.com/Lora-net/packet_forwarder.git
cd packet_forwarder/lora_pkt_fwd

# 编辑配置文件
cp global_conf.json.sx1250.EU868 global_conf.json

# 修改网关ID和服务器地址
# "gateway_ID": "AA555A0000000000"
# "server_address": "your-network-server.com"
# "serv_port_up": 1700
# "serv_port_down": 1700

# 启动网关
./lora_pkt_fwd
```

### 3.3 ChirpStack网络服务器部署

```bash
# Docker Compose部署
cat > docker-compose.yml << 'EOF'
version: "3"
services:
  chirpstack:
    image: chirpstack/chirpstack:4
    ports:
      - "8080:8080"
    volumes:
      - ./configuration/chirpstack:/etc/chirpstack
    depends_on:
      - postgresql
      - redis
      - mosquitto

  postgresql:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: chirpstack
      POSTGRES_DB: chirpstack
    volumes:
      - postgresql:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redis:/data

  mosquitto:
    image: eclipse-mosquitto:2
    volumes:
      - ./configuration/mosquitto:/mosquitto/config

volumes:
  postgresql:
  redis:
EOF

docker compose up -d
```

### 3.4 Python设备模拟

```python
import struct
import socket
import time

GATEWAY_IP = "127.0.0.1"
GATEWAY_PORT = 1700

def create_uplink_data(dev_addr, fcnt, payload):
    mhdr = 0x40
    fctrl = 0x80
    fport = 1

    phypayload = struct.pack(
        ">BLBB",
        mhdr,
        dev_addr,
        fctrl,
        fcnt,
    )
    phypayload += struct.pack("B", fport)
    phypayload += payload.encode("utf-8")

    return phypayload

dev_addr = 0x260B8A7E
fcnt = 0

while True:
    payload = f"temp:{20 + fcnt % 10}.5"
    data = create_uplink_data(dev_addr, fcnt, payload)
    print(f"发送上行数据: {payload}, FCnt: {fcnt}")

    fcnt += 1
    time.sleep(60)
```

### 3.5 MQTT数据订阅

```python
import paho.mqtt.client as mqtt
import json

def on_connect(client, userdata, flags, rc):
    print(f"已连接，返回码: {rc}")
    client.subscribe("application/+/device/+/event/up")

def on_message(client, userdata, msg):
    data = json.loads(msg.payload)
    device_name = data.get("deviceInfo", {}).get("deviceName", "unknown")
    payload = data.get("data", {})
    print(f"设备: {device_name}")
    print(f"数据: {payload}")
    print("---")

client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

client.connect("localhost", 1883, 60)
client.loop_forever()
```

---

## 四、与NB-IoT对比

| 维度 | LoRaWAN | NB-IoT |
|------|---------|--------|
| 频谱 | 非授权频段 | 授权频段（运营商） |
| 部署方 | 企业/社区自建 | 运营商部署 |
| 通信距离 | 5-15km | 1-10km |
| 数据速率 | 0.3-50 kbps | 0.1-100 kbps |
| 电池寿命 | 10年+ | 5-10年 |
| 设备成本 | 低（$2-5） | 中（$5-10） |
| 运营成本 | 自建无月租 | 运营商月租 |
| 网络覆盖 | 自建覆盖 | 运营商覆盖 |
| 移动性 | 有限支持 | 支持切换 |
| 实时性 | Class A延迟高 | 较好 |
| 安全性 | AES-128 | LTE安全体系 |
| 适用场景 | 私有网络、农业 | 运营商覆盖区域 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 智慧农业 | LoRaWAN Class A | 远距离、低功耗、自建网络 |
| 城市环境监测 | LoRaWAN / NB-IoT | 均可，看覆盖情况 |
| 智能水表 | LoRaWAN Class A | 低频上报，电池寿命长 |
| 资产追踪 | NB-IoT | 需要移动性和运营商覆盖 |
| 工业监控 | LoRaWAN Class B/C | 私有网络，数据安全 |
| 智能停车 | LoRaWAN | 地下车库覆盖好 |
| 冷链物流 | NB-IoT | 需要跨区域运营商覆盖 |
| 智能路灯 | LoRaWAN Class C | 需要下行控制 |

---

## 六、学习资源

- [LoRa Alliance官网](https://lora-alliance.org/)
- [LoRaWAN规范1.1](https://lora-alliance.org/resource_hub/lorawan-specification-v1-1/)
- [ChirpStack开源网络服务器](https://www.chirpstack.io/)
- [Semtech LoRa开发者资源](https://www.semtech.com/lora)
- [The Things Network](https://www.thethingsnetwork.org/)
- [LoRaWAN中文社区](https://lorawancn.com/)

---

[← 上一篇](03-Matter智能家居协议.md) | [返回目录](../README.md)
