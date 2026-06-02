# D-ID数字人平台

> **D-ID数字人平台**：AI数字人视频生成，Creative Reality Studio创意现实工作室

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[D-ID](https://www.d-id.com/)

---

## 一、D-ID是什么

### 1.1 定义

D-ID是一家AI数字人视频生成平台，核心产品Creative Reality Studio允许用户通过上传照片、输入文本或音频即可生成逼真的数字人说话视频。支持照片驱动、文本转视频、多语言口型同步等功能，广泛应用于营销视频、培训内容、客户服务等场景。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 照片驱动 | 单张照片即可生成说话视频 |
| 文本转视频 | 输入文本自动生成配音和口型动画 |
| 多语言口型同步 | 支持120+语言，口型自动匹配 |
| Creative Reality | 创意现实工作室，一站式视频制作 |
| API集成 | 完善的REST API，支持批量生产 |
| 实时对话 | 支持实时数字人交互对话 |
| 多风格数字人 | 写实、卡通、插画等多种风格 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 营销视频 | 产品介绍、品牌宣传视频生成 |
| 企业培训 | 标准化培训视频批量制作 |
| 客户服务 | 数字人客服实时交互 |
| 社交媒体 | 短视频内容批量生产 |
| 电子商务 | 产品讲解和导购视频 |
| 新闻播报 | 自动化新闻视频生成 |

---

## 二、核心概念

### 2.1 Creative Reality Studio

Creative Reality Studio是D-ID的核心产品，提供一站式数字人视频制作环境。用户可以在Web界面中选择或上传数字人形象、编写脚本、选择语音，一键生成数字人说话视频。支持添加背景、字幕、品牌元素等，无需视频制作经验。

### 2.2 照片驱动（Photo-to-Video）

照片驱动是D-ID的标志性功能。用户上传一张正面人脸照片，D-ID的AI模型会分析面部特征，生成自然的说话动画，包括嘴型变化、面部微表情、头部轻微运动等。支持写实照片、AI生成人像、绘画风格图片等多种输入。

### 2.3 口型同步（Lip Sync）

D-ID的口型同步技术支持120+语言，能够根据音频内容自动生成匹配的嘴型动画。无论是文本转语音还是上传自定义音频，口型都能精确匹配发音节奏，实现自然流畅的说话效果。

### 2.4 API集成

D-ID提供完善的REST API，支持从数字人创建、视频生成到状态查询的完整工作流。API支持批量视频生产、Webhook回调通知、自定义数字人形象等功能，方便企业集成到现有系统中。

---

## 三、使用方法

### 3.1 网页端使用

1. 访问 [studio.d-id.com](https://studio.d-id.com/)
2. 登录账号
3. 选择或上传数字人形象
4. 输入脚本文本
5. 选择语音和语言
6. 点击"Generate"生成视频

### 3.2 API创建视频

```python
import requests

API_KEY = "your_api_key"
BASE_URL = "https://api.d-id.com"

headers = {
    "Authorization": f"Basic {API_KEY}",
    "Content-Type": "application/json",
}

def create_talk(image_url, text, voice_id="en-US-JennyNeural"):
    payload = {
        "source_url": image_url,
        "script": {
            "type": "text",
            "input": text,
            "provider": {
                "type": "microsoft",
                "voice_id": voice_id,
            },
        },
        "config": {
            "fluent": True,
            "pad_audio": 0.0,
        },
    }

    response = requests.post(
        f"{BASE_URL}/talks", json=payload, headers=headers
    )
    return response.json()

result = create_talk(
    image_url="https://example.com/photo.jpg",
    text="欢迎使用D-ID数字人视频生成平台，让我们一起创造精彩的数字人内容。",
    voice_id="zh-CN-XiaoxiaoNeural",
)

talk_id = result["id"]
print(f"视频生成任务ID: {talk_id}")
```

### 3.3 查询视频状态

```python
def get_talk_status(talk_id):
    response = requests.get(
        f"{BASE_URL}/talks/{talk_id}", headers=headers
    )
    data = response.json()
    return {
        "status": data.get("status"),
        "result_url": data.get("result_url"),
    }

status = get_talk_status(talk_id)
print(f"状态: {status['status']}")
if status["status"] == "done":
    print(f"视频URL: {status['result_url']}")
```

### 3.4 使用自定义音频

```python
def create_talk_with_audio(image_url, audio_url):
    payload = {
        "source_url": image_url,
        "script": {
            "type": "audio",
            "audio_url": audio_url,
        },
    }

    response = requests.post(
        f"{BASE_URL}/talks", json=payload, headers=headers
    )
    return response.json()

result = create_talk_with_audio(
    image_url="https://example.com/photo.jpg",
    audio_url="https://example.com/voice.mp3",
)
print(f"任务ID: {result['id']}")
```

### 3.5 批量视频生成

```python
import time

scripts = [
    "欢迎来到我们的产品发布会",
    "今天为大家介绍最新款智能手机",
    "这款手机拥有突破性的AI功能",
    "感谢观看，请访问我们的官网了解更多",
]

image_url = "https://example.com/speaker.jpg"
voice_id = "zh-CN-YunxiNeural"

tasks = []
for script in scripts:
    result = create_talk(image_url, script, voice_id)
    tasks.append(result["id"])
    print(f"已提交: {result['id']}")

while tasks:
    for task_id in tasks[:]:
        status = get_talk_status(task_id)
        if status["status"] == "done":
            print(f"完成: {task_id} -> {status['result_url']}")
            tasks.remove(task_id)
        elif status["status"] == "error":
            print(f"失败: {task_id}")
            tasks.remove(task_id)
    time.sleep(10)
```

### 3.6 实时对话（Clips API）

```python
def create_clip(image_url, text):
    payload = {
        "presenter_id": "your_presenter_id",
        "driver_id": "your_driver_id",
        "script": {
            "type": "text",
            "input": text,
            "provider": {
                "type": "microsoft",
                "voice_id": "zh-CN-XiaoxiaoNeural",
            },
        },
    }

    response = requests.post(
        f"{BASE_URL}/clips", json=payload, headers=headers
    )
    return response.json()

clip = create_clip(
    image_url="https://example.com/photo.jpg",
    text="你好，有什么可以帮助你的吗？",
)
print(f"对话片段ID: {clip['id']}")
```

---

## 四、与HeyGen对比

| 维度 | D-ID | HeyGen |
|------|------|--------|
| 核心定位 | 创意现实工作室 | 商业数字人视频 |
| 照片驱动 | ✅ 核心功能 | ✅ Photo Avatar |
| 数字人克隆 | ❌ | ✅ 2分钟视频克隆 |
| 模板系统 | 有限 | ✅ 丰富模板库 |
| 多语言 | 120+语言 | 40+语言 |
| 口型同步 | 优秀 | 优秀 |
| 实时对话 | ✅ Clips API | ✅ Interactive Avatar |
| API完善度 | 良好 | 优秀 |
| 4K输出 | ❌ 最高1080p | ✅ |
| 语音克隆 | 有限 | ✅ 完整语音克隆 |
| 批量生产 | ✅ API支持 | ✅ API支持 |
| 定价 | 积分制 | 订阅制 |
| 适用场景 | 创意营销、社交媒体 | 企业视频、培训、电商 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 社交媒体短视频 | D-ID网页端 | 快速生成，照片驱动 |
| 创意营销内容 | D-ID Creative Reality | 多风格数字人 |
| 企业培训视频 | HeyGen | 模板丰富，质量稳定 |
| 电商直播 | HeyGen Interactive | 实时交互能力 |
| 客户服务 | D-ID Clips API | 实时对话集成 |
| 批量视频生产 | D-ID API / HeyGen API | 两者均支持 |
| 个人数字分身 | HeyGen Avatar | 克隆效果更逼真 |
| 历史人物复活 | D-ID照片驱动 | 单张照片即可 |

---

## 六、学习资源

- [D-ID官网](https://www.d-id.com/)
- [D-ID API文档](https://docs.d-id.com/)
- [Creative Reality Studio](https://studio.d-id.com/)
- [D-ID GitHub示例](https://github.com/d-id)
- [D-ID博客](https://www.d-id.com/blog/)

---

[← 上一篇](05-HeyGen数字人.md) | [返回目录](../README.md)
