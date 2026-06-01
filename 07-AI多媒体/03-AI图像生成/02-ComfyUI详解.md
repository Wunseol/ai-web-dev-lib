# ComfyUI详解（开源）

> **ComfyUI详解**：节点式Stable Diffusion界面

> **官方文档**：[ComfyUI Docs](https://docs.comfy.org/)
> **GitHub**：[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
> **最新版本**：v0.18.2
> **GitHub Stars**：108k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：ComfyUI版本更新频繁，节点API可能变化。请以[官方文档](https://docs.comfy.org/)为准。

📌 **版本要求**：

- Python >= 3.8
- CUDA >= 11.x（GPU版本）
- 显存 >= 8GB（推荐）

ComfyUI（开源）是一个开源的Stable Diffusion图形界面，采用节点式设计，允许用户通过连接节点来构建复杂的图像生成工作流。

---

## 一、是什么

ComfyUI（开源）是一个开源的Stable Diffusion图形界面，采用节点式设计，允许用户通过连接节点来构建复杂的图像生成工作流。

### 应用场景

| 场景     | 说明          |
| ------ | ----------- |
| 专业图像生成 | 复杂的多步骤生成流程  |
| 工作流设计  | 可视化设计生成流程   |
| 批量处理   | 高效批量生成图像    |
| 模型测试   | 测试和比较不同模型效果 |

---

## 二、核心概念

### 2.1 节点架构

ComfyUI采用基于节点的模块化架构，每个节点代表一个独立功能单元，通过输入/输出端口连接形成完整工作流：

```
┌─────────────────────────────────────────────────────────────────┐
│                    ComfyUI 节点架构                               │
├─────────────────────────────────────────────────────────────────┤
│  模型加载节点                                                     │
│  ├── CheckpointLoaderSimple → 输出 Model + CLIP + VAE           │
│  ├── VAELoader → 单独加载VAE                                    │
│  └── LoraLoader → 加载LoRA微调                                  │
├─────────────────────────────────────────────────────────────────┤
│  条件编码节点                                                     │
│  ├── CLIPTextEncode → 编码正向/负向提示词                         │
│  └── ConditionCombine → 合并多个条件                              │
├─────────────────────────────────────────────────────────────────┤
│  采样节点                                                        │
│  ├── KSampler → 基础采样器                                      │
│  └── KSamplerAdvanced → 高级采样器（支持噪声控制）                │
├─────────────────────────────────────────────────────────────────┤
│  解码与输出节点                                                   │
│  ├── VAEDecode → 潜空间→像素图像                                 │
│  └── SaveImage → 保存图像到磁盘                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 工作流系统

ComfyUI的核心是工作流（Workflow），通过连接节点定义图像生成的完整流程：

| 特性 | 说明 |
|------|------|
| 可视化编辑 | 拖拽节点、连线操作，所见即所得 |
| JSON存储 | 工作流以JSON格式保存，可导入导出 |
| API映射 | 每个工作流可直接转换为API调用 |
| 模板复用 | 支持加载预设工作流模板 |

**基本工作流结构**：

```
LoadCheckpoint → CLIPTextEncode(+) → KSampler → VAEDecode → SaveImage
              → CLIPTextEncode(-) ↗
              → EmptyLatentImage ↗
```

### 2.3 核心节点类型

| 节点类型 | 代表节点 | 功能 |
|----------|----------|------|
| 模型加载 | CheckpointLoaderSimple | 加载SD主模型 |
| 文本编码 | CLIPTextEncode | 编码提示词为条件向量 |
| 采样生成 | KSampler | 执行去噪采样过程 |
| 潜空间操作 | EmptyLatentImage | 创建空白潜空间图像 |
| 解码输出 | VAEDecode | 潜空间解码为像素图像 |
| 图像处理 | ImageScale | 缩放、裁剪图像 |
| 控制扩展 | ControlNetApply | 应用ControlNet条件控制 |

---

## 三、核心特点

| 特点    | 说明          |
| ----- | ----------- |
| 节点式设计 | 可视化工作流，灵活组合 |
| 专业级   | 功能强大，支持高级操作 |
| 资源优化  | 显存占用低，效率高   |
| 可扩展   | 支持自定义节点     |
| 开源免费  | 完全开源，可商用    |
| API支持 | 支持API调用     |

---

## 四、安装部署

### 3.1 便携版安装（推荐）

1. 访问 [ComfyUI Releases](https://github.com/comfyanonymous/ComfyUI/releases)
2. 下载对应系统的便携版
3. 解压后运行 `run_cpu.bat` 或 `run_nvidia_gpu.bat`

### 3.2 Docker部署

```bash
docker run -d -p 8188:8188 --gpus all \
  -v ./models:/app/models \
  -v ./output:/app/output \
  comfyanonymous/comfyui
```

### 3.3 手动安装

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
python main.py
```

### 3.4 访问界面

打开浏览器访问 http://127.0.0.1:8188

---

## 五、快速开始

### 4.1 基本文生图工作流

1. 添加 `Load Checkpoint` 节点，选择模型
2. 添加 `CLIP Text Encode (Prompt)` 节点，输入正向提示词
3. 添加 `CLIP Text Encode (Prompt)` 节点，输入负向提示词
4. 添加 `Empty Latent Image` 节点，设置图像尺寸
5. 添加 `KSampler` 节点，设置采样参数
6. 添加 `VAE Decode` 节点
7. 添加 `Save Image` 节点
8. 连接节点并点击 `Queue Prompt`

### 4.2 使用API生成图像

```python
import json
import urllib.request
import urllib.parse

def queue_prompt(prompt):
    p = {"prompt": prompt}
    data = json.dumps(p).encode('utf-8')
    req = urllib.request.Request("http://127.0.0.1:8188/prompt", data=data)
    return json.loads(urllib.request.urlopen(req).read())

prompt = {
    "3": {
        "class_type": "KSampler",
        "inputs": {
            "seed": 123456789,
            "steps": 20,
            "cfg": 7,
            "sampler_name": "euler",
            "scheduler": "normal",
            "denoise": 1,
            "model": ["4", 0],
            "positive": ["6", 0],
            "negative": ["7", 0],
            "latent_image": ["5", 0]
        }
    },
    "4": {
        "class_type": "CheckpointLoaderSimple",
        "inputs": {
            "ckpt_name": "v1-5-pruned-emaonly.safetensors"
        }
    },
    "5": {
        "class_type": "EmptyLatentImage",
        "inputs": {
            "width": 512,
            "height": 512,
            "batch_size": 1
        }
    },
    "6": {
        "class_type": "CLIPTextEncode",
        "inputs": {
            "text": "a beautiful landscape",
            "clip": ["4", 1]
        }
    },
    "7": {
        "class_type": "CLIPTextEncode",
        "inputs": {
            "text": "",
            "clip": ["4", 1]
        }
    },
    "8": {
        "class_type": "VAEDecode",
        "inputs": {
            "samples": ["3", 0],
            "vae": ["4", 2]
        }
    },
    "9": {
        "class_type": "SaveImage",
        "inputs": {
            "filename_prefix": "ComfyUI",
            "images": ["8", 0]
        }
    }
}

result = queue_prompt(prompt)
print(result)
```

---

## 六、核心节点详解

### 5.1 模型加载节点

**CheckpointLoaderSimple**：

- 加载Stable Diffusion模型
- 输出：Model、CLIP、VAE

**VAELoader**：

- 单独加载VAE模型
- 用于使用自定义VAE

**LoraLoader**：

- 加载LoRA模型
- 可叠加多个LoRA

### 5.2 提示词节点

**CLIPTextEncode**：

- 编码文本提示词
- 支持权重语法 `(word:1.5)`

**CLIPTextEncodeSDXL**：

- SDXL专用提示词编码
- 支持两个提示词输入

### 5.3 采样节点

**KSampler**：

- 基础采样器
- 参数：seed、steps、cfg、sampler、scheduler

**KSamplerAdvanced**：

- 高级采样器
- 支持添加噪声控制

### 5.4 图像节点

**EmptyLatentImage**：

- 创建空白潜空间图像
- 设置宽高和批次大小

**LoadImage**：

- 加载本地图像
- 用于图生图

**ImageScale**：

- 缩放图像
- 支持多种缩放算法

### 5.5 控制节点

**ControlNetApply**：

- 应用ControlNet
- 需要预处理器配合

**ControlNetLoader**：

- 加载ControlNet模型

---

## 七、高级工作流

### 6.1 图生图工作流

```
LoadImage → VAEEncode → KSampler → VAEDecode → SaveImage
                ↑
LoadCheckpoint → CLIPTextEncode (positive)
              → CLIPTextEncode (negative)
```

### 6.2 ControlNet工作流

```
LoadImage → ControlNetPreprocessor → ControlNetApply → KSampler
                    ↓
LoadControlNetModel
```

### 6.3 高清修复工作流

```
KSampler → VAEDecode → ImageScale → VAEEncode → KSampler → VAEDecode
```

### 6.4 批量生成

```python
import json
import urllib.request

def batch_generate(prompts, base_prompt):
    results = []

    for i, prompt in enumerate(prompts):
        workflow = create_workflow(prompt, base_prompt, seed=i)
        result = queue_prompt(workflow)
        results.append(result)

    return results

prompts = [
    "a cat sitting on a chair",
    "a dog running in the park",
    "a bird flying in the sky"
]

results = batch_generate(prompts, "high quality, detailed")
```

---

## 八、自定义节点

### 7.1 安装自定义节点

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/xxx/custom_node.git
```

### 7.2 常用自定义节点

| 节点包                 | 功能           |
| ------------------- | ------------ |
| ComfyUI-IPAdapter   | IP-Adapter支持 |
| ComfyUI-AnimateDiff | 动画生成         |
| ComfyUI-ControlNet  | ControlNet扩展 |
| ComfyUI-Inspire     | 各种实用节点       |
| WAS Node Suite      | 综合节点包        |

---

## 九、与WebUI对比

| 对比项   | ComfyUI | WebUI |
| ----- | ------- | ----- |
| 界面    | 节点式     | 表单式   |
| 灵活性   | 高       | 中     |
| 学习曲线  | 陡峭      | 平缓    |
| 显存占用  | 低       | 高     |
| 批量处理  | 强       | 一般    |
| API支持 | 完善      | 一般    |

---

## 十、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | ComfyUI基本概念 | 节点架构、工作流概念、与WebUI区别 | 能说清ComfyUI的定位和核心架构 |
| 了解 | 安装与基本操作 | 便携版安装、界面操作、基本工作流加载 | 能完成安装并运行基本文生图工作流 |
| 掌握 | 核心节点使用 | 模型加载、提示词编码、采样器、VAE解码 | 能独立搭建文生图/图生图工作流 |
| 掌握 | 自定义节点管理 | 节点安装、ComfyUI Manager、常用节点包 | 能安装和管理自定义节点扩展功能 |
| 掌握 | 高级工作流 | ControlNet工作流、高清修复、批量生成 | 能设计多步骤复杂工作流 |
| 精通 | API集成 | API调用、JSON工作流格式、批量自动化 | 能通过API实现自动化图像生成 |
| 精通 | 工作流开发 | 自定义节点开发、工作流模板设计、性能优化 | 能开发自定义节点并优化工作流性能 |

---

## 十一、学习资源

- [ComfyUI GitHub](https://github.com/comfyanonymous/ComfyUI)
- [ComfyUI文档](https://comfyanonymous.github.io/ComfyUI_examples/)
- [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager)
- [自定义节点列表](https://github.com/WASasquatch/comfyui_was_node_suite)

---

[← 上一篇](01-图片提示词详解.md) | [返回目录](../README.md) | [下一篇 →](03-Fooocus详解.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
