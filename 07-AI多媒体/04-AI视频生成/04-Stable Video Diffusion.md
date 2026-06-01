# Stable Video Diffusion

> **Stable Video Diffusion**：开源视频生成技术

> **官方文档**：[SVD GitHub](https://github.com/Stability-AI/generative-models) | [Hugging Face](https://huggingface.co/stabilityai)
> **文档版本**：v2.0
> **更新时间**：2026-05-04

⚠️ **时效性说明**：开源模型版本迭代较快，模型权重和API接口可能随版本更新调整，请以GitHub仓库为准。

---

## 一、Stable Video Diffusion简介

### 1.1 是什么

Stable Video Diffusion（SVD）是Stability AI开源的视频生成模型，基于Stable Diffusion架构扩展而来，支持从图像生成短视频。

### 1.2 特点

| 特点    | 说明       |
| ----- | -------- |
| 开源免费  | 完全开源，可商用 |
| 本地部署  | 支持本地运行   |
| 高质量输出 | 生成高质量视频帧 |
| 可定制   | 支持模型微调   |
| 社区支持  | 活跃的开源社区  |

### 1.3 模型版本

| 版本              | 说明   | 适用场景   |
| --------------- | ---- | ------ |
| SVD 1.1         | 基础版本 | 通用视频生成 |
| SVD 1.1-XT      | 扩展版本 | 更长视频生成 |
| SVD 1.0-Img2Vid | 图生视频 | 图片动画化  |

---

## 二、核心概念

### 2.1 SVD架构

```
┌─────────────────────────────────────────────────────────────────┐
│                     SVD 图生视频架构                               │
├─────────────────────────────────────────────────────────────────┤
│  输入                                                            │
│  ├── 参考图片 → CLIP图像编码 + VAE潜空间编码                       │
│  └── 运动条件 → motion_bucket_id（控制运动幅度）                   │
├─────────────────────────────────────────────────────────────────┤
│  扩散去噪过程                                                     │
│  ├── 帧潜空间初始化（基于参考图加噪声）                             │
│  ├── UNet 3D去噪（时间+空间维度联合建模）                          │
│  ├── 参考图条件注入（Cross-Attention）                            │
│  └── 逐步去噪N步 → 生成帧潜空间表示                                │
├─────────────────────────────────────────────────────────────────┤
│  解码                                                            │
│  ├── VAE解码（潜空间 → 像素空间）                                  │
│  └── 分块解码（decode_chunk_size控制显存）                        │
├─────────────────────────────────────────────────────────────────┤
│  输出                                                            │
│  └── 视频帧序列（25帧@7fps ≈ 3.5秒视频）                         │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 图片→视频流程

| 步骤 | 操作 | 说明 |
|------|------|------|
| 1. 准备图片 | 选择高质量静态图片 | 建议分辨率1024×576，画面主体清晰 |
| 2. 图片编码 | CLIP+VAE编码 | 提取图像语义特征和潜空间表示 |
| 3. 设置参数 | motion_bucket_id、num_frames等 | 控制运动强度、帧数、推理步数 |
| 4. 扩散去噪 | UNet 3D逐步去噪 | 以参考图为条件生成视频帧潜空间 |
| 5. VAE解码 | 潜空间→像素空间 | 分块解码降低显存峰值 |
| 6. 导出视频 | 帧序列→MP4/GIF | 设置帧率，导出最终视频 |

### 2.3 运动控制参数

| 参数 | 说明 | 取值范围 | 效果 |
|------|------|----------|------|
| motion_bucket_id | 运动强度 | 1-255 | 值越大运动越剧烈，127为默认中等强度 |
| noise_aug_strength | 噪声增强 | 0.0-1.0 | 值越大对参考图偏离越大，增加多样性 |
| num_frames | 生成帧数 | 1-25 | 帧数越多视频越长，显存需求越大 |
| num_inference_steps | 推理步数 | 1-50 | 步数越多质量越高，速度越慢 |
| fps | 输出帧率 | 1-30 | 帧率影响视频播放速度和流畅度 |
| decode_chunk_size | 解码块大小 | 1-8 | 值越小显存越低，速度越慢 |

---

## 三、应用场景

| 场景 | 说明 | 推荐参数 |
|------|------|----------|
| 图片动画化 | 将静态照片转为动态视频 | motion_bucket_id=127, num_frames=25 |
| 风景视频 | 自然风景缓慢运动 | motion_bucket_id=80, noise_aug_strength=0.1 |
| 产品展示 | 产品特写微动效果 | motion_bucket_id=64, num_frames=14 |
| 艺术创作 | 风格化图片动态化 | motion_bucket_id=127, noise_aug_strength=0.2 |
| 视频素材 | 生成背景/过渡素材 | motion_bucket_id=100, num_frames=25 |

---

## 四、本地部署

### 4.1 硬件要求

| 资源   | 最低要求  | 推荐配置     |
| ---- | ----- | -------- |
| GPU  | 8GB显存 | 16GB以上显存 |
| 内存   | 16GB  | 32GB     |
| 存储   | 20GB  | 50GB SSD |
| CUDA | 11.8+ | 12.0+    |

### 4.2 安装步骤

**方式一：使用Diffusers**

```bash
pip install diffusers transformers accelerate torch
```

**方式二：使用ComfyUI**

```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt

python main.py
```

### 4.3 基本使用

**Python代码示例**：

```python
import torch
from diffusers import StableVideoDiffusionPipeline
from diffusers.utils import load_image, export_to_video

pipe = StableVideoDiffusionPipeline.from_pretrained(
    "stabilityai/stable-video-diffusion-img2vid-xt",
    torch_dtype=torch.float16,
    variant="fp16"
)
pipe.to("cuda")

image = load_image("input_image.png")
image = image.resize((1024, 576))

frames = pipe(image, num_frames=25, decode_chunk_size=8).frames[0]

export_to_video(frames, "output_video.mp4", fps=7)
```

### 4.4 参数说明

| 参数                  | 说明    | 默认值 |
| ------------------- | ----- | --- |
| num_frames          | 生成帧数  | 25  |
| num_inference_steps | 推理步数  | 25  |
| fps                 | 输出帧率  | 7   |
| decode_chunk_size   | 解码块大小 | 8   |
| motion_bucket_id    | 运动强度  | 127 |

---

## 五、AnimateDiff简介

### 5.1 是什么

AnimateDiff是一个开源的动画生成框架，可以将Stable Diffusion模型扩展为视频生成能力，支持各种SD模型生成动画。

### 5.2 特点

| 特点     | 说明                     |
| ------ | ---------------------- |
| 兼容SD模型 | 支持各种Stable Diffusion模型 |
| 动画生成   | 专为动画设计                 |
| 风格多样   | 继承SD模型风格               |
| 社区丰富   | 大量社区资源                 |

### 5.3 安装使用

**安装依赖**：

```bash
pip install diffusers transformers accelerate torch
```

**基本使用**：

```python
from diffusers import AnimateDiffPipeline, MotionAdapter, EulerDiscreteScheduler
from diffusers.utils import export_to_gif
import torch

adapter = MotionAdapter.from_pretrained(
    "guoyww/animatediff-motion-adapter-v1-5-2",
    torch_dtype=torch.float16
)

pipe = AnimateDiffPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    motion_adapter=adapter,
    torch_dtype=torch.float16
)
pipe.scheduler = EulerDiscreteScheduler.from_config(
    pipe.scheduler.config,
    beta_schedule="linear",
    timestep_spacing="trailing"
)
pipe.to("cuda")

