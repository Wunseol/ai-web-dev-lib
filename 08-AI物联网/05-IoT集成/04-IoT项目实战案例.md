# IoT项目实战案例

> **IoT项目实战案例**：智能家居与工业IoT完整项目案例

> **文档版本**：v1.0
> **更新时间**：2026-05-06

---

## 一、智能家居系统

### 1.1 项目概述

| 项目 | 说明 |
|------|------|
| 目标 | 构建AI驱动的智能家居系统 |
| 设备 | 温湿度传感器、光照传感器、智能插座、摄像头 |
| 通信 | MQTT + WiFi |
| AI能力 | 语音控制、行为预测、异常告警 |

### 1.2 系统架构

```
传感器节点(ESP32) → MQTT Broker(EMQX) → 边缘网关(树莓派) → 云平台
                                              ↓
                                        AI推理引擎
                                        (语音/行为)
```

### 1.3 硬件清单

| 设备 | 型号 | 数量 | 用途 |
|------|------|------|------|
| 边缘网关 | 树莓派5 | 1 | MQTT Broker + AI推理 |
| 温湿度传感器 | ESP32-S3 + DHT22 | 3 | 各房间环境监测 |
| 光照传感器 | ESP32-S3 + BH1750 | 2 | 客厅/卧室光照 |
| 智能插座 | ESP32-S3 + 继电器 | 4 | 灯光/空调控制 |
| 摄像头 | USB摄像头 | 1 | 安防监控 |

### 1.4 传感器端代码（ESP32）

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

#define DHT_PIN 4
#define DHT_TYPE DHT22

const char* ssid = "home_wifi";
const char* password = "wifi_password";
const char* mqtt_server = "192.168.1.100";
const int mqtt_port = 1883;

DHT dht(DHT_PIN, DHT_TYPE);
WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
    Serial.begin(115200);
    dht.begin();
    
    WiFi.begin(ssid, password);
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
    }
    
    client.setServer(mqtt_server, mqtt_port);
    client.setCallback(callback);
}

void callback(char* topic, byte* payload, unsigned int length) {
    String message;
    for (int i = 0; i < length; i++) {
        message += (char)payload[i];
    }
    
    if (String(topic) == "home/living/light/control") {
        if (message == "ON") {
            digitalWrite(RELAY_PIN, HIGH);
        } else {
            digitalWrite(RELAY_PIN, LOW);
        }
    }
}

void loop() {
    if (!client.connected()) {
        reconnect();
    }
    client.loop();
    
    float humidity = dht.readHumidity();
    float temperature = dht.readTemperature();
    
    if (!isnan(humidity) && !isnan(temperature)) {
        char payload[100];
        sprintf(payload, "{\"temperature\":%.1f,\"humidity\":%.1f}", temperature, humidity);
        client.publish("home/living/environment", payload);
    }
    
    delay(10000);
}

void reconnect() {
    while (!client.connected()) {
        if (client.connect("esp32_living")) {
            client.subscribe("home/living/light/control");
        } else {
            delay(5000);
        }
    }
}
```

### 1.5 边缘网关代码（树莓派）

```python
import paho.mqtt.client as mqtt
import json
import time
from datetime import datetime

class SmartHomeController:
    def __init__(self):
        self.client = mqtt.Client(client_id="home_gateway")
        self.client.on_connect = self.on_connect
        self.client.on_message = self.on_message
        self.rules = {
            "night_mode": {"start": 22, "end": 6, "light_level": "dim"},
            "away_mode": {"temperature_threshold": 15, "alert": True}
        }
        self.mode = "normal"

    def on_connect(self, client, userdata, flags, rc):
        print(f"连接结果: {rc}")
        client.subscribe("home/#")

    def on_message(self, client, userdata, msg):
        try:
            data = json.loads(msg.payload.decode())
            self.process_message(msg.topic, data)
        except Exception as e:
            print(f"处理错误: {e}")

    def process_message(self, topic, data):
        if "environment" in topic:
            self.handle_environment(topic, data)
        elif "alert" in topic:
            self.handle_alert(topic, data)

    def handle_environment(self, topic, data):
        temp = data.get("temperature", 0)
        humidity = data.get("humidity", 0)
        
        if temp > 30:
            self.client.publish("home/living/ac/control", "ON")
        elif temp < 18:
            self.client.publish("home/living/ac/control", "OFF")
        
        if humidity > 80:
            self.client.publish("home/living/dehumidifier/control", "ON")

    def handle_alert(self, topic, data):
        alert_type = data.get("type")
        if alert_type == "intrusion":
            self.send_notification("检测到入侵!", data)
        elif alert_type == "fire":
            self.send_notification("火灾警报!", data)

    def send_notification(self, message, data):
        print(f"[通知] {message} - {data}")

    def start(self):
        self.client.connect("localhost", 1883, 60)
        self.client.loop_forever()

controller = SmartHomeController()
controller.start()
```

---

## 二、工业IoT预测性维护

### 2.1 项目概述

| 项目 | 说明 |
|------|------|
| 目标 | 工业设备故障预测与预警 |
| 设备 | 振动传感器、温度传感器、电流传感器 |
| 通信 | MQTT + 工业以太网 |
| AI能力 | 异常检测、故障预测、RUL估计 |

### 2.2 系统架构

```
工业设备 → 传感器阵列 → PLC/边缘网关 → MQTT → 流处理 → AI模型 → 告警
                                                          ↓
                                                      维护工单系统
```

### 2.3 数据采集

```python
import paho.mqtt.client as mqtt
import json
import time
import numpy as np
from collections import deque

