# Stable Diffusion WebUI详解

> **Stable Diffusion WebUI详解**：AUTOMATIC1111版Stable Diffusion Web界面

> **文档版本**：v2.0
> **更新时间**：2026-05-05
> **官方文档**：[SD WebUI GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui)

⚠️ **时效性提示**：SD WebUI版本与插件更新频繁，模型格式和API接口可能变化，请以[官方GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui)为准。

Stable Diffusion WebUI（AUTOMATIC1111版）是最流行的Stable Diffusion图形界面，提供丰富的功能和插件生态。

---

## 一、是什么

### 1.1 定义

Stable Diffusion WebUI是一个基于浏览器的Stable Diffusion图形界面，由AUTOMATIC1111开发维护，是目前最流行的SD前端工具。

**Stable Diffusion概述**：Stable Diffusion是目前最流行的开源图像生成模型，由Stability AI开发，支持根据文本描述生成图像。其开源特性催生了丰富的工具生态（WebUI、ComfyUI、Fooocus等）和庞大的社区模型库。

### 1.2 核心特点

| 特点   | 说明              |
| ---- | --------------- |
| 功能丰富 | 文生图、图生图、局部重绘等   |
| 插件生态 | 大量社区插件扩展        |
| 模型支持 | SD1.5、SDXL、SD3等 |
| 开源免费 | 完全开源，免费使用       |
| 活跃维护 | 社区活跃，更新频繁       |

### 1.3 适用人群

| 人群 | 需求 | 推荐工具 |
|------|------|----------|
| 零基础用户 | 快速体验图像生成 | Fooocus、在线平台 |
| 设计师/创作者 | 日常创作与风格定制 | Stable Diffusion WebUI |
| 专业用户 | 复杂工作流与精细控制 | ComfyUI |
| 开发者 | API集成与批量生成 | Stability AI API |

### 1.4 应用场景

| 场景 | 说明 |
|------|------|
| AI绘画创作 | 文生图、图生图、风格迁移等艺术创作 |
| 设计辅助 | 概念设计、素材生成、灵感探索 |
| 图片编辑 | 局部重绘、图像修复、超分辨率放大 |
| 模型开发 | LoRA训练、模型合并、自定义模型测试 |
| 批量生成 | 通过API实现自动化批量图像生成 |

### 1.5 与其他工具对比

| 工具       | 特点        | 适用场景      |
| -------- | --------- | --------- |
| SD WebUI | 功能全面，插件丰富 | 深度使用、定制   |
| ComfyUI  | 节点式工作流    | 高级用户、复杂流程 |
| Fooocus  | 简单易用      | 快速出图、新手友好 |

---

## 二、核心概念

### 2.1 SD架构

Stable Diffusion的核心架构由三大组件构成：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Stable Diffusion 架构                         │
├─────────────────────────────────────────────────────────────────┤
│  CLIP（文本编码器）                                               │
│  ├── 将文本提示词编码为特征向量                                    │
│  ├── 引导图像生成方向                                             │
│  └── 正向/负向提示词分别编码                                      │
├─────────────────────────────────────────────────────────────────┤
│  UNet（去噪网络）                                                 │
│  ├── 核心生成引擎，逐步去噪                                       │
│  ├── 以CLIP特征为条件引导去噪过程                                  │
│  └── 采样步数决定去噪精度与生成耗时                                │
├─────────────────────────────────────────────────────────────────┤
│  VAE（变分自编码器）                                              │
│  ├── 编码器：将图像压缩到潜在空间                                   │
│  ├── 解码器：将潜在表示还原为像素图像                               │
│  └── 不同VAE影响色彩与细节表现                                    │
└─────────────────────────────────────────────────────────────────┘
```

⚠️ 不同SD版本（1.5/SDXL/FLUX）的架构细节有差异，SDXL使用双文本编码器，FLUX采用Transformer架构

### 2.2 WebUI架构

Stable Diffusion WebUI基于Gradio框架构建浏览器界面，后端封装SD推理流程，前端提供表单式交互：

```
┌─────────────────────────────────────────────────────────────────┐
│                  SD WebUI 架构                                   │
├─────────────────────────────────────────────────────────────────┤
│  前端界面（Gradio）                                              │
│  ├── txt2img → 文生图界面                                       │
│  ├── img2img → 图生图界面                                       │
│  ├── Extras → 图像后处理                                        │
│  ├── Extensions → 插件管理                                      │
│  └── Settings → 全局设置                                        │
├─────────────────────────────────────────────────────────────────┤
│  后端推理（Python）                                              │
│  ├── 模型加载与管理（Checkpoint/LoRA/VAE/Embedding）            │
│  ├── 采样器调度（Euler/DPM++/DDIM等）                           │
│  ├── 图像编解码（VAE Encode/Decode）                            │
│  └── 扩展插件系统（Extensions API）                              │
├─────────────────────────────────────────────────────────────────┤
│  底层依赖                                                        │
│  ├── PyTorch → 深度学习框架                                     │
│  ├── xformers → 显存优化加速                                    │
│  └── CUDA → GPU推理加速                                         │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 采样器

