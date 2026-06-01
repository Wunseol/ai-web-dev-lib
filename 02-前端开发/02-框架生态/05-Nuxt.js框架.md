# Nuxt.js框架

> **Nuxt.js框架**：Vue.js全栈框架与服务端渲染

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Nuxt官网](https://nuxt.com/)
> **Nuxt版本**：3.17 (2026年4月)

Nuxt.js是Vue.js的全栈框架，提供服务端渲染(SSR)、静态站点生成(SSG)、自动导入等功能，是构建Vue全栈应用的首选方案。

---

## 一、是什么

Nuxt.js是一个基于Vue.js的全栈框架，提供了完整的项目结构、路由系统、数据获取和部署方案。

### 核心特点

| 特点 | 说明 |
|------|------|
| SSR/SSG | 服务端渲染和静态站点生成 |
| 自动导入 | 组件、组合式函数自动导入 |
| 文件路由 | 基于文件系统的路由 |
| 数据获取 | useFetch、useAsyncData等 |
| 模块系统 | 丰富的模块生态 |
| TypeScript | 原生TypeScript支持 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 企业官网 | SEO友好的网站 |
| 电商平台 | 服务端渲染商城 |
| 博客系统 | 静态生成博客 |
| 后台管理 | 全栈应用 |
| 内容站点 | 内容驱动的网站 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://nuxt.com/docs)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| Nuxt 3.17 | 2026年4月 | 性能优化、新特性 |
| Nuxt 3.15 | 2025年12月 | Nitro 2.10、改进的缓存 |
| Nuxt 3.13 | 2025年8月 | 新的组件模式 |
| Nuxt 3.0 | 2022年11月 | Vue 3、新的架构 |

**Nuxt 3 重要特性**：
- **Vue 3支持**：使用Composition API
- **Nitro引擎**：高性能服务端引擎
- **自动导入**：无需手动import
- **服务端组件**： Islands架构支持

---

## 二、安装方法

### 2.1 创建项目

**使用nuxi命令（推荐）**：

```bash
# 创建新项目
npx nuxi@latest init my-nuxt-app

# 进入项目目录
cd my-nuxt-app

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

**使用npx创建**：

```bash
npx nuxi@latest init my-app --packageManager npm
npx nuxi@latest init my-app --packageManager pnpm
npx nuxi@latest init my-app --packageManager yarn
```

### 2.2 项目结构

```
my-nuxt-app/
├── .nuxt/              # 构建输出（自动生成）
├── app/
│   ├── app.vue         # 根组件
│   ├── app.config.ts   # 应用配置
│   └── router.options.ts
├── assets/             # 需要构建的静态资源
├── components/         # 组件（自动导入）
├── composables/        # 组合式函数（自动导入）
├── content/            # 内容文件（Nuxt Content）
├── layouts/            # 布局组件
├── middleware/         # 路由中间件
├── modules/            # 本地模块
├── pages/              # 页面路由
├── plugins/            # 插件
├── public/             # 静态文件
├── server/             # 服务端代码
│   ├── api/            # API路由
│   ├── routes/         # 服务端路由
│   └── middleware/     # 服务端中间件
├── nuxt.config.ts      # Nuxt配置
└── package.json
```

### 2.3 开发命令

```bash
# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview

# 生成静态站点
npm run generate

# 类型检查
npm run postinstall
```

---

## 三、基本使用

### 3.1 页面路由

Nuxt使用文件系统路由，`pages`目录下的文件自动映射为路由。

```
pages/
├── index.vue           # / 路由
├── about.vue           # /about 路由
├── blog/
│   ├── index.vue       # /blog 路由
│   └── [id].vue        # /blog/:id 动态路由
└── user/
    └── [id]/
        └── profile.vue # /user/:id/profile 嵌套路由
```

**页面示例**：

```vue
<template>
  <div>
    <h1>首页</h1>
    <NuxtLink to="/about">关于我们</NuxtLink>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
console.log(route.path)
</script>
```

**动态路由**：

```vue
<template>
  <div>
    <h1>文章ID: {{ route.params.id }}</h1>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const { data: post } = await useFetch(`/api/posts/${route.params.id}`)
</script>
```

### 3.2 组件

`components`目录下的组件自动导入。

```vue
<template>
  <div class="card">
    <h2>{{ title }}</h2>
    <slot />
  </div>
</template>

<script setup lang="ts">
defineProps<{
  title: string
}>()
</script>
```

**使用组件（无需导入）**：

```vue
<template>
  <Card title="My Card">
    <p>Card content here</p>
  </Card>
</template>
```

**组件命名规则**：

```
components/
├── Card.vue              # <Card />
├── base/
│   └── Button.vue        # <BaseButton />
└── user/
    └── Profile.vue       # <UserProfile />
```

### 3.3 布局

`layouts`目录定义布局组件。

```vue
<template>
  <div class="layout">
    <header>
      <nav>
        <NuxtLink to="/">首页</NuxtLink>
        <NuxtLink to="/about">关于</NuxtLink>
      </nav>
    </header>
    <main>
      <slot />
    </main>
    <footer>
      <p>© 2026 My App</p>
    </footer>
  </div>
</template>
```

**使用布局**：

```vue
<template>
  <div>
    <h1>关于页面</h1>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: 'default'
})
</script>
```

### 3.4 数据获取

#### useFetch

```vue
<template>
  <div>
    <div v-if="pending">加载中...</div>
    <div v-else-if="error">加载失败: {{ error.message }}</div>
    <div v-else>
      <ul>
        <li v-for="user in data" :key="user.id">
          {{ user.name }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
const { data, pending, error } = await useFetch('/api/users')
</script>
```

#### useAsyncData

```vue
<template>
  <div>
    <h1>{{ data?.title }}</h1>
    <p>{{ data?.content }}</p>
  </div>
</template>

<script setup lang="ts">
const { data } = await useAsyncData('post', () => 
  $fetch('/api/posts/1')
)
</script>
```

#### useLazyFetch

```vue
<template>
  <div>
    <div v-if="pending">加载中...</div>
    <div v-else>
      {{ data }}
    </div>
  </div>
</template>

<script setup lang="ts">
const { data, pending } = await useLazyFetch('/api/data')
</script>
```

### 3.5 状态管理

#### useState

```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="count++">+1</button>
  </div>
</template>

<script setup lang="ts">
const count = useState('counter', () => 0)
</script>
```

#### 组合式函数

```ts
export const useCounter = () => {
  const count = useState<number>('counter', () => 0)
  
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = 0
  
  return {
    count,
    increment,
    decrement,
    reset
  }
}
```

**使用组合式函数**：

```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
    <button @click="increment">+</button>
  </div>
</template>

<script setup lang="ts">
const { count, increment, decrement, reset } = useCounter()
</script>
```

### 3.6 中间件

**路由中间件**：

```ts
export default defineNuxtRouteMiddleware((to, from) => {
  const isAuthenticated = useState('auth')
  
  if (!isAuthenticated.value && to.path !== '/login') {
    return navigateTo('/login')
  }
})
```

**使用中间件**：

```vue
<script setup lang="ts">
definePageMeta({
  middleware: 'auth'
})
</script>
```

---

## 四、API路由

### 4.1 服务端API

`server/api`目录下的文件自动映射为API端点。

```ts
export default defineEventHandler((event) => {
  return {
    message: 'Hello World'
  }
})
```

**带参数的API**：

```ts
export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  
  return {
    received: body
  }
})
```

**动态路由API**：

```ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')
  
  return {
    id,
    data: `Item ${id}`
  }
})
```

### 4.2 数据库操作

```ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export default defineEventHandler(async (event) => {
  const method = getMethod(event)
  
  if (method === 'GET') {
    return await prisma.user.findMany()
  }
  
  if (method === 'POST') {
    const body = await readBody(event)
    return await prisma.user.create({
      data: body
    })
  }
})
```

---

## 五、部署方法

### 5.1 Vercel部署

```bash
# 安装Vercel CLI
npm i -g vercel

