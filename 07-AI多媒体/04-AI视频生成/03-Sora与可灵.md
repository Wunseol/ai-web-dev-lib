# Sora与可灵

> **Sora与可灵**：商业视频生成工具详解

> **文档版本**：v2.0
> **更新时间**：2026-05-04

---

## 一、是什么

Sora与可灵是当前最具代表性的两款AI视频生成工具，分别由OpenAI和快手推出，代表了视频生成技术的最前沿水平。

**Sora**是OpenAI发布的视频生成模型，能够根据文本描述生成长达60秒的高质量视频，擅长生成物理真实感强的视频，是目前最先进的视频生成技术之一。

**可灵**是快手推出的AI视频生成工具，支持文生视频和图生视频，是目前国产视频生成工具中的佼佼者，中文提示词理解能力强。

**视频生成技术概述**：AI视频生成是指通过深度学习模型，根据文本描述或参考图片自动生成视频内容的技术。核心挑战在于保持时序一致性（前后帧连贯）、物理合理性（遵循现实世界规律）和运镜可控性（精确控制镜头运动）。

**适用人群**：

| 人群 | 典型需求 |
|------|----------|
| 内容创作者 | 短视频素材、创意视频制作 |
| 营销人员 | 产品宣传视频、广告素材 |
| 影视从业者 | 概念验证、预可视化素材 |
| 设计师 | 动态视觉设计、动画素材 |
| 开发者 | 视频生成API集成、自动化工作流 |

---

## 二、核心概念

### 2.1 视频生成原理

**扩散模型**：Sora与可灵均基于扩散模型架构，通过逐步去噪的方式从随机噪声生成视频帧。扩散模型在图像生成领域已取得巨大成功，扩展到视频领域后需要额外处理时间维度的连贯性。

**时空补丁（Spacetime Patches）**：Sora的核心创新之一，将视频数据压缩为时空补丁序列，类似于ViT将图像分割为补丁的方式，使Transformer能够高效处理视频数据。

**Transformer架构**：结合Transformer架构处理时空补丁序列，使模型能够捕捉长距离的时间依赖关系，实现复杂场景和角色交互的生成。

**数据驱动**：大规模视频数据训练，使模型学习到丰富的视觉规律和物理常识。

### 2.2 运镜控制

| 镜头类型 | 英文关键词 | 效果 |
|----------|-----------|------|
| 推镜头 | zoom in / dolly in | 画面逐渐靠近主体 |
| 拉镜头 | zoom out / dolly out | 画面逐渐远离主体 |
| 横摇 | pan left / pan right | 镜头水平转动 |
| 竖摇 | tilt up / tilt down | 镜头垂直转动 |
| 跟踪 | tracking shot / follow | 镜头跟随主体移动 |
| 环绕 | orbit / 360 shot | 镜头环绕主体旋转 |
| 航拍 | aerial / drone shot | 俯瞰视角 |
| 手持 | handheld / shaky cam | 手持摄影感 |

**视角关键词**：

| 视角 | 英文关键词 |
|------|-----------|
| 低角度 | low angle shot |
| 高角度 | high angle shot |
| 平视 | eye level |
| 过肩镜头 | over the shoulder |
| 第一人称 | POV shot |

### 2.3 时序一致性

视频生成最大的挑战是保持前后帧的连贯性：

| 问题 | 表现 | 提示词对策 |
|------|------|-----------|
| 闪烁 | 相邻帧亮度/颜色突变 | 添加 smooth, consistent lighting |
| 变形 | 物体形状突然变化 | 添加 maintaining shape, stable form |
| 身份漂移 | 人物外貌逐渐变化 | 添加 consistent appearance, same person throughout |
| 场景跳变 | 背景突然改变 | 添加 continuous scene, no scene change |

### 2.4 视频参数

| 参数 | 说明 | Sora | 可灵 | Runway |
|------|------|------|------|--------|
| 视频时长 | 生成视频长度 | 最长60秒 | 最长2分钟 | 最长10秒 |
| 分辨率 | 输出分辨率 | 1080p | 1080p | 1080p |
| 宽高比 | 视频比例 | 多种 | 多种 | 多种 |
| 创意度 | 生成创意程度 | 可调 | 可调 | 可调 |

---

## 三、应用场景

### 3.1 Sora提示词技巧

**提示词结构**：

```text
[场景描述], [主体动作], [镜头运动], [环境细节], [风格/氛围]

示例：
A woman with long silver hair walks gracefully through a magical forest,
camera slowly tracking her from behind, fireflies floating around her,
gentle wind blowing her hair and the leaves, soft ambient lighting,
cinematic, dreamy atmosphere, 4K, smooth motion
```

**场景描述技巧**：

