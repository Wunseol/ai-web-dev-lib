# Tailwind CSS

> **Tailwind CSS**：原子化CSS框架

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[Tailwind CSS官网](https://tailwindcss.com/)
> **当前版本**：⚠️ Tailwind CSS 4.1.18（2025年4月）

Tailwind CSS是功能类优先的CSS框架，通过组合原子类快速构建界面。

---

## 重要更新说明

> ⚠️ **Tailwind CSS 4.0 重大变更**（2025年1月发布）
>
> Tailwind CSS 4.0 是一次重大版本更新，与 v3.x **不完全兼容**。主要变化包括：
>
> - **全新配置方式**：从 JavaScript 配置文件（tailwind.config.js）改为 CSS-first 配置
> - **性能大幅提升**：完整构建快 5 倍，增量构建快 100+ 倍
> - **简化安装**：只需一行 CSS 导入，零配置即可开始
> - **自动内容检测**：无需配置 content 路径
> - **现代 CSS 特性**：使用 cascade layers、@property、color-mix() 等
> - **容器查询**：内置支持，无需插件
> - **3D 变换**：新增 rotate-x-*、rotate-y-* 等 3D 工具类

---

## 一、是什么

Tailwind CSS是一个实用优先的CSS框架，提供大量预定义的CSS类，通过组合快速构建界面。

### 核心特点

| 特点 | 说明 |
|------|------|
| 原子类 | 每个类只做一件事，如 `flex`、`text-center` |
| 组合式 | 通过组合多个类实现复杂样式 |
| 响应式 | 内置响应式断点前缀 |
| 状态变体 | 支持 hover、focus、dark 等状态 |
| 高度可定制 | 可扩展主题、添加自定义类 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 快速开发 | 快速构建界面，无需编写自定义 CSS |
| 响应式设计 | 多端适配，一套代码多端运行 |
| 组件开发 | UI组件开发，保持样式一致性 |
| 定制设计 | 高度定制，满足设计需求 |

---

## 二、安装与配置

### 2.1 使用 Vite 安装（推荐）

> ⚠️ **版本说明**：以下命令基于 Tailwind CSS 4.x，不同版本安装方式可能不同。

**步骤 1：创建项目**

```bash
npm create vite@latest my-project
cd my-project
```

**步骤 2：安装 Tailwind CSS**

```bash
npm install tailwindcss @tailwindcss/vite
```

**步骤 3：配置 Vite 插件**

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tailwindcss(),
  ],
})
```

**步骤 4：导入 Tailwind CSS**

```css
/* src/style.css */
@import "tailwindcss";
```

**步骤 5：启动开发服务器**

```bash
npm run dev
```

**步骤 6：在 HTML 中使用**

```html
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="/src/style.css" rel="stylesheet">
</head>
<body>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
</body>
</html>
```

### 2.2 使用 PostCSS 安装

**步骤 1：安装 Tailwind CSS**

```bash
npm install tailwindcss @tailwindcss/postcss
```

**步骤 2：配置 PostCSS**

```javascript
// postcss.config.js
export default {
  plugins: ["@tailwindcss/postcss"],
}
```

**步骤 3：导入 Tailwind CSS**

```css
/* src/style.css */
@import "tailwindcss";
```

### 2.3 使用 CDN（快速体验）

> ⚠️ **注意**：CDN 方式仅适合快速体验，生产环境请使用构建工具。

```html
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <h1 class="text-3xl font-bold text-blue-500">
    Hello Tailwind!
  </h1>
</body>
</html>
```

---

## 三、核心概念

### 3.1 原子类

每个 Tailwind 类对应一个 CSS 属性：

```html
<!-- 传统 CSS -->
<button class="btn">提交</button>

<style>
.btn {
  padding: 0.5rem 1rem;
  background-color: #3b82f6;
  color: white;
  border-radius: 0.25rem;
}
</style>

<!-- Tailwind CSS -->
<button class="px-4 py-2 bg-blue-500 text-white rounded">
  提交