# 部署
vercel

# 生产部署
vercel --prod
```

**nuxt.config.ts配置**：

```ts
export default defineNuxtConfig({
  nitro: {
    preset: 'vercel'
  }
})
```

### 5.2 Netlify部署

```ts
export default defineNuxtConfig({
  nitro: {
    preset: 'netlify'
  }
})
```

### 5.3 Node.js部署

```ts
export default defineNuxtConfig({
  nitro: {
    preset: 'node-server'
  }
})
```

```bash
# 构建
npm run build

# 启动服务器
node .output/server/index.mjs
```

### 5.4 静态部署

```ts
export default defineNuxtConfig({
  ssr: false
})
```

```bash
# 生成静态文件
npm run generate
```

### 5.5 Docker部署

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

EXPOSE 3000

ENV NUXT_HOST=0.0.0.0
ENV NUXT_PORT=3000

CMD ["node", ".output/server/index.mjs"]
```

---

## 六、常用模块

### 6.1 Nuxt Content

内容管理模块，支持Markdown文件。

```bash
npm install @nuxt/content
```

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/content']
})
```

```vue
<template>
  <ContentDoc />
</template>
```

### 6.2 Nuxt Image

图片优化模块。

```bash
npm install @nuxt/image
```

```vue
<template>
  <NuxtImg src="/image.jpg" width="400" height="300" />