采样器决定UNet的去噪策略，直接影响生成质量和速度：

| 采样器 | 特点 | 推荐场景 |
|--------|------|----------|
| Euler | 速度快，效果稳定 | 快速预览 |
| Euler a | 细节丰富，风格化 | 通用生成 |
| DPM++ 2M Karras | 质量高，收敛快 | ⭐推荐日常使用 |
| DPM++ SDE Karras | 细节最佳，速度较慢 | 高质量生成 |
| DDIM | 确定性，可复现 | 图生图、插值 |

⚠️ 采样器性能因模型版本不同可能有差异，建议实际测试选择

### 2.4 模型类型

| 模型 | 分辨率 | 特点 | 适用场景 |
|------|--------|------|----------|
| SD 1.5 | 512×512 | 生态最丰富，LoRA/插件最多 | 通用场景、风格化 |
| SDXL | 1024×1024 | 质量更高，双文本编码器 | 高质量生成 |
| FLUX | 1024×1024+ | Transformer架构，理解力强 | 最新最佳效果 |

⚠️ 模型版本持续更新，FLUX为较新架构，生态仍在发展中

### 2.5 ControlNet

ControlNet是Stable Diffusion的结构化控制扩展，通过引入额外条件（边缘、深度、姿态等）精确控制生成图像的构图和结构，而非仅依赖文本提示词。

**常用ControlNet模型**：

| ControlNet类型 | 输入 | 控制效果 |
|----------------|------|----------|
| Canny | 边缘检测图 | 精确轮廓控制 |
| Depth | 深度图 | 空间结构控制 |
| OpenPose | 骨骼姿态图 | 人物姿态控制 |
| Lineart | 线稿图 | 线稿上色 |
| Tile | 分块图 | 细节增强/超分辨率 |

**典型工作流**：

```text
OpenPose控制人物姿态：
1. 准备参考图 → 提取OpenPose骨骼图
2. 加载ControlNet OpenPose模型
3. 输入提示词描述外观/风格
4. 生成与骨骼姿态一致的新图像

Canny边缘控制：
1. 准备参考图 → 提取Canny边缘图
2. 加载ControlNet Canny模型
3. 输入提示词描述内容/风格
4. 生成与边缘轮廓一致的新图像
```

**ControlNet权重**：默认1.0，降低权重可减弱控制强度，允许更多创意自由度。

### 2.6 LoRA

LoRA（Low-Rank Adaptation）是轻量级风格适配模型，通过小参数量的微调模块改变基础模型的生成风格或内容，无需重新训练完整模型。

**核心要点**：

- 文件体积小（通常10-200MB），便于分享和加载
- 可叠加使用多个LoRA，混合不同风格
- 通过权重参数控制影响强度

**使用方法**：

1. 下载LoRA模型（从Civitai等平台）
2. 放入 `models/Lora` 目录
3. 在提示词中引用：`<lora:model_name:weight>`

**权重建议**：

| 权重 | 效果 |
|------|------|
| 0.3-0.5 | 轻微风格影响 |
| 0.6-0.8 | ⭐推荐，风格明显且稳定 |
| 0.9-1.0 | 强烈风格，可能出现过拟合 |

**多LoRA叠加**：

```text
<lora:style_a:0.6>, <lora:character_b:0.8>, <lora:detail_c:0.4>
```

⚠️ 多LoRA叠加时建议降低单个权重，避免特征冲突

---

## 三、安装部署

### 3.1 硬件要求

| 配置  | 最低要求              | 推荐配置          |
| --- | ----------------- | ------------- |
| GPU | 4GB显存             | 8GB+显存        |
| 内存  | 8GB               | 16GB+         |
| 存储  | 20GB              | 50GB+（含模型）    |
| 系统  | Windows/Linux/Mac | Windows/Linux |

**本地部署硬件要求**：

- GPU：建议8GB以上显存（SDXL/FLUX建议12GB+）
- 内存：建议16GB以上
- 存储：模型约2-10GB（视模型数量）

### 3.2 Windows安装

**一键安装包**：