```text
1. 从宏观到微观：先描述整体场景，再描述细节
2. 包含物理规律：描述光线、重力、材质等物理属性
3. 明确时间流逝：描述变化的过程而非静态画面

好的示例：
A cup of hot coffee on a wooden table, steam rising slowly from the cup,
warm morning light streaming through the window, dust particles visible in the light beam,
camera slowly zooms in on the cup, cozy atmosphere, cinematic

差的示例：
Coffee on table, steam, morning, warm
```

**镜头控制关键词**：

```text
运镜：
- camera slowly zooms in（缓慢推镜头）
- camera pans right（镜头右摇）
- tracking shot following the subject（跟踪镜头）
- aerial view descending（航拍下降）
- static shot（固定镜头）

视角：
- low angle shot（低角度）
- high angle shot（高角度）
- eye level（平视）
- over the shoulder（过肩镜头）
- POV shot（第一人称视角）
```

**提示词要素**：

| 要素 | 说明 | 示例 |
|------|------|------|
| 主体 | 明确描述主体 | 一只金毛犬 |
| 动作 | 描述具体动作 | 奔跑、跳跃 |
| 场景 | 描述环境背景 | 阳光明媚的海滩 |
| 光线 | 描述光线效果 | 自然光、日落 |
| 镜头 | 描述镜头运动 | 跟随镜头、航拍 |
| 风格 | 描述视频风格 | 电影感、纪录片 |

**中文提示词示例**：

```text
一只金毛犬在阳光明媚的海滩上奔跑，海浪轻拍沙滩，
镜头跟随狗狗移动，电影感，4K，慢动作
```

