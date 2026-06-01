# Astro框架

> **Astro框架**：静态站点生成与Islands架构框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Astro官网](https://astro.build/zh-cn/)
> **Astro版本**：6.0 (2026年3月)

Astro是一个现代化的静态站点生成框架，默认零JavaScript输出，支持Islands架构和多框架组件混用。

---

## 一、是什么

Astro是一个用于构建快速网站的框架，采用Islands架构，默认生成零JavaScript的静态HTML，只在需要交互的地方加载JavaScript。

### 核心特点

| 特点 | 说明 |
|------|------|
| 零JS默认 | 默认输出纯HTML，无JavaScript |
| Islands架构 | 按需加载交互组件 |
| 多框架支持 | 可混用React、Vue、Svelte组件 |
| 内容集合 | 类型安全的内容管理 |
| 服务端渲染 | 支持SSR模式 |
| 性能优先 | 默认优化，开箱即用 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 博客网站 | 内容驱动的博客 |
| 文档站点 | 技术文档、知识库 |
| 企业官网 | 营销网站 |
| 作品集 | 个人作品展示 |
| 电商网站 | 内容为主的电商 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://astro.build/zh-cn/docs/)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| Astro 6.0 | 2026年3月 | 性能优化、新特性 |
| Astro 5.0 | 2025年4月 | Content Layer、新路由 |
| Astro 4.0 | 2024年1月 | View Transitions改进 |
| Astro 3.0 | 2023年8月 | 性能优化 |

**Astro 6 重要特性**：
- **更快的构建**：优化的构建性能
- **Content Layer**：更强大的内容管理
- **Server Islands**：服务端Islands支持
- **改进的类型安全**：更好的TypeScript支持

---

## 二、安装方法

### 2.1 创建项目

**使用npm**：

```bash
npm create astro@latest my-astro-site
```

**使用pnpm**：

```bash
pnpm create astro@latest my-astro-site
```

**使用yarn**：

```bash
yarn create astro my-astro-site
```

**交互式选项**：

```
✔ Where would you like to create your new project? ./my-astro-site
✔ How would you like to start your new project? Include sample files
✔ Install dependencies? Yes
✔ Initialize a new git repository? Yes
```

### 2.2 项目结构

```
my-astro-site/
├── public/              # 静态资源
│   ├── favicon.svg
│   └── images/
├── src/
│   ├── components/      # 组件
│   │   └── Card.astro
│   ├── content/         # 内容集合
│   │   ├── config.ts
│   │   └── blog/
│   ├── layouts/         # 布局组件
│   │   └── Layout.astro
│   ├── pages/           # 页面路由
│   │   └── index.astro
│   └── styles/          # 样式文件
│       └── global.css
├── astro.config.mjs     # Astro配置
├── package.json
└── tsconfig.json
```

### 2.3 开发命令

```bash
# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview

# 类型检查
npm run astro check
```

---

## 三、基本使用

### 3.1 Astro组件

Astro组件使用`.astro`文件，包含三个部分：组件脚本、组件模板和组件样式。

```astro
---
// 组件脚本（服务端执行）
const { title, description } = Astro.props;
const items = ['Item 1', 'Item 2', 'Item 3'];
---

<!-- 组件模板 -->
<div class="card">
  <h2>{title}</h2>
  <p>{description}</p>
  <ul>
    {items.map((item) => (
      <li>{item}</li>
    ))}
  </ul>
</div>

<!-- 组件样式 -->
<style>
  .card {
    padding: 1.5rem;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
  }
  
  h2 {
    margin: 0 0 0.5rem;
    color: #1f2937;
  }
</style>
```

### 3.2 页面

`src/pages`目录下的文件自动映射为路由。

```astro
---
import Layout from '../layouts/Layout.astro';
import Card from '../components/Card.astro';

const pageTitle = '首页';
---

<Layout title={pageTitle}>
  <main>
    <h1>欢迎来到Astro</h1>
    <Card title="卡片标题" description="卡片描述" />
  </main>
</Layout>
```

**动态路由**：

```astro
---
export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({
    params: { slug: post.slug },
    props: { post },
  }));
}

const { post } = Astro.props;
---

<h1>{post.data.title}</h1>
<Content />
```

### 3.3 布局

```astro
---
interface Props {
  title: string;
}

const { title } = Astro.props;
---

<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{title}</title>
  </head>
  <body>
    <nav>
      <a href="/">首页</a>
      <a href="/blog">博客</a>
      <a href="/about">关于</a>
    </nav>
    <main>
      <slot />
    </main>
    <footer>
      <p>© 2026 My Site</p>
    </footer>
  </body>
</html>

<style>
  nav {
    display: flex;
    gap: 1rem;
    padding: 1rem;
    background: #f3f4f6;
  }
  
  main {
    padding: 2rem;
    max-width: 1200px;
    margin: 0 auto;
  }
</style>
```

### 3.4 内容集合

**定义内容集合**：

```ts
import { defineCollection, z } from 'astro:content';

const blogCollection = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.date(),
    updatedDate: z.date().optional(),
    author: z.string().default('Anonymous'),
    tags: z.array(z.string()).default([]),
  }),
});

export const collections = {
  blog: blogCollection,
};
```

**使用内容集合**：

```astro
---
import { getCollection } from 'astro:content';

const posts = await getCollection('blog');
---

<ul>
  {posts.map((post) => (
    <li>
      <a href={`/blog/${post.slug}/`}>
        {post.data.title}
      </a>
      <time datetime={post.data.pubDate.toISOString()}>
        {post.data.pubDate.toLocaleDateString('zh-CN')}
      </time>
    </li>
  ))}
</ul>
```

**渲染内容**：

```astro
---
import { getEntry } from 'astro:content';

const post = await getEntry('blog', 'my-first-post');
const { Content } = await post.render();
---

<h1>{post.data.title}</h1>
<Content />
```

### 3.5 样式处理

**全局样式**：

```astro
---
import '../styles/global.css';
---

<!-- 或在布局中导入 -->
```

**CSS Modules**：

```astro
---
import styles from './Button.module.css';
---

<button class={styles.button}>
  Click me
</button>
```

**Tailwind CSS**：

```bash
npx astro add tailwind
```

```astro
<button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Click me
</button>
```

---

## 四、多框架集成

### 4.1 集成React

```bash
npx astro add react
```

```astro
---
import ReactCounter from '../components/Counter';
---

<ReactCounter client:load />
```

**React组件**：

```tsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

### 4.2 集成Vue

```bash
npx astro add vue
```

```astro
---
import VueCounter from '../components/VueCounter.vue';
---

<VueCounter client:load />
```

**Vue组件**：

```vue
<template>
  <button @click="count++">
    Count: {{ count }}
  </button>
</template>

<script setup>
import { ref } from 'vue';
const count = ref(0);
</script>
```

### 4.3 集成Svelte

```bash
npx astro add svelte
```

```astro
---
import SvelteCounter from '../components/SvelteCounter.svelte';
---

<SvelteCounter client:load />
```

### 4.4 客户端指令

| 指令 | 说明 |
|------|------|
| `client:load` | 页面加载时立即加载JS |
| `client:idle` | 浏览器空闲时加载 |
| `client:visible` | 组件可见时加载 |
| `client:media` | 媒体查询匹配时加载 |
| `client:only` | 跳过服务端渲染 |

```astro
<ReactComponent client:load />
<VueComponent client:idle />
<SvelteComponent client:visible />
<HeavyComponent client:media="(max-width: 768px)" />
<ReactApp client:only="react" />
```

---

## 五、高级特性

### 5.1 View Transitions

```astro
---
import { ViewTransitions } from 'astro:transitions';
---

<head>
  <ViewTransitions />
</head>
```

**自定义过渡动画**：

```astro
<a href="/about" transition:name="about-link">关于</a>

<h1 transition:name="page-title">标题</h1>
```

### 5.2 服务端渲染(SSR)

```ts
import { defineConfig } from 'astro/config';

export default defineConfig({
  output: 'server',
  adapter: {
    name: 'vercel',
    adapter: vercel()
  }
});
```

### 5.3 API端点

```ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = async ({ params, request }) => {
  const users = await getUsers();
  
  return new Response(JSON.stringify(users), {
    status: 200,
    headers: {
      'Content-Type': 'application/json'
    }
  });
};

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json();
  
  return new Response(JSON.stringify({ success: true }), {
    status: 201
  });
};
```

### 5.4 图片优化

```astro
---
import { Image } from 'astro:assets';
import myImage from '../assets/my-image.jpg';
---