1. 下载：https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases
2. 解压到非中文路径
3. 运行 `run.bat`
4. 等待依赖安装完成
5. 浏览器访问 http://127.0.0.1:7860

**手动安装**：

```bash
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui
webui-user.bat
```

### 3.3 Linux安装

```bash
sudo apt install wget git python3 python3-venv libgl1 libglib2.0-0
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui
./webui.sh
```

### 3.4 启动参数

| 参数            | 说明           |
| ------------- | ------------ |
| `--xformers`  | 启用xformers加速 |
| `--medvram`   | 中等显存优化       |
| `--lowvram`   | 低显存优化        |
| `--api`       | 启用API        |
| `--listen`    | 允许外部访问       |
| `--port 7860` | 指定端口         |

**修改启动参数**：
编辑 `webui-user.bat`（Windows）或 `webui-user.sh`（Linux）：

```bash
set COMMANDLINE_ARGS=--xformers --medvram
```

### 3.5 部署方式选择

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| 本地部署 WebUI | Stable Diffusion WebUI | 个人使用、深度定制 |
| 本地部署 ComfyUI | 节点式工作流界面 | 专业用户、复杂工作流 |
| 本地部署 Fooocus | 简化版界面，开箱即用 | 快速上手、日常使用 |
| 云端API | 通过API调用生成服务 | 应用集成、批量生成 |
| 在线平台 | 使用在线生成平台 | 快速体验、轻度使用 |

---

## 四、核心功能

### 4.1 文生图（txt2img）

根据文字描述从零生成图像，是最基础的图像生成方式。

**界面说明**：

| 区域              | 说明     |
| --------------- | ------ |
| Prompt          | 正向提示词  |
| Negative Prompt | 反向提示词  |
| Sampling Method | 采样方法   |
| Sampling Steps  | 采样步数   |
| Width/Height    | 图像尺寸   |
| CFG Scale       | 提示词相关性 |
| Seed            | 随机种子   |

**提示词示例**：

```text
正向提示词：
(best quality), (masterpiece), (highres),
a beautiful sunset over the ocean, highly detailed, 4k,
warm color palette, cinematic lighting

负面提示词：
lowres, bad anatomy, bad hands, text, error,
missing fingers, extra digit, fewer digits,
cropped, worst quality, low quality, blurry
```

**关键参数**：

| 参数 | 说明 | 推荐值 |
|------|------|--------|
| Steps | 采样步数 | 20-30 |
| CFG Scale | 提示词引导强度 | 7-12 |
| Sampler | 采样器 | DPM++ 2M Karras |
| Size | 图像尺寸 | 模型原生分辨率 |

### 4.2 图生图（img2img）

基于参考图生成新图像，在原图基础上进行风格转换或内容修改。

**流程**：

1. 上传参考图
2. 输入提示词描述目标效果
3. 调整Denoising Strength（重绘强度）
4. 生成新图像

**重绘强度参考**：

| 强度范围 | 效果 | 适用场景 |
|----------|------|----------|
| 0.1-0.3 | 微调，保留大部分原图 | 色彩调整、细节优化 |
| 0.4-0.6 | 中等变化，保留构图 | 风格转换、局部修改 |
| 0.7-0.9 | 大幅变化，仅保留大致结构 | 创意重绘 |

**功能**：

- 参考图重绘
- 风格迁移
- 图像变体

### 4.3 局部重绘（Inpainting）

修改图像的局部区域，保持非选中区域不变。

**流程**：

1. 上传原图
2. 用画笔标记需要修改的区域（蒙版）
3. 输入提示词描述目标内容
4. 调整重绘参数
5. 生成修改后的图像

**蒙版模式**：

| 模式 | 说明 |
|------|------|
| Inpaint masked | 仅重绘蒙版区域 |
| Inpaint not masked | 重绘蒙版外的区域 |

**重绘模式**：

| 模式             | 说明          |
| -------------- | ----------- |
| fill           | 填充（适合大范围修改） |
| original       | 保留原图（适合小修改） |
| latent noise   | 潜空间噪声       |
| latent nothing | 无潜空间        |

**Denoising Strength建议**：局部重绘通常使用0.5-0.8的重绘强度，过低则修改不明显，过高则与周围不协调。

### 4.4 图像后处理（Extras）

| 功能 | 说明 |
|------|------|
| 超分辨率 | 放大图像尺寸 |
| 面部修复 | 修复面部细节 |
| 缩放 | 调整图像大小 |

### 4.5 PNG Info

读取生成图像的参数和提示词，便于复现和学习。

---

## 五、参数详解

### 5.1 采样方法

