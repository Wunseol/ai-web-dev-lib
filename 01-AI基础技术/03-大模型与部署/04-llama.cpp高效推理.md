# llama.cpp高效推理

> **llama.cpp高效推理**：C++高性能本地推理

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[llama.cpp GitHub](https://github.com/ggerganov/llama.cpp)

llama.cpp是一个用C++编写的高效大模型推理框架，专注于在消费级硬件上运行大语言模型，支持CPU和GPU推理。

---

## 一、是什么

llama.cpp是一个轻量级、高性能的大模型推理引擎，使用GGUF格式模型文件，可在普通电脑上运行大语言模型。

### 核心特点

| 特点 | 说明 |
|------|------|
| 纯C++实现 | 无外部依赖，编译简单 |
| GGUF格式 | 高效的模型量化格式 |
| 多平台支持 | Windows/macOS/Linux |
| CPU/GPU推理 | 支持多种后端 |
| 内存高效 | 支持量化模型运行 |

### 与其他方案对比

| 特性 | llama.cpp | vLLM | Ollama |
|------|-----------|------|--------|
| 语言 | C++ | Python | Go |
| 依赖 | 无 | 多 | 少 |
| CPU推理 | 优秀 | 一般 | 良好 |
| GPU推理 | 良好 | 优秀 | 良好 |
| 生产部署 | 中等 | 优秀 | 开发测试 |

---

## 二、安装部署

### 2.1 下载预编译版本

```bash
# Windows
# 从GitHub Releases下载llama-*-win-x64.zip

# macOS
brew install llama.cpp

# Linux
# 从GitHub Releases下载或编译
```

### 2.2 从源码编译

```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# 基础编译
make

# CUDA支持编译
LLAMA_CUDA=1 make

# Metal支持（macOS）
make
```

### 2.3 验证安装

```bash
./llama-cli --version
```

---

## 三、快速开始

### 3.1 下载模型

```bash
# 从Hugging Face下载GGUF模型
# 推荐模型源：TheBloke、MaziyarPanahi等

# 示例：下载Qwen2.5 GGUF
huggingface-cli download Qwen/Qwen2.5-7B-Instruct-GGUF \
    qwen2.5-7b-instruct-q4_k_m.gguf \
    --local-dir ./models
```

### 3.2 命令行推理

```bash
# 基本推理
./llama-cli -m ./models/qwen2.5-7b-instruct-q4_k_m.gguf \
    -p "你好，请介绍一下自己" \
    -n 256

# 交互模式
./llama-cli -m ./models/qwen2.5-7b-instruct-q4_k_m.gguf \
    -i \
    --color
```

### 3.3 启动API服务

```bash
# 启动OpenAI兼容API
./llama-server -m ./models/qwen2.5-7b-instruct-q4_k_m.gguf \
    --host 0.0.0.0 \
    --port 8080
```

### 3.4 Python调用

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="dummy"
)

response = client.chat.completions.create(
    model="local-model",
    messages=[{"role": "user", "content": "你好"}]
)

print(response.choices[0].message.content)
```

---

## 四、量化格式选择

### 4.1 GGUF量化类型

| 格式 | 说明 | 推荐场景 |
|------|------|----------|
| Q4_K_M | 4-bit中等量化 | 平衡质量和大小 |
| Q4_K_S | 4-bit小量化 | 更小体积 |
| Q5_K_M | 5-bit中等量化 | 更高质量 |
| Q6_K | 6-bit量化 | 高质量需求 |
| Q8_0 | 8-bit量化 | 最高质量 |

### 4.2 选择建议

| 显存/内存 | 推荐格式 |
|-----------|----------|
| 8GB | Q4_K_S |
| 12GB | Q4_K_M |
| 16GB | Q5_K_M |
| 24GB+ | Q6_K或Q8_0 |

---

## 五、核心参数

### 5.1 基本参数

| 参数 | 说明 | 示例 |
|------|------|------|
| -m | 模型路径 | -m model.gguf |
| -n | 最大输出token数 | -n 512 |
| -t | 线程数 | -t 8 |
| -c | 上下文长度 | -c 4096 |
| -ngl | GPU层数 | -ngl 35 |

### 5.2 性能参数

```bash
# GPU加速推理
./llama-cli -m model.gguf \
    -ngl 35 \
    -t 4 \
    -c 4096 \
    -b 512

# 纯CPU推理
./llama-cli -m model.gguf \
    -t 8 \
    -c 2048
```

---

## 六、模型转换

### 6.1 转换HuggingFace模型

```bash
# 安装Python依赖
pip install sentencepiece protobuf

# 转换为GGUF
python convert-hf-to-gguf.py /path/to/model \
    --outfile model.gguf \
    --outtype q4_k_m
```

### 6.2 量化已有GGUF

```bash
./llama-quantize ./model-f16.gguf ./model-q4_k_m.gguf Q4_K_M
```

---

## 七、学习资源

- [llama.cpp GitHub](https://github.com/ggerganov/llama.cpp)
- [GGUF格式说明](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)
- [HuggingFace GGUF模型](https://huggingface.co/models?search=gguf)

---

[← 上一篇](03-vLLM生产级推理.md) | [返回目录](../README.md) | [下一篇 →](05-推理模型详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
