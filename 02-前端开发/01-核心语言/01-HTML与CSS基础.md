# HTML与CSS基础

> **HTML与CSS基础**：Web页面结构与样式开发基础

> **文档版本**：v2.0

> **更新时间**：2026-04-28
> **官方文档**：[MDN Web Docs](https://developer.mozilla.org/zh-CN/)

HTML是网页的结构语言，CSS是网页的样式语言，是Web开发的基础。

---

## 一、是什么

HTML（HyperText Markup Language）是用于创建网页的标准标记语言，CSS（Cascading Style Sheets）是用于描述网页样式的语言。

### 应用场景

| 场景 | 说明 |
|------|------|
| 网站开发 | 企业官网、电商平台、博客 |
| 移动端网页 | H5页面、响应式网站 |
| 邮件模板 | HTML邮件 |
| 小程序 | 小程序页面结构 |

---

## 二、核心内容

### 2.1 HTML核心

| 内容 | 说明 |
|------|------|
| 文档结构 | DOCTYPE、html、head、body |
| 语义化标签 | header、nav、main、article、section、footer |
| 文本标签 | h1-h6、p、span、a、strong、em |
| 列表 | ul、ol、li、dl、dt、dd |
| 表格 | table、tr、td、th、thead、tbody |
| 表单 | form、input、select、textarea、button |
| 多媒体 | img、video、audio、canvas |
| 链接与资源 | a、link、script、style |

### 2.2 CSS核心

| 内容 | 说明 |
|------|------|
| 选择器 | 元素、类、ID、属性、伪类、伪元素 |
| 盒模型 | margin、border、padding、content |
| 布局 | display、position、float、flex、grid |
| 文本样式 | font、text、line-height、color |
| 背景 | background-color、background-image |
| 动画 | transition、animation、transform |
| 响应式 | 媒体查询、viewport、rem、vw/vh |

### 2.3 Flexbox布局

| 属性 | 说明 |
|------|------|
| display: flex | 开启弹性布局 |
| flex-direction | 主轴方向（row/column） |
| justify-content | 主轴对齐 |
| align-items | 交叉轴对齐 |
| flex-wrap | 换行方式 |
| flex | flex-grow、flex-shrink、flex-basis简写 |

### 2.4 Grid布局

| 属性 | 说明 |
|------|------|
| display: grid | 开启网格布局 |
| grid-template-columns | 列定义 |
| grid-template-rows | 行定义 |
| gap | 间距 |
| grid-area | 区域命名 |
| justify-items | 水平对齐 |
| align-items | 垂直对齐 |

---

## 三、详细使用指南

### 3.1 HTML文件创建和基本结构

#### 创建HTML文件

**步骤**：
1. 创建新文件，命名为 `index.html`（首页通常使用此名称）
2. 使用文本编辑器（VS Code、Sublime Text等）打开
3. 输入基本结构代码

**基本结构示例**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="网页描述">
    <meta name="keywords" content="关键词1, 关键词2">
    <title>网页标题</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="#home">首页</a></li>
                <li><a href="#about">关于</a></li>
                <li><a href="#contact">联系</a></li>
            </ul>
        </nav>
    </header>
    
    <main>
        <article>
            <h1>文章标题</h1>
            <p>这是段落内容。</p>
        </article>
    </main>
    
    <footer>
        <p>&copy; 2026 版权所有</p>
    </footer>
    
    <script src="script.js"></script>
</body>
</html>
```

**结构说明**：

| 标签 | 作用 |
|------|------|
| `<!DOCTYPE html>` | 声明文档类型为HTML5 |
| `<html lang="zh-CN">` | 根元素，lang属性指定语言 |
| `<head>` | 包含元数据（不显示在页面中） |
| `<meta charset="UTF-8">` | 字符编码设置 |
| `<meta name="viewport">` | 响应式视口设置 |
| `<title>` | 网页标题（显示在浏览器标签） |
| `<body>` | 页面可见内容 |
| `<header>` | 页眉区域 |
| `<nav>` | 导航区域 |
| `<main>` | 主要内容区域 |
| `<article>` | 独立文章内容 |
| `<footer>` | 页脚区域 |

#### 常用HTML标签示例

**文本标签**：

```html
<h1>一级标题</h1>
<h2>二级标题</h2>
<h3>三级标题</h3>

<p>这是一个段落。</p>

<strong>重要文本（加粗）</strong>
<em>强调文本（斜体）</em>
<span>行内容器</span>

<a href="https://example.com" target="_blank">链接文本</a>
```

**列表标签**：

```html
<ul>
    <li>无序列表项1</li>
    <li>无序列表项2</li>
</ul>

<ol>
    <li>有序列表项1</li>
    <li>有序列表项2</li>
</ol>

<dl>
    <dt>术语</dt>
    <dd>术语描述</dd>
</dl>
```

**表单标签**：

```html
<form action="/submit" method="POST">
    <label for="username">用户名：</label>
    <input type="text" id="username" name="username" required>
    
    <label for="email">邮箱：</label>
    <input type="email" id="email" name="email">
    
    <label for="password">密码：</label>
    <input type="password" id="password" name="password" minlength="6">
    
    <label for="gender">性别：</label>
    <select id="gender" name="gender">
        <option value="">请选择</option>
        <option value="male">男</option>
        <option value="female">女</option>
    </select>
    
    <label for="message">留言：</label>
    <textarea id="message" name="message" rows="4" cols="50"></textarea>
    
    <button type="submit">提交</button>
    <button type="reset">重置</button>
</form>
```

**多媒体标签**：

```html
<img src="image.jpg" alt="图片描述" width="300" height="200">

<video controls width="400" height="300">
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    您的浏览器不支持视频播放。
</video>

<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    您的浏览器不支持音频播放。
</audio>
```

---

### 3.2 CSS引入方式和基本语法

#### CSS引入方式

**1. 外部样式表（推荐）**：

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* styles.css */
body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}
```

**优点**：可复用、易维护、浏览器可缓存

**2. 内部样式表**：

```html
<head>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
    </style>
</head>
```

**适用场景**：单页面应用、邮件模板

**3. 内联样式（不推荐）**：

```html
<p style="color: red; font-size: 16px;">红色文本</p>
```

**缺点**：难以维护、无法复用、优先级过高

#### CSS基本语法

**选择器**：

```css
/* 元素选择器 */
p {
    color: #333;
    line-height: 1.6;
}

/* 类选择器 */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

/* ID选择器 */
#header {
    background-color: #fff;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

/* 属性选择器 */
input[type="text"] {
    border: 1px solid #ccc;
    padding: 8px 12px;
}

/* 后代选择器 */
article p {
    margin-bottom: 1em;
}

/* 子选择器 */
nav > ul > li {
    display: inline-block;
}

/* 伪类选择器 */
a:hover {
    color: #007bff;
    text-decoration: underline;
}

a:active {
    color: #0056b3;
}

/* 伪元素选择器 */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
}

.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

**盒模型**：

```css
.box {
    /* 内容区域 */
    width: 300px;
    height: 200px;
    
    /* 内边距 */
    padding: 20px;
    padding-top: 10px;
    padding-right: 15px;
    padding-bottom: 10px;
    padding-left: 15px;
    padding: 10px 15px; /* 上下 左右 */
    padding: 10px 15px 20px; /* 上 左右 下 */
    padding: 10px 15px 20px 25px; /* 上 右 下 左 */
    
    /* 边框 */
    border: 1px solid #ccc;
    border-radius: 8px;
    
    /* 外边距 */
    margin: 20px auto;
}

/* 盒模型计算方式 */
.box-sizing-content {
    box-sizing: content-box; /* 默认：width = 内容宽度 */
}

.box-sizing-border {
    box-sizing: border-box; /* 推荐：width = 内容 + padding + border */
}
```

**常用CSS属性**：

```css
/* 文本样式 */
.text {
    color: #333;
    font-family: "Microsoft YaHei", Arial, sans-serif;
    font-size: 16px;
    font-weight: 400;
    line-height: 1.6;
    text-align: center;
    text-decoration: none;
    text-indent: 2em;
    letter-spacing: 1px;
    word-spacing: 2px;
}

/* 背景样式 */
.background {
    background-color: #f5f5f5;
    background-image: url("bg.jpg");
    background-repeat: no-repeat;
    background-position: center center;
    background-size: cover;
    background-attachment: fixed;
    
    /* 简写 */
    background: #f5f5f5 url("bg.jpg") no-repeat center/cover fixed;
}

/* 渐变背景 */
.gradient {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    background: radial-gradient(circle, #fff 0%, #000 100%);
}

/* 阴影 */
.shadow {
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

/* 过渡动画 */
.transition {
    transition: all 0.3s ease;
    transition: transform 0.3s ease, opacity 0.3s ease;
}

.transition:hover {
    transform: translateY(-5px);
    opacity: 0.8;
}
```

**选择器优先级**：

| 优先级 | 选择器 | 示例 |
|--------|--------|------|
| 最高 | `!important` | `color: red !important;` |
| 高 | 内联样式 | `style="color: red;"` |
| 中 | ID选择器 | `#id { }` |
| 低 | 类/伪类/属性选择器 | `.class { }` `:hover { }` |
| 最低 | 元素/伪元素选择器 | `div { }` `::before { }` |

---

### 3.3 Flexbox布局详细使用

Flexbox是一维布局模型，适合处理行或列方向的元素排列。

#### 基本概念

```
┌─────────────────────────────────────┐
│           Flex Container            │
│  ┌─────── main axis (主轴) ──────►  │
│  │                                  │
│  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐    │
│  │  │Item│ │Item│ │Item│ │Item│    │
│  │  └────┘ └────┘ └────┘ └────┘    │
│  │                                  │
│  │        cross axis (交叉轴)       │
│  ▼                                  │
└─────────────────────────────────────┘
```

#### 容器属性

```css
.flex-container {
    display: flex;
    
    /* 主轴方向 */
    flex-direction: row;            /* 默认：水平从左到右 */
    flex-direction: row-reverse;    /* 水平从右到左 */
    flex-direction: column;         /* 垂直从上到下 */
    flex-direction: column-reverse; /* 垂直从下到上 */
    
    /* 主轴对齐 */
    justify-content: flex-start;    /* 默认：起点对齐 */
    justify-content: flex-end;      /* 终点对齐 */
    justify-content: center;        /* 居中对齐 */
    justify-content: space-between; /* 两端对齐，中间平分 */
    justify-content: space-around;  /* 两侧间距相等 */
    justify-content: space-evenly;  /* 所有间距相等 */
    
    /* 交叉轴对齐 */
    align-items: stretch;     /* 默认：拉伸填满 */
    align-items: flex-start;  /* 起点对齐 */
    align-items: flex-end;    /* 终点对齐 */
    align-items: center;      /* 居中对齐 */
    align-items: baseline;    /* 基线对齐 */
    
    /* 换行方式 */
    flex-wrap: nowrap;       /* 默认：不换行 */
    flex-wrap: wrap;         /* 换行 */
    flex-wrap: wrap-reverse; /* 反向换行 */
    
    /* 多行对齐 */
    align-content: flex-start;
    align-content: flex-end;
    align-content: center;
    align-content: space-between;
    align-content: space-around;
    align-content: stretch;
    
    /* 间距（推荐使用） */
    gap: 20px;           /* 行列间距 */
    row-gap: 20px;       /* 行间距 */
    column-gap: 20px;    /* 列间距 */
}
```

#### 项目属性

```css
.flex-item {
    /* 放大比例 */
    flex-grow: 0;  /* 默认：不放大 */
    flex-grow: 1;  /* 放大填满剩余空间 */
    
    /* 缩小比例 */
    flex-shrink: 1;  /* 默认：可缩小 */
    flex-shrink: 0;  /* 不缩小 */
    
    /* 基础大小 */
    flex-basis: auto;   /* 默认：使用元素本身大小 */
    flex-basis: 200px;  /* 固定基础大小 */
    flex-basis: 25%;    /* 百分比 */
    
    /* 简写（推荐） */
    flex: 0 1 auto;     /* 默认值 */
    flex: 1;            /* flex: 1 1 0% */
    flex: auto;         /* flex: 1 1 auto */
    flex: none;         /* flex: 0 0 auto */
    
    /* 单独对齐 */
    align-self: auto;       /* 继承父元素 */
    align-self: flex-start;
    align-self: flex-end;
    align-self: center;
    align-self: stretch;
    
    /* 排列顺序 */
    order: 0;   /* 默认 */
    order: -1;  /* 向前移动 */
    order: 1;   /* 向后移动 */
}
```

#### 常见布局示例

**1. 水平居中**：

```css
.center-horizontal {
    display: flex;
    justify-content: center;
}
```

**2. 垂直居中**：

```css
.center-vertical {
    display: flex;
    align-items: center;
}

/* 完全居中 */
.center-both {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

**3. 导航栏**：

```html
<nav class="navbar">
    <div class="logo">Logo</div>
    <ul class="nav-links">
        <li><a href="#">首页</a></li>
        <li><a href="#">产品</a></li>
        <li><a href="#">关于</a></li>
    </ul>
    <button class="login-btn">登录</button>
</nav>
```

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    background-color: #fff;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.nav-links {
    display: flex;
    gap: 20px;
    list-style: none;
    margin: 0;
    padding: 0;
}

.nav-links li a {
    text-decoration: none;
    color: #333;
}
```

**4. 卡片列表**：

```html
<div class="card-container">
    <div class="card">卡片1</div>
    <div class="card">卡片2</div>
    <div class="card">卡片3</div>
    <div class="card">卡片4</div>
</div>
```

```css
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 calc(25% - 20px);
    min-width: 250px;
    padding: 20px;
    background: #fff;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

**5. 圣杯布局**：

```html
<div class="holy-grail">
    <header>Header</header>
    <div class="content">
        <main>Main</main>
        <aside class="sidebar-left">Left Sidebar</aside>
        <aside class="sidebar-right">Right Sidebar</aside>
    </div>
    <footer>Footer</footer>
</div>
```

```css
.holy-grail {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.holy-grail header,
.holy-grail footer {
    padding: 20px;
    background-color: #333;
    color: #fff;
}

.content {
    display: flex;
    flex: 1;
}

.content main {
    flex: 1;
    padding: 20px;
    order: 2;
}

.sidebar-left {
    width: 200px;
    padding: 20px;
    background-color: #f5f5f5;
    order: 1;
}

.sidebar-right {
    width: 200px;
    padding: 20px;
    background-color: #f5f5f5;
    order: 3;
}
```

---

### 3.4 Grid布局详细使用

Grid是二维布局系统，可同时控制行和列。

#### 基本概念

```
┌─────────────────────────────────────────┐
│              Grid Container             │
│  ┌─────┬─────┬─────┬─────┬─────┐        │
│  │     │     │     │     │     │ Row 1  │
│  ├─────┼─────┼─────┼─────┼─────┤        │
│  │     │     │     │     │     │ Row 2  │
│  ├─────┼─────┼─────┼─────┼─────┤        │
│  │     │     │     │     │     │ Row 3  │
│  └─────┴─────┴─────┴─────┴─────┘        │
│  Col1  Col2  Col3  Col4  Col5           │
│         Grid Lines (网格线)              │
└─────────────────────────────────────────┘
```

#### 容器属性

```css
.grid-container {
    display: grid;
    
    /* 定义列 */
    grid-template-columns: 200px 200px 200px;  /* 固定宽度 */
    grid-template-columns: 1fr 1fr 1fr;        /* 等分 */
    grid-template-columns: 200px 1fr 2fr;      /* 混合 */
    grid-template-columns: repeat(3, 1fr);     /* 重复 */
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* 自适应 */
    
    /* 定义行 */
    grid-template-rows: 100px auto 100px;
    
    /* 间距 */
    gap: 20px;
    row-gap: 20px;
    column-gap: 20px;
    
    /* 区域命名 */
    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";
    
    /* 对齐 */
    justify-items: start | end | center | stretch;
    align-items: start | end | center | stretch;
    justify-content: start | end | center | space-around | space-between | space-evenly;
    align-content: start | end | center | space-around | space-between | space-evenly;
    
    /* 自动行列 */
    grid-auto-columns: 100px;
    grid-auto-rows: minmax(100px, auto);
    grid-auto-flow: row | column | dense;
}
```

#### 项目属性

```css
.grid-item {
    /* 起止线 */
    grid-column-start: 1;
    grid-column-end: 3;
    grid-row-start: 1;
    grid-row-end: 2;
    
    /* 简写 */
    grid-column: 1 / 3;      /* 从第1条线到第3条线 */
    grid-column: 1 / span 2; /* 从第1条线开始跨越2列 */
    grid-row: 1 / 2;
    
    /* 区域命名 */
    grid-area: header;
    grid-area: 1 / 1 / 2 / 4; /* row-start / col-start / row-end / col-end */
    
    /* 单独对齐 */
    justify-self: start | end | center | stretch;
    align-self: start | end | center | stretch;
}
```

#### 常见布局示例

**1. 基础网格**：

```css
.basic-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

**2. 响应式网格**：

```css
.responsive-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

**3. 经典页面布局**：

```html
<div class="page-layout">
    <header class="header">Header</header>
    <nav class="sidebar">Sidebar</nav>
    <main class="main">Main Content</main>
    <aside class="aside">Aside</aside>
    <footer class="footer">Footer</footer>
</div>
```

```css
.page-layout {
    display: grid;
    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
    gap: 20px;
}

.header { grid-area: header; background: #333; color: #fff; padding: 20px; }
.sidebar { grid-area: sidebar; background: #f5f5f5; padding: 20px; }
.main { grid-area: main; padding: 20px; }
.aside { grid-area: aside; background: #f5f5f5; padding: 20px; }
.footer { grid-area: footer; background: #333; color: #fff; padding: 20px; }
```

**4. 图片画廊**：

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    grid-auto-rows: 200px;
    gap: 10px;
}

.gallery-item {
    overflow: hidden;
    border-radius: 8px;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* 大图 */
.gallery-item.large {
    grid-column: span 2;
    grid-row: span 2;
}
```

**5. 12列栅格系统**：

```css
.grid-12 {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 20px;
}

.col-6 { grid-column: span 6; }
.col-4 { grid-column: span 4; }
.col-3 { grid-column: span 3; }
.col-8 { grid-column: span 8; }
```

---

### 3.5 浏览器开发者工具使用

> **注意**：开发者工具界面和功能可能随浏览器版本更新而变化，以下以Chrome浏览器为例。

#### 打开开发者工具

| 方式 | 操作 |
|------|------|
| 快捷键（Windows） | `F12` 或 `Ctrl + Shift + I` |
| 快捷键（Mac） | `Cmd + Option + I` |
| 右键菜单 | 右键点击页面元素 → "检查" |
| 菜单 | 更多工具 → 开发者工具 |

#### 主要面板功能

**1. Elements（元素面板）**

用于查看和编辑HTML/CSS：

- 查看DOM结构
- 实时编辑HTML
- 查看和修改CSS样式
- 查看盒模型
- 模拟元素状态（:hover、:focus等）

**操作步骤**：
1. 点击左上角选择工具图标
2. 点击页面元素进行选中
3. 在右侧Styles面板修改CSS
4. 修改会实时反映在页面上

**2. Console（控制台）**

用于执行JavaScript和查看日志：

```javascript
// 选择元素
document.querySelector('.container')

// 修改样式
document.body.style.backgroundColor = 'red'

// 查看变量
console.log('Hello World')
console.table([{name: '张三', age: 25}])
```

**3. Network（网络面板）**

用于分析网络请求：

- 查看所有资源加载情况
- 分析加载时间
- 查看请求/响应详情
- 模拟网络速度

**4. Device Toolbar（设备工具栏）**

用于响应式测试：

- 点击设备图标或 `Ctrl + Shift + M`
- 选择预设设备或自定义尺寸
- 测试不同屏幕尺寸

#### CSS调试技巧

**1. 查看计算样式**：

在Elements面板的Computed标签中查看最终计算值。

**2. 查看样式来源**：

点击样式旁边的链接跳转到源文件。

**3. 临时禁用样式**：

取消勾选样式前的复选框。

**4. 添加新样式**：

在样式面板空白处点击添加新规则。

**5. 复制CSS**：

右键点击元素 → Copy → Copy styles。

#### 常用快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + Shift + C` | 选择元素模式 |
| `Ctrl + Shift + M` | 切换设备模式 |
| `Ctrl + [` / `]` | 切换面板 |
| `Esc` | 显示/隐藏抽屉 |
| `Ctrl + Shift + P` | 命令面板 |

---

### 3.6 响应式设计实践

#### 核心概念

响应式设计使网页能够适应不同屏幕尺寸，提供良好的用户体验。

**三大要素**：
1. 弹性网格布局
2. 弹性图片/媒体
3. 媒体查询

#### Viewport设置

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

| 属性 | 说明 |
|------|------|
| `width=device-width` | 宽度等于设备宽度 |
| `initial-scale=1.0` | 初始缩放比例为1 |
| `maximum-scale=1.0` | 最大缩放比例 |
| `user-scalable=no` | 禁止用户缩放（不推荐） |

#### 媒体查询

**基本语法**：

```css
@media media-type and (media-feature) {
    /* CSS规则 */
}
```

**常用断点**：

```css
/* 移动优先（推荐） */
.container {
    width: 100%;
    padding: 10px;
}

/* 平板 */
@media (min-width: 768px) {
    .container {
        max-width: 750px;
        padding: 20px;
    }
}

/* 桌面 */
@media (min-width: 992px) {
    .container {
        max-width: 970px;
    }
}

/* 大屏桌面 */
@media (min-width: 1200px) {
    .container {
        max-width: 1170px;
    }
}
```

**设备断点参考**：

| 设备类型 | 断点范围 |
|----------|----------|
| 手机 | < 768px |
| 平板 | 768px - 991px |
| 桌面 | 992px - 1199px |
| 大屏桌面 | ≥ 1200px |

**常用媒体特性**：

```css
/* 屏幕宽度 */
@media (min-width: 768px) { }
@media (max-width: 767px) { }

/* 屏幕方向 */
@media (orientation: portrait) { }  /* 竖屏 */
@media (orientation: landscape) { } /* 横屏 */

/* 分辨率 */
@media (-webkit-min-device-pixel-ratio: 2) { }
@media (min-resolution: 192dpi) { }

/* 暗色模式 */
@media (prefers-color-scheme: dark) { }
@media (prefers-color-scheme: light) { }

/* 打印 */
@media print { }
```

#### 响应式单位

```css
/* 相对单位 */
.responsive-text {
    /* rem - 相对于根元素字体大小 */
    font-size: 1.5rem;
    
    /* em - 相对于父元素字体大小 */
    padding: 1em;
    
    /* vw - 视口宽度的1% */
    width: 50vw;
    
    /* vh - 视口高度的1% */
    height: 100vh;
    
    /* vmin - vw和vh中较小的值 */
    font-size: 5vmin;
    
    /* vmax - vw和vh中较大的值 */
    font-size: 3vmax;
    
    /* % - 相对于父元素 */
    width: 80%;
}
```

**rem适配方案**：

```css
html {
    font-size: 16px; /* 基准值 */
}

@media (min-width: 768px) {
    html {
        font-size: 18px;
    }
}

@media (min-width: 1200px) {
    html {
        font-size: 20px;
    }
}

/* 使用rem */
.title {
    font-size: 2rem; /* 32px / 36px / 40px */
}
```

#### 响应式图片

```css
/* 自适应图片 */
img {
    max-width: 100%;
    height: auto;
}

/* 背景图片 */
.responsive-bg {
    background-image: url('small.jpg');
    background-size: cover;
    background-position: center;
}

@media (min-width: 768px) {
    .responsive-bg {
        background-image: url('medium.jpg');
    }
}

@media (min-width: 1200px) {
    .responsive-bg {
        background-image: url('large.jpg');
    }
}
```

**使用picture元素**：

```html
<picture>
    <source media="(min-width: 1200px)" srcset="large.jpg">
    <source media="(min-width: 768px)" srcset="medium.jpg">
    <img src="small.jpg" alt="响应式图片">
</picture>
```

**使用srcset属性**：

```html
<img 
    src="small.jpg"
    srcset="small.jpg 480w, medium.jpg 768w, large.jpg 1200w"
    sizes="(max-width: 600px) 480px, (max-width: 900px) 768px, 1200px"
    alt="响应式图片">
```

#### 响应式布局示例

**响应式导航**：

```html
<nav class="responsive-nav">
    <div class="logo">Logo</div>
    <button class="menu-toggle" aria-label="菜单">
        <span></span>
        <span></span>
        <span></span>
    </button>
    <ul class="nav-menu">
        <li><a href="#">首页</a></li>
        <li><a href="#">产品</a></li>
        <li><a href="#">关于</a></li>
        <li><a href="#">联系</a></li>
    </ul>
</nav>
```

```css
.responsive-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 20px;
    background: #fff;
}

.menu-toggle {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;
}

.menu-toggle span {
    width: 25px;
    height: 3px;
    background: #333;
}

.nav-menu {
    display: flex;
    gap: 30px;
    list-style: none;
}

@media (max-width: 768px) {
    .menu-toggle {
        display: flex;
    }
    
    .nav-menu {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        flex-direction: column;
        padding: 20px;
        background: #fff;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    }
    
    .nav-menu.active {
        display: flex;
    }
}
```

**响应式卡片网格**：

```css
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: #fff;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
}
```

---

## 四、学习路径

```
HTML基础语法 → HTML语义化标签 → CSS基础选择器 → CSS盒模型 → Flexbox布局 → Grid布局 → 响应式设计 → CSS动画
```

### 4.1 HTML基础语法

**学习内容**：
- 文档结构（DOCTYPE、html、head、body）
- 常用标签（div、span、p、a、img）
- 表单元素（input、select、textarea）
- 表格结构（table、tr、td）

**实践项目**：创建一个简单的个人介绍页面

### 4.2 HTML语义化

**学习内容**：
- 语义化标签的作用
- header、nav、main、article、section、footer
- SEO优化基础

**实践项目**：重构一个企业官网页面

### 4.3 CSS基础

**学习内容**：
- CSS引入方式（内联、内部、外部）
- 选择器优先级
- 盒模型（margin、border、padding）
- 文本样式

**实践项目**：美化个人介绍页面

### 4.4 Flexbox布局

**学习内容**：
- Flex容器和项目
- 主轴和交叉轴
- 对齐方式
- 常见布局模式

**实践项目**：实现导航栏、卡片列表布局

### 4.5 Grid布局

**学习内容**：
- Grid容器和项目
- 行列定义
- 区域命名
- 复杂布局实现

**实践项目**：实现复杂页面布局

### 4.6 响应式设计

**学习内容**：
- 媒体查询
- 移动端适配
- rem、vw/vh单位
- 响应式图片

**实践项目**：实现响应式网站

---

## 五、学习资源

### 官方文档
- [MDN Web Docs](https://developer.mozilla.org/zh-CN/) - 最权威的Web开发文档
- [W3C标准](https://www.w3.org/standards/) - Web标准规范

### 教程网站
- [W3Schools](https://www.w3schools.com/) - 基础教程
- [CSS-Tricks](https://css-tricks.com/) - CSS技巧和文章

### 互动学习
- [Flexbox Froggy](https://flexboxfroggy.com/) - Flexbox游戏学习
- [Grid Garden](https://cssgridgarden.com/) - Grid游戏学习
- [CSS Diner](https://flukeout.github.io/) - CSS选择器练习

### 工具
- [Can I Use](https://caniuse.com/) - 浏览器兼容性查询
- [CSS Gradient Generator](https://cssgradient.io/) - CSS渐变生成器
- [Clippy](https://bennettfeely.com/clippy/) - CSS clip-path生成器

---

## 六、注意事项

> **时效性提醒**：以下内容可能随时间变化，请以最新官方文档为准：

1. **浏览器兼容性**：部分CSS属性在不同浏览器中支持程度不同，使用前请查询 [Can I Use](https://caniuse.com/)
2. **开发者工具**：浏览器开发者工具界面和功能会随版本更新而变化
3. **最佳实践**：CSS布局技术不断发展，关注新的布局方案（如Container Queries）
4. **性能优化**：CSS性能优化策略会随浏览器引擎更新而变化
5. **响应式断点**：设备尺寸不断更新，断点设置应根据目标用户设备调整

---

[返回目录](../README.md) | [下一篇 →](02-JavaScript基础.md)