| 方法               | 特点     | 推荐场景  |
| ---------------- | ------ | ----- |
| Euler a          | 快速，效果好 | 通用    |
| DPM++ 2M Karras  | 细节丰富   | 推荐    |
| DPM++ SDE Karras | 高质量    | 高质量需求 |
| DDIM             | 经典方法   | 特定场景  |

### 5.2 采样步数

| 步数    | 效果      |
| ----- | ------- |
| 15-20 | 快速预览    |
| 20-30 | 平衡质量与速度 |
| 30-50 | 高质量     |
| 50+   | 提升有限    |

### 5.3 CFG Scale

| 值    | 效果      |
| ---- | ------- |
| 1-4  | 自由发挥    |
| 5-8  | 平衡（推荐）  |
| 9-15 | 严格遵循提示词 |
| 15+  | 过度拟合    |

### 5.4 尺寸建议

| 模型     | 推荐尺寸                 |
| ------ | -------------------- |
| SD 1.5 | 512x512, 512x768     |
| SDXL   | 1024x1024, 1024x1536 |

---

## 六、提示词技巧

### 6.1 提示词结构

```text
主体描述 + 环境描述 + 风格控制 + 技术参数
```

**基本结构**：

```
质量词 + 主体 + 细节 + 风格 + 负向提示词
```

### 6.2 常用关键词分类

| 类型 | 关键词 |
|------|--------|
| 风格 | realistic, anime, oil painting, watercolor, digital art |
| 质量 | masterpiece, best quality, highres, 4k, 8k |
| 光线 | natural light, sunset, studio lighting, volumetric lighting |
| 角度 | front view, side view, close up, wide angle |

### 6.3 权重控制

| 语法         | 说明      |
| ---------- | ------- |
| (word)     | 增强1.1倍  |
| ((word))   | 增强1.21倍 |
| (word:1.5) | 增强1.5倍  |
| [word]     | 减弱      |

**权重控制示例**：

```text
增强权重：(keyword:1.2) 或 ((keyword))
减弱权重：(keyword:0.8) 或 [[keyword]]
精确权重：(keyword:1.5)

示例：
(blue eyes:1.3), (long hair:1.2), (short dress:0.8)
```

⚠️ 权重语法因WebUI版本不同可能略有差异

---

## 七、扩展插件

### 7.1 安装插件

**方式一：扩展管理器**

1. 点击 Extensions → Available
2. 搜索插件
3. 点击 Install

**方式二：URL安装**

1. 点击 Extensions → Install from URL
2. 输入插件GitHub地址
3. 点击 Install

### 7.2 常用插件推荐

| 插件                  | 功能       |
| ------------------- | -------- |
| ControlNet          | 精确控制生成   |
| ADetailer           | 面部修复     |
| OpenPose Editor     | 姿势编辑     |
| CiviTAI Browser     | 模型浏览下载   |
| Ultimate SD Upscale | 高清放大     |
| LoRA Block Weight   | LoRA权重调整 |

### 7.3 ControlNet详解

ControlNet是SD最重要的插件之一，可以精确控制图像生成。

**控制类型**：

| 类型       | 说明   |
| -------- | ---- |
| Canny    | 边缘检测 |
| OpenPose | 姿势控制 |
| Depth    | 深度图  |
| Normal   | 法线图  |
| Tile     | 分块控制 |

---

## 八、模型管理

### 8.1 模型类型

| 类型         | 说明   | 存放路径                     |
| ---------- | ---- | ------------------------ |
| Checkpoint | 主模型  | models/Stable-diffusion/ |
| LoRA       | 风格模型 | models/Lora/             |
| VAE        | 颜色校正 | models/VAE/              |
| Embedding  | 文本嵌入 | embeddings/              |

### 8.2 基础模型推荐

| 模型               | 特点   | 适用场景  |
| ---------------- | ---- | ----- |
| SD 1.5           | 生态丰富 | 通用    |
| SDXL             | 高质量  | 高质量需求 |
| SD3              | 最新版本 | 尝鲜    |
| Realistic Vision | 写实风格 | 真实照片  |
| DreamShaper      | 通用   | 多风格   |

### 8.3 风格模型（LoRA）

| LoRA         | 风格   |
| ------------ | ---- |
| Anime        | 动漫风格 |
| Realistic    | 写实风格 |
| Oil Painting | 油画风格 |
| Watercolor   | 水彩风格 |

### 8.4 模型下载

- Civitai：https://civitai.com/
- Hugging Face：https://huggingface.co/

### 8.5 模型选择建议

