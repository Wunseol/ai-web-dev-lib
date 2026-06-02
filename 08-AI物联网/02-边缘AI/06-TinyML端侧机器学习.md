# TinyML端侧机器学习

> **TinyML端侧机器学习**：微控制器上运行ML模型，IoT+AI融合关键技术，低功耗智能边缘

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[TinyML Foundation](https://www.tinyml.org/)

---

## 一、TinyML是什么

### 1.1 定义

TinyML是指在资源极度受限的微控制器（MCU）上部署和运行机器学习模型的技术领域。典型目标平台仅有数十KB内存和几百KB闪存，功耗在毫瓦级别。TinyML将AI推理能力从云端下沉到传感器端，实现低延迟、低功耗、隐私安全的端侧智能，是IoT与AI融合的关键技术。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 微控制器运行 | 在ARM Cortex-M等MCU上运行，无需Linux |
| 低功耗 | 毫瓦级功耗，电池供电可运行数月 |
| 实时推理 | 本地推理延迟低于10ms，无需网络 |
| 传感器融合 | 直接处理传感器原始数据，减少传输 |
| 隐私保护 | 数据不出设备，天然隐私安全 |
| 低成本 | MCU成本低于$1，适合大规模部署 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 唤醒词检测 | 智能音箱始终在线的语音唤醒 |
| 异常检测 | 工业设备振动异常实时监测 |
| 姿态识别 | 可穿戴设备手势和动作识别 |
| 图像分类 | 低分辨率图像快速分类 |
| 预测性维护 | 电机、轴承故障早期预警 |
| 环境监测 | 空气质量、温湿度异常检测 |

---

## 二、核心概念

### 2.1 模型优化

在MCU上运行ML模型必须经过严格优化：量化（Quantization）将浮点权重转换为8位整数，减少4倍内存占用；剪枝（Pruning）移除不重要的权重连接，降低计算量；知识蒸馏（Knowledge Distillation）用大模型指导小模型训练，保持精度的同时缩小模型体积。

### 2.2 推理框架

TinyML推理框架专为MCU设计：TensorFlow Lite Micro是Google主导的框架，社区最活跃；ONNX Micro Runtime支持ONNX模型格式，兼容性好；Edge Impulse提供端到端MLOps平台，从数据采集到部署一站式完成。

### 2.3 典型硬件

| 平台 | 内存 | 闪存 | 特点 |
|------|------|------|------|
| Arduino Nano 33 BLE | 256KB | 1MB | 入门友好，BLE支持 |
| ESP32-S3 | 512KB | 8-16MB | WiFi+BLE，AI指令加速 |
| STM32F746 | 320KB | 1MB | 工业级，性能稳定 |
| Raspberry Pi Pico | 264KB | 2MB | 双核，性价比高 |
| Nordic nRF52840 | 256KB | 1MB | 超低功耗，BLE 5.0 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| TinyML | MCU运行，毫瓦功耗，KB级内存 | 传感器端智能、电池供电 |
| 边缘AI | SoC运行，瓦级功耗，MB-GB内存 | 摄像头AI、网关推理 |
| 云端AI | 服务器运行，无功耗限制 | 大模型推理、批量处理 |
| 端云协同 | 端侧初筛+云端精判 | 复杂场景、精度要求高 |

---

## 四、快速上手

### 4.1 TensorFlow Lite Micro

```bash
# 安装Arduino IDE和TFLite Micro库
# 在Arduino IDE中：工具 → 管理库 → 搜索 Arduino_TensorFlowLite
```

```cpp
#include <TensorFlowLite.h>
#include "tensorflow/lite/micro/all_ops_resolver.h"
#include "tensorflow/lite/micro/micro_interpreter.h"
#include "model.h"

const tflite::Model* model = tflite::GetModel(g_model);
tflite::AllOpsResolver resolver;

constexpr int kTensorArenaSize = 60 * 1024;
uint8_t tensor_arena[kTensorArenaSize];

tflite::MicroInterpreter interpreter(model, resolver, tensor_arena, kTensorArenaSize);
interpreter.AllocateTensors();

float* input = interpreter.input(0)->data.f;
input[0] = 0.5f;

interpreter.Invoke();

float output = interpreter.output(0)->data.f[0];
```

### 4.2 Edge Impulse项目

1. 注册Edge Impulse账号
2. 连接开发板或上传数据
3. 设计Impulse（预处理 + 模型）
4. 训练模型并评估精度
5. 部署为C++库或Arduino库

### 4.3 模型量化

```python
import tensorflow as tf

converter = tf.lite.TFLiteConverter.from_keras_model(model)
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.representative_dataset = representative_dataset_gen
converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
converter.inference_input_type = tf.int8
converter.inference_output_type = tf.int8

quantized_model = converter.convert()
```

---

## 五、最佳实践

1. **模型选择**：优先使用轻量级模型架构如MobileNetV1、SqueezeNet、DS-CNN，避免大型模型

2. **量化策略**：训练后量化（PTQ）快速验证，量化感知训练（QAT）追求更高精度

3. **内存规划**：Tensor Arena大小需精确计算，预留10%余量，避免运行时内存溢出

4. **数据采集**：在目标设备上采集真实传感器数据，模拟数据与实际数据差异大

5. **功耗优化**：使用事件驱动模式，传感器数据超阈值才触发推理，降低平均功耗

6. **OTA更新**：设计模型固件分区，支持远程更新ML模型，无需物理接触设备

---

## 六、学习资源

- [TinyML Foundation官网](https://www.tinyml.org/)
- [TinyML书（O'Reilly）](https://www.oreilly.com/library/view/tinyml/9781492052036/)
- [TensorFlow Lite Micro文档](https://www.tensorflow.org/lite/microcontrollers)
- [Edge Impulse文档](https://docs.edgeimpulse.com/)
- [TinyML开源社区](https://github.com/tensorflow/tflite-micro)

---

[← 上一篇](05-边缘AI硬件选型.md) | [返回目录](../README.md)
