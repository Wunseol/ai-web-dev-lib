# Modal Serverless GPU

> **Modal Serverless GPU**：Serverless GPU计算平台，按需GPU，AI训练/推理的Serverless方案

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Modal](https://modal.com/)

---

## 一、Modal是什么

### 1.1 定义
Modal 是一个 Serverless GPU 计算平台，提供按需 GPU 资源和 Python 原生开发体验，开发者无需管理基础设施即可运行 AI 训练、推理和批处理任务，按实际使用计费，是 AI 工作负载 Serverless 化的核心方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Serverless GPU | 按需分配 GPU 资源，无需预购或预留 |
| 自动扩缩 | 根据负载自动扩缩容，零到百实例秒级启动 |
| 容器化运行 | 自动构建容器镜像，依赖管理透明 |
| Python 原生 | 装饰器驱动的 API，纯 Python 定义计算任务 |
| 按需计费 | 仅按实际运行时间计费，无闲置成本 |
| 共享存储 | 内置分布式存储，跨实例数据共享 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 模型训练 | 按需启动 GPU 训练任务，无需管理集群 |
| 模型推理 | Serverless 推理 API，自动扩缩容 |
| 批量处理 | 大规模数据处理与并行计算 |
| 模型微调 | LoRA/QLoRA 等参数高效微调 |
| ETL 管线 | 数据预处理与特征工程 |
| 实验迭代 | 快速迭代实验，无需排队等 GPU |

---

## 二、核心概念

### 2.1 App
Modal 应用的顶层容器，定义计算任务的集合和共享资源。

### 2.2 Function
使用 `@app.function` 装饰器定义的无状态计算函数，Modal 负责调度和执行。

### 2.3 Image
自定义容器镜像，定义函数的运行环境、依赖和系统包。

### 2.4 Volume
持久化分布式存储卷，跨函数和实例共享数据。

### 2.5 Dict / Queue
分布式字典和队列，用于函数间通信与状态共享。

---

## 三、技术对比

| 对比维度 | Modal | RunPod | Vast.ai | AWS SageMaker |
|----------|-------|--------|---------|---------------|
| 计费模式 | 按秒计费 | 按小时 | 按小时 | 按小时 |
| GPU 类型 | A100/H100 | A100/H100 | 多种 | A100/H100 |
| Serverless | ✅ | 部分 | ❌ | 部分 |
| 自动扩缩 | ✅ | ❌ | ❌ | ✅ |
| Python 原生 | ✅ | ❌ | ❌ | 部分 |
| 容器管理 | 自动 | 手动 | 手动 | 半自动 |
| 冷启动 | ~10s | ~30s | ~60s | ~120s |
| 最低成本 | 极低 | 中等 | 低 | 高 |

---

## 四、快速上手

### 4.1 安装配置

```bash
pip install modal
modal token new
```

### 4.2 函数定义

```python
import modal

app = modal.App("hello-gpu")

@app.function(gpu="A100", timeout=600)
def train_model():
    import torch
    print(f"GPU: {torch.cuda.get_device_name(0)}")
    print(f"GPU Memory: {torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB")

@app.function(gpu="T4", image=modal.Image.debian_slim().pip_install("transformers", "torch"))
def inference(text: str) -> dict:
    from transformers import pipeline
    classifier = pipeline("sentiment-analysis")
    result = classifier(text)
    return {"label": result[0]["label"], "score": result[0]["score"]}
```

### 4.3 模型部署

```python
import modal

app = modal.App("llm-serving")

volume = modal.Volume.from_name("model-cache", create_if_missing=True)

@app.function(
    gpu="A100",
    volumes={"/models": volume},
    allow_concurrent_inputs=10,
)
@modal.asgi_app()
def serve():
    from fastapi import FastAPI
    from transformers import AutoModelForCausalLM, AutoTokenizer

    web_app = FastAPI()
    tokenizer = AutoTokenizer.from_pretrained("/models/llama")
    model = AutoModelForCausalLM.from_pretrained("/models/llama", device_map="auto")

    @web_app.post("/generate")
    async def generate(prompt: str) -> str:
        inputs = tokenizer(prompt, return_tensors="pt").to("cuda")
        outputs = model.generate(**inputs, max_new_tokens=256)
        return tokenizer.decode(outputs[0])

    return web_app
```

### 4.4 批量处理

```python
@app.function(gpu="A100", timeout=3600)
def batch_inference(items: list[dict]) -> list[dict]:
    results = []
    for item in items:
        result = process(item)
        results.append(result)
    return results

@app.function()
def run_batch():
    data = load_data()
    results = batch_inference.remote_batch(data)
    save_results(results)
```

---

## 五、最佳实践

1. **镜像优化**：预装常用依赖到自定义 Image，减少冷启动时间
2. **Volume 缓存**：将模型权重存储在 Volume 中，避免每次启动重新下载
3. **并发控制**：设置 `allow_concurrent_inputs` 控制单实例并发数，平衡延迟与吞吐
4. **超时设置**：根据任务类型设置合理 timeout，训练任务可设较长超时
5. **成本监控**：利用 Modal Dashboard 监控 GPU 使用量和费用
6. **函数拆分**：将 CPU 密集和 GPU 密集操作拆分为不同函数，按需分配 GPU
7. **优雅降级**：设置 GPU 降级策略，A100 不可用时自动降级到 T4

---

## 六、学习资源

- [Modal 官方文档](https://modal.com/docs)
- [Modal GitHub 示例](https://github.com/modal-labs/modal-examples)
- [Modal 博客](https://modal.com/blog)
- [Modal 定价](https://modal.com/pricing)
- [Serverless GPU 最佳实践](https://modal.com/docs/guide/gpu)

---

[← 上一篇](02-VS Code运维开发.md) | [返回目录](../README.md)
