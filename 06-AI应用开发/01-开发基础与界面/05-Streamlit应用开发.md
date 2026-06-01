# Streamlit应用开发（开源）

> **Streamlit**：快速构建数据应用框架

> **官方文档**：[Streamlit Docs](https://docs.streamlit.io/)
> **GitHub**：[streamlit/streamlit](https://github.com/streamlit/streamlit)
> **最新版本**：v1.56.0
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：Streamlit版本更新频繁，组件API可能随版本变化。请以[官方文档](https://docs.streamlit.io/)为准。

📌 **版本要求**：
- Python >= 3.8
- streamlit >= 1.30.0

Streamlit（开源）是快速构建数据应用的Python框架，专注于数据可视化和机器学习应用，Python原生，无需前端知识。

---

## 一、是什么

Streamlit（开源）是一个开源的Python框架，用于快速构建数据应用和机器学习演示，无需HTML/CSS/JavaScript知识，纯Python即可创建交互式Web应用。

### 应用场景

| 场景 | 说明 |
|------|------|
| 数据仪表盘 | 数据可视化仪表盘 |
| 机器学习演示 | ML模型演示和测试 |
| 数据分析报告 | 交互式数据分析报告 |
| AI应用原型 | 快速验证AI应用想法 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| Python原生 | 纯Python编写，无需前端知识 |
| 快速开发 | 几分钟创建应用 |
| 丰富组件 | 图表、表格、媒体等 |
| 实时更新 | 代码修改自动刷新 |
| 部署简单 | 支持Streamlit Cloud免费部署 |
| 开源免费 | 完全开源，可商用 |

---

## 三、安装部署

### 3.1 安装Streamlit

```bash
pip install streamlit
```

### 3.2 创建第一个应用

创建 `app.py`：

```python
import streamlit as st

st.title("我的第一个Streamlit应用")

name = st.text_input("请输入你的名字")
if st.button("提交"):
    st.write(f"你好，{name}！")
```

### 3.3 运行应用

```bash
streamlit run app.py
```

---

## 四、快速开始

### 4.1 基本组件

```python
import streamlit as st

st.title("标题")
st.header("大标题")
st.subheader("小标题")
st.text("普通文本")
st.markdown("**Markdown文本**")
st.code("print('代码块')", language="python")

st.write("通用输出，自动识别类型")
```

### 4.2 输入组件

```python
import streamlit as st

name = st.text_input("文本输入")
age = st.number_input("数字输入", min_value=0, max_value=150)
content = st.text_area("多行文本")
date = st.date_input("日期选择")
time = st.time_input("时间选择")
color = st.color_picker("颜色选择")

checked = st.checkbox("复选框")
option = st.radio("单选", ["选项1", "选项2", "选项3"])
options = st.multiselect("多选", ["A", "B", "C", "D"])
selected = st.selectbox("下拉选择", ["选项A", "选项B"])
value = st.slider("滑块", 0, 100, 50)

file = st.file_uploader("文件上传")
image = st.camera_input("摄像头拍照")

if st.button("按钮"):
    st.write("按钮被点击")
```

### 4.3 布局组件

```python
import streamlit as st

with st.sidebar:
    st.title("侧边栏")
    st.write("侧边栏内容")

col1, col2, col3 = st.columns(3)
with col1:
    st.write("列1")
with col2:
    st.write("列2")
with col3:
    st.write("列3")

tab1, tab2 = st.tabs(["标签1", "标签2"])
with tab1:
    st.write("标签1内容")
with tab2:
    st.write("标签2内容")

with st.expander("展开内容"):
    st.write("隐藏的内容")

with st.container():
    st.write("容器内容")
```

---

## 五、核心功能详解

### 5.1 数据展示

```python
import streamlit as st
import pandas as pd
import numpy as np

df = pd.DataFrame({
    'A': [1, 2, 3, 4, 5],
    'B': [10, 20, 30, 40, 50]
})

st.dataframe(df)

st.data_editor(df)

st.table(df)

st.json({"name": "张三", "age": 25})

st.metric("销售额", "¥1,234,567", "12%")
```

### 5.2 图表展示

```python
import streamlit as st
import pandas as pd
import numpy as np

df = pd.DataFrame(
    np.random.randn(20, 3),
    columns=['A', 'B', 'C']
)

st.line_chart(df)
st.bar_chart(df)
st.area_chart(df)

import matplotlib.pyplot as plt
fig, ax = plt.subplots()
ax.plot(df['A'])
st.pyplot(fig)

import plotly.express as px
fig = px.scatter(df, x='A', y='B')
st.plotly_chart(fig)
```

### 5.3 多媒体

```python
import streamlit as st

st.image("image.jpg", caption="图片标题")

st.audio("audio.mp3")

st.video("video.mp4")
```

### 5.4 状态管理

```python
import streamlit as st

if 'count' not in st.session_state:
    st.session_state.count = 0

if st.button("增加"):
    st.session_state.count += 1

st.write(f"计数: {st.session_state.count}")

if st.button("重置"):
    st.session_state.count = 0
    st.rerun()
```

### 5.5 缓存机制

```python
import streamlit as st
import pandas as pd

@st.cache_data
def load_data(url):
    return pd.read_csv(url)

@st.cache_resource
def load_model():
    import torch
    return torch.load("model.pt")

data = load_data("data.csv")
model = load_model()
```

---

## 六、实战案例

### 6.1 数据分析仪表盘

```python
import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px

st.set_page_config(page_title="数据分析仪表盘", layout="wide")

st.title("📊 数据分析仪表盘")

@st.cache_data
def load_data():
    return pd.DataFrame({
        '日期': pd.date_range('2024-01-01', periods=100),
        '销售额': np.random.randn(100).cumsum() + 100,
        '用户数': np.random.randint(100, 500, 100),
        '类别': np.random.choice(['A', 'B', 'C'], 100)
    })

df = load_data()

st.sidebar.header("筛选")
categories = st.sidebar.multiselect(
    "选择类别",
    df['类别'].unique(),
    df['类别'].unique()
)

date_range = st.sidebar.date_input(
    "选择日期范围",
    [df['日期'].min(), df['日期'].max()]
)

filtered_df = df[
    (df['类别'].isin(categories)) &
    (df['日期'] >= pd.Timestamp(date_range[0])) &
    (df['日期'] <= pd.Timestamp(date_range[1]))
]

col1, col2, col3 = st.columns(3)
with col1:
    st.metric("总销售额", f"¥{filtered_df['销售额'].sum():,.0f}")
with col2:
    st.metric("总用户数", f"{filtered_df['用户数'].sum():,}")
with col3:
    st.metric("平均销售额", f"¥{filtered_df['销售额'].mean():,.0f}")

col1, col2 = st.columns(2)
with col1:
    fig = px.line(filtered_df, x='日期', y='销售额', title='销售趋势')
    st.plotly_chart(fig, use_container_width=True)

with col2:
    fig = px.bar(filtered_df.groupby('类别')['销售额'].sum().reset_index(),
                 x='类别', y='销售额', title='类别销售额')
    st.plotly_chart(fig, use_container_width=True)

st.dataframe(filtered_df, use_container_width=True)
```

### 6.2 AI对话应用

```python
import streamlit as st
from openai import OpenAI

st.title("💬 AI聊天助手")

if "messages" not in st.session_state:
    st.session_state.messages = []

for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

if prompt := st.chat_input("输入消息"):
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)

    with st.chat_message("assistant"):
        client = OpenAI(api_key="your-api-key")
        response = client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=[
                {"role": m["role"], "content": m["content"]}
                for m in st.session_state.messages
            ]
        )
        answer = response.choices[0].message.content
        st.markdown(answer)
    
    st.session_state.messages.append({"role": "assistant", "content": answer})
```

### 6.3 图像处理应用

```python
import streamlit as st
from PIL import Image
import numpy as np

st.title("🖼️ 图像处理应用")

uploaded_file = st.file_uploader("上传图片", type=["jpg", "png", "jpeg"])

if uploaded_file:
    image = Image.open(uploaded_file)
    
    col1, col2 = st.columns(2)
    
    with col1:
        st.subheader("原图")
        st.image(image, use_container_width=True)
    
    with col2:
        st.subheader("处理选项")
        operation = st.selectbox(
            "选择操作",
            ["灰度", "翻转", "旋转", "调整大小"]
        )
        
        if operation == "灰度":
            processed = image.convert('L')
        elif operation == "翻转":
            processed = image.transpose(Image.FLIP_LEFT_RIGHT)
        elif operation == "旋转":
            angle = st.slider("旋转角度", 0, 360, 90)
            processed = image.rotate(angle)
        elif operation == "调整大小":
            width = st.slider("宽度", 100, 1000, image.width)
            height = st.slider("高度", 100, 1000, image.height)
            processed = image.resize((width, height))
        
        st.subheader("处理结果")
        st.image(processed, use_container_width=True)
```

---

## 七、部署选项

### 7.1 Streamlit Cloud

1. 将代码推送到GitHub
2. 访问 https://streamlit.io/cloud
3. 连接GitHub仓库
4. 一键部署

### 7.2 Docker部署

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

---

## 八、学习资源

- [Streamlit官方文档](https://docs.streamlit.io/)
- [Streamlit GitHub](https://github.com/streamlit/streamlit)
- [Streamlit示例](https://streamlit.io/gallery)
- [Streamlit Cloud](https://streamlit.io/cloud)

---

[← 上一篇](04-Gradio应用开发.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