class IndustrialDataCollector:
    def __init__(self, device_id, sampling_rate=1000):
        self.device_id = device_id
        self.sampling_rate = sampling_rate
        self.vibration_buffer = deque(maxlen=sampling_rate * 10)
        self.temperature_buffer = deque(maxlen=600)
        self.current_buffer = deque(maxlen=600)
        self.client = mqtt.Client(client_id=f"collector_{device_id}")
        self.client.connect("broker.industrial.local", 1883)

    def collect_vibration(self):
        for _ in range(self.sampling_rate):
            value = np.random.normal(0, 0.1)
            self.vibration_buffer.append({
                'timestamp': time.time(),
                'value': value
            })
        self._publish_vibration()

    def _publish_vibration(self):
        data = list(self.vibration_buffer)[-self.sampling_rate:]
        features = self._extract_features(data)
        payload = json.dumps({
            'device_id': self.device_id,
            'timestamp': int(time.time()),
            'features': features
        })
        self.client.publish(f"industrial/{self.device_id}/vibration", payload)

    def _extract_features(self, data):
        values = [d['value'] for d in data]
        values_array = np.array(values)
        fft = np.abs(np.fft.fft(values_array))
        return {
            'rms': float(np.sqrt(np.mean(values_array ** 2))),
            'peak': float(np.max(np.abs(values_array))),
            'crest_factor': float(np.max(np.abs(values_array)) / np.sqrt(np.mean(values_array ** 2))),
            'dominant_freq': float(np.argmax(fft[1:len(fft)//2]) + 1)
        }
```

### 2.4 故障预测模型

```python
import numpy as np
from sklearn.ensemble import IsolationForest

class PredictiveMaintenanceModel:
    def __init__(self):
        self.anomaly_detector = IsolationForest(
            contamination=0.05,
            random_state=42
        )
        self.is_trained = False
        self.health_history = deque(maxlen=1000)

    def train(self, normal_data):
        self.anomaly_detector.fit(normal_data)
        self.is_trained = True

    def predict(self, features):
        if not self.is_trained:
            return {"status": "unknown", "confidence": 0}

        feature_vector = np.array([[
            features['rms'],
            features['peak'],
            features['crest_factor'],
            features['dominant_freq']
        ]])

        prediction = self.anomaly_detector.predict(feature_vector)[0]
        score = self.anomaly_detector.score_samples(feature_vector)[0]

        health_score = max(0, min(100, 50 + score * 10))
        self.health_history.append(health_score)

        trend = self._calculate_trend()

        return {
            "status": "normal" if prediction == 1 else "anomaly",
            "health_score": round(health_score, 1),
            "trend": trend,
            "confidence": round(abs(score), 3)
        }

    def _calculate_trend(self):
        if len(self.health_history) < 10:
            return "stable"
        recent = list(self.health_history)[-10:]
        slope = np.polyfit(range(len(recent)), recent, 1)[0]
        if slope < -2:
            return "degrading"
        elif slope > 2:
            return "improving"
        return "stable"
```

### 2.5 告警与工单

```python
class MaintenanceAlertSystem:
    def __init__(self, mqtt_client):
        self.client = mqtt_client
        self.alert_rules = {
            "critical": {"health_threshold": 20, "action": "immediate"},
            "warning": {"health_threshold": 50, "action": "schedule"},
            "info": {"health_threshold": 70, "action": "monitor"}
        }

    def evaluate(self, device_id, prediction):
        health = prediction["health_score"]
        status = prediction["status"]
        trend = prediction["trend"]

        if health < 20 or status == "anomaly":
            self._send_alert(device_id, "critical", prediction)
        elif health < 50 or trend == "degrading":
            self._send_alert(device_id, "warning", prediction)
        elif health < 70:
            self._send_alert(device_id, "info", prediction)

    def _send_alert(self, device_id, level, prediction):
        alert = {
            "device_id": device_id,
            "level": level,
            "health_score": prediction["health_score"],
            "trend": prediction["trend"],
            "action": self.alert_rules[level]["action"],
            "timestamp": int(time.time())
        }
        self.client.publish(f"alert/maintenance/{level}", json.dumps(alert))
        print(f"[{level.upper()}] 设备 {device_id}: 健康度 {prediction['health_score']}%, 趋势 {prediction['trend']}")
```

---

## 三、项目经验总结

### 3.1 关键经验

| 经验 | 说明 |
|------|------|
| 先跑通再优化 | 先实现基本功能，再逐步优化 |
| 数据质量优先 | 垃圾进垃圾出，数据清洗很重要 |
| 边缘预处理 | 在边缘端做初步过滤，减少云端压力 |
| 安全从设计开始 | 不要事后补安全，要从设计阶段考虑 |
| 渐进式部署 | 先小规模验证，再逐步扩大 |

### 3.2 常见陷阱

| 陷阱 | 解决方案 |
|------|----------|
| 忽视网络不稳定 | 设计重连和离线缓存机制 |
| 过度依赖云端 | 关键逻辑放在边缘端 |
| 忽视设备管理 | 建立设备注册和生命周期管理 |
| 安全措施不足 | 参考IoT安全最佳实践 |
| 数据格式不统一 | 早期定义统一的数据模型 |

---

## 四、学习资源

- [Home Assistant](https://www.home-assistant.io/)
- [Eclipse IoT](https://iot.eclipse.org/)
- [工业互联网联盟](https://www.iiconsortium.org/)
- [AWS IoT文档](https://docs.aws.amazon.com/iot/)

---

> **详细学习请参考**: [IoT安全最佳实践](./03-IoT安全最佳实践.md) · [边缘AI部署实战](../02-边缘AI/04-边缘AI部署实战.md) · [IoT数据采集与处理](../03-设备接入/04-IoT数据采集与处理.md)

[← 上一篇](03-IoT安全最佳实践.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
