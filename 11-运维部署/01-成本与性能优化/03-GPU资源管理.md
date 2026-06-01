# GPU资源管理

> **GPU资源管理**：GPU选型、资源调度与成本优化

> **官方文档**：[NVIDIA CUDA](https://docs.nvidia.com/cuda/) · [NVIDIA GPU Cloud](https://ngc.nvidia.com/) · [vLLM](https://docs.vllm.ai/)
> **GitHub**：[vllm-project/vllm](https://github.com/vllm-project/vllm) · [NVIDIA/nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit)
> **最新版本**：CUDA 12.8 · vLLM v0.8.5
> **文档版本**：v1.0
> **更新时间**：2026-05-06

⚠️ **版本变更警告**：
- CUDA 12.8 对部分旧GPU不再支持
- vLLM 0.8.x 新增了更多模型支持和优化
- GPU云服务定价可能随时调整
- 不同GPU架构的优化策略不同

📌 **版本要求**：
- CUDA >= 11.8（推荐 12.x）
- Python >= 3.10
- vLLM >= 0.6.0（推荐 0.8.x）
- nvidia-container-toolkit >= 1.14.0

---

## 一、GPU选型

### 1.1 消费级GPU

| GPU | 显存 | 算力(FP16) | 价格 | 适用场景 |
|-----|------|-----------|------|----------|
| RTX 4090 | 24GB | 82.6 TFLOPS | ¥13,000-16,000 | 7B模型推理 |
| RTX 4080 | 16GB | 48.7 TFLOPS | ¥8,000-10,000 | 小模型推理 |
| RTX 3090 | 24GB | 35.6 TFLOPS | ¥6,000-8,000 | 7B模型推理（二手） |
| RTX 4060 Ti 16GB | 16GB | 22.1 TFLOPS | ¥3,500-4,500 | 小模型/微调 |

### 1.2 数据中心GPU

| GPU | 显存 | 算力(FP16) | 云服务月费 | 适用场景 |
|-----|------|-----------|-----------|----------|
| A100 80GB | 80GB | 312 TFLOPS | ~$2,000 | 大模型训练/推理 |
| A100 40GB | 40GB | 312 TFLOPS | ~$1,500 | 中等模型训练 |
| H100 80GB | 80GB | 990 TFLOPS | ~$3,500 | 大模型高效训练 |
| L40S | 48GB | 362 TFLOPS | ~$1,200 | 推理/微调 |

### 1.3 模型与GPU匹配

| 模型参数量 | 量化 | 最小显存 | 推荐GPU |
|-----------|------|----------|---------|
| 0.5B | FP16 | 1GB | RTX 4060 |
| 7B | FP16 | 14GB | RTX 4090 |
| 7B | INT4 | 4GB | RTX 4080 |
| 14B | FP16 | 28GB | A100 40GB |
| 14B | INT4 | 8GB | RTX 4090 |
| 72B | INT4 | 40GB | A100 80GB |

---

## 二、GPU监控

### 2.1 nvidia-smi

```bash
# 实时监控
nvidia-smi -l 1

# 查看GPU使用率
nvidia-smi --query-gpu=utilization.gpu,utilization.memory,memory.used,memory.total --format=csv

# 查看进程占用
nvidia-smi --query-compute-apps=pid,name,used_memory --format=csv
```

### 2.2 Python监控

```python
import subprocess
import json

class GPUMonitor:
    def __init__(self):
        self.gpu_count = self._get_gpu_count()

    def _get_gpu_count(self):
        try:
            result = subprocess.run(
                ["nvidia-smi", "--query-gpu=count", "--format=csv,noheader"],
                capture_output=True, text=True
            )
            return len(result.stdout.strip().split('\n'))
        except Exception:
            return 0

    def get_status(self):
        result = subprocess.run([
            "nvidia-smi",
            "--query-gpu=index,name,utilization.gpu,utilization.memory,memory.used,memory.total,temperature.gpu,power.draw",
            "--format=csv,noheader,nounits"
        ], capture_output=True, text=True)

        gpus = []
        for line in result.stdout.strip().split('\n'):
            parts = [p.strip() for p in line.split(',')]
            if len(parts) >= 8:
                gpus.append({
                    "index": int(parts[0]),
                    "name": parts[1],
                    "gpu_util": float(parts[2]),
                    "mem_util": float(parts[3]),
                    "mem_used": float(parts[4]),
                    "mem_total": float(parts[5]),
                    "temperature": float(parts[6]),
                    "power_draw": float(parts[7])
                })
        return gpus

    def check_health(self):
        gpus = self.get_status()
        alerts = []
        for gpu in gpus:
            if gpu["temperature"] > 85:
                alerts.append(f"GPU {gpu['index']}: 温度过高 {gpu['temperature']}°C")
            if gpu["mem_util"] > 95:
                alerts.append(f"GPU {gpu['index']}: 显存使用率过高 {gpu['mem_util']}%")
            if gpu["gpu_util"] < 10 and gpu["mem_used"] > 1000:
                alerts.append(f"GPU {gpu['index']}: GPU空闲但显存被占用")
        return alerts

monitor = GPUMonitor()
status = monitor.get_status()
for gpu in status:
    print(f"GPU {gpu['index']}: {gpu['name']} | 使用率 {gpu['gpu_util']}% | 显存 {gpu['mem_used']}/{gpu['mem_total']}MB | 温度 {gpu['temperature']}°C")
```

---

## 三、vLLM推理优化

### 3.1 基础部署

```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="Qwen/Qwen2.5-7B-Instruct",
    tensor_parallel_size=1,
    gpu_memory_utilization=0.9,
    max_model_len=4096,
    dtype="float16"
)

sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=512
)

outputs = llm.generate(["什么是AI？"], sampling_params)
for output in outputs:
    print(output.outputs[0].text)
```

### 3.2 API服务部署

```bash
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct \
    --tensor-parallel-size 1 \
    --gpu-memory-utilization 0.9 \
    --max-model-len 4096 \
    --port 8000
```

### 3.3 量化部署

```bash
# AWQ量化
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct-AWQ \
    --quantization awq \
    --gpu-memory-utilization 0.85 \
    --port 8000

# GPTQ量化
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct-GPTQ-Int4 \
    --quantization gptq \
    --gpu-memory-utilization 0.85 \
    --port 8000
```

---

## 四、资源调度

### 4.1 多模型调度

```python
class GPUResourceManager:
    def __init__(self):
        self.models = {}
        self.gpu_status = {}

    def load_model(self, model_name, model_path, gpu_id=0, gpu_memory_util=0.9):
        from vllm import LLM
        self.models[model_name] = {
            "llm": LLM(
                model=model_path,
                tensor_parallel_size=1,
                gpu_memory_utilization=gpu_memory_util,
            ),
            "gpu_id": gpu_id
        }

    def unload_model(self, model_name):
        if model_name in self.models:
            del self.models[model_name]
            import gc
            import torch
            gc.collect()
            torch.cuda.empty_cache()

    def generate(self, model_name, prompts, sampling_params=None):
        if model_name not in self.models:
            raise ValueError(f"模型 {model_name} 未加载")
        return self.models[model_name]["llm"].generate(prompts, sampling_params)
```

### 4.2 显存优化

```python
import torch

def optimize_gpu_memory():
    torch.cuda.empty_cache()
    torch.cuda.synchronize()

    allocated = torch.cuda.memory_allocated() / 1024**3
    reserved = torch.cuda.memory_reserved() / 1024**3

    print(f"已分配: {allocated:.2f} GB")
    print(f"已保留: {reserved:.2f} GB")

def set_memory_fraction(fraction=0.9):
    torch.cuda.set_per_process_memory_fraction(fraction, 0)
```

---

## 五、云GPU成本优化

### 5.1 云服务对比

| 服务商 | GPU | 按需价格 | 抢占式价格 | 适用场景 |
|--------|-----|----------|-----------|----------|
| AWS | A100 80GB | $3.50/h | $1.10/h | 训练 |
| GCP | A100 80GB | $3.67/h | $1.21/h | 训练 |
| Azure | A100 80GB | $3.40/h | $1.06/h | 训练 |
| AutoDL | RTX 4090 | ¥2.6/h | - | 推理/微调 |
| 矩池云 | A100 40GB | ¥6.8/h | - | 训练 |

### 5.2 抢占式实例策略

```python
import time
import subprocess

class SpotInstanceManager:
    def __init__(self, check_interval=60):
        self.check_interval = check_interval
        self.checkpoint_dir = "/data/checkpoints"

    def run_with_checkpoint(self, training_script):
        while True:
            try:
                subprocess.run(["python", training_script], check=True)
                break
            except subprocess.CalledProcessError:
                print("实例被中断，等待恢复...")
                time.sleep(self.check_interval)

    def save_checkpoint(self, model, optimizer, epoch, path):
        import torch
        torch.save({
            'epoch': epoch,
            'model_state_dict': model.state_dict(),
            'optimizer_state_dict': optimizer.state_dict(),
        }, path)

    def load_checkpoint(self, model, optimizer, path):
        import torch
        checkpoint = torch.load(path)
        model.load_state_dict(checkpoint['model_state_dict'])
        optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
        return checkpoint['epoch']
```

---

## 六、学习资源

- [NVIDIA CUDA文档](https://docs.nvidia.com/cuda/)
- [vLLM文档](https://docs.vllm.ai/)
- [NVIDIA GPU Cloud](https://ngc.nvidia.com/)
- [PyTorch CUDA教程](https://pytorch.org/tutorials/advanced/cuda.html)

---

> **详细学习请参考**: [成本控制](./01-成本控制.md) · [API成本优化实战](./02-API成本优化实战.md) · [Docker容器化](../06-容器化与编排/01-Docker容器化.md)


---

[← 上一篇](./02-API成本优化实战.md) | [返回目录](../README.md) | [下一篇 →](./04-API性能优化.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
