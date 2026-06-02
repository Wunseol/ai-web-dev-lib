# Whisper语音识别

> **Whisper语音识别**：OpenAI开源多语言语音识别（ASR），支持99种语言

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[OpenAI Whisper](https://github.com/openai/whisper)

---

## 一、Whisper是什么

### 1.1 定义

Whisper是OpenAI于2022年开源的自动语音识别（ASR）系统，基于68万小时多语言多任务监督数据训练而成。支持99种语言的语音识别、语音翻译、语言检测和时间戳对齐，是目前开源领域最具影响力的通用语音识别模型。最新版本Whisper large-v3在多语言识别精度和鲁棒性上进一步提升。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 多语言识别 | 支持99种语言的语音转文字 |
| 语音翻译 | 将任意语言语音翻译为英文文本 |
| 鲁棒性强 | 在噪声、口音、低质量音频下表现优异 |
| 时间戳对齐 | 支持词级和句级时间戳 |
| 语言检测 | 自动识别音频所属语言 |
| 开源免费 | 完全开源，可本地部署和商用 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 多语言字幕 | 视频、会议多语言字幕自动生成 |
| 语音转写 | 采访、播客、会议录音转文字 |
| 语音翻译 | 跨语言语音内容实时翻译 |
| 语言检测 | 自动识别音频语言类型 |
| 语音助手 | 多语言语音交互系统 |
| 媒体处理 | 批量音视频内容转录与索引 |

---

## 二、核心概念

### 2.1 模型规模

Whisper提供5种不同规模的模型，从tiny到large-v3，在速度和精度之间提供灵活选择。

| 模型 | 参数量 | 英文模型 | 多语言模型 | 显存需求 | 相对速度 |
|------|--------|----------|------------|----------|----------|
| tiny | 39M | ✓ | ✓ | ~1GB | 32x |
| base | 74M | ✓ | ✓ | ~1GB | 16x |
| small | 244M | ✓ | ✓ | ~2GB | 6x |
| medium | 769M | ✓ | ✓ | ~5GB | 2x |
| large-v3 | 1550M | - | ✓ | ~10GB | 1x |

### 2.2 多语言识别

Whisper的多语言能力源于其训练数据覆盖99种语言。模型采用Encoder-Decoder Transformer架构，输入为Mel频谱图，输出为文本token序列。多语言识别时，模型会自动检测语言并转录为原始文字。

### 2.3 语音翻译

Whisper支持将任意语言的语音直接翻译为英文文本。翻译任务与识别任务共享同一模型架构，通过任务token区分识别（transcribe）和翻译（translate）模式。翻译质量在常见语言上接近专业翻译水平。

### 2.4 时间戳对齐

Whisper支持两种时间戳模式：句级时间戳（segment-level）默认输出，标识每个句子的起止时间；词级时间戳（word-level）通过`word_timestamps=True`参数启用，可精确到每个单词的时间对齐，适用于字幕制作和语音编辑场景。

### 2.5 架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                     Whisper 识别架构                             │
├─────────────────────────────────────────────────────────────────┤
│  音频输入                                                        │
│  └── WAV/MP3等格式，自动重采样至16kHz                            │
├─────────────────────────────────────────────────────────────────┤
│  特征提取                                                        │
│  └── Mel频谱图：80维对数Mel滤波器组，30ms窗口，20ms步长           │
├─────────────────────────────────────────────────────────────────┤
│  Encoder（编码器）                                               │
│  └── Transformer编码器，提取音频表征                              │
├─────────────────────────────────────────────────────────────────┤
│  Decoder（解码器）                                               │
│  ├── 特殊token：<|start|> <|lang|> <|task|> <|notimestamps|>   │
│  ├── 识别模式：输出原始语言文本                                   │
│  ├── 翻译模式：输出英文文本                                      │
│  └── 时间戳：嵌入文本中的时间标记                                 │
├─────────────────────────────────────────────────────────────────┤
│  输出                                                            │
│  └── 带时间戳的识别/翻译文本                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、安装与使用

### 3.1 安装Whisper

```bash
pip install openai-whisper
```

### 3.2 安装FFmpeg

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install ffmpeg

# macOS
brew install ffmpeg

# Windows（使用Chocolatey）
choco install ffmpeg

# Windows（使用winget）
winget install Gyan.FFmpeg
```

### 3.3 基本语音识别

```python
import whisper

model = whisper.load_model("base")

result = model.transcribe("audio.mp3")
print(result["text"])
```

### 3.4 指定语言识别

```python
import whisper

model = whisper.load_model("small")

result = model.transcribe("chinese_audio.mp3", language="zh")
print(result["text"])
```

### 3.5 语音翻译

```python
import whisper

model = whisper.load_model("small")

result = model.transcribe("chinese_audio.mp3", task="translate")
print(result["text"])
```

### 3.6 词级时间戳

```python
import whisper

model = whisper.load_model("small")

result = model.transcribe("audio.mp3", word_timestamps=True)

for segment in result["segments"]:
    for word in segment["words"]:
        print(f"[{word['start']:.2f}s - {word['end']:.2f}s] {word['word']}")
```

### 3.7 语言检测

```python
import whisper

model = whisper.load_model("base")

audio = whisper.load_audio("audio.mp3")
audio = whisper.pad_or_trim(audio)
mel = whisper.log_mel_spectrogram(audio).to(model.device)

_, probs = model.detect_language(mel)
detected_lang = max(probs, key=probs.get)
print(f"检测到语言: {detected_lang}，置信度: {probs[detected_lang]:.2f}")
```

### 3.8 批量转录

```python
import whisper
import os

model = whisper.load_model("medium")

audio_dir = "./audio_files"
results = []

for filename in sorted(os.listdir(audio_dir)):
    if filename.endswith((".mp3", ".wav", ".m4a")):
        filepath = os.path.join(audio_dir, filename)
        result = model.transcribe(filepath)
        results.append({
            "file": filename,
            "text": result["text"],
            "language": result["language"]
        })
        print(f"已处理: {filename}")

for r in results:
    print(f"\n文件: {r['file']}")
    print(f"语言: {r['language']}")
    print(f"文本: {r['text'][:100]}...")
```

### 3.9 生成SRT字幕

```python
import whisper

model = whisper.load_model("small")

result = model.transcribe("video.mp4")

def format_timestamp(seconds):
    hours = int(seconds // 3600)
    minutes = int((seconds % 3600) // 60)
    secs = int(seconds % 60)
    millis = int((seconds % 1) * 1000)
    return f"{hours:02d}:{minutes:02d}:{secs:02d},{millis:03d}"

with open("output.srt", "w", encoding="utf-8") as f:
    for i, segment in enumerate(result["segments"], 1):
        start = format_timestamp(segment["start"])
        end = format_timestamp(segment["end"])
        f.write(f"{i}\n")
        f.write(f"{start} --> {end}\n")
        f.write(f"{segment['text'].strip()}\n\n")

print("SRT字幕文件已生成: output.srt")
```

---

## 四、与FunASR对比

| 维度 | Whisper | FunASR |
|------|---------|--------|
| 开发方 | OpenAI | 阿里达摩院 |
| 训练数据 | 68万小时多语言 | 6万小时中文为主 |
| 语言支持 | 99种语言 | 中文为主，部分英文 |
| 中文识别 | 优秀 | 极佳（中文专项优化） |
| 英文识别 | 极佳 | 良好 |
| 实时识别 | 不原生支持（需whisper-streaming） | 原生支持流式识别 |
| 标点恢复 | 不支持（需后处理） | 原生支持CT-Punc |
| 说话人分离 | 不支持（需配合pyannote） | 原生支持CAM++ |
| 语音翻译 | 支持（翻译为英文） | 不支持 |
| 部署难度 | 简单（pip install） | 中等（需配置多模型） |
| 模型规模 | tiny~large-v3 | Paraformer系列 |
| 商用许可 | MIT | MIT |

---

## 五、适用场景

| 场景 | 推荐模型 | 说明 |
|------|----------|------|
| 多语言字幕生成 | medium / large-v3 | 需要高精度多语言识别 |
| 快速语音转写 | tiny / base | 对速度要求高，精度可接受 |
| 语音翻译 | medium / large-v3 | 翻译任务需要较大模型 |
| 会议记录 | small / medium | 平衡速度与精度 |
| 播客转录 | medium | 长音频需要较好鲁棒性 |
| 视频字幕 | small + 词级时间戳 | 需要精确时间对齐 |
| 语言检测 | tiny / base | 检测任务不需要大模型 |
| 嵌入式/边缘部署 | tiny | 资源受限环境 |

---

## 六、学习资源

- [OpenAI Whisper GitHub](https://github.com/openai/whisper)
- [Whisper论文](https://cdn.openai.com/papers/whisper.pdf)
- [Whisper API文档](https://platform.openai.com/docs/guides/speech-to-text)
- [whisper-streaming](https://github.com/ufal/whisper-streaming)
- [WhisperX（加速+对齐）](https://github.com/m-bain/whisperX)
- [insanely-fast-whisper](https://github.com/Vaibhavs10/insanely-fast-whisper)

---

[← 上一篇](04-ElevenLabs语音合成.md) | [返回目录](../README.md)
