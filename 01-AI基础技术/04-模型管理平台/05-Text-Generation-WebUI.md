# Text-Generation-WebUI

> **Text-Generation-WebUI**：Gradio风格本地模型界面

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Text-Generation-WebUI GitHub](https://github.com/oobabooga/text-generation-webui)

Text-Generation-WebUI（简称oobabooga）是一个流行的开源Web界面，用于运行大语言模型，提供丰富的功能和自定义选项。

---

## 一、是什么

Text-Generation-WebUI是一个基于Gradio的大模型Web界面，支持多种模型后端和推理引擎，功能丰富且高度可定制。

### 核心特点

| 特点 | 说明 |
|------|------|
| 多后端支持 | transformers、llama.cpp、ExLlamaV2等 |
| 丰富界面 | 聊天、笔记本、默认模式 |
| 扩展系统 | 支持插件扩展功能 |
| 模型管理 | 内置模型下载和管理 |
| API接口 | 支持API调用 |

### 与其他方案对比

| 特性 | Text-Generation-WebUI | LM Studio | Ollama |
|------|----------------------|-----------|--------|
| 界面 | Web界面 | 桌面应用 | 命令行 |
| 定制性 | 高 | 中 | 低 |
| 扩展性 | 插件系统 | 无 | 无 |
| 学习曲线 | 中等 | 简单 | 简单 |

---

## 二、安装部署

### 2.1 一键安装

**Windows**：
```bash
# 下载安装脚本
curl -LO https://github.com/oobabooga/text-generation-webui/releases/download/installer/installer.bat
./installer.bat
```

**Linux/macOS**：
```bash
curl -LO https://github.com/oobabooga/text-generation-webui/releases/download/installer/installer.sh
chmod +x installer.sh
./installer.sh
```

### 2.2 手动安装

```bash
# 克隆仓库
git clone https://github.com/oobabooga/text-generation-webui
cd text-generation-webui

# 创建虚拟环境
conda create -n textgen python=3.11
conda activate textgen

# 安装依赖
pip install -r requirements.txt
```

### 2.3 启动服务

```bash
python server.py
```

访问 http://localhost:7860 使用Web界面。

---

## 三、模型管理

### 3.1 下载模型

**方式一：界面下载**
1. 点击"Model"标签
2. 输入Hugging Face模型ID
3. 点击"Download"

**方式二：命令行**
```bash
python download-model.py Qwen/Qwen2.5-7B-Instruct
```

### 3.2 模型格式支持

| 格式 | 说明 | 后端 |
|------|------|------|
| PyTorch (.bin) | 原始格式 | transformers |
| Safetensors | 安全格式 | transformers |
| GGUF | 量化格式 | llama.cpp |
| EXL2 | 高效格式 | ExLlamaV2 |

---

## 四、使用指南

### 4.1 界面模式

| 模式 | 说明 |
|------|------|
| Default | 单次问答模式 |
| Notebook | 连续对话模式 |
| Chat | 聊天模式 |

### 4.2 参数设置

| 参数 | 说明 | 建议值 |
|------|------|--------|
| temperature | 随机性 | 0.7 |
| top_p | 核采样 | 0.9 |
| top_k | Top-K采样 | 40 |
| repetition_penalty | 重复惩罚 | 1.1 |
| max_new_tokens | 最大输出 | 512 |

### 4.3 推理后端选择

| 后端 | 适用场景 |
|------|----------|
| transformers | 通用，支持最广 |
| llama.cpp | GGUF模型，CPU友好 |
| ExLlamaV2 | 高速GPU推理 |
| AutoGPTQ | GPTQ量化模型 |

---

## 五、API使用

### 5.1 启动API

```bash
python server.py --api --listen
```

### 5.2 API调用示例

```python
import requests

url = "http://localhost:5000/api/v1/generate"
payload = {
    "prompt": "你好，请介绍一下自己",
    "max_new_tokens": 256,
    "temperature": 0.7
}

response = requests.post(url, json=payload)
print(response.json())
```

### 5.3 OpenAI兼容API

```bash
python server.py --api --extensions openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:5000/v1",
    api_key="dummy"
)

response = client.chat.completions.create(
    model="local-model",
    messages=[{"role": "user", "content": "你好"}]
)
```

---

## 六、扩展功能

### 6.1 安装扩展

```bash
# 扩展目录
cd extensions
git clone https://github.com/xxx/extension-name
```

### 6.2 常用扩展

| 扩展 | 功能 |
|------|------|
| openai | OpenAI兼容API |
| superbooga | 长文本处理 |
| whisper_stt | 语音输入 |
| sd_api_pictures | 图像生成 |

---

## 七、学习资源

- [Text-Generation-WebUI GitHub](https://github.com/oobabooga/text-generation-webui)
- [Wiki文档](https://github.com/oobabooga/text-generation-webui/wiki)
- [扩展列表](https://github.com/oobabooga/text-generation-webui/wiki/Extensions)

---

[← 上一篇](04-Lobe Chat部署.md) | [返回目录](../README.md) | [下一篇 →](06-Cherry Studio使用.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
