# Adobe Firefly图像生成

> **Adobe Firefly图像生成**：Adobe AI图像生成，创意工具深度集成

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Adobe Firefly](https://firefly.adobe.com/)

---

## 一、Adobe Firefly是什么

### 1.1 定义

Adobe Firefly是Adobe推出的AI图像生成服务，基于Firefly Image 4模型，深度集成Photoshop、Illustrator等创意工具。其最大特点是训练数据全部来自Adobe Stock、公有领域和过期版权内容，确保商业使用安全，是目前企业级AI图像生成的首选方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 商业安全 | 训练数据版权清晰，商用无风险 |
| 创意工具集成 | Photoshop/Illustrator/Premiere深度集成 |
| 创意填充 | 智能扩展和填充图像区域 |
| 风格参考 | 上传参考图控制生成风格 |
| 结构参考 | 基于轮廓/深度图控制构图 |
| 文字效果 | 生成创意文字排版效果 |
| 多语言支持 | 支持100+语言的提示词 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 商业设计 | 版权安全的商业素材生成 |
| 创意填充 | Photoshop中智能扩展和修补 |
| 品牌素材 | 统一风格的品牌视觉内容 |
| 广告创意 | 快速生成广告概念图 |
| 社交媒体 | 批量生成社交平台配图 |
| UI设计 | 界面素材和图标生成 |

---

## 二、核心概念

### 2.1 文生图（Text to Image）

Firefly的文生图功能支持通过自然语言描述生成图像。Firefly Image 4模型在文本遵循、图像质量和细节表现上较前代大幅提升，支持4:1到1:4的宽高比，单次生成4张图像供选择。

### 2.2 风格参考（Style Reference）

风格参考允许用户上传一张参考图片，Firefly会提取其视觉风格（色调、笔触、氛围等）应用到生成结果中。支持调整风格参考强度，实现从轻微风格倾向到完全风格复刻的精细控制。

### 2.3 结构参考（Structure Reference）

结构参考通过分析参考图的轮廓、边缘或深度信息，控制生成图像的构图和布局。用户可以精确控制生成结果的空间结构，同时保留内容创作的自由度。结构强度可调，从松散引导到严格匹配。

### 2.4 创意填充（Generative Fill）

创意填充是Firefly与Photoshop深度集成的核心功能。用户选择图像中的任意区域，输入描述文本，Firefly即可智能生成内容填充该区域，并自动匹配周围的光照、透视和风格。支持移除对象、扩展画布、添加元素等操作。

---

## 三、使用方法

### 3.1 Firefly网页端

1. 访问 [firefly.adobe.com](https://firefly.adobe.com/)
2. 登录Adobe账号
3. 选择"Text to Image"
4. 输入提示词描述
5. 设置宽高比、风格参考、结构参考等参数
6. 点击"Generate"生成图像

### 3.2 Photoshop创意填充

1. 在Photoshop中打开图像
2. 使用选框工具选择要填充的区域
3. 点击浮动工具栏中的"Generative Fill"
4. 输入描述文本（或留空进行智能移除）
5. 点击"Generate"生成3个候选结果
6. 选择满意的结果应用

### 3.3 Illustrator矢量生成

1. 在Illustrator中选择对象或区域
2. 使用"Generative Shape Fill"功能
3. 输入描述文本
4. 生成矢量填充图案

### 3.4 Firefly API调用

```javascript
const clientId = "your_client_id";
const clientSecret = "your_client_secret";

async function getAccessToken() {
    const response = await fetch(
        "https://ims-na1.adobelogin.com/ims/token/v3",
        {
            method: "POST",
            headers: { "Content-Type": "application/x-www-form-urlencoded" },
            body: new URLSearchParams({
                grant_type: "client_credentials",
                client_id: clientId,
                client_secret: clientSecret,
                scope: "openid,AdobeID,firefly_api",
            }),
        }
    );
    const data = await response.json();
    return data.access_token;
}

async function generateImage(prompt, accessToken) {
    const response = await fetch(
        "https://firefly-api.adobe.io/v3/images/generate",
        {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                Authorization: `Bearer ${accessToken}`,
                "x-api-key": clientId,
            },
            body: JSON.stringify({
                n: 4,
                prompt: prompt,
                size: { width: 1024, height: 1024 },
            }),
        }
    );
    const data = await response.json();
    return data.outputs;
}

const token = await getAccessToken();
const images = await generateImage(
    "一只金色的凤凰在星空下展翅飞翔，奇幻风格，细节丰富",
    token
);
images.forEach((img, i) => {
    console.log(`图像${i + 1}: ${img.image.url}`);
});
```

### 3.5 Python SDK调用

```python
import requests

CLIENT_ID = "your_client_id"
CLIENT_SECRET = "your_client_secret"

def get_access_token():
    response = requests.post(
        "https://ims-na1.adobelogin.com/ims/token/v3",
        data={
            "grant_type": "client_credentials",
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
            "scope": "openid,AdobeID,firefly_api",
        },
    )
    return response.json()["access_token"]

def generate_image(prompt, access_token):
    response = requests.post(
        "https://firefly-api.adobe.io/v3/images/generate",
        headers={
            "Content-Type": "application/json",
            "Authorization": f"Bearer {access_token}",
            "x-api-key": CLIENT_ID,
        },
        json={
            "n": 4,
            "prompt": prompt,
            "size": {"width": 1024, "height": 1024},
        },
    )
    return response.json()

token = get_access_token()
result = generate_image(
    "现代简约风格的咖啡店室内设计，温暖色调，自然光",
    token,
)
for i, output in enumerate(result["outputs"]):
    print(f"图像{i + 1}: {output['image']['url']}")
```

---

## 四、与Midjourney/FLUX对比

| 维度 | Adobe Firefly | Midjourney | FLUX |
|------|---------------|------------|------|
| 开发方 | Adobe | Midjourney | Black Forest Labs |
| 最新模型 | Firefly Image 4 | V6.1 | FLUX.1-dev |
| 商用安全 | ✅ 训练数据版权清晰 | ⚠️ 需付费订阅 | ⚠️ dev版非商业 |
| 创意工具集成 | ✅ PS/AI/Premiere | ❌ 独立平台 | ❌ 需ComfyUI等 |
| 创意填充 | ✅ 原生支持 | ❌ | ❌ |
| 风格参考 | ✅ | ✅ (--sref) | ✅ (IP-Adapter) |
| 结构参考 | ✅ | ❌ | ✅ (ControlNet) |
| 艺术风格 | 良好 | 极佳 | 优秀 |
| 文本遵循 | 优秀 | 良好 | 优秀 |
| 文字渲染 | 支持 | V6.1支持 | 有限支持 |
| 本地部署 | ❌ 仅云端 | ❌ 仅云端 | ✅ 开源可本地 |
| API | ✅ Firefly API | ❌ | ✅ BFL API |
| 定价 | 积分制/订阅 | 订阅制 | 开源免费/API付费 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 商业广告素材 | Firefly + Photoshop | 版权安全，创意填充修图 |
| 品牌视觉设计 | Firefly + Illustrator | 风格统一，矢量输出 |
| 电商产品图 | Firefly创意填充 | 场景替换和背景扩展 |
| 社交媒体配图 | Firefly网页端 | 快速生成，批量制作 |
| 概念艺术 | Midjourney / FLUX | 艺术风格更突出 |
| 技术实验 | FLUX开源版 | 可控性强，本地部署 |

---

## 六、学习资源

- [Adobe Firefly官网](https://firefly.adobe.com/)
- [Firefly API文档](https://developer.adobe.com/firefly-services/docs/firefly-api/)
- [Photoshop创意填充教程](https://helpx.adobe.com/photoshop/using/generative-fill.html)
- [Adobe Firefly博客](https://blog.adobe.com/en/topics/firefly)
- [Adobe Developer Console](https://developer.adobe.com/console)

---

[← 上一篇](09-Midjourney详解.md) | [返回目录](../README.md)