output = pipe(
    prompt="a beautiful sunset over the ocean, highly detailed",
    num_frames=16,
    guidance_scale=7.5,
    num_inference_steps=25
)

frames = output.frames[0]
export_to_gif(frames, "animation.gif")
```

### 5.4 支持的模型

| 模型类型       | 说明                        |
| ---------- | ------------------------- |
| SD 1.5系列   | Stable Diffusion 1.5及衍生模型 |
| SDXL       | Stable Diffusion XL       |
| LoRA       | 支持LoRA风格适配                |
| ControlNet | 支持ControlNet控制            |

---

## 六、ComfyUI工作流

### 6.1 ComfyUI简介

ComfyUI是基于节点的Stable Diffusion界面，支持SVD和AnimateDiff，适合专业用户进行视频生成工作流设计。

### 6.2 SVD工作流节点

```
Load Image → SVD Image to Video → Save Video
```

### 6.3 AnimateDiff工作流节点

```
Load Checkpoint → AnimateDiff Model → 
CLIP Text Encode → KSampler → VAE Decode → Save Video
```

### 6.4 学习资源

- [ComfyUI GitHub](https://github.com/comfyanonymous/ComfyUI)
- [ComfyUI Examples](https://comfyanonymous.github.io/ComfyUI_examples/)

---

## 七、实战案例

### 7.1 图片动画化

**场景**：将静态图片转换为动态视频

**工具**：Stable Video Diffusion

**步骤**：

1. 准备高质量静态图片
2. 调整图片分辨率为1024x576
3. 设置运动强度参数
4. 生成视频

**代码示例**：

```python
import torch
from diffusers import StableVideoDiffusionPipeline
from diffusers.utils import load_image, export_to_video

pipe = StableVideoDiffusionPipeline.from_pretrained(
    "stabilityai/stable-video-diffusion-img2vid",
    torch_dtype=torch.float16
)
pipe.to("cuda")

image = load_image("landscape.png")
image = image.resize((1024, 576))

frames = pipe(
    image,
    num_frames=25,
    motion_bucket_id=127,
    noise_aug_strength=0.1
).frames[0]