</button>
```

### 3.2 类名规则

| 规则 | 示例 | 说明 |
|------|------|------|
| 属性-值 | `text-center` | text-align: center |
| 属性-方向-值 | `px-4` | padding-left/right: 1rem |
| 属性-颜色-色阶 | `bg-blue-500` | 蓝色背景，色阶 500 |
| 响应式前缀 | `md:text-lg` | 中屏及以上生效 |
| 状态前缀 | `hover:bg-blue-700` | 悬停时生效 |

---

## 四、常用类名详解

### 4.1 布局类

**Flexbox 布局**

```html
<!-- 基础 Flex 容器 -->
<div class="flex">
  <div>项目 1</div>
  <div>项目 2</div>
</div>

<!-- 主轴对齐 -->
<div class="flex justify-center">      <!-- 居中 -->
<div class="flex justify-between">     <!-- 两端对齐 -->
<div class="flex justify-around">      <!-- 环绕对齐 -->
<div class="flex justify-evenly">      <!-- 均匀分布 -->

<!-- 交叉轴对齐 -->
<div class="flex items-center">        <!-- 垂直居中 -->
<div class="flex items-start">         <!-- 顶部对齐 -->
<div class="flex items-end">           <!-- 底部对齐 -->

<!-- 方向 -->
<div class="flex flex-row">            <!-- 水平方向 -->
<div class="flex flex-col">            <!-- 垂直方向 -->
<div class="flex flex-row-reverse">    <!-- 反向水平 -->
<div class="flex flex-col-reverse">    <!-- 反向垂直 -->

<!-- 换行 -->
<div class="flex flex-wrap">           <!-- 允许换行 -->
<div class="flex flex-nowrap">         <!-- 不换行 -->

<!-- 间距 -->
<div class="flex gap-4">               <!-- 间距 1rem -->
<div class="flex gap-x-2">             <!-- 水平间距 -->
<div class="flex gap-y-4">             <!-- 垂直间距 -->
```

**Grid 布局**

```html
<!-- 基础网格 -->
<div class="grid grid-cols-3">         <!-- 3列网格 -->
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>

<!-- 动态列数（Tailwind 4.x 支持） -->
<div class="grid grid-cols-15">         <!-- 15列网格 -->

<!-- 间距 -->
<div class="grid grid-cols-3 gap-4">   <!-- 统一间距 -->
<div class="grid grid-cols-3 gap-x-2 gap-y-4">

