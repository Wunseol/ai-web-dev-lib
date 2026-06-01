# Stable Audio详解

> **Stable Audio**：Stability AI出品的AI音频生成平台，支持本地部署

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方网站**：[stableaudio.com](https://stableaudio.com/)
> **开源模型**：[stability-ai/stable-audio-open-1.0](https://huggingface.co/stability-ai/stable-audio-open-1.0)
> ⚠️ **时效性**：AI音频生成领域发展迅速，本文档内容可能随模型更新而变化

---

## 一、概述

### 1.1 是什么

Stable Audio是Stability AI推出的AI音频生成平台，支持文字生成音乐和音效。其独特之处在于既提供在线服务，也开源了模型支持本地部署，适合需要数据隐私或定制化的用户。

**核心定义**：可本地部署的AI音频生成平台，音乐与音效双支持。

**本质**：从"云端依赖"转向"本地可控"的开源音频生成方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 开源可用 | 模型开源，可本地部署 |
| 音效生成 | 支持音乐和音效生成 |
| 本地部署 | 数据隐私保护 |
| 多种时长 | 支持不同长度音频生成 |
| 高质量输出 | 专业级音频质量 |

### 1.3 应用场景

| 场景 | 说明 |
|------|------|
| 游戏开发 | 生成游戏音效和背景音乐 |
| 视频制作 | 创作视频配乐 |
| 音乐制作 | 快速音乐原型 |
| 数据隐私 | 本地部署保护数据 |

---

## 二、核心概念

### 2.1 Stable Audio架构

Stable Audio基于Stability AI的音频生成架构，核心采用潜在扩散模型（Latent Diffusion Model）实现音频生成。系统由文本编码器（T5/CLAP）、潜在扩散模型和VAE解码器三部分组成。文本编码器将输入描述转化为语义向量，扩散模型在潜在空间中迭代去噪生成音频表征，最终通过VAE解码器还原为高质量音频波形。

### 2.2 音频扩散模型

Stable Audio的核心是音频扩散模型，其工作原理基于逐步去噪的过程：

```
随机噪声 → 扩散去噪（N步） → 潜在音频表征 → VAE解码 → 音频波形
```

| 阶段 | 说明 |
|------|------|
| 前向扩散 | 将真实音频逐步添加噪声，直到变为纯随机噪声 |
| 反向去噪 | 从随机噪声出发，逐步去噪还原音频 |
| 条件引导 | 通过文本条件引导去噪方向，生成符合描述的音频 |
| 潜在空间 | 在压缩的潜在空间中操作，大幅降低计算成本 |

### 2.3 参数控制

Stable Audio提供丰富的参数控制，是区别于Suno/Udio等云端平台的核心优势：

| 参数 | 范围 | 说明 |
|------|------|------|
| steps | 50-200 | 去噪步数，越高音质越精细，生成越慢 |
| cfg_scale | 1-15 | 分类器自由引导强度，越高越贴合提示词 |
| seconds_total | 1-60 | 生成音频时长（秒） |
| seed | 任意整数 | 随机种子，固定种子可复现结果 |
| sampling_rate | 44100 | 输出采样率 |
| noise_level | 0-1 | 初始噪声水平 |

---

## 三、核心功能

### 3.1 功能列表

| 功能 | 说明 |
|------|------|
| 文字生成音乐 | 输入描述生成音乐 |
| 文字生成音效 | 生成各种环境音效 |
| 时长控制 | 指定音频长度 |
| 风格控制 | 选择音乐风格 |
| 本地部署 | 使用开源模型 |
| API调用 | 通过API生成音频 |

### 3.2 使用方式

**在线使用**：

1. 访问 [stableaudio.com](https://stableaudio.com/)
2. 输入音频描述
3. 设置时长
4. 点击生成
5. 下载音频

**本地部署**：

```python
# 安装依赖
pip install stable-audio-tools

# 加载模型
from stable_audio_tools import get_pretrained_model
model, model_config = get_pretrained_model("stability-ai/stable-audio-open-1.0")

# 生成音频
prompt = "A peaceful piano melody in a minor key"
audio = model.generate(prompt, seconds=30)
```

### 3.3 价格方案

| 方案 | 价格 | 额度 |
|------|------|------|
| 免费版 | 免费 | 每月20次生成 |
| Pro | $12/月 | 500次生成 |
| Enterprise | 定制 | 无限制 |

---

## 四、学习内容与深度

| 知识点 | 了解 | 掌握 | 精通 |
|--------|------|------|------|
| Stable Audio平台 | 知道Stable Audio是开源音频生成平台 | 能使用在线/本地方式生成音乐和音效 | 能深度定制模型参数，优化生成质量 |
| 音频扩散模型原理 | 知道扩散模型可生成音频 | 理解去噪过程和条件引导机制 | 能调整扩散参数实现精确控制 |
| 参数调优 | 知道steps和cfg_scale参数 | 能根据需求调整参数组合 | 能针对不同场景制定最优参数策略 |
| 本地部署 | 知道Stable Audio支持本地部署 | 能完成本地部署和基本使用 | 能进行模型微调和自定义训练 |
| 音效生成 | 知道可生成环境音效 | 能生成各类游戏/影视音效 | 能构建完整的音效生成管线 |

---

## 五、本地部署详解

### 5.1 环境要求

| 要求 | 说明 |
|------|------|
| GPU | NVIDIA GPU，至少8GB显存 |
| 内存 | 至少16GB RAM |
| 存储 | 至少20GB空间 |
| Python | 3.8+ |

### 5.2 安装步骤

```bash
# 克隆仓库
git clone https://github.com/Stability-AI/stable-audio-tools.git
cd stable-audio-tools

# 创建虚拟环境
python -m venv venv
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 下载模型
huggingface-cli download stability-ai/stable-audio-open-1.0
```

### 5.3 代码示例

```python
import torch
from stable_audio_tools import get_pretrained_model
from stable_audio_tools.inference.generation import generate_audio

# 加载模型
model, model_config = get_pretrained_model("stability-ai/stable-audio-open-1.0")
model = model.to('cuda')

# 生成音频
prompt = "A cinematic orchestral piece with strings and brass"
audio = generate_audio(
    model,
    prompt=prompt,
    seconds_total=30,
    steps=100,
    cfg_scale=7.0
)

# 保存音频
import soundfile as sf
sf.write("output.wav", audio.cpu().numpy(), 44100)
```

---

## 六、最佳实践

### 6.1 提示词技巧

| 类型 | 示例 |
|------|------|
| 音乐 | "A gentle piano melody, classical style" |
| 音效 | "Rain falling on a tin roof, ambient" |
| 环境 | "Forest sounds with birds chirping" |
| 氛围 | "Cinematic tension building, orchestral" |

### 6.2 参数调优

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| steps | 50-150 | 生成步数，越高越精细 |
| cfg_scale | 5-10 | 提示词引导强度 |
| seconds | 10-60 | 音频时长 |

---

## 七、与其他工具对比

| 特性 | Stable Audio | Suno | Udio |
|------|--------------|------|------|
| 本地部署 | ✅ | ❌ | ❌ |
| 人声演唱 | ❌ | ✅ | ✅ |
| 音效生成 | ✅ | ❌ | ❌ |
| 开源 | ✅ | ❌ | ❌ |
| 音质 | ★★★★☆ | ★★★★★ | ★★★★★ |

---

## 八、学习资源

### 8.1 官方资源

- [Stable Audio官网](https://stableaudio.com/)
- [开源模型](https://huggingface.co/stability-ai/stable-audio-open-1.0)
- [GitHub仓库](https://github.com/Stability-AI/stable-audio-tools)

### 8.2 相关教程

- [Stable Audio文档](https://stableaudio.com/documentation)
- [本地部署教程](https://github.com/Stability-AI/stable-audio-tools#installation)

---

> 📅验证日期：2026-05-04

[← 上一篇](03-Udio详解.md) | [返回目录](../README.md) | [下一篇 →](05-MusicGen详解.md)

> 文档更新时间：2026-05-04
> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
