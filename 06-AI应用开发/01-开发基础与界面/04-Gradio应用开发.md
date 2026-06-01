# Gradio应用开发（开源）

> **Gradio**：快速构建ML应用界面

> **官方文档**：[Gradio Docs](https://www.gradio.app/docs)
> **GitHub**：[gradio-app/gradio](https://github.com/gradio-app/gradio)
> **最新版本**：v6.10.0
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：Gradio版本更新频繁，组件API可能随版本变化。请以[官方文档](https://www.gradio.app/docs)为准。

📌 **版本要求**：

- Python >= 3.8
- gradio >= 4.0

Gradio（开源）是Hugging Face出品的快速构建ML应用界面的Python库，简单易用，几分钟即可创建Web界面。

---

## 一、是什么

Gradio（开源）是一个开源的Python库，用于快速构建机器学习和深度学习应用的Web界面，无需前端知识，几行代码即可创建交互式界面。

### 应用场景

| 场景      | 说明          |
| ------- | ----------- |
| AI模型演示  | 快速展示AI模型效果  |
| 快速原型开发  | 快速验证想法和原型   |
| 模型API发布 | 将模型封装为API服务 |
| 团队协作    | 分享模型给团队成员   |

---

## 二、核心特点

| 特点             | 说明             |
| -------------- | -------------- |
| 简单易用           | 几行代码创建界面       |
| Hugging Face出品 | 与HF生态无缝集成      |
| 丰富组件           | 支持文本、图像、音频、视频等 |
| 一键分享           | 支持公网分享链接       |
| API自动生成        | 自动生成API接口      |
| 开源免费           | 完全开源，可商用       |

---

## 三、安装部署

### 3.1 安装Gradio

```bash
pip install gradio
```

### 3.2 验证安装

```python
import gradio as gr

def greet(name):
    return f"你好，{name}！"

demo = gr.Interface(fn=greet, inputs="text", outputs="text")
demo.launch()
```

---

## 四、快速开始

### 4.1 创建简单界面

```python
import gradio as gr

def greet(name, intensity):
    return "你好，" * intensity + name + "！"

demo = gr.Interface(
    fn=greet,
    inputs=[
        gr.Textbox(label="姓名", placeholder="请输入姓名"),
        gr.Slider(minimum=1, maximum=10, value=1, label="热情程度")
    ],
    outputs=gr.Textbox(label="问候语"),
    title="问候生成器",
    description="输入姓名和热情程度，生成个性化问候语"
)

demo.launch()
```

### 4.2 图像处理界面

```python
import gradio as gr
import numpy as np
from PIL import Image

def process_image(image, filter_type):
    if image is None:
        return None

    if filter_type == "灰度":
        return np.array(Image.fromarray(image).convert('L'))
    elif filter_type == "翻转":
        return np.fliplr(image)
    else:
        return image

demo = gr.Interface(
    fn=process_image,
    inputs=[
        gr.Image(label="上传图片"),
        gr.Radio(["原图", "灰度", "翻转"], label="滤镜类型")
    ],
    outputs=gr.Image(label="处理结果"),
    title="图像处理器"
)

demo.launch()
```

### 4.3 聊天界面

```python
import gradio as gr

def chat(message, history):
    response = f"你说了：{message}"
    return response

demo = gr.ChatInterface(
    fn=chat,
    title="AI聊天助手",
    description="与AI助手进行对话"
)

demo.launch()
```

---

## 五、核心组件详解

### 5.1 输入组件

```python
import gradio as gr

with gr.Blocks() as demo:
    gr.Textbox(label="文本输入", placeholder="请输入文本")
    gr.TextArea(label="多行文本", lines=5)
    gr.Number(label="数字输入", value=0)
    gr.Slider(label="滑块", minimum=0, maximum=100, value=50)
    gr.Checkbox(label="复选框")
    gr.Radio(["选项1", "选项2", "选项3"], label="单选")
    gr.Dropdown(["选项A", "选项B", "选项C"], label="下拉选择")
    gr.Image(label="图片上传")
    gr.Audio(label="音频上传")
    gr.Video(label="视频上传")
    gr.File(label="文件上传")

demo.launch()
```

### 5.2 输出组件

```python
import gradio as gr
import numpy as np

def process(text):
    return (
        f"处理结果: {text}",
        np.random.randint(0, 255, (100, 100, 3), dtype=np.uint8),
        {"result": text, "length": len(text)}
    )

with gr.Blocks() as demo:
    with gr.Row():
        text_input = gr.Textbox(label="输入")

    with gr.Row():
        text_output = gr.Textbox(label="文本输出")
        image_output = gr.Image(label="图片输出")
        json_output = gr.JSON(label="JSON输出")

    btn = gr.Button("处理")
    btn.click(process, inputs=text_input, outputs=[text_output, image_output, json_output])

demo.launch()
```

### 5.3 布局组件

```python
import gradio as gr

with gr.Blocks() as demo:
    gr.Markdown("# 标题\n这是描述文本")

    with gr.Tab("标签页1"):
        gr.Textbox(label="标签页1的内容")

    with gr.Tab("标签页2"):
        gr.Slider(label="标签页2的内容")

    with gr.Row():
        gr.Textbox(label="左侧")
        gr.Textbox(label="右侧")

    with gr.Column():
        gr.Textbox(label="上方")
        gr.Textbox(label="下方")

    with gr.Accordion("折叠内容"):
        gr.Textbox(label="隐藏的内容")

demo.launch()
```

### 5.4 事件处理

```python
import gradio as gr

def on_click(text):
    return f"点击了按钮，输入: {text}"

def on_change(text):
    return f"文本变化: {text}"

with gr.Blocks() as demo:
    text_input = gr.Textbox(label="输入")
    output = gr.Textbox(label="输出")

    btn = gr.Button("提交")
    btn.click(on_click, inputs=text_input, outputs=output)

    text_input.change(on_change, inputs=text_input, outputs=output)

demo.launch()
```

---

## 六、实战案例

### 6.1 AI对话应用

```python
import gradio as gr
from openai import OpenAI

client = OpenAI(api_key="your-api-key")

def chat(message, history):
    messages = [{"role": "system", "content": "你是一个友好的AI助手。"}]

    for user_msg, assistant_msg in history:
        messages.append({"role": "user", "content": user_msg})
        messages.append({"role": "assistant", "content": assistant_msg})

    messages.append({"role": "user", "content": message})

    response = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=messages
    )

    return response.choices[0].message.content

demo = gr.ChatInterface(
    fn=chat,
    title="AI聊天助手",
    description="基于GPT的智能对话助手",
    examples=["你好", "介绍一下自己", "什么是人工智能？"]
)

demo.launch()
```

### 6.2 图像生成应用

```python
import gradio as gr
from diffusers import StableDiffusionPipeline
import torch

model_id = "runwayml/stable-diffusion-v1-5"
pipe = StableDiffusionPipeline.from_pretrained(model_id, torch_dtype=torch.float16)
pipe = pipe.to("cuda")

def generate_image(prompt, negative_prompt, steps, guidance_scale):
    image = pipe(
        prompt=prompt,
        negative_prompt=negative_prompt,
        num_inference_steps=steps,
        guidance_scale=guidance_scale
    ).images[0]

    return image

demo = gr.Interface(
    fn=generate_image,
    inputs=[
        gr.Textbox(label="提示词", placeholder="描述你想生成的图像"),
        gr.Textbox(label="负面提示词", placeholder="描述不想出现的内容"),
        gr.Slider(minimum=10, maximum=50, value=30, label="推理步数"),
        gr.Slider(minimum=1, maximum=20, value=7.5, label="引导强度")
    ],
    outputs=gr.Image(label="生成结果"),
    title="AI图像生成",
    description="使用Stable Diffusion生成图像"
)

demo.launch()
```

### 6.3 文档问答应用

```python
import gradio as gr
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import Chroma
from langchain.text_splitter import RecursiveCharacterTextSplitter

def process_document(file, question):
    with open(file.name, 'r', encoding='utf-8') as f:
        content = f.read()

    text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = text_splitter.split_text(content)

    embeddings = OpenAIEmbeddings()
    vectorstore = Chroma.from_texts(chunks, embeddings)

    llm = ChatOpenAI(model="gpt-3.5-turbo")

    docs = vectorstore.similarity_search(question, k=3)
    context = "\n\n".join([doc.page_content for doc in docs])

    prompt = f"""根据以下文档内容回答问题：

文档内容：
{context}

问题：{question}

请根据文档内容给出准确回答："""

    response = llm.invoke(prompt)
    return response.content

demo = gr.Interface(
    fn=process_document,
    inputs=[
        gr.File(label="上传文档", file_types=[".txt", ".md"]),
        gr.Textbox(label="问题", placeholder="请输入问题")
    ],
    outputs=gr.Textbox(label="回答"),
    title="文档问答系统",
    description="上传文档，提问获取答案"
)

demo.launch()
```

### 6.4 多模态应用

```python
import gradio as gr
from openai import OpenAI

client = OpenAI(api_key="your-api-key")

def analyze_image(image, question):
    import base64
    from io import BytesIO

    buffered = BytesIO()
    image.save(buffered, format="PNG")
    img_base64 = base64.b64encode(buffered.getvalue()).decode()

    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": question},
                    {
                        "type": "image_url",
                        "image_url": {
                            "url": f"data:image/png;base64,{img_base64}"
                        }
                    }
                ]
            }
        ]
    )

    return response.choices[0].message.content

demo = gr.Interface(
    fn=analyze_image,
    inputs=[
        gr.Image(type="pil", label="上传图片"),
        gr.Textbox(label="问题", placeholder="请输入关于图片的问题")
    ],
    outputs=gr.Textbox(label="分析结果"),
    title="图像理解助手",
    description="上传图片，提问获取分析结果"
)

demo.launch()
```

---

## 七、部署选项

### 7.1 本地运行

```python
demo.launch()
```

### 7.2 公网分享

```python
demo.launch(share=True)
```

### 7.3 自定义端口

```python
demo.launch(server_name="0.0.0.0", server_port=7860)
```

### 7.4 Hugging Face Spaces部署

创建 `app.py` 和 `requirements.txt`，上传到Hugging Face Spaces即可。

---

## 八、学习资源

- [Gradio官方文档](https://www.gradio.app/)
- [Gradio GitHub](https://github.com/gradio-app/gradio)
- [Gradio示例](https://www.gradio.app/demos/)
- [Hugging Face Spaces](https://huggingface.co/spaces)

---

[← 上一篇](03-Go AI API开发基础.md) | [返回目录](../README.md) | [下一篇 →](05-Streamlit应用开发.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