<!-- 跨列跨行 -->
<div class="col-span-2">               <!-- 跨2列 -->
<div class="row-span-3">               <!-- 跨3行 -->
<div class="col-start-2">              <!-- 从第2列开始 -->
```

### 4.2 间距类

**内边距（Padding）**

```html
<div class="p-4">      <!-- 四边内边距 1rem -->
<div class="px-4">     <!-- 左右内边距 1rem -->
<div class="py-4">     <!-- 上下内边距 1rem -->
<div class="pt-4">     <!-- 上内边距 1rem -->
<div class="pr-4">     <!-- 右内边距 1rem -->
<div class="pb-4">     <!-- 下内边距 1rem -->
<div class="pl-4">     <!-- 左内边距 1rem -->
```

**外边距（Margin）**

```html
<div class="m-4">      <!-- 四边外边距 1rem -->
<div class="mx-auto">  <!-- 水平居中 -->
<div class="mt-4">     <!-- 上外边距 1rem -->
<div class="-mt-4">    <!-- 负外边距 -->
```

**间距值对照表**

| 类名后缀 | 值 | 像素值 |
|---------|-----|--------|
| 0 | 0 | 0px |
| 1 | 0.25rem | 4px |
| 2 | 0.5rem | 8px |
| 3 | 0.75rem | 12px |
| 4 | 1rem | 16px |
| 6 | 1.5rem | 24px |
| 8 | 2rem | 32px |
| 12 | 3rem | 48px |
| 16 | 4rem | 64px |

### 4.3 尺寸类

**宽度**

```html
<div class="w-full">      <!-- width: 100% -->
<div class="w-screen">    <!-- width: 100vw -->
<div class="w-64">        <!-- width: 16rem -->
<div class="w-1/2">       <!-- width: 50% -->
<div class="w-1/3">       <!-- width: 33.333% -->
<div class="max-w-lg">    <!-- max-width: 32rem -->
<div class="min-w-0">     <!-- min-width: 0 -->
```

**高度**

```html
<div class="h-full">      <!-- height: 100% -->
<div class="h-screen">    <!-- height: 100vh -->
<div class="h-64">        <!-- height: 16rem -->
<div class="min-h-screen"><!-- min-height: 100vh -->
```

### 4.4 文字类

**字体大小**

```html
<p class="text-xs">      <!-- 0.75rem / 12px -->
<p class="text-sm">      <!-- 0.875rem / 14px -->
<p class="text-base">    <!-- 1rem / 16px -->
<p class="text-lg">      <!-- 1.125rem / 18px -->
<p class="text-xl">      <!-- 1.25rem / 20px -->
<p class="text-2xl">     <!-- 1.5rem / 24px -->
<p class="text-3xl">     <!-- 1.875rem / 30px -->
<p class="text-4xl">     <!-- 2.25rem / 36px -->
```

**字体粗细**

```html
<p class="font-light">     <!-- 300 -->
<p class="font-normal">    <!-- 400 -->
<p class="font-medium">    <!-- 500 -->
<p class="font-semibold">  <!-- 600 -->
<p class="font-bold">      <!-- 700 -->
```

**文字颜色**

```html
<p class="text-gray-500">    <!-- 灰色 -->
<p class="text-blue-500">    <!-- 蓝色 -->
<p class="text-red-500">     <!-- 红色 -->
<p class="text-green-500">   <!-- 绿色 -->
<p class="text-white">       <!-- 白色 -->
<p class="text-black">       <!-- 黑色 -->
```

**文字对齐**

```html
<p class="text-left">      <!-- 左对齐 -->
<p class="text-center">    <!-- 居中 -->
<p class="text-right">     <!-- 右对齐 -->
<p class="text-justify">   <!-- 两端对齐 -->
```

**行高**

```html
<p class="leading-none">     <!-- 1 -->
<p class="leading-tight">    <!-- 1.25 -->
<p class="leading-normal">   <!-- 1.5 -->
<p class="leading-relaxed">  <!-- 1.625 -->
<p class="leading-loose">    <!-- 2 -->
```

### 4.5 背景类

```html
<!-- 背景色 -->
<div class="bg-white">          <!-- 白色背景 -->
<div class="bg-gray-100">       <!-- 浅灰背景 -->
<div class="bg-blue-500">       <!-- 蓝色背景 -->

<!-- 背景透明度 -->
<div class="bg-blue-500/50">    <!-- 50% 透明度 -->
<div class="bg-blue-500/80">    <!-- 80% 透明度 -->

<!-- 渐变背景 -->
<div class="bg-gradient-to-r from-blue-500 to-purple-500">
  线性渐变
</div>

<!-- Tailwind 4.x 新增渐变类型 -->
<div class="bg-linear-45 from-blue-500 to-purple-500">
  45度渐变
</div>

<div class="bg-radial from-white to-gray-900">
  径向渐变
</div>

<div class="bg-conic from-red-600 to-red-600">
  圆锥渐变
</div>
```

### 4.6 边框类

```html
<!-- 边框宽度 -->
<div class="border">           <!-- 1px 边框 -->
<div class="border-2">         <!-- 2px 边框 -->
<div class="border-4">         <!-- 4px 边框 -->
<div class="border-t">         <!-- 上边框 -->
<div class="border-b">         <!-- 下边框 -->

<!-- 边框颜色 -->
<div class="border-gray-300">
<div class="border-blue-500">

<!-- 边框样式 -->
<div class="border-solid">     <!-- 实线 -->
<div class="border-dashed">    <!-- 虚线 -->
<div class="border-dotted">    <!-- 点线 -->

<!-- 圆角 -->
<div class="rounded">          <!-- 0.25rem -->
<div class="rounded-md">       <!-- 0.375rem -->
<div class="rounded-lg">       <!-- 0.5rem -->
<div class="rounded-xl">       <!-- 0.75rem -->
<div class="rounded-full">     <!-- 完全圆形 -->
```

### 4.7 阴影类

```html
<div class="shadow-sm">      <!-- 小阴影 -->
<div class="shadow">         <!-- 默认阴影 -->
<div class="shadow-md">      <!-- 中等阴影 -->
<div class="shadow-lg">      <!-- 大阴影 -->
<div class="shadow-xl">      <!-- 超大阴影 -->
<div class="shadow-none">    <!-- 无阴影 -->