| 需求 | 推荐模型 | 理由 |
|------|----------|------|
| 通用生成 | SD 1.5 + 精选LoRA | 生态最丰富，资源最多 |
| 高质量写实 | SDXL | 原生高分辨率，细节更好 |
| 最佳效果 | FLUX | 最新架构，理解力与质量最优 |
| 动漫风格 | SD 1.5 动漫微调模型 | 社区动漫模型成熟 |
| 精细控制 | SD 1.5 + ControlNet | ControlNet对1.5支持最完善 |

---

## 九、API调用

### 9.1 启用API

```bash
webui-user.bat --api
```

### 9.2 API示例

```python
import requests

api_key = "your-api-key"
url = "https://api.stability.ai/v1/generation/stable-diffusion-xl-1024-v1-0/text-to-image"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

data = {
    "text_prompts": [{"text": "a beautiful sunset over the ocean"}],
    "cfg_scale": 7,
    "height": 1024,
    "width": 1024,
    "steps": 30
}

response = requests.post(url, headers=headers, json=data)
```

⚠️ Stability AI API版本和端点可能随更新变化，请参考[官方API文档](https://platform.stability.ai/docs)

---

## 十、常见问题与解决

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 人物畸形（手/脸） | 负面提示词不足或步数过低 | 添加详细负面词，增加采样步数 |
| 风格不符预期 | 风格关键词不够或权重不足 | 添加艺术家参考，调整权重 |
| 画面模糊/低质 | 分辨率不匹配模型 | 使用模型原生分辨率，配合Hires fix |
| ControlNet无效 | 权重过低或预处理器错误 | 提高权重，检查预处理器选择 |
| LoRA过拟合 | 权重过高 | 降低LoRA权重至0.6-0.8 |
| 显存不足 | 模型/分辨率过大 | 降低分辨率、使用xformers、选择FP16模型 |
| 生成速度慢 | 采样器/步数选择不当 | 使用DPM++ 2M Karras，减少步数至20-25 |
| 图片颜色异常 | VAE未加载 | 加载VAE模型，或在设置中指定默认VAE |

**显存不足解决方案**：

```bash
--lowvram  # 低显存
--medvram  # 中等显存
```

**生成速度慢解决方案**：

```bash
--xformers  # 启用xformers加速
```

---

## 十一、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | SD基础概念 | 架构组成（UNet/VAE/CLIP）、部署方式、模型类型 | 能完成本地部署并生成基本图像 |
| 了解 | 提示词基础 | 正向/负面提示词结构、常用关键词 | 能编写有效提示词生成目标图像 |
| 掌握 | 核心功能 | 文生图/图生图/局部重绘、采样器选择、参数调优 | 能根据需求选择合适功能并调优参数 |
| 掌握 | ControlNet | 常用ControlNet类型、权重调节、多条件组合 | 能使用ControlNet精确控制构图和姿态 |
| 掌握 | LoRA使用 | LoRA加载、权重调节、多LoRA叠加 | 能使用LoRA定制风格并合理控制权重 |
| 精通 | 提示词工程 | 权重语法、质量词组合、风格控制技巧 | 能编写高质量提示词精确控制生成效果 |
| 精通 | 高级工作流 | API集成、批量生成、自动化管道 | 能通过API实现自动化图像生成工作流 |

---

## 十二、学习资源

### 12.1 官方资源

| 资源     | 链接                                                           |
| ------ | ------------------------------------------------------------ |
| GitHub | https://github.com/AUTOMATIC1111/stable-diffusion-webui      |
| Wiki   | https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki |

### 12.2 模型资源

| 资源           | 链接                            |
| ------------ | ----------------------------- |
| Civitai      | https://civitai.com/          |
| Hugging Face | https://huggingface.co/models |

### 12.3 相关工具

| 工具 | 链接 |
|------|------|
| ComfyUI | https://github.com/comfyanonymous/ComfyUI |
| Fooocus | https://github.com/lllyasviel/Fooocus |

### 12.4 学习路径

1. **第一步**：安装SD WebUI
2. **第二步**：下载基础模型
3. **第三步**：学习基本参数
4. **第四步**：尝试不同模型
5. **第五步**：安装ControlNet等插件
6. **第六步**：学习提示词技巧

---

> ⚠️ SD WebUI版本与插件更新频繁，模型格式和API接口可能变化，请以官方最新文档为准
> ⚠️ FLUX为较新架构，生态和工具链仍在快速发展中
> ⚠️ Stability AI API版本和端点可能随更新变化

[← 上一篇](06-LiblibAI平台.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-05
> 维护者：镜星人工智能科技团队
