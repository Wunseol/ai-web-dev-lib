# LiblibAI平台

> **LiblibAI平台**：中国领先的AI创作平台

> **文档版本**：v1.0
> **更新时间**：2026-05-03

> **项目状态**：活跃维护
> **官方网址**：[LiblibAI](https://www.liblib.art/)
> **定位**：中国领先的AI创作平台

⚠️ **时效性提示**：LiblibAI平台功能与模型持续更新，API接口可能随版本变化，请以[官方文档](https://www.liblib.art/apis)为准。

---

## 一、是什么

LiblibAI（哩布哩布AI）是中国领先的AI创作平台，提供在线AI绘画、模型社区、API服务等功能。平台集成了多种主流AI模型，包括Seedance 2.0、可灵3.0、Seedream 5.0等。

### 应用场景

| 场景    | 说明           |
| ----- | ------------ |
| AI绘画  | 文生图、图生图、局部重绘 |
| 视频生成  | AI视频创作       |
| 模型社区  | 模型分享、下载、使用   |
| API服务 | 企业级API调用     |

---

## 二、核心概念

### 2.1 LiblibAI架构

LiblibAI采用云端一体化架构，将模型托管、在线推理、社区分享和API服务整合在同一平台：

```
┌─────────────────────────────────────────────────────────────────┐
│                    LiblibAI 架构                                 │
├─────────────────────────────────────────────────────────────────┤
│  用户接入层                                                      │
│  ├── Web在线生图界面（零门槛）                                    │
│  ├── API服务接口（企业级）                                       │
│  └── 模型社区（分享与下载）                                      │
├─────────────────────────────────────────────────────────────────┤
│  模型服务层                                                      │
│  ├── 图像生成模型（Seedream 5.0、全能图片模型V2等）              │
│  ├── 视频生成模型（Seedance 2.0、可灵3.0等）                     │
│  ├── LoRA风格模型库                                              │
│  └── 数字人模型                                                  │
├─────────────────────────────────────────────────────────────────┤
│  基础设施层                                                      │
│  ├── 云端GPU集群（无需本地部署）                                  │
│  ├── 模型管理与版本控制                                          │
│  └── 计费与配额系统                                              │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 模型社区

LiblibAI的模型社区是其核心特色之一，为中文用户提供了本地化的模型生态：

| 社区功能 | 说明 |
|----------|------|
| 模型分享 | 用户上传分享自定义模型与LoRA |
| 模型下载 | 一键下载模型到在线工作台使用 |
| 风格模板 | 预设风格模板，一键应用 |
| 提示词分享 | 社区提示词库，学习与复用 |
| 在线体验 | 无需下载，直接在线试用模型 |

### 2.3 在线生图流程

LiblibAI的在线生图流程简化了本地部署的复杂性：

```text
1. 选择模型 → 从模型库中选择基础模型
2. 配置LoRA → 可选加载风格LoRA模型
3. 输入提示词 → 正向/负向提示词
4. 设置参数 → 采样方法、步数、尺寸等
5. 生成图像 → 云端推理，无需本地GPU
6. 后处理 → 局部重绘、放大、编辑
7. 下载/分享 → 保存到本地或分享到社区
```

---

## 三、核心功能

### 3.1 支持的模型

| 模型                | 类型   | 说明             |
| ----------------- | ---- | -------------- |
| Seedance 2.0      | 视频生成 | 最强视频模型，15s音画同步 |
| 可灵 3.0            | 视频生成 | 最新多模态视频模型      |
| Seedream 5.0 Lite | 图像生成 | 指令响应更精准        |
| 全能图片模型V2          | 图像生成 | 支持联网图搜         |
| 星流图像大模型           | 图像生成 | 真懂美、高可控        |

### 3.2 在线WebUI

**功能特点**：

- 零门槛使用，无需本地部署
- 支持多种模型切换
- 提示词智能补全
- 风格预览
- 参数一键默认

### 3.3 模型社区

**社区功能**：

- 模型分享与下载
- LoRA模型库
- 风格模板
- 提示词分享

---

## 四、使用指南

### 4.1 注册登录

1. 访问 https://www.liblib.art/
2. 使用手机号或微信登录
3. 完成实名认证（部分功能需要）

### 4.2 在线生图

**基本流程**：

1. 选择模型
2. 输入提示词
3. 设置参数
4. 生成图像
5. 下载或编辑

**提示词示例**：

```
正向提示词：
best quality, masterpiece, ultra high res,
1girl, beautiful face, detailed eyes,
white dress, garden background, soft lighting

反向提示词：
low quality, bad anatomy, worst quality,
text, watermark, blurry
```

### 3.3 参数设置

| 参数     | 说明        | 推荐值                 |
| ------ | --------- | ------------------- |
| 采样方法   | 生成算法      | DPM++ 2M Karras     |
| 采样步数   | 迭代次数      | 20-30               |
| 提示词相关性 | CFG Scale | 7-9                 |
| 随机种子   | 控制随机性     | -1（随机）              |
| 图像尺寸   | 分辨率       | 512x512 或 1024x1024 |

---

## 四、API服务

### 4.1 API接入

**API开放平台**：https://www.liblib.art/apis

**支持功能**：

- 文生图API
- 图生图API
- 模型调用API
- LoRA调用

### 5.2 Python调用示例

```python
import httpx
import json
import base64

class LiblibAIClient:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.base_url = "https://openapi.liblibai.cloud"

    async def text_to_image(
        self,
        prompt: str,
        negative_prompt: str = "",
        width: int = 512,
        height: int = 512,
        steps: int = 20,
        cfg_scale: float = 7.0
    ):
        url = f"{self.base_url}/api/generate/text2img"

        headers = {
            "Authorization": f"Bearer {self.api_key}",
            "Content-Type": "application/json"
        }

        data = {
            "prompt": prompt,
            "negativePrompt": negative_prompt,
            "width": width,
            "height": height,
            "steps": steps,
            "cfgScale": cfg_scale
        }

        async with httpx.AsyncClient() as client:
            response = await client.post(url, headers=headers, json=data)
            result = response.json()

            if result.get("code") == 0:
                return result["data"]["images"]
            else:
                raise Exception(result.get("message"))

client = LiblibAIClient("your-api-key")
images = await client.text_to_image("a beautiful sunset over the ocean")
```

### 4.3 模型调用

```python
async def generate_with_model(
    model_id: str,
    prompt: str,
    lora_models: list = None
):
    url = f"{self.base_url}/api/generate/text2img"

    data = {
        "modelId": model_id,
        "prompt": prompt,
        "loraModels": lora_models or []
    }

    async with httpx.AsyncClient() as client:
        response = await client.post(url, headers=headers, json=data)
        return response.json()
```

---

## 六、高级功能

### 6.1 局部重绘

**使用场景**：

- 修改图像局部区域
- 添加或删除元素
- 修复图像瑕疵

**操作步骤**：

1. 上传原始图像
2. 使用画笔标记编辑区域
3. 输入编辑提示词
4. 生成并预览

### 6.2 图生图

**参数说明**：
| 参数 | 说明 | 范围 |
|------|------|------|
| 参考强度 | 原图影响程度 | 0.3-0.8 |
| 重绘幅度 | 修改程度 | 0.3-1.0 |

### 6.3 LoRA使用

```python
async def generate_with_lora(
    prompt: str,
    lora_model: str,
    lora_weight: float = 0.8
):
    data = {
        "prompt": prompt,
        "loraModels": [
            {
                "modelId": lora_model,
                "weight": lora_weight
            }
        ]
    }

    async with httpx.AsyncClient() as client:
        response = await client.post(url, headers=headers, json=data)
        return response.json()
```

---

## 七、数字人功能

### 7.1 功能介绍

LiblibAI已上线数字人功能，支持：

- 2D数字人生成
- 口型同步
- 表情控制
- 动作生成

### 7.2 使用流程

1. 上传人物照片
2. 输入驱动音频或文本
3. 选择数字人风格
4. 生成数字人视频

---

## 八、与其他平台对比

### 8.1 功能对比

| 平台           | 模型丰富度 | 中文支持  | API服务 | 价格    |
| ------------ | ----- | ----- | ----- | ----- |
| LiblibAI     | ★★★★★ | ★★★★★ | ★★★★☆ | 免费+付费 |
| Civitai      | ★★★★★ | ★★☆☆☆ | ★★☆☆☆ | 免费    |
| Hugging Face | ★★★★★ | ★★★☆☆ | ★★★★★ | 免费+付费 |
| Tensor.art   | ★★★★☆ | ★★★☆☆ | ★★★☆☆ | 免费+付费 |

### 8.2 适用场景

| 场景   | 推荐平台         |
| ---- | ------------ |
| 中文用户 | LiblibAI     |
| 模型探索 | Civitai      |
| 技术开发 | Hugging Face |
| 快速生成 | Tensor.art   |

---

## 九、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | LiblibAI基本概念 | 平台架构、核心功能、模型生态 | 能说清LiblibAI的定位和核心功能 |
| 了解 | 注册与在线生图 | 账号注册、模型选择、基本提示词 | 能在线生成基本图像 |
| 掌握 | 在线生图技巧 | 提示词编写、参数调优、风格预设 | 能通过参数调整生成高质量图像 |
| 掌握 | 图生图与局部重绘 | 参考图上传、重绘强度、蒙版编辑 | 能进行图像编辑和局部修改 |
| 掌握 | LoRA与模型管理 | LoRA加载、权重调节、模型选择 | 能使用LoRA定制风格生成图像 |
| 精通 | API集成 | API调用、Python SDK、批量生成 | 能通过API实现自动化图像生成 |
| 精通 | 高级应用 | 数字人功能、视频生成、工作流优化 | 能综合运用平台能力完成复杂创作任务 |

---

## 十、学习资源

- [LiblibAI官网](https://www.liblib.art/)
- [API文档](https://www.liblib.art/apis)
- [经验教学](https://www.liblib.art/teaching)
- [模型社区](https://www.liblib.art/models)

---

> ⚠️ LiblibAI平台功能与模型持续更新，API接口可能随版本变化

[← 上一篇](05-GPT-Image-2图像生成.md) | [返回目录](../README.md) | [下一篇 →](07-Stable Diffusion WebUI详解.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
