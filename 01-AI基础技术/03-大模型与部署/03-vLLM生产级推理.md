# vLLM生产级推理

> **vLLM生产级推理**：高性能大模型推理引擎

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[vLLM GitHub](https://github.com/vllm-project/vllm)

vLLM是一个高性能的大语言模型推理和服务引擎，专为生产环境设计，支持PagedAttention技术实现高效内存管理。

---

## 一、是什么

vLLM是一个开源的大模型推理引擎，通过创新的PagedAttention算法实现高吞吐量和低延迟的模型推理，适合生产环境部署。

### 核心特点

| 特点 | 说明 |
|------|------|
| PagedAttention | 创新的注意力算法，高效内存管理 |
| 高吞吐量 | 支持批量请求处理 |
| 兼容OpenAI API | 无缝对接现有应用 |
| 多GPU支持 | 支持张量并行和流水线并行 |
| 量化支持 | 支持AWQ、GPTQ等量化方法 |

### 与Ollama对比

| 特性 | vLLM | Ollama |
|------|------|--------|
| 定位 | 生产级推理服务 | 本地开发测试 |
| 并发能力 | 高（批量处理） | 低（串行处理） |
| 内存效率 | 高（PagedAttention） | 一般 |
| 部署复杂度 | 中等 | 简单 |
| API兼容 | OpenAI API | 自有API |

---

## 二、安装部署

### 2.1 环境要求

| 要求 | 说明 |
|------|------|
| Python | 3.8+ |
| CUDA | 11.8+ |
| GPU显存 | 建议16GB+ |
| 操作系统 | Linux推荐 |

### 2.2 安装方式

```bash
# pip安装
pip install vllm

# 从源码安装
git clone https://github.com/vllm-project/vllm.git
cd vllm
pip install -e .
```

### 2.3 验证安装

```python
import vllm
print(vllm.__version__)
```

---

## 三、快速开始

### 3.1 命令行启动

```bash
# 启动OpenAI兼容API服务
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct \
    --host 0.0.0.0 \
    --port 8000 \
    --dtype auto
```

### 3.2 Python API使用

```python
from vllm import LLM, SamplingParams

# 初始化模型
llm = LLM(model="Qwen/Qwen2.5-7B-Instruct")

# 设置采样参数
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=256
)

# 生成文本
prompts = ["你好，请介绍一下自己", "什么是人工智能？"]
outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    print(f"Prompt: {output.prompt}")
    print(f"Response: {output.outputs[0].text}")
```

### 3.3 OpenAI兼容API调用

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="dummy"
)

response = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[
        {"role": "user", "content": "你好"}
    ]
)

print(response.choices[0].message.content)
```

---

## 四、核心参数配置

### 4.1 模型加载参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| --model | 模型路径或HuggingFace ID | 必填 |
| --dtype | 数据类型 | auto |
| --tensor-parallel-size | 张量并行GPU数 | 1 |
| --gpu-memory-utilization | GPU显存利用率 | 0.9 |
| --max-model-len | 最大上下文长度 | 模型默认 |

### 4.2 服务参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| --host | 服务地址 | localhost |
| --port | 服务端口 | 8000 |
| --api-key | API密钥 | 无 |

### 4.3 性能参数

```bash
# 高性能配置示例
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct \
    --tensor-parallel-size 2 \
    --gpu-memory-utilization 0.95 \
    --max-model-len 8192 \
    --max-num-seqs 256
```

---

## 五、量化部署

### 5.1 AWQ量化

```bash
# 使用AWQ量化模型
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct-AWQ \
    --quantization awq
```

### 5.2 GPTQ量化

```bash
# 使用GPTQ量化模型
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-7B-Instruct-GPTQ-Int4 \
    --quantization gptq
```

---

## 六、生产部署建议

### 6.1 Docker部署

```dockerfile
FROM nvidia/cuda:11.8-devel-ubuntu22.04

RUN pip install vllm

EXPOSE 8000

CMD ["python", "-m", "vllm.entrypoints.openai.api_server", \
     "--model", "Qwen/Qwen2.5-7B-Instruct", \
     "--host", "0.0.0.0"]
```

```bash
# 构建并运行
docker build -t vllm-server .
docker run -d --gpus all -p 8000:8000 vllm-server
```

### 6.2 性能优化

| 优化项 | 建议 |
|--------|------|
| GPU显存 | 设置gpu-memory-utilization为0.9-0.95 |
| 批处理 | 增大max-num-seqs提高吞吐量 |
| 量化 | 使用AWQ/GPTQ减少显存占用 |
| 多GPU | 使用tensor-parallel-size扩展 |

---

## 七、学习资源

- [vLLM GitHub](https://github.com/vllm-project/vllm)
- [vLLM文档](https://vllm.readthedocs.io/)
- [PagedAttention论文](https://arxiv.org/abs/2309.06180)

---

[← 上一篇](02-Ollama本地部署.md) | [返回目录](../README.md) | [下一篇 →](04-llama.cpp高效推理.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