<!-- Tailwind 4.x 新增内阴影 -->
<div class="inset-shadow">   <!-- 内阴影 -->
<div class="inset-shadow-md">
```

### 4.8 过渡与动画

```html
<!-- 过渡 -->
<button class="transition duration-300 ease-in-out hover:bg-blue-700">
  过渡按钮
</button>

<!-- 过渡属性 -->
<div class="transition-all">        <!-- 所有属性 -->
<div class="transition-colors">     <!-- 颜色属性 -->
<div class="transition-opacity">    <!-- 透明度 -->
<div class="transition-transform">  <!-- 变换 -->

<!-- 过渡时长 -->
<div class="duration-75">    <!-- 75ms -->
<div class="duration-150">   <!-- 150ms -->
<div class="duration-300">   <!-- 300ms -->
<div class="duration-500">   <!-- 500ms -->

<!-- 动画 -->
<div class="animate-spin">     <!-- 旋转 -->
<div class="animate-ping">     <!-- 闪烁 -->
<div class="animate-pulse">    <!-- 脉冲 -->
<div class="animate-bounce">   <!-- 弹跳 -->
```

---

## 五、响应式设计

### 5.1 断点说明

> ⚠️ **注意**：断点值为最小宽度，采用移动优先策略。

| 前缀 | 最小宽度 | 说明 |
|------|---------|------|
| `sm:` | 640px | 小屏幕 |
| `md:` | 768px | 中等屏幕（平板） |
| `lg:` | 1024px | 大屏幕（笔记本） |
| `xl:` | 1280px | 超大屏幕（桌面） |
| `2xl:` | 1536px | 超超大屏幕 |

### 5.2 响应式使用方法

**基本用法**

```html
<!-- 移动端隐藏，平板及以上显示 -->
<div class="hidden md:block">
  仅在平板及以上显示
</div>

<!-- 移动端全宽，桌面端半宽 -->
<div class="w-full md:w-1/2">
  响应式宽度
</div>

<!-- 响应式布局 -->
<div class="flex flex-col md:flex-row">
  <div class="w-full md:w-1/2">左侧</div>
  <div class="w-full md:w-1/2">右侧</div>
</div>

<!-- 响应式网格 -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4">
  <div>项目 1</div>
  <div>项目 2</div>
  <div>项目 3</div>
  <div>项目 4</div>
</div>
```

**响应式文字**

```html
<h1 class="text-2xl md:text-4xl lg:text-6xl">
  响应式标题
</h1>

<p class="text-sm md:text-base lg:text-lg">
  响应式段落
</p>
```

**响应式间距**

```html
<div class="p-4 md:p-8 lg:p-12">
  响应式内边距
</div>

<div class="gap-2 md:gap-4 lg:gap-6">
  响应式间距
</div>
```

### 5.3 容器查询（Tailwind 4.x 新增）

> ⚠️ **新特性**：Tailwind CSS 4.0 内置容器查询支持，无需安装插件。

```html
<!-- 定义容器 -->
<div class="@container">
  <!-- 基于容器宽度响应 -->
  <div class="grid grid-cols-1 @sm:grid-cols-3 @lg:grid-cols-4">
    <div>项目 1</div>
    <div>项目 2</div>
    <div>项目 3</div>
  </div>
</div>
```

**容器查询断点**

| 前缀 | 容器最小宽度 |
|------|-------------|
| `@xs:` | 320px |
| `@sm:` | 384px |
| `@md:` | 448px |
| `@lg:` | 512px |
| `@xl:` | 576px |
| `@2xl:` | 672px |
| `@3xl:` | 768px |
| `@4xl:` | 896px |
| `@5xl:` | 1024px |

**最大宽度容器查询**

```html
<div class="@container">
  <!-- 容器宽度小于 md 时生效 -->
  <div class="@max-md:grid-cols-1">
    最大宽度查询
  </div>
</div>
```

---

## 六、状态变体

### 6.1 交互状态

```html
<!-- 悬停状态 -->
<button class="bg-blue-500 hover:bg-blue-700">
  悬停变色