<Image 
  src={myImage} 
  alt="描述" 
  width={400} 
  height={300} 
/>
```

---

## 六、部署

### 6.1 静态部署

```bash
npm run build
```

输出到`dist`目录，可部署到任何静态文件服务器。

### 6.2 Vercel部署

```bash
npx astro add vercel
```

### 6.3 Netlify部署

```bash
npx astro add netlify
```

### 6.4 Node.js部署

```bash
npx astro add node
```

```bash
npm run build
node dist/server/entry.mjs
```

---

## 七、学习路径

```
Astro基础 → 组件开发 → 内容集合 → 多框架集成 → 部署
```

### 7.1 Astro基础

**学习内容**：
- 项目创建
- 目录结构
- 页面路由

**实践项目**：创建个人博客

### 7.2 组件开发

**学习内容**：
- Astro组件
- 布局系统
- 样式处理

**实践项目**：实现可复用组件

### 7.3 内容集合

**学习内容**：
- 内容定义
- Schema验证
- 内容渲染

**实践项目**：实现博客文章管理

### 7.4 多框架集成

**学习内容**：
- React集成
- Vue集成
- 客户端指令

**实践项目**：实现交互组件

---

## 八、常见问题

### 8.1 静态 vs SSR

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| static | 纯静态HTML | 博客、文档 |
| server | 服务端渲染 | 动态内容 |
| hybrid | 混合模式 | 部分动态页面 |

### 8.2 何时使用client指令

| 场景 | 推荐 |
|------|------|
| 纯展示组件 | 不需要client指令 |
| 表单交互 | client:load |
| 复杂交互 | client:visible |
| 大型应用 | client:idle |

---

## 九、学习资源

- [Astro官网](https://astro.build/zh-cn/)
- [Astro文档](https://astro.build/zh-cn/docs/)
- [Astro教程](https://astro.build/zh-cn/tutorial/)
- [Astro GitHub](https://github.com/withastro/astro)
- [Astro集成](https://astro.build/integrations/)

---

[← 上一篇](06-Svelte框架.md) | [返回目录](../README.md)
