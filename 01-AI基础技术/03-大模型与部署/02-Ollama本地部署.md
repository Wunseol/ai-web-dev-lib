# Ollama本地部署

> **Ollama本地部署**：本地大模型运行工具（开源）

> **文档版本**：v1.3
> **更新时间**：2026-05-03
> **官方文档**：[Ollama官网](https://ollama.com/)
> **GitHub**：[ollama/ollama](https://github.com/ollama/ollama)
> **模型库**：[Ollama Library](https://ollama.com/library)

⚠️ **版本变更警告**：Ollama支持的模型列表持续更新，下表中的模型名称和参数可能随版本变化。请以 `ollama list` 和 [Ollama模型库](https://ollama.com/library) 为准。

---

## 一、Ollama是什么

### 1.1 定义

Ollama是一个开源的本地大模型运行工具，支持在本地机器上轻松运行、管理和调用大语言模型。

### 1.2 核心特点

| 特点    | 说明                     |
| ----- | ---------------------- |
| 简单易用  | 一键下载和运行模型              |
| 跨平台   | 支持 macOS、Linux、Windows |
| 开源免费  | 完全开源，免费使用              |
| 模型丰富  | 支持多种开源大模型              |
| API支持 | 提供 REST API 接口         |
| 云模型支持 | 支持调用云端大模型              |

### 1.3 适用场景

- 本地开发和测试大模型应用
- 数据隐私要求高的场景
- 降低API调用成本
- 学习和研究大模型

---

## 二、安装部署

### 2.1 系统要求

| 系统      | 最低要求                      | 推荐配置     |
| ------- | ------------------------- | -------- |
| macOS   | Apple Silicon 或 macOS 11+ | 16GB+ 内存 |
| Linux   | 任意发行版                     | 16GB+ 内存 |
| Windows | Windows 10/11             | 16GB+ 内存 |

### 2.2 macOS 安装

```bash
# 方式1：官网下载
# 访问 https://ollama.com/download 下载安装包

# 方式2：Homebrew
brew install ollama
```

### 2.3 Linux 安装

```bash
# 一键安装
curl -fsSL https://ollama.com/install.sh | sh
```

### 2.4 Windows 安装

```powershell
# 访问官网下载安装包
# https://ollama.com/download

# 或使用 winget
winget install Ollama.Ollama
```

### 2.5 验证安装

```bash
# 查看版本
ollama --version

# 查看帮助
ollama --help
```

---

## 三、模型管理

### 3.1 下载模型

```bash
# 下载模型（最新版本）
ollama pull qwen3

# 下载指定参数版本
ollama pull qwen3:8b
ollama pull qwen3:14b

# 下载编程模型
ollama pull qwen3-coder

# 下载推理模型
ollama pull deepseek-r1
```

### 3.2 运行模型

```bash
# 运行模型（交互模式）
ollama run qwen3

# 运行指定版本
ollama run qwen3:8b

# 运行编程模型
ollama run qwen3-coder

# 运行推理模型
ollama run deepseek-r1:7b
```

### 3.3 查看已安装模型

```bash
# 列出所有模型
ollama list

# 输出示例
# NAME              ID              SIZE    MODIFIED
# qwen3:latest      a80c4f17acd5    5.2 GB  2 hours ago
# deepseek-r1:7b    b8f48cd6e854    4.7 GB  1 day ago
```

### 3.4 删除模型

```bash
# 删除模型
ollama rm qwen3

# 删除指定版本
ollama rm qwen3:8b
```

### 3.5 模型信息

```bash
# 查看模型详情
ollama show qwen3
```

---

## 四、常用模型推荐

### 4.1 通用模型

| 模型     | 参数量 | 大小    | 说明             |
| ------ | --- | ----- | -------------- |
| qwen3  | 8B  | 5.2GB | 阿里通义千问，中文最强    |
| qwen3  | 14B | 9GB   | 更强中文能力         |
| qwen3  | 32B | 20GB  | 专业级中文能力        |
| llama4 | 17B | 6.5GB | Meta最新模型，MoE架构 |
| gemma3 | 4B  | 3.3GB | Google开源模型，多模态 |
| gemma3 | 12B | 8GB   | 更强多模态能力        |

### 4.2 编程模型

| 模型          | 参数量 | 大小    | 说明            |
| ----------- | --- | ----- | ------------- |
| qwen3-coder | 7B  | 4.7GB | 阿里编程模型        |
| deepseek-v3 | 7B  | 4.7GB | DeepSeek通用+编程 |

### 4.3 推理模型

| 模型          | 参数量 | 大小    | 说明           |
| ----------- | --- | ----- | ------------ |
| deepseek-r1 | 7B  | 4.7GB | DeepSeek推理模型 |
| deepseek-r1 | 14B | 9GB   | 更强推理能力       |
| deepseek-r1 | 32B | 20GB  | 专业推理能力       |

### 4.4 云模型（需联网）

| 模型                     | 说明          |
| ---------------------- | ----------- |
| qwen3-coder:480b-cloud | 通义千问云端编程模型  |
| glm-4.7:cloud          | 智谱云端模型      |
| minimax-m2.1:cloud     | MiniMax云端模型 |

### 4.5 模型选择建议

| 场景    | 推荐模型           | 原因        |
| ----- | -------------- | --------- |
| 日常对话  | qwen3:8b       | 中文友好，体积适中 |
| 编程辅助  | qwen3-coder    | 编程优化      |
| 复杂推理  | deepseek-r1:7b | 推理能力强     |
| 低配置机器 | gemma3:4b      | 体积小、多模态   |
| 专业任务  | qwen3:32b      | 能力最强      |

---

## 五、API调用

### 5.1 启动服务

```bash
# 启动 Ollama 服务（默认端口 11434）
ollama serve

# 指定端口
OLLAMA_HOST=0.0.0.0:8080 ollama serve
```

### 5.2 REST API

**生成文本**：

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen3",
  "prompt": "为什么天空是蓝色的？"
}'
```

**对话接口**：

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3",
  "messages": [
    {"role": "user", "content": "你好"}
  ]
}'
```

**流式输出**：

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3",
  "messages": [
    {"role": "user", "content": "写一首诗"}
  ],
  "stream": true
}'
```

### 5.3 Python调用

**安装依赖**：

```bash
pip install ollama
```

**基本使用**：

```python
import ollama

# 生成文本
response = ollama.generate(model='qwen3', prompt='你好')
print(response['response'])

# 对话模式
response = ollama.chat(model='qwen3', messages=[
    {'role': 'user', 'content': '你好，请介绍一下自己'}
])
print(response['message']['content'])
```

**流式输出**：

```python
import ollama

stream = ollama.chat(
    model='qwen3',
    messages=[{'role': 'user', 'content': '写一首诗'}],
    stream=True
)

for chunk in stream:
    print(chunk['message']['content'], end='', flush=True)
```

### 5.4 OpenAI兼容API

Ollama提供OpenAI兼容的API接口：

```python
from openai import OpenAI

client = OpenAI(
    base_url='http://localhost:11434/v1',
    api_key='ollama',  # 必填但不使用
)

response = client.chat.completions.create(
    model="qwen3",
    messages=[
        {"role": "user", "content": "你好"}
    ]
)
print(response.choices[0].message.content)
```

### 5.5 与LangChain集成

```python
from langchain_community.llms import Ollama

llm = Ollama(model="qwen3")

response = llm.invoke("你好，请介绍一下自己")
print(response)
```

---

## 六、高级配置

### 6.1 环境变量

| 变量                       | 说明      | 默认值              |
| ------------------------ | ------- | ---------------- |
| OLLAMA_HOST              | 服务地址    | 127.0.0.1:11434  |
| OLLAMA_MODELS            | 模型存储路径  | ~/.ollama/models |
| OLLAMA_ORIGINS           | 允许的跨域来源 | *                |
| OLLAMA_NUM_PARALLEL      | 并行请求数   | 1                |
| OLLAMA_MAX_LOADED_MODELS | 最大加载模型数 | 1                |

### 6.2 GPU加速

```bash
# 查看GPU使用情况
nvidia-smi

# Ollama 自动检测并使用 GPU
# 无需额外配置

# 指定GPU
CUDA_VISIBLE_DEVICES=0 ollama run qwen3
```

### 6.3 模型参数调整

```bash
# 设置上下文长度
ollama run qwen3 --num-ctx 8192

# 设置温度
ollama run qwen3 --temperature 0.7

# 设置top_p
ollama run qwen3 --top-p 0.9
```

### 6.4 创建自定义模型

**创建Modelfile**：

```
FROM qwen3:8b

# 设置参数
PARAMETER temperature 0.7
PARAMETER num_ctx 4096

# 设置系统提示
SYSTEM 你是一个专业的编程助手，擅长Python开发。
```

**创建模型**：

```bash
ollama create my-model -f Modelfile
ollama run my-model
```

---

## 七、常见问题

### Q1: 模型下载速度慢？

**解决方案**：使用国内镜像或代理

```bash
# 设置代理
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
ollama pull qwen3
```

### Q2: 内存不足？

**解决方案**：使用量化模型或更小的模型

```bash
# 使用更小的模型
ollama run qwen3:8b

# 或使用量化版本（如果有）
ollama run qwen3:8b-q4
```

### Q3: 如何查看运行日志？

```bash
# macOS/Linux
journalctl -u ollama -f

# Windows
# 查看服务日志
```

### Q4: 如何更新模型？

```bash
# 重新拉取模型
ollama pull qwen3
```

### Q5: API调用报错？

**检查清单**：

1. 确认Ollama服务正在运行：`ollama serve`
2. 确认端口正确：默认11434
3. 确认模型已下载：`ollama list`

---

## 八、学习资源

### 8.1 官方资源

| 资源            | 链接                                              |
| ------------- | ----------------------------------------------- |
| Ollama官网      | https://ollama.com/                             |
| Ollama GitHub | https://github.com/ollama/ollama                |
| 模型库           | https://ollama.com/library                      |
| 文档            | https://github.com/ollama/ollama/tree/main/docs |

### 8.2 学习路径

1. **第一步**：安装Ollama并验证
2. **第二步**：下载并运行第一个模型（推荐qwen3:8b）
3. **第三步**：学习API调用
4. **第四步**：与LangChain/OpenAI集成
5. **第五步**：创建自定义模型

---

[← 上一篇](01-大模型基础.md) | [返回目录](../README.md) | [下一篇 →](03-vLLM生产级推理.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
