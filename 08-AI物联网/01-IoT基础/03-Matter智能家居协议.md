# Matter智能家居协议

> **Matter智能家居协议**：智能家居互联互通标准，2025年主流厂商全面支持，统一碎片化生态

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Matter](https://csa-iot.org/all-solutions/matter/)

---

## 一、Matter是什么

### 1.1 定义

Matter是由CSA（连接标准联盟，原Zigbee联盟）主导制定的智能家居互联互通协议，旨在解决不同品牌设备无法互通的碎片化问题。由Apple、Google、Amazon、Samsung等巨头联合推动，基于IPv6协议，支持Thread、WiFi和以太网传输，2025年已获得主流厂商全面支持。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 互操作性 | 不同品牌设备无缝互通，打破生态壁垒 |
| 本地控制 | 设备通信不依赖云端，断网仍可控制 |
| 安全性 | 基于证书的设备认证，端到端加密通信 |
| 多Admin | 一个设备可同时被多个控制器管理 |
| 统一标准 | 一套协议覆盖照明、安防、暖通等场景 |
| 向后兼容 | 支持桥接现有Zigbee/Z-Wave设备 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 智能照明 | 灯泡、灯带、开关跨品牌联动 |
| 智能门锁 | 统一管理不同品牌门锁 |
| 暖通空调 | 温控器、空调跨平台控制 |
| 安防传感 | 门窗传感器、运动检测统一接入 |
| 窗帘遮阳 | 电机窗帘跨生态自动化 |
| 影音设备 | 电视、音箱统一控制 |

---

## 二、核心概念

### 2.1 协议架构

Matter采用分层架构：应用层定义设备类型和交互模型；数据层负责数据序列化和安全；消息层处理消息路由和可靠性；传输层支持TCP/UDP over IPv6。物理传输支持Thread（低功耗Mesh）、WiFi（高带宽）和以太网（稳定可靠）。

### 2.2 Thread网络

Thread是基于IEEE 802.15.4的低功耗Mesh网络协议，是Matter的首选低功耗传输方案。Thread网络中的Border Router负责连接Thread网络与IP网络，设备通过Thread自组网形成Mesh拓扑，具备自愈能力。

### 2.3 设备类型

Matter定义了标准化的设备类型（Device Type），每种设备类型有固定的属性和命令。例如：On/Off Light（开关灯）、Dimmable Light（调光灯）、Door Lock（门锁）、Temperature Sensor（温度传感器）等。

### 2.4 Fabric与多Admin

Fabric是Matter中的安全域概念，每个控制器（如Apple Home、Google Home）创建独立的Fabric。一个设备可以同时加入多个Fabric，实现多Admin管理，这是Matter打破生态壁垒的核心机制。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Matter | 互联互通标准，IP原生，多Admin | 新项目首选，跨品牌需求 |
| Zigbee | 成熟生态，低功耗，需网关 | 已有Zigbee设备迁移 |
| Z-Wave | 稳定可靠，Sub-GHz抗干扰 | 安防系统、美国市场 |
| WiFi | 高带宽，直接联网，功耗高 | 摄像头、音箱等高功耗设备 |
| Bluetooth | 短距离，低功耗，配网方便 | 传感器、穿戴设备 |
| 蓝牙Mesh | Mesh组网，照明场景 | 商业照明 |

---

## 四、快速上手

### 4.1 开发环境搭建

```bash
# 安装Matter SDK依赖
sudo apt-get install git gcc g++ python3 python3-pip

# 克隆Matter SDK
git clone https://github.com/project-chip/connectedhomeip.git
cd connectedhomeip

# 初始化子模块
./scripts/checkout_submodules.py --shallow --platform linux
```

### 4.2 编译示例设备

```bash
# 编译照明设备示例
./scripts/build/build_examples.py --target linux-x64-light build

# 运行照明设备
./out/linux-x64-light/chip-lighting-app
```

### 4.3 与Home Assistant集成

Home Assistant 2024.1+原生支持Matter：

1. 确保Home Assistant运行2024.1及以上版本
2. 进入"设备与服务"→"添加集成"
3. 搜索"Matter"并添加
4. 使用Home Assistant App扫描Matter设备二维码
5. 设备自动配网并出现在设备列表

### 4.4 设备配网流程

```bash
# 使用chip-tool配网Matter设备
./out/linux-x64-chip-tool/chip-tool pairing onnetwork 1 20202021

# 控制开关灯
./out/linux-x64-chip-tool/chip-tool onoff on 1 1

# 读取温度
./out/linux-x64-chip-tool/chip-tool temperaturemeasurement read measured-value 1 1
```

---

## 五、最佳实践

1. **网络规划**：确保至少部署一个Thread Border Router，推荐使用Apple HomePod Mini或Google Nest Hub作为Border Router

2. **设备选型**：新项目优先选择Matter原生设备，避免桥接方案带来的功能损失

3. **安全配置**：为每个Fabric设置独立的PIN码和证书，定期审查已配网设备列表

4. **多控制器管理**：利用多Admin特性，同时使用Apple Home和Google Home管理同一设备，提升用户体验

5. **OTA更新**：Matter支持OTA固件更新，部署后确保OTA Provider正常工作，及时推送安全补丁

6. **桥接遗留设备**：使用Matter Bridge将现有Zigbee/Z-Wave设备接入Matter网络，保护已有投资

---

## 六、学习资源

- [Matter官方规范](https://csa-iot.org/all-solutions/matter/)
- [Matter SDK (GitHub)](https://github.com/project-chip/connectedhomeip)
- [CSA开发者资源](https://developer.csa-iot.org/)
- [Matter Home Assistant文档](https://www.home-assistant.io/integrations/matter/)
- [Thread Group官网](https://www.threadgroup.org/)

---

[← 上一篇](02-MQTT通信协议.md) | [返回目录](../README.md)
