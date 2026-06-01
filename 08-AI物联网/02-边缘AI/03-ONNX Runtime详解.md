# ONNX Runtime详解

> **ONNX Runtime详解**：跨平台推理引擎

> **官方文档**：[ONNX Runtime官网](https://onnxruntime.ai/) · [API文档](https://onnxruntime.ai/docs/api/python/)
> **GitHub**：[microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)
> **最新版本**：v1.26.0（2026-04发布）
> **GitHub Stars**：9k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- ONNX Runtime 1.26.0 新增了对更多ONNX算子的支持
- GPU版本需要匹配CUDA版本，请参考[官方兼容性矩阵](https://onnxruntime.ai/docs/execution-providers/CUDA-ExecutionProvider.html)
- ONNX opset版本兼容性：建议使用opset 17+以获得最佳兼容性
- Python API在不同版本间可能有细微变化，请以官方文档为准

📌 **版本要求**：
- Python >= 3.8
- onnxruntime >= 1.15.0（推荐 1.26.0+）
- CUDA >= 11.8（如使用GPU版本）
- ONNX >= 1.15.0（模型转换时）

ONNX Runtime（开源）是微软开源的跨平台推理引擎，支持ONNX格式模型，可在CPU、GPU、边缘设备上高效运行。

---

## 一、是什么

ONNX Runtime（开源）是微软开源的高性能推理引擎，支持ONNX（Open Neural Network Exchange）格式模型，可在多种硬件平台上高效运行深度学习模型。

### 应用场景

| 场景 | 说明 |
|------|------|
| 模型推理 | 高效运行深度学习模型 |
| 边缘部署 | 在边缘设备上运行模型 |
| 跨平台部署 | 统一模型格式，多平台运行 |
| 生产环境 | 高性能、低延迟推理 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 跨平台 | Windows、Linux、macOS、Android、iOS |
| 多硬件 | CPU、GPU、TensorRT、OpenVINO |
| 高性能 | 优化的推理引擎 |
| 开源免费 | 完全开源，可商用 |
| 模型兼容 | 支持PyTorch、TensorFlow等导出的ONNX模型 |
| 量化支持 | 支持INT8量化推理 |

---

## 三、安装部署

### 3.1 基础安装

```bash
pip install onnxruntime
```

### 3.2 GPU版本

```bash
pip install onnxruntime-gpu
```

### 3.3 验证安装

```python
import onnxruntime as ort
print(f"ONNX Runtime版本: {ort.__version__}")
print(f"可用Provider: {ort.get_available_providers()}")
```

---

## 四、快速开始

### 4.1 模型转换

**PyTorch转ONNX**：

```python
import torch
import torch.nn as nn

class SimpleModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(784, 256)
        self.fc2 = nn.Linear(256, 10)
    
    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return self.fc2(x)

model = SimpleModel()
model.eval()

dummy_input = torch.randn(1, 784)

torch.onnx.export(
    model,
    dummy_input,
    "model.onnx",
    input_names=["input"],
    output_names=["output"],
    dynamic_axes={
        "input": {0: "batch_size"},
        "output": {0: "batch_size"}
    }
)

print("模型已导出为ONNX格式")
```

### 4.2 加载和推理

```python
import onnxruntime as ort
import numpy as np

session = ort.InferenceSession("model.onnx")

input_name = session.get_inputs()[0].name

input_data = np.random.randn(1, 784).astype(np.float32)

outputs = session.run(None, {input_name: input_data})

print(f"输出形状: {outputs[0].shape}")
print(f"预测结果: {np.argmax(outputs[0])}")
```

### 4.3 GPU推理

```python
import onnxruntime as ort

providers = ['CUDAExecutionProvider', 'CPUExecutionProvider']
session = ort.InferenceSession("model.onnx", providers=providers)

print(f"使用的Provider: {session.get_providers()}")
```

---

## 五、核心功能详解

### 5.1 模型信息获取

```python
import onnxruntime as ort

session = ort.InferenceSession("model.onnx")

print("输入信息:")
for inp in session.get_inputs():
    print(f"  名称: {inp.name}, 类型: {inp.type}, 形状: {inp.shape}")

print("输出信息:")
for out in session.get_outputs():
    print(f"  名称: {out.name}, 类型: {out.type}, 形状: {out.shape}")

print("模型元数据:")
metadata = session.get_modelmeta()
print(f"  生产者: {metadata.producer_name}")
print(f"  版本: {metadata.version}")
```

### 5.2 动态输入

```python
import onnxruntime as ort
import numpy as np

session = ort.InferenceSession("model.onnx")

batch_sizes = [1, 4, 8, 16]

for batch_size in batch_sizes:
    input_data = np.random.randn(batch_size, 784).astype(np.float32)
    outputs = session.run(None, {"input": input_data})
    print(f"Batch {batch_size}: 输出形状 {outputs[0].shape}")
```

### 5.3 多输出模型

```python
import onnxruntime as ort
import numpy as np

session = ort.InferenceSession("multi_output_model.onnx")

input_data = np.random.randn(1, 3, 224, 224).astype(np.float32)

outputs = session.run(None, {"input": input_data})

for i, output in enumerate(outputs):
    print(f"输出{i}: 形状 {output.shape}")
```

### 5.4 异步推理

```python
import onnxruntime as ort
import numpy as np
import asyncio

session = ort.InferenceSession("model.onnx")

async def async_inference(input_data):
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(
        None,
        lambda: session.run(None, {"input": input_data})
    )
    return result

async def main():
    inputs = [np.random.randn(1, 784).astype(np.float32) for _ in range(10)]
    
    tasks = [async_inference(inp) for inp in inputs]
    results = await asyncio.gather(*tasks)
    
    print(f"完成 {len(results)} 次推理")

asyncio.run(main())
```

### 5.5 量化模型推理

```python
import onnxruntime as ort
import numpy as np

session = ort.InferenceSession("quantized_model.onnx")

input_data = np.random.randint(0, 255, (1, 3, 224, 224)).astype(np.uint8)

outputs = session.run(None, {"input": input_data})
print(f"量化模型输出: {outputs[0].shape}")
```

---

## 六、性能优化

### 6.1 Session选项

```python
import onnxruntime as ort

so = ort.SessionOptions()
so.intra_num_threads = 4
so.inter_num_threads = 4
so.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL

session = ort.InferenceSession("model.onnx", so)
```

### 6.2 IO绑定

```python
import onnxruntime as ort
import numpy as np

session = ort.InferenceSession("model.onnx")

io_binding = session.io_binding()

input_data = np.random.randn(1, 784).astype(np.float32)
io_binding.bind_cpu_input("input", input_data)
io_binding.bind_output("output")

session.run_with_iobinding(io_binding)

output = io_binding.get_outputs()[0].numpy()
print(f"输出: {output.shape}")
```

### 6.3 性能测试

```python
import onnxruntime as ort
import numpy as np
import time

session = ort.InferenceSession("model.onnx")
input_data = np.random.randn(1, 784).astype(np.float32)

for _ in range(10):
    session.run(None, {"input": input_data})

start = time.time()
iterations = 1000
for _ in range(iterations):
    session.run(None, {"input": input_data})
end = time.time()

latency = (end - start) / iterations * 1000
throughput = iterations / (end - start)

print(f"平均延迟: {latency:.2f} ms")
print(f"吞吐量: {throughput:.2f} 次/秒")
```

---

## 七、与TensorFlow Lite对比

| 对比项 | ONNX Runtime | TensorFlow Lite |
|--------|--------------|-----------------|
| 来源 | 微软 | Google |
| 模型格式 | ONNX | TFLite |
| 框架支持 | PyTorch、TensorFlow等 | TensorFlow |
| 硬件支持 | 广泛 | 广泛 |
| 性能 | 高 | 高 |
| 学习曲线 | 中 | 中 |

---

## 八、常见问题

### 8.1 模型加载失败

**问题**：无法加载ONNX模型

**解决方案**：
- 检查模型文件完整性
- 确认ONNX版本兼容
- 使用onnx库验证模型

```python
import onnx
model = onnx.load("model.onnx")
onnx.checker.check_model(model)
```

### 8.2 GPU推理失败

**问题**：CUDA相关错误

**解决方案**：
- 确认CUDA版本匹配
- 安装正确的GPU版本
- 检查GPU显存

---

## 九、学习资源

- [ONNX Runtime官网](https://onnxruntime.ai/)
- [ONNX Runtime GitHub](https://github.com/microsoft/onnxruntime)
- [ONNX官方文档](https://onnx.ai/)
- [PyTorch导出ONNX](https://pytorch.org/docs/stable/onnx.html)

---

[← 上一篇](02-模型优化技术.md) | [返回目录](../README.md) | [下一篇 →](04-边缘AI部署实战.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