</template>
```

### 6.3 Nuxt Tailwind

Tailwind CSS集成。

```bash
npm install @nuxtjs/tailwindcss
```

```ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/tailwindcss']
})
```

### 6.4 Pinia状态管理

```bash
npm install @pinia/nuxt pinia
```

```ts
export default defineNuxtConfig({
  modules: ['@pinia/nuxt']
})
```

---

## 七、学习路径

```
Nuxt基础 → 文件路由 → 数据获取 → 状态管理 → API路由 → 部署
```

### 7.1 Nuxt基础

**学习内容**：
- 项目创建
- 目录结构
- 自动导入

**实践项目**：创建Nuxt项目，实现首页

### 7.2 文件路由

**学习内容**：
- 页面路由
- 动态路由
- 布局系统

**实践项目**：实现多页面应用

### 7.3 数据获取

**学习内容**：
- useFetch
- useAsyncData
- 缓存策略

**实践项目**：实现数据渲染

### 7.4 状态管理

**学习内容**：
- useState
- 组合式函数
- Pinia集成

**实践项目**：实现购物车功能

### 7.5 部署

**学习内容**：
- Vercel部署
- Node.js部署
- 静态部署

**实践项目**：部署到生产环境

---

## 八、常见问题

### 8.1 Nuxt 2 vs Nuxt 3

| 特性 | Nuxt 2 | Nuxt 3 |
|------|--------|--------|
| Vue版本 | Vue 2 | Vue 3 |
| 构建工具 | Webpack | Vite |
| 服务端引擎 | Server | Nitro |
| 自动导入 | 部分 | 完全支持 |
| TypeScript | 可选 | 原生支持 |

### 8.2 SSR vs SSG

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| SSR | 服务端渲染 | 动态内容、个性化页面 |
| SSG | 静态生成 | 博客、文档站 |
| SPA | 客户端渲染 | 后台管理 |
| Hybrid | 混合模式 | 部分页面SSR |

---

## 九、学习资源

- [Nuxt官网](https://nuxt.com/)
- [Nuxt文档](https://nuxt.com/docs)
- [Nuxt模块](https://nuxt.com/modules)
- [Nuxt GitHub](https://github.com/nuxt/nuxt)
- [Nuxt示例](https://nuxt.com/docs/examples)

---

[← 上一篇](04-Vue框架.md) | [返回目录](../README.md) | [下一篇 →](06-Svelte框架.md)
