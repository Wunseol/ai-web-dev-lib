# FLUX图像生成

> **FLUX图像生成**：开源图像生成质量标杆，由Stable Diffusion原团队Black Forest Labs开发

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Black Forest Labs](https://blackforestlabs.ai/)

---

## 一、FLUX是什么

### 1.1 定义

FLUX是由Black Forest Labs（Stable Diffusion原班人马创立）开发的图像生成模型系列。基于Transformer架构，采用流匹配（Flow Matching）训练范式，在文本理解、图像质量和生成多样性上实现了显著突破，成为2025年开源图像生成领域的新标杆。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| Transformer架构 | 摒弃U-Net，采用DiT架构实现更强扩展性 |
| 流匹配训练 | 使用Rectified Flow替代DDPM，训练更高效 |
| 文本理解增强 | 集成T5编码器，文本遵循能力大幅提升 |
| 多种变体 | dev（开发）、schnell（快速）、pro（商业）三种定位 |
| 高分辨率原生 | 支持0.1-2.0MP分辨率范围，无需高清修复 |
| 人物生成优秀 | 手部、面部细节生成质量显著优于SD系列 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 艺术创作 | 高质量艺术风格图像生成 |
| 设计辅助 | 概念设计、UI素材快速生成 |
| 商业广告 | 产品场景图、营销素材制作 |
| 漫画插画 | 连贯风格的角色与场景生成 |
| 照片修复 | 图像编辑与风格迁移 |
| 原型设计 | 快速可视化创意概念 |

---

## 二、核心概念

### 2.1 模型变体

FLUX提供三种主要变体：FLUX.1-schnell为快速推理优化，4步即可出图，适合实时应用；FLUX.1-dev为开发者版本，质量与速度平衡，可本地部署；FLUX.1-pro为商业版本，质量最高，通过API访问。

### 2.2 流匹配（Flow Matching）

FLUX采用Rectified Flow作为训练范式，相比传统扩散模型的DDPM采样，流匹配直接学习从噪声到数据的确定性映射路径，推理效率更高，采样步数更少。

### 2.3 双文本编码器

FLUX同时使用CLIP和T5-XXL双文本编码器。CLIP负责语义理解，T5负责细粒度文本遵循，两者协同使模型能精确理解复杂提示词。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| FLUX.1-dev | 开源，Transformer架构，质量优秀 | 本地部署、自定义训练 |
| FLUX.1-schnell | 4步出图，速度极快 | 实时应用、批量生成 |
| FLUX.1-pro | 质量最高，API访问 | 商业项目、高质量需求 |
| SD3 Medium | U-Net架构，社区生态丰富 | LoRA训练、成熟工作流 |
| Midjourney | 艺术风格强，闭源 | 艺术创作、概念设计 |
| DALL-E 3 | 文本遵循好，ChatGPT集成 | 快速生成、非技术用户 |

---

## 四、快速上手

### 4.1 模型选择

| 变体 | 参数量 | 步数 | 显存需求 | 许可 |
|------|--------|------|----------|------|
| schnell | 12B | 4步 | 12GB+ | Apache 2.0 |
| dev | 12B | 20-50步 | 16GB+ | 非商业 |
| pro | 12B | 20-50步 | API | 商业 |

### 4.2 ComfyUI中使用

```bash
# 安装ComfyUI后，下载模型到models/checkpoints/
# FLUX.1-dev.safetensors 或 FLUX.1-schnell.safetensors
```

ComfyUI工作流关键节点：
- `ModelSamplingFlux`：设置FLUX采样参数
- `FluxGuidance`：设置引导强度（schnell设为1.0，dev设为3.5）
- `CLIPTextEncode`：使用dual_clip编码器
- `KSampler`：schnell用4步euler，dev用20-30步euler

### 4.3 API调用

```python
import requests

API_URL = "https://api.bfl.ml/v1/flux-pro"
headers = {"Content-Type": "application/json", "X-Key": "your_api_key"}

payload = {
    "prompt": "一只金色的凤凰在星空下展翅飞翔，奇幻风格，细节丰富",
    "width": 1024,
    "height": 1024,
    "steps": 30,
    "guidance": 3.5
}

response = requests.post(API_URL, json=payload, headers=headers)
print(response.json())
```

---

## 五、最佳实践

1. **提示词编写**：FLUX对自然语言理解能力强，使用描述性句子比关键词堆叠效果更好，例如"一位穿着红色长裙的女性站在樱花树下"优于"woman, red dress, cherry blossom"

2. **引导强度调节**：dev版本推荐guidance 2.5-4.0，过低会导致图像与提示词不符，过高会产生过饱和和不自然效果

3. **分辨率选择**：优先使用1:1（1024×1024）、3:4（768×1024）、4:3（1024×768）等标准比例，非标准比例可能导致构图异常

4. **schnell使用技巧**：schnell模型guidance固定为1.0，步数固定4步，不要尝试调整这些参数

5. **LoRA训练**：FLUX的LoRA训练需要至少20-30张高质量图片，学习率建议1e-4，使用ai-toolkit或kohya_ss进行训练

6. **负面提示词**：FLUX通常不需要负面提示词，模型本身已具备良好的内容过滤能力

---

## 六、学习资源

- [Black Forest Labs官网](https://blackforestlabs.ai/)
- [FLUX GitHub仓库](https://github.com/black-forest-labs/flux)
- [ComfyUI FLUX工作流](https://comfyanonymous.github.io/ComfyUI_examples/flux/)
- [FLUX提示词指南](https://docs.bfl.ml/guides/prompting/)
- [FLUX LoRA训练教程](https://github.com/ostris/ai-toolkit)

---

[← 上一篇](07-Stable Diffusion WebUI详解.md) | [下一篇](09-Midjourney详解.md) | [返回目录](../README.md)
