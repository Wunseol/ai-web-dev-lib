# Fooocus详解（开源）

> **Fooocus详解**：简化版Stable Diffusion界面

> **官方文档**：[Fooocus GitHub](https://github.com/lllyasviel/Fooocus)
> **GitHub**：[lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus)
> **GitHub Stars**：46k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **项目状态警告**：Fooocus维护活跃度下降（更新频率降低），建议关注ComfyUI作为替代方案。

📌 **版本要求**：

- Python >= 3.8
- CUDA >= 11.x（GPU版本）
- 显存 >= 8GB（推荐）

Fooocus（开源）是简化版的Stable Diffusion界面，专注于图像生成，操作简单，适合快速上手。

---

## 一、是什么

Fooocus（开源）是基于Stable Diffusion的简化版图像生成界面，由ControlNet作者开发，专注于易用性和生成质量。

### 应用场景

| 场景     | 说明          |
| ------ | ----------- |
| 快速图像生成 | 简单几步生成高质量图像 |
| AI绘画入门 | 无需复杂设置即可上手  |
| 设计灵感   | 快速生成设计参考图   |
| 内容创作   | 生成文章配图、封面图  |

---

## 二、核心概念

### 2.1 Fooocus架构

Fooocus采用极简封装架构，在Stable Diffusion底层之上自动处理参数优化，用户只需关注提示词输入：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Fooocus 架构                                  │
├─────────────────────────────────────────────────────────────────┤
│  用户界面层                                                      │
│  ├── 提示词输入（正向）                                          │
│  ├── 图像尺寸选择                                                │
│  ├── 风格预设选择                                                │
│  └── 图生图/局部重绘入口                                         │
├─────────────────────────────────────────────────────────────────┤
│  自动优化层（核心差异）                                           │
│  ├── 自动选择采样器与步数                                        │
│  ├── 自动配置CFG Scale                                          │
│  ├── 自动应用Refiner模型                                        │
│  ├── 自动处理负面提示词                                          │
│  └── 自动优化显存占用                                            │
├─────────────────────────────────────────────────────────────────┤
│  SD推理层                                                        │
│  ├── SDXL模型加载                                                │
│  ├── LoRA风格模型加载                                            │
│  └── VAE解码与图像输出                                           │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 与SD WebUI差异

| 对比维度 | SD WebUI | Fooocus |
|----------|----------|---------|
| 设计理念 | 暴露所有参数供用户调节 | 自动优化参数，用户只管提示词 |
| 默认模型 | SD 1.5 | SDXL |
| 参数数量 | 20+可调参数 | 仅提示词、尺寸、风格 |
| 负面提示词 | 需手动编写 | 自动优化，通常无需设置 |
| Refiner | 需手动配置 | 自动应用 |
| 适用人群 | 中高级用户 | 零基础入门 |

### 2.3 自动优化策略

Fooocus的核心竞争力在于自动优化策略，由ControlNet作者基于经验精心调校：

| 优化项 | 策略说明 |
|--------|----------|
| 采样器 | 自动选择最优采样器，无需用户选择 |
| 采样步数 | 根据模型和分辨率自动设定合理步数 |
| CFG Scale | 自动配置最佳提示词引导强度 |
| Refiner | 自动在合适步数切换Refiner模型提升细节 |
| 负面提示词 | 内置高质量负面提示词，用户无需手动编写 |
| 显存管理 | 自动检测显存并选择最优配置 |

---

## 三、核心特点

| 特点    | 说明          |
| ----- | ----------- |
| 简单易用  | 极简界面，几步生成图像 |
| 自动优化  | 自动应用最佳参数    |
| 质量优先  | 专注生成高质量图像   |
| 开源免费  | 完全开源，可商用    |
| 资源占用低 | 4GB显存即可运行   |
| 模型丰富  | 支持多种SD模型    |

---

## 四、安装部署

### 3.1 Windows安装

1. 下载安装包：https://github.com/lllyasviel/Fooocus/releases
2. 解压到任意目录
3. 运行 `run.bat`
4. 等待模型下载完成
5. 浏览器访问 http://127.0.0.1:7865

### 3.2 Python安装

```bash
git clone https://github.com/lllyasviel/Fooocus.git
cd Fooocus
python -m venv fooocus_env
fooocus_env\Scripts\activate
pip install -r requirements_versions.txt
python entry_with_update.py
```

### 3.3 Docker部署

```bash
docker run -d -p 7865:7865 \
  -v fooocus_models:/app/models \
  --gpus all \
  fooocus/fooocus
```

---

## 五、快速开始

### 4.1 基本使用

1. 打开浏览器访问 http://127.0.0.1:7865
2. 在提示词框输入描述
3. 点击"Generate"生成图像
4. 等待生成完成

### 4.2 提示词示例

```
a beautiful sunset over the ocean, golden hour, cinematic lighting
```

```
一个美丽的中国古典园林，春天，樱花盛开，高清摄影
```

### 4.3 使用风格预设

Fooocus内置多种风格预设：

- Fooocus V2（默认）
- Fooocus Photograph
- Fooocus Anime
- Cinematic Default
- SAI 3D Art

---

## 六、核心功能详解

### 5.1 提示词输入

**正向提示词**：

- 描述想要生成的内容
- 支持中英文
- 建议使用具体描述

**负向提示词**：

- 描述不想出现的内容
- Fooocus自动优化，通常无需手动设置

### 5.2 图像尺寸

| 尺寸        | 适用场景  |
| --------- | ----- |
| 512x512   | 快速预览  |
| 1024x1024 | 正方形图像 |
| 1024x768  | 横向图像  |
| 768x1024  | 纵向图像  |
| 1536x1536 | 高清图像  |

### 5.3 图生图

```python
# 使用API进行图生图
import requests

url = "http://127.0.0.1:7865/sdapi/v1/img2img"
data = {
    "prompt": "a beautiful landscape",
    "init_images": ["base64_encoded_image"],
    "denoising_strength": 0.7
}

response = requests.post(url, json=data)
```

### 5.4 局部重绘

1. 上传原始图像
2. 使用画笔标记需要修改的区域
3. 输入修改描述
4. 点击生成

### 5.5 模型切换

Fooocus支持多种模型：

- Juggernaut XL（写实风格）
- DreamShaper XL（通用风格）
- Realistic Stock Photo（照片风格）
- Anime（动漫风格）

---

## 七、高级功能

### 6.1 风格混合

```python
# 使用多个风格
styles = ["Fooocus Photograph", "Cinematic Default"]
```

### 6.2 参考图像

1. 上传参考图像
2. 设置参考强度
3. 生成相似风格图像

### 6.3 图像放大

```python
# API调用放大
import requests

url = "http://127.0.0.1:7865/sdapi/v1/extra-single-image"
data = {
    "image": "base64_encoded_image",
    "resize_mode": 1,
    "upscaling_resize": 2
}

response = requests.post(url, json=data)
```

---

## 八、与其他工具对比

| 对比项  | Fooocus | ComfyUI | WebUI |
| ---- | ------- | ------- | ----- |
| 易用性  | ★★★★★   | ★★☆☆☆   | ★★★★☆ |
| 灵活性  | ★★★☆☆   | ★★★★★   | ★★★★☆ |
| 学习曲线 | 平缓      | 陡峭      | 中等    |
| 显存占用 | 低       | 低       | 高     |
| 推荐场景 | 快速生成    | 专业用户    | 通用    |

---

## 九、常见问题

### 8.1 显存不足

**问题**：CUDA out of memory

**解决方案**：

- 降低图像尺寸
- 关闭其他GPU程序
- 使用CPU模式（较慢）

### 8.2 生成速度慢

**问题**：生成时间过长

**解决方案**：

- 减少生成数量
- 使用更小的模型
- 升级GPU

### 8.3 图像质量不佳

**问题**：生成图像不符合预期

**解决方案**：

- 优化提示词
- 尝试不同风格预设
- 切换模型

---

## 十、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | Fooocus基本概念 | 架构特点、与WebUI差异、自动优化策略 | 能说清Fooocus的定位和核心优势 |
| 了解 | 安装与基本操作 | 下载安装、界面操作、基本文生图 | 能完成安装并生成第一张图 |
| 掌握 | 提示词技巧 | 正向提示词编写、风格预设使用、中英文提示词 | 能通过提示词生成符合预期的图像 |
| 掌握 | 图生图与局部重绘 | 参考图上传、重绘强度调节、局部编辑 | 能基于参考图进行风格转换和局部修改 |
| 掌握 | 模型与风格管理 | 模型切换、风格预设、风格混合 | 能选择合适模型和风格生成目标图像 |
| 精通 | API集成 | API调用方式、批量生成、自动化流程 | 能通过API实现自动化图像生成 |
| 精通 | 高级定制 | 自定义模型配置、性能优化、工作流扩展 | 能深度定制Fooocus满足特定需求 |

---

## 十一、学习资源

- [Fooocus GitHub](https://github.com/lllyasviel/Fooocus)
- [Fooocus文档](https://github.com/lllyasviel/Fooocus/wiki)
- [模型下载](https://civitai.com/)
- [提示词教程](https://prompthero.com/)

---

> ⚠️ Fooocus维护活跃度下降，建议关注ComfyUI作为替代方案

[← 上一篇](02-ComfyUI详解.md) | [返回目录](../README.md) | [下一篇 →](04-GPT-4o图像生成详解.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