export_to_video(frames, "landscape_video.mp4", fps=7)
```

### 7.2 动画GIF生成

**场景**：生成动画GIF用于社交媒体

**工具**：AnimateDiff

**步骤**：

1. 选择合适的SD模型
2. 编写提示词
3. 设置帧数和参数
4. 生成GIF

**代码示例**：

```python
from diffusers import AnimateDiffPipeline, MotionAdapter
from diffusers.utils import export_to_gif
import torch

adapter = MotionAdapter.from_pretrained(
    "guoyww/animatediff-motion-adapter-v1-5-2",
    torch_dtype=torch.float16
)

pipe = AnimateDiffPipeline.from_pretrained(
    "Lykon/dreamshaper-7",
    motion_adapter=adapter,
    torch_dtype=torch.float16
)
pipe.to("cuda")

output = pipe(
    prompt="cute cat playing with yarn, cartoon style",
    negative_prompt="blurry, low quality",
    num_frames=16,
    guidance_scale=7.5
)

export_to_gif(output.frames[0], "cat_animation.gif")
```

### 7.3 风格化视频生成

**场景**：生成特定风格的视频

**工具**：AnimateDiff + LoRA

**步骤**：

1. 加载基础SD模型
2. 加载风格LoRA
3. 编写风格化提示词
4. 生成视频

---

## 八、性能优化

### 8.1 显存优化

| 方法       | 说明       | 效果      |
| -------- | -------- | ------- |
| fp16     | 半精度推理    | 显存减半    |
| xformers | 注意力优化    | 显存减少30% |
| CPU卸载    | 部分模型放CPU | 支持低显存   |
| 批量解码     | 分批解码帧    | 减少峰值显存  |

### 8.2 速度优化

| 方法            | 说明      | 效果      |
| ------------- | ------- | ------- |
| torch.compile | 模型编译    | 速度提升20% |
| 减少步数          | 减少推理步数  | 速度提升    |
| 小分辨率          | 降低输出分辨率 | 速度提升    |

### 8.3 质量优化

| 方法    | 说明       | 效果     |
| ----- | -------- | ------ |
| 增加步数  | 增加推理步数   | 质量提升   |
| 高分辨率  | 提高输出分辨率  | 细节提升   |
| 高质量输入 | 使用高质量输入图 | 输出质量提升 |

---

## 九、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | SVD基础概念 | SVD架构、图片→视频流程、运动控制参数 | 能使用SVD将图片生成视频 |
| 掌握 | SVD与AnimateDiff开发 | 参数调优、ComfyUI工作流、AnimateDiff动画生成 | 能独立完成图片动画化和动画GIF生成 |
| 精通 | 高级定制与优化 | 模型微调、显存/速度优化、风格LoRA集成、工作流自动化 | 能部署定制化视频生成系统并优化性能 |

---

## 十、最佳实践

### 10.1 参数选择建议

| 场景 | motion_bucket_id | num_frames | noise_aug_strength | 说明 |
|------|------------------|------------|---------------------|------|
| 微动效果 | 64 | 14 | 0.1 | 产品展示、人物肖像 |
| 中等运动 | 127 | 25 | 0.1 | 通用场景、风景视频 |
| 剧烈运动 | 180 | 25 | 0.05 | 运动场景、动作视频 |

### 10.2 输入图片要求

| 要求 | 说明 |
|------|------|
| 分辨率 | 建议1024×576（16:9）或576×1024（9:16） |
| 画质 | 高清、无模糊、主体清晰 |
| 构图 | 主体居中、留有运动空间 |
| 风格 | 写实风格效果最佳，过度风格化可能失真 |

### 10.3 常见问题与解决

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 视频闪烁 | 时序一致性不足 | 降低motion_bucket_id，增加推理步数 |
| 运动过度 | motion_bucket_id过高 | 降低至80-127范围 |
| 画面模糊 | 推理步数不足 | 增加num_inference_steps至25+ |
| 显存不足 | 模型过大 | 使用fp16、减小decode_chunk_size、CPU卸载 |
| 参考图失真 | noise_aug_strength过高 | 降低至0.05-0.1 |
| 生成速度慢 | 硬件/参数限制 | 使用xformers、torch.compile、减少帧数 |

---

## 十一、学习资源

### 11.1 官方资源

| 资源                 | 链接                                                |
| ------------------ | ------------------------------------------------- |
| SVD GitHub         | https://github.com/Stability-AI/generative-models |
| AnimateDiff GitHub | https://github.com/guoyww/AnimateDiff             |
| ComfyUI GitHub     | https://github.com/comfyanonymous/ComfyUI         |
| Hugging Face模型     | https://huggingface.co/stabilityai                |

### 11.2 学习顺序

1. **第一步**：了解SVD基本原理和使用方法
2. **第二步**：本地部署SVD进行图片动画化
3. **第三步**：学习AnimateDiff进行动画创作
4. **第四步**：使用ComfyUI设计视频生成工作流
5. **第五步**：尝试模型微调和风格定制

---

> ⚠️ 开源模型版本迭代较快，模型权重和API接口可能随版本更新调整

[← 上一篇](03-Sora与可灵.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
