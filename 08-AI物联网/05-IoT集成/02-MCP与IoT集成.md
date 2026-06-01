# MCP与IoT集成

> **MCP与IoT集成**：通过MCP协议将AI Agent与IoT设备连接

> **官方文档**：[MCP官方文档](https://modelcontextprotocol.io/) · [MQTT协议](https://mqtt.org/) · [EMQX](https://www.emqx.io/docs/)
> **GitHub**：[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) · [emqx/emqx](https://github.com/emqx/emqx)
> **最新版本**：MCP v1.0+ · EMQX v6.2.0 · paho-mqtt v2.1.0
> **GitHub Stars**：MCP Servers 50k+ · EMQX 15k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- MCP协议仍在快速迭代中，API可能随版本变化，请以官方文档为准
- MQTTX 1.13.0 新增了原生 MCP 集成支持
- EMQX 6.2 新增了原生 Agent 发现和治理功能
- FastMCP API 在不同版本间可能有变化

📌 **版本要求**：
- Python >= 3.10
- mcp >= 1.0.0
- paho-mqtt >= 2.0.0（如使用）
- MQTT Broker 支持 MQTT 3.1.1 或 5.0

---

## 一、MCP与IoT集成是什么

### 1.1 定义

通过MCP协议将AI Agent与IoT设备、传感器、MQTT Broker等连接，使AI能够直接感知和控制物理世界。

### 1.2 架构图

```
┌─────────────┐    MCP协议    ┌─────────────┐    MQTT协议    ┌─────────────┐
│  AI Agent   │ ◀──────────▶ │  MCP Server  │ ◀──────────▶ │  IoT设备     │
│  (Claude等) │              │  (IoT Bridge)│              │  传感器/执行器│
└─────────────┘              └─────────────┘              └─────────────┘
```

---

## 二、IoT MCP Server开发

### 2.1 MQTT工具Server

```python
import paho.mqtt.client as mqtt
from mcp.server.fastmcp import FastMCP
import json

mcp = FastMCP("iot-server")
mqtt_client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
mqtt_client.connect("localhost", 1883)

@mcp.tool()
def publish_message(topic: str, payload: str) -> str:
    """向MQTT主题发布消息"""
    mqtt_client.publish(topic, payload)
    return f"已发布到 {topic}: {payload}"

@mcp.tool()
def read_sensor(device_id: str) -> dict:
    """读取传感器数据"""
    return {"device_id": device_id, "temperature": 25.5, "humidity": 60}

@mcp.tool()
def control_device(device_id: str, action: str) -> str:
    """控制IoT设备"""
    topic = f"device/{device_id}/control"
    mqtt_client.publish(topic, json.dumps({"action": action}))
    return f"已发送控制指令到 {device_id}: {action}"

if __name__ == "__main__":
    mcp.run()
```

---

## 三、最佳实践

1. **安全隔离**：IoT控制操作需二次确认
2. **状态缓存**：传感器数据缓存，减少重复读取
3. **异步处理**：IoT操作可能耗时，使用异步模式
4. **权限最小化**：只暴露必要的设备操作

---

## 四、学习资源

- [MCP官方文档](https://modelcontextprotocol.io/)
- [MQTT协议](https://mqtt.org/)
- [EMQX文档](https://www.emqx.io/docs/)

---

[← 上一篇](01-端侧小模型部署.md) | [返回目录](../README.md) | [下一篇 →](03-IoT安全最佳实践.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