</button>

<!-- 焦点状态 -->
<input class="border focus:border-blue-500 focus:ring-2">

<!-- 激活状态 -->
<button class="bg-blue-500 active:bg-blue-800">
  点击变色
</button>

<!-- 禁用状态 -->
<button class="bg-blue-500 disabled:bg-gray-300 disabled:cursor-not-allowed" disabled>
  禁用按钮
</button>
```

### 6.2 表单状态

```html
<!-- 必填 -->
<input class="required:border-red-500">

<!-- 有效/无效 -->
<input class="valid:border-green-500 invalid:border-red-500">

<!-- 只读 -->
<input class="readonly:bg-gray-100" readonly>

<!-- 占位符显示 -->
<input class="placeholder-shown:border-gray-300">
```

### 6.3 子元素状态

```html
<!-- first-child -->
<ul>
  <li class="first:font-bold">第一项加粗</li>
  <li>第二项</li>
  <li class="last:font-bold">最后一项加粗</li>
</ul>

<!-- odd/even -->
<ul>
  <li class="odd:bg-gray-100">奇数行</li>
  <li class="even:bg-gray-200">偶数行</li>
</ul>
```

### 6.4 暗黑模式

```html
<!-- 基于系统偏好 -->
<div class="bg-white dark:bg-gray-900">
  <p class="text-gray-900 dark:text-white">
    暗黑模式支持
  </p>
</div>

<!-- 暗黑模式下的悬停 -->
<button class="bg-gray-100 dark:bg-gray-800 hover:bg-gray-200 dark:hover:bg-gray-700">
  按钮
</button>
```

### 6.5 not-* 变体（Tailwind 4.x 新增）

```html
<!-- 非悬停状态 -->
<div class="not-hover:opacity-75">
  非悬停时半透明
</div>

<!-- 否定媒体查询 -->
<div class="not-supports-hanging-punctuation:px-4">
  不支持时添加内边距
</div>
```

---

## 七、自定义配置

### 7.1 CSS-first 配置（Tailwind 4.x）

> ⚠️ **重大变更**：Tailwind CSS 4.0 使用 CSS 配置，不再使用 tailwind.config.js。

**主题定制**

```css
/* src/style.css */
@import "tailwindcss";

@theme {
  /* 自定义字体 */
  --font-display: "Satoshi", sans-serif;
  
  /* 自定义断点 */
  --breakpoint-3xl: 1920px;
  
  /* 自定义颜色 */
  --color-brand-100: oklch(0.99 0 0);
  --color-brand-200: oklch(0.98 0.04 113.22);
  --color-brand-300: oklch(0.94 0.11 115.03);
  --color-brand-400: oklch(0.92 0.19 114.08);
  --color-brand-500: oklch(0.84 0.18 117.33);
  --color-brand-600: oklch(0.53 0.12 118.34);
  
  /* 自定义缓动函数 */
  --ease-fluid: cubic-bezier(0.3, 0, 0, 1);
  --ease-snappy: cubic-bezier(0.2, 0, 0, 1);
  
  /* 自定义间距 */
  --spacing: 0.25rem;
}
```

**使用自定义主题**

```html
<h1 class="font-display text-brand-500">
  使用自定义主题
</h1>

<div class="bg-brand-100 text-brand-600">
  自定义颜色
</div>
```

### 7.2 自定义工具类

```css
@import "tailwindcss";