⚠️ Sora API和参数可能随版本更新变化，请参考 [OpenAI Sora文档](https://openai.com/sora)

### 3.2 可灵提示词技巧

**提示词结构**：

```text
[场景描述], [主体动作], [镜头运动], [风格/氛围]

中文示例：
一位穿着白色长裙的少女站在樱花树下，微风吹过，花瓣缓缓飘落，
镜头从远处缓缓推近，柔和的逆光，梦幻唯美的氛围，电影质感

英文示例：
A girl in a white dress standing under cherry blossom trees,
gentle breeze blowing petals slowly falling,
camera slowly pushing in, soft backlighting,
dreamy aesthetic, cinematic quality
```

**中文提示词优化**：

```text
1. 使用具体描述代替抽象概念
   好：金色阳光透过树叶洒下斑驳光影
   差：光线很好

2. 按空间顺序描述
   好：前景是盛开的花朵，中景是行走的少女，背景是远山
   差：有花有人有山

3. 动作描述要完整
   好：少女缓缓转身，长发随风飘动
   差：少女转身
```

**文生视频参数设置**：

| 参数 | 说明 | 建议值 |
|------|------|--------|
| 视频时长 | 生成视频长度 | 5-10秒 |
| 分辨率 | 输出分辨率 | 1080p |
| 宽高比 | 视频比例 | 16:9 |
| 创意度 | 生成创意程度 | 中等 |

**图生视频**：

```text
使用场景：
- 静态图片动态化
- 产品展示动画
- 人物肖像动画

操作步骤：
1. 上传参考图片
2. 描述期望的动态效果
3. 选择运动幅度
4. 生成视频

提示词示例：
让图片中的人物微笑并眨眼，头发轻轻飘动
```

**参考图+提示词组合**：

```text
1. 上传参考图（关键帧）
2. 描述从参考图开始的运动和变化
3. 保持提示词与参考图内容一致

示例：
参考图：一个女孩站在海边
提示词：女孩缓缓走向大海，海浪轻拍沙滩，
       镜头从侧面跟随，夕阳余晖洒在海面上，
       温暖的色调，电影质感
```

**运镜控制关键词**：

```text
可灵支持的运镜关键词：
- 推镜头 / zoom in
- 拉镜头 / zoom out
- 左摇 / pan left
- 右摇 / pan right
- 上摇 / tilt up
- 下摇 / tilt down
- 跟随 / tracking
- 环绕 / orbit
```

⚠️ 可灵AI提示词规则可能随版本更新调整，请参考 [可灵AI官网](https://klingai.kuaishou.com)

### 3.3 Runway提示词技巧

**是什么**：Runway是专业的AI视频创作平台，提供多种AI视频工具，包括视频生成（Gen-3 Alpha）、视频编辑、视频增强等功能。

**核心功能**：

| 功能 | 说明 |
|------|------|
| Gen-3 Alpha | 最新视频生成模型 |
| 视频编辑 | AI辅助视频编辑 |
| 视频增强 | 提升视频质量 |
| 背景移除 | 智能背景处理 |
| 运动追踪 | 自动运动追踪 |

**使用流程**：

1. 注册Runway账号
2. 选择Gen-3工具
3. 输入文本描述
4. 生成并编辑视频

**提示词要点**：

```text
Runway Gen-3提示词侧重：
1. 明确描述主体和动作
2. 指定镜头运动方式
3. 控制视频风格和氛围
4. 视频时长较短（最长10秒），聚焦单一场景
```

⚠️ Runway功能与模型可能随版本更新变化，请参考 [Runway官网](https://runwayml.com/)

---

## 四、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | 视频生成工具基本概念 | Sora/可灵/Runway核心能力与差异、基本操作流程 | 能使用工具生成基本视频 |
| 掌握 | 各工具提示词技巧 | Sora/可灵/Runway提示词结构差异、运镜控制、参数调优 | 能通过提示词精确控制镜头运动和动作 |
| 精通 | 高级控制与工作流 | 时序一致性优化、图生视频工作流、跨工具迁移、负面约束 | 能生成高质量连贯视频并构建自动化工作流 |

---

## 五、最佳实践

### 5.1 视频提示词模板

**人物动作模板**：

```text
[数量]person, [性别/年龄], [服装描述],
[action description], [movement direction],
[background scene], [lighting],
[camera movement], [atmosphere],
[style], [quality keywords]

示例：
1 person, young woman, wearing flowing white dress,
walking gracefully through a field of lavender,
moving from left to right,
rolling hills in background, golden hour sunlight,
camera tracking alongside her, peaceful and dreamy,
cinematic, smooth motion, 4K, temporally consistent
```

**场景变化模板**：

```text
[starting scene], [transition description], [ending scene],
[environmental changes], [lighting changes],
[camera movement], [atmosphere],
[style], [quality keywords]

示例：
quiet mountain lake at dawn, sun slowly rising above the peaks,
warm light gradually illuminating the water surface,
mist lifting from the lake, birds starting to fly,
camera slowly rising for aerial view, serene to majestic,
cinematic, smooth transition, 4K
```

**镜头运动模板**：

```text
[scene description], [camera movement],
[speed of movement], [focus point],
[style], [quality keywords]

示例：
vast desert landscape with sand dunes,
camera doing a slow aerial orbit around a lone tree,
medium speed, tree remains in center frame,
cinematic, Lawrence of Arabia style, 4K, smooth
```

### 5.2 工具选择建议

| 维度 | Sora | 可灵 | Runway |
|------|------|------|--------|
| 视频质量 | ★★★★★ | ★★★★★ | ★★★★☆ |
| 视频时长 | 最长60秒 | 最长2分钟 | 最长10秒 |
| 中文支持 | 一般 | 优秀 | 一般 |
| 价格 | 订阅制 | 按次付费 | 订阅制 |
| 功能丰富度 | ★★★★☆ | ★★★★☆ | ★★★★★ |
| 上手难度 | 简单 | 简单 | 中等 |

**选择建议**：

```text
- 需要物理真实感强的长视频 → Sora
- 需要中文提示词/图生视频/超长视频 → 可灵
- 需要视频编辑+生成一体化工作流 → Runway
- 产品营销视频 → 可灵（中文优势）或 Sora（画质优势）
- 社交媒体短视频 → 可灵（9:16竖屏支持好）
- 动画背景素材 → Sora（物理一致性好）
```

### 5.3 常见问题与解决

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 画面闪烁 | 时序一致性不足 | 添加 smooth, consistent, temporally coherent |
| 人物变形 | 动作描述不清晰 | 明确动作方向和速度，添加 maintaining form |
| 场景跳变 | 提示词包含多个场景 | 一次只描述一个连续场景 |
| 运动不自然 | 物理规律描述缺失 | 添加物理属性描述（gravity, weight等） |
| 镜头混乱 | 运镜描述矛盾 | 只指定一种镜头运动 |
| 风格不一致 | 风格关键词冲突 | 统一风格描述，避免混搭 |
| 中文提示词效果差 | 可灵以外工具中文理解弱 | 使用英文提示词或切换至可灵 |

---

## 六、学习资源

- [OpenAI Sora](https://openai.com/sora)
- [OpenAI技术报告](https://openai.com/research/video-generation-models-as-world-simulators)
- [可灵AI官网](https://klingai.kuaishou.com/)
- [快手AI创作中心](https://ai.kuaishou.com/)
- [Runway官网](https://runwayml.com/)
- [Runway学习中心](https://learn.runwayml.com/)
- [Pika](https://pika.art/)

---

> ⚠️ Sora API和参数可能随版本更新变化
> ⚠️ 可灵AI提示词规则可能随版本更新调整
> ⚠️ Runway功能与模型可能随版本更新变化

[← 上一篇](02-视频生成概述.md) | [返回目录](../README.md) | [下一篇 →](04-Stable Video Diffusion.md)

> 文档更新时间：2026-05-04
> 维护者：镜星人工智能科技团队
