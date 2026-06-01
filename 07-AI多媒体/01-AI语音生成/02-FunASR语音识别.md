# FunASR语音识别（开源）

> **FunASR语音识别**：阿里开源的工业级语音识别工具

> **官方文档**：[FunASR GitHub](https://github.com/modelscope/FunASR)
> **GitHub**：[alibaba-damo-academy/FunASR](https://github.com/alibaba-damo-academy/FunASR)
> **GitHub Stars**：15.2k+
> **文档版本**：v1.2
> **更新时间**：2026-05-04

⚠️ **版本变更警告**：FunASR版本更新频繁，模型和API可能随版本变化。请以[GitHub仓库](https://github.com/modelscope/FunASR)为准。

📌 **版本要求**：

- Python >= 3.8
- funasr >= 1.0
- torch >= 1.13

FunASR（开源）是阿里巴巴达摩院开源的语音识别工具，提供高质量的中文语音识别能力，支持实时识别、离线识别、标点恢复等功能。

---

## 一、是什么

FunASR（开源）是阿里巴巴达摩院开源的语音识别工具，提供高质量的中文语音识别能力，支持实时识别、离线识别、标点恢复等功能。

### 应用场景

| 场景   | 说明        |
| ---- | --------- |
| 语音转写 | 会议记录、字幕生成 |
| 智能客服 | 语音交互系统    |
| 语音助手 | 语音控制应用    |
| 实时字幕 | 直播字幕生成    |

---

## 二、核心概念

### 2.1 FunASR架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        FunASR 识别架构                           │
├─────────────────────────────────────────────────────────────────┤
│  音频输入                                                        │
│  └── 音频文件/流式音频                                            │
├─────────────────────────────────────────────────────────────────┤
│  VAD 语音活动检测（FSMN-VAD）                                    │
│  └── 检测有效语音片段，过滤静音/噪声                              │
├─────────────────────────────────────────────────────────────────┤
│  ASR 语音识别（Paraformer）                                      │
│  ├── 非自回归模型，一次输出完整文本                               │
│  ├── Paraformer-zh：中文离线识别                                 │
│  └── Paraformer-zh-streaming：中文流式识别                       │
├─────────────────────────────────────────────────────────────────┤
│  后处理模块                                                      │
│  ├── 标点恢复（CT-Punc）：为文本添加标点                          │
│  ├── 逆文本正则化（ITN）：数字/日期等格式化                       │
│  └── 说话人分离（CAM++）：识别不同说话人                          │
├─────────────────────────────────────────────────────────────────┤
│  输出                                                            │
│  └── 带标点/说话人标注的识别文本                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 识别流程

| 步骤 | 模块 | 说明 |
|------|------|------|
| 1. 音频输入 | 原始音频 | WAV/PCM格式，建议16kHz采样率 |
| 2. VAD检测 | FSMN-VAD | 切分有效语音片段，过滤静音段 |
| 3. 声学编码 | Paraformer | 提取声学特征，非自回归解码 |
| 4. 文本输出 | Paraformer | 一次性输出完整识别文本 |
| 5. 标点恢复 | CT-Punc | 为识别文本添加标点符号 |
| 6. 说话人分离 | CAM++ | 识别不同说话人（可选） |

### 2.3 模型选择

| 模型 | 类型 | 特点 | 适用场景 |
|------|------|------|----------|
| Paraformer-zh | 非自回归ASR | 速度快、精度高、一次解码 | 离线中文识别 |
| Paraformer-zh-streaming | 流式ASR | 实时输出、低延迟 | 实时语音识别 |
| FSMN-VAD | 语音活动检测 | 轻量高效、准确切分 | 长音频预处理 |
| CT-Punc | 标点恢复 | 准确添加标点 | 文本后处理 |
| CAM++ | 说话人分离 | 区分不同说话人 | 会议记录、多人对话 |
| SeAe | 语音增强 | 降噪、去混响 | 噪声环境识别 |

---

## 三、核心特点

| 特点    | 说明             |
| ----- | -------------- |
| 中文效果好 | 针对中文优化，识别准确    |
| 工业级   | 生产可用，稳定可靠      |
| 实时识别  | 支持流式识别         |
| 多功能   | 支持VAD、标点恢复、ITN |
| 开源免费  | 完全开源，可商用       |
| 模型丰富  | 支持多种预训练模型      |

---

## 四、安装部署

### 4.1 安装FunASR

```bash
pip install funasr modelscope
```

### 4.2 安装额外依赖

```bash
pip install torch torchaudio
```

### 4.3 验证安装

```python
from funasr import AutoModel

model = AutoModel(model="paraformer-zh")
print("FunASR安装成功")
```

---

## 五、快速开始

### 5.1 基本语音识别

```python
from funasr import AutoModel

model = AutoModel(model="paraformer-zh")

result = model.generate(input="audio.wav")
print(result[0]["text"])
```

### 5.2 带标点的语音识别

```python
from funasr import AutoModel

model = AutoModel(
    model="paraformer-zh",
    punc_model="ct-punc"
)

result = model.generate(input="audio.wav")
print(result[0]["text"])
```

### 5.3 批量识别

```python
from funasr import AutoModel
import os

model = AutoModel(model="paraformer-zh")

audio_dir = "./audio_files"
audio_files = [os.path.join(audio_dir, f) for f in os.listdir(audio_dir) if f.endswith('.wav')]

results = model.generate(input=audio_files)

for i, result in enumerate(results):
    print(f"文件: {audio_files[i]}")
    print(f"文本: {result['text']}")
    print("---")
```

---

## 六、核心功能详解

### 6.1 离线语音识别

```python
from funasr import AutoModel

model = AutoModel(
    model="paraformer-zh",
    model_revision="v2.0.4",
    vad_model="fsmn-vad",
    vad_model_revision="v2.0.4",
    punc_model="ct-punc",
    punc_model_revision="v2.0.4",
)

result = model.generate(
    input="long_audio.wav",
    batch_size_s=300
)

print(result[0]["text"])
```

### 6.2 实时语音识别

```python
from funasr import AutoModel

model = AutoModel(
    model="paraformer-zh-streaming",
    model_revision="v2.0.4"
)

import asyncio
from funasr.utils.postprocess_utils import rich_transcription_postprocess

async def streaming_recognition(audio_stream):
    cache = {}
    text = ""

    async for chunk in audio_stream:
        result = model.generate(
            input=chunk,
            cache=cache,
            is_final=False
        )
        if result:
            text += rich_transcription_postprocess(result[0]["text"])

    result = model.generate(
        input=b"",
        cache=cache,
        is_final=True
    )
    if result:
        text += rich_transcription_postprocess(result[0]["text"])

    return text
```

### 6.3 语音活动检测（VAD）

```python
from funasr import AutoModel

vad_model = AutoModel(model="fsmn-vad")

result = vad_model.generate(input="audio.wav")

print("语音片段:")
for segment in result[0]["value"]:
    print(f"开始: {segment[0]}ms, 结束: {segment[1]}ms")
```

### 6.4 标点恢复

```python
from funasr import AutoModel

punc_model = AutoModel(model="ct-punc")

text_without_punc = "今天天气很好我们出去玩吧"
result = punc_model.generate(input=text_without_punc)
print(result[0]["text"])
```

### 6.5 说话人分离

```python
from funasr import AutoModel

model = AutoModel(
    model="paraformer-zh",
    vad_model="fsmn-vad",
    punc_model="ct-punc",
    spk_model="cam++"
)

result = model.generate(input="meeting.wav")

for segment in result[0]["sentence_info"]:
    print(f"说话人: {segment['spk']}")
    print(f"文本: {segment['text']}")
    print(f"时间: {segment['start']} - {segment['end']}")
    print("---")
```

---

## 七、与RAG集成

### 7.1 语音问答系统

```python
from funasr import AutoModel
from openai import OpenAI

asr_model = AutoModel(
    model="paraformer-zh",
    punc_model="ct-punc"
)

client = OpenAI(api_key="your-api-key")

def voice_qa(audio_file):
    result = asr_model.generate(input=audio_file)
    question = result[0]["text"]

    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": "你是一个友好的AI助手。"},
            {"role": "user", "content": question}
        ]
    )

    return {
        "question": question,
        "answer": response.choices[0].message.content
    }

result = voice_qa("question.wav")
print(f"问题: {result['question']}")
print(f"回答: {result['answer']}")
```

### 7.2 会议记录系统

```python
from funasr import AutoModel

model = AutoModel(
    model="paraformer-zh",
    vad_model="fsmn-vad",
    punc_model="ct-punc",
    spk_model="cam++"
)

def transcribe_meeting(audio_file, output_file):
    result = model.generate(input=audio_file)

    with open(output_file, "w", encoding="utf-8") as f:
        for segment in result[0]["sentence_info"]:
            speaker = segment.get("spk", "未知")
            text = segment["text"]
            start = segment["start"] / 1000
            end = segment["end"] / 1000

            line = f"[{start:.1f}s - {end:.1f}s] 说话人{speaker}: {text}\n"
            f.write(line)

    print(f"会议记录已保存到: {output_file}")

transcribe_meeting("meeting.wav", "meeting_minutes.txt")
```

---

## 八、模型选择

| 模型                      | 说明     | 适用场景   |
| ----------------------- | ------ | ------ |
| paraformer-zh           | 中文语音识别 | 通用中文识别 |
| paraformer-zh-streaming | 流式识别   | 实时语音识别 |
| fsmn-vad                | 语音活动检测 | 长音频处理  |
| ct-punc                 | 标点恢复   | 文本后处理  |
| cam++                   | 说话人分离  | 会议记录   |

---

## 九、常见问题

### 9.1 识别准确率低

**解决方案**：

- 确保音频质量良好
- 使用VAD模型处理长音频
- 选择合适的模型

### 9.2 内存占用高

**解决方案**：

- 使用量化模型
- 减小batch_size
- 分段处理长音频

---

## 十、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | FunASR基础概念 | Paraformer/FSMN-VAD/CT-Punc核心作用、识别流程、模型选择 | 能使用FunASR完成基本语音识别 |
| 掌握 | FunASR功能开发 | 离线/实时识别、VAD检测、标点恢复、说话人分离、与RAG集成 | 能搭建完整语音识别应用 |
| 精通 | 高级定制与优化 | 模型微调、流式架构设计、长音频处理优化、多模型Pipeline编排 | 能设计生产级语音识别系统 |

---

## 十一、学习资源

- [FunASR GitHub](https://github.com/alibaba-damo-academy/FunASR)
- [FunASR文档](https://github.com/alibaba-damo-academy/FunASR/blob/main/docs/tutorial.md)
- [ModelScope模型](https://www.modelscope.cn/models/iic/speech_paraformer-large_asr_nat-zh-cn-16k-common-vocab8404-pytorch)

---

> ⚠️ FunASR版本更新频繁，模型和API可能随版本变化，请以GitHub仓库为准

[← 上一篇](01-语音服务集成.md) | [返回目录](../README.md) | [下一篇 →](03-indextts2语音合成.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