@layer utilities {
  /* 自定义工具类 */
  .text-shadow {
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  }
  
  /* 自定义渐变文字 */
  .text-gradient {
    background: linear-gradient(to right, #3b82f6, #8b5cf6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
}
```

### 7.3 自定义组件类

```css
@import "tailwindcss";

@layer components {
  /* 自定义按钮组件 */
  .btn {
    @apply px-4 py-2 rounded font-medium transition-colors;
  }
  
  .btn-primary {
    @apply bg-blue-500 text-white hover:bg-blue-700;
  }
  
  .btn-secondary {
    @apply bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
}
```

**使用自定义组件**

```html
<button class="btn btn-primary">主要按钮</button>
<button class="btn btn-secondary">次要按钮</button>
```

### 7.4 添加内容源

```css
@import "tailwindcss";

/* 添加额外的内容扫描路径 */
@source "../node_modules/@my-company/ui-lib";
```

### 7.5 CSS 主题变量

Tailwind CSS 4.x 会自动将主题变量导出为 CSS 变量：

```css
/* 自动生成的 CSS 变量 */
:root {
  --font-display: "Satoshi", sans-serif;
  --color-brand-500: oklch(0.84 0.18 117.33);
  --ease-fluid: cubic-bezier(0.3, 0, 0, 1);
}
```

**在 JavaScript 中使用**

```javascript
const brandColor = getComputedStyle(document.documentElement)
  .getPropertyValue('--color-brand-500');
```

**在行内样式中使用**

```html
<div style="color: var(--color-brand-500)">
  使用 CSS 变量
</div>
```

---

## 八、实战示例

### 8.1 卡片组件

```html
<div class="max-w-sm rounded-lg overflow-hidden shadow-lg bg-white dark:bg-gray-800">
  <img class="w-full h-48 object-cover" src="/img/card-top.jpg" alt="图片">
  <div class="p-6">
    <div class="text-blue-500 text-sm font-semibold mb-2">标签</div>
    <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-2">
      卡片标题
    </h3>
    <p class="text-gray-700 dark:text-gray-300 text-base">
      这是卡片的描述内容，可以包含多行文字。
    </p>
    <button class="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-700 transition-colors">
      了解更多
    </button>
  </div>
</div>
```

### 8.2 导航栏

```html
<nav class="bg-white dark:bg-gray-900 shadow-md">
  <div class="max-w-7xl mx-auto px-4">
    <div class="flex justify-between h-16">
      <!-- Logo -->
      <div class="flex items-center">
        <span class="text-xl font-bold text-gray-900 dark:text-white">
          Logo
        </span>
      </div>
      
      <!-- 桌面导航 -->
      <div class="hidden md:flex items-center space-x-4">
        <a href="#" class="text-gray-700 dark:text-gray-300 hover:text-blue-500">
          首页
        </a>
        <a href="#" class="text-gray-700 dark:text-gray-300 hover:text-blue-500">
          关于
        </a>
        <a href="#" class="text-gray-700 dark:text-gray-300 hover:text-blue-500">
          服务
        </a>
        <a href="#" class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-700">
          联系我们
        </a>
      </div>
      
      <!-- 移动端菜单按钮 -->
      <div class="md:hidden flex items-center">
        <button class="text-gray-700 dark:text-gray-300">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
      </div>
    </div>
  </div>
</nav>
```

### 8.3 响应式网格布局

```html
<div class="container mx-auto px-4">
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
    <!-- 卡片 1 -->
    <div class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
      <h3 class="text-lg font-semibold mb-2">功能 1</h3>
      <p class="text-gray-600">功能描述文字</p>
    </div>
    
    <!-- 卡片 2 -->
    <div class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
      <h3 class="text-lg font-semibold mb-2">功能 2</h3>
      <p class="text-gray-600">功能描述文字</p>
    </div>
    
    <!-- 更多卡片... -->
  </div>
</div>
```

### 8.4 表单样式

```html
<form class="max-w-md mx-auto space-y-6">
  <!-- 输入框 -->
  <div>
    <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">
      用户名
    </label>
    <input 
      type="text" 
      class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent dark:bg-gray-800 dark:border-gray-600 dark:text-white"
      placeholder="请输入用户名"
    >
  </div>
  
  <!-- 邮箱 -->
  <div>
    <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">
      邮箱
    </label>
    <input 
      type="email" 
      class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent dark:bg-gray-800 dark:border-gray-600 dark:text-white"
      placeholder="请输入邮箱"
    >
  </div>
  
  <!-- 选择框 -->
  <div>
    <label class="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">
      选择选项
    </label>
    <select class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 dark:bg-gray-800 dark:border-gray-600 dark:text-white">
      <option>选项 1</option>
      <option>选项 2</option>
      <option>选项 3</option>
    </select>
  </div>
  
  <!-- 复选框 -->
  <div class="flex items-center">
    <input type="checkbox" class="w-4 h-4 text-blue-500 rounded focus:ring-blue-500">
    <label class="ml-2 text-sm text-gray-700 dark:text-gray-300">
      同意条款
    </label>
  </div>
  
  <!-- 提交按钮 -->
  <button 
    type="submit" 
    class="w-full py-3 bg-blue-500 text-white font-semibold rounded-lg hover:bg-blue-700 transition-colors focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
  >
    提交
  </button>
</form>
```

---

## 九、最佳实践

### 9.1 类名组织

推荐按以下顺序组织类名：

```html
<div class="
  /* 布局 */
  flex flex-col
  /* 间距 */
  p-4 gap-2
  /* 尺寸 */
  w-full h-auto
  /* 排版 */
  text-center text-lg
  /* 背景 */
  bg-white
  /* 边框 */
  border rounded-lg
  /* 效果 */
  shadow-md
  /* 状态 */
  hover:shadow-lg
  /* 响应式 */
  md:flex-row md:p-8
">
  内容
</div>
```

### 9.2 提取组件

当类名过多时，使用 @apply 提取：

```css
@layer components {
  .card {
    @apply bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow;
  }
  
  .card-title {
    @apply text-xl font-bold text-gray-900 mb-2;
  }
  
  .card-text {
    @apply text-gray-600;
  }
}
```

### 9.3 使用编辑器插件

推荐安装 Tailwind CSS IntelliSense 插件：
- 类名自动补全
- 悬停预览 CSS
- 语法高亮
- 错误提示

---

## 十、学习路径

```
核心概念 → 基础类名 → 响应式设计 → 状态变体 → 自定义配置 → 实战项目
```

### 10.1 入门阶段

**学习内容**：
- 安装配置
- 原子类概念
- 布局类（flex、grid）
- 间距类（padding、margin）

**实践项目**：使用 Tailwind 构建简单页面

### 10.2 进阶阶段

**学习内容**：
- 文字样式
- 背景与边框
- 响应式断点
- 状态变体

**实践项目**：实现响应式页面

### 10.3 高级阶段

**学习内容**：
- 自定义主题
- 自定义工具类
- 组件提取
- 暗黑模式

**实践项目**：构建完整组件库

---

## 十一、常见问题

### Q1: Tailwind CSS 4.x 与 3.x 的主要区别？

| 特性 | v3.x | v4.x |
|------|------|------|
| 配置方式 | tailwind.config.js | CSS @theme |
| 内容检测 | 手动配置 content | 自动检测 |
| 安装复杂度 | 多步骤 | 一行 CSS |
| 构建速度 | 基准 | 快 5-100 倍 |
| 容器查询 | 需要插件 | 内置支持 |

### Q2: 如何从 v3.x 升级到 v4.x？

1. 使用官方升级工具：
```bash
npx @tailwindcss/upgrade
```

2. 手动迁移配置文件到 CSS

3. 查看官方升级指南：[Upgrade Guide](https://tailwindcss.com/docs/upgrade-guide)

### Q3: 类名太多怎么维护？

- 使用编辑器插件辅助
- 提取常用组合为组件类
- 使用 @apply 简化重复代码
- 保持类名顺序一致

---

## 十二、学习资源

### 官方资源

- [Tailwind CSS 官网](https://tailwindcss.com/)
- [Tailwind UI](https://tailwindui.com/) - 官方组件库
- [Headless UI](https://headlessui.com/) - 无样式组件
- [Tailwind Play](https://play.tailwindcss.com/) - 在线演练场

### 第三方资源

- [Tailwind Components](https://tailwindcomponents.com/) - 社区组件
- [Tailwind Toolbox](https://www.tailwindtoolbox.com/) - 模板资源

---

## 版本历史

| 版本 | 发布时间 | 主要更新 |
|------|---------|---------|
| v4.0 | 2025年1月 | CSS-first 配置、性能提升、容器查询 |
| v3.x | 2021-2024 | JIT 引擎、任意值支持 |
| v2.x | 2020-2021 | 暗黑模式、JIT 预览 |
| v1.x | 2019 | 首个稳定版本 |

[← 上一篇](04-Biome代码工具.md) | 

> ⚠️ **注意**：版本信息可能随时间变化，请以官方文档为准。

[← 上一篇](04-Biome代码工具.md) | [返回目录](../README.md)
