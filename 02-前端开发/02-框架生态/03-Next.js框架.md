# Next.js框架

> **Next.js框架**：React全栈框架与服务端渲染

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[Next.js官网](https://nextjs.org/)

Next.js是React的全栈框架，支持SSR、SSG、ISR等多种渲染模式，内置路由、API、优化等功能。

---

## 一、是什么

Next.js是一个React全栈框架，提供服务端渲染、静态生成、API路由等功能。

### 应用场景

| 场景 | 说明 |
|------|------|
| 企业官网 | SEO友好的网站 |
| 电商平台 | 服务端渲染商城 |
| 博客系统 | 静态生成博客 |
| 后台管理 | 全栈应用 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://nextjs.org/blog)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| Next.js 16.2 | 2026年3月 | Turbopack文件系统缓存稳定版 |
| Next.js 16 | 2025年10月 | Turbopack成为默认打包器 |
| Next.js 15 | 2024年10月 | React 19支持、Turbopack Dev稳定 |
| Next.js 14 | 2023年10月 | App Router稳定、Server Actions |

**Next.js 16 重要特性**：
- **Turbopack默认启用**：构建速度提升2-5倍，Fast Refresh提升5-10倍
- **生产环境稳定**：Turbopack同时支持开发和生产环境
- **文件系统缓存**：大幅提升大型项目的编译速度

---

## 二、核心内容

### 2.1 渲染模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| SSR | 服务端渲染 | 动态内容、个性化页面 |
| SSG | 静态站点生成 | 博客、文档站 |
| ISR | 增量静态再生 | 内容更新频繁的静态站 |
| CSR | 客户端渲染 | 后台管理、无需SEO的页面 |

### 2.2 路由系统

| 内容 | 说明 |
|------|------|
| App Router | 基于app目录的新路由系统（推荐） |
| Pages Router | 基于pages目录的传统路由 |
| 动态路由 | 参数化路由 `[id]` |
| API路由 | 服务端API端点 |
| 中间件 | 请求拦截中间件 |

### 2.3 数据获取

| 方法 | 说明 | 路由模式 |
|------|------|----------|
| async/await + fetch | 服务器组件数据获取 | App Router（推荐） |
| getServerSideProps | 服务端获取数据 | Pages Router |
| getStaticProps | 构建时获取数据 | Pages Router |
| getStaticPaths | 动态路径生成 | Pages Router |
| SWR/React Query | 客户端数据获取 | 两种路由均可 |

### 2.4 性能优化

| 内容 | 说明 |
|------|------|
| 图片优化 | next/image组件自动优化 |
| 字体优化 | next/font自动优化 |
| 代码分割 | 自动代码分割 |
| 预加载 | Link组件预加载 |

### 2.5 部署

| 方式 | 说明 |
|------|------|
| Vercel | 官方托管平台（推荐） |
| Docker | 容器化部署 |
| Node.js | 自托管部署 |
| 静态导出 | 静态文件部署 |

---

## 三、项目创建

### 3.1 环境要求

> ⚠️ **注意**：Node.js版本要求可能随Next.js版本更新而变化。

| Next.js版本 | Node.js最低版本 |
|-------------|-----------------|
| 16.x | 18.18+ |
| 15.x | 18.18+ |
| 14.x | 18.17+ |

### 3.2 创建项目

**方式一：使用create-next-app（推荐）**

```bash
# 交互式创建
npx create-next-app@latest my-app

# 非交互式创建（指定选项）
npx create-next-app@latest my-app \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*"
```

**方式二：手动创建**

```bash
# 创建项目目录
mkdir my-app && cd my-app

# 初始化package.json
npm init -y

# 安装依赖
npm install next@latest react@latest react-dom@latest

# 安装开发依赖（TypeScript）
npm install -D typescript @types/react @types/node
```

### 3.3 项目结构

```
my-app/
├── app/                    # App Router目录
│   ├── layout.tsx         # 根布局
│   ├── page.tsx           # 首页
│   ├── globals.css        # 全局样式
│   └── api/               # API路由
│       └── hello/
│           └── route.ts
├── public/                # 静态资源
├── next.config.ts         # Next.js配置
├── tsconfig.json          # TypeScript配置
└── package.json
```

### 3.4 启动项目

```bash
# 开发模式
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm run start

# 代码检查
npm run lint
```

---

## 四、路由系统详解

### 4.1 App Router（推荐）

> **说明**：App Router是Next.js 13+引入的新路由系统，基于React Server Components。

#### 基本路由

```
app/
├── page.tsx           # / 路由
├── about/
│   └── page.tsx       # /about 路由
├── blog/
│   ├── page.tsx       # /blog 路由
│   └── [id]/
│       └── page.tsx   # /blog/123 动态路由
└── dashboard/
    ├── layout.tsx     # /dashboard 布局
    └── page.tsx       # /dashboard 路由
```

**页面示例**：

```tsx
// app/page.tsx
export default function Home() {
  return (
    <main>
      <h1>首页</h1>
    </main>
  )
}
```

**布局示例**：

```tsx
// app/layout.tsx
import './globals.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="zh-CN">
      <body>
        <nav>导航栏</nav>
        {children}
        <footer>页脚</footer>
      </body>
    </html>
  )
}
```

#### 动态路由

```tsx
// app/blog/[id]/page.tsx
interface PageProps {
  params: Promise<{ id: string }>
}

export default async function BlogPost({ params }: PageProps) {
  const { id } = await params
  
  return (
    <article>
      <h1>文章ID: {id}</h1>
    </article>
  )
}
```

**路由分组**：

```
app/
├── (marketing)/        # 路由分组，不影响URL
│   ├── about/
│   │   └── page.tsx    # /about
│   └── contact/
│       └── page.tsx    # /contact
└── (shop)/
    ├── products/
    │   └── page.tsx    # /products
    └── cart/
        └── page.tsx    # /cart
```

#### API路由

```tsx
// app/api/hello/route.ts
import { NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json({ message: 'Hello World' })
}

export async function POST(request: Request) {
  const body = await request.json()
  return NextResponse.json({ received: body })
}
```

### 4.2 Pages Router（传统）

> **说明**：Pages Router是Next.js的传统路由系统，仍被支持但推荐使用App Router。

#### 基本路由

```
pages/
├── index.tsx           # / 路由
├── about.tsx           # /about 路由
├── blog/
│   ├── index.tsx       # /blog 路由
│   └── [id].tsx        # /blog/123 动态路由
└── api/
    └── hello.ts        # /api/hello API路由
```

#### 动态路由

```tsx
// pages/blog/[id].tsx
import { GetServerSideProps } from 'next'

interface Props {
  id: string
}

export default function BlogPost({ id }: Props) {
  return <h1>文章ID: {id}</h1>
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  return {
    props: { id: context.params?.id }
  }
}
```

---

## 五、数据获取

### 5.1 App Router数据获取（推荐）

> **说明**：App Router中，组件默认为服务器组件，可直接使用async/await获取数据。

#### 服务器组件数据获取

```tsx
// app/users/page.tsx
interface User {
  id: number
  name: string
  email: string
}

// 默认为服务器组件，可直接使用async
export default async function UsersPage() {
  const res = await fetch('https://api.example.com/users')
  const users: User[] = await res.json()

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

#### 数据缓存控制

```tsx
// 不缓存（每次请求都获取最新数据）
const res = await fetch('https://api.example.com/data', {
  cache: 'no-store'
})

// 定时重新验证（每60秒）
const res = await fetch('https://api.example.com/data', {
  next: { revalidate: 60 }
})

// 使用标签重新验证
const res = await fetch('https://api.example.com/data', {
  next: { tags: ['users'] }
})

// 在Server Action或API路由中重新验证
import { revalidateTag } from 'next/cache'
revalidateTag('users')
```

#### 客户端数据获取

```tsx
// app/components/UserList.tsx
'use client'

import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then(res => res.json())

export default function UserList() {
  const { data, error, isLoading } = useSWR('/api/users', fetcher)

  if (isLoading) return <div>加载中...</div>
  if (error) return <div>加载失败</div>

  return (
    <ul>
      {data?.map((user: any) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

### 5.2 Pages Router数据获取

#### getServerSideProps（服务端渲染）

```tsx
// pages/users.tsx
import { GetServerSideProps } from 'next'

interface Props {
  users: User[]
}

export default function UsersPage({ users }: Props) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}

export const getServerSideProps: GetServerSideProps = async () => {
  const res = await fetch('https://api.example.com/users')
  const users = await res.json()

  return {
    props: { users }
  }
}
```

#### getStaticProps（静态生成）

```tsx
// pages/blog/index.tsx
import { GetStaticProps } from 'next'

interface Props {
  posts: Post[]
}

export default function BlogPage({ posts }: Props) {
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}

export const getStaticProps: GetStaticProps = async () => {
  const res = await fetch('https://api.example.com/posts')
  const posts = await res.json()

  return {
    props: { posts },
    revalidate: 60  // ISR: 每60秒重新生成
  }
}
```

#### getStaticPaths（动态路由静态生成）

```tsx
// pages/blog/[id].tsx
import { GetStaticPaths, GetStaticProps } from 'next'

interface Props {
  post: Post
}

export default function BlogPost({ post }: Props) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  )
}

export const getStaticPaths: GetStaticPaths = async () => {
  const res = await fetch('https://api.example.com/posts')
  const posts: Post[] = await res.json()

  const paths = posts.map(post => ({
    params: { id: String(post.id) }
  }))

  return {
    paths,
    fallback: 'blocking'  // 或 true, false
  }
}

export const getStaticProps: GetStaticProps = async (context) => {
  const { id } = context.params as { id: string }
  const res = await fetch(`https://api.example.com/posts/${id}`)
  const post = await res.json()

  return {
    props: { post }
  }
}
```

---

## 六、部署方法

### 6.1 Vercel部署（推荐）

> **说明**：Vercel是Next.js官方托管平台，提供最佳的开发体验。

**方式一：通过Vercel CLI**

```bash
# 安装Vercel CLI
npm i -g vercel

# 登录
vercel login

# 部署
vercel

# 部署到生产环境
vercel --prod
```

**方式二：通过Git仓库**

1. 将代码推送到GitHub/GitLab/Bitbucket
2. 登录 [Vercel](https://vercel.com/)
3. 点击 "New Project"
4. 导入Git仓库
5. 自动检测Next.js并配置
6. 点击 "Deploy"

**环境变量配置**：

```bash
# 在Vercel控制台设置环境变量
# 或使用CLI
vercel env add DATABASE_URL
vercel env add API_KEY
```

### 6.2 Docker部署

**创建Dockerfile**：

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# 安装依赖
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci

# 构建应用
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# 生产镜像
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

RUN mkdir .next
RUN chown nextjs:nodejs .next

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

**更新next.config.ts**：

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'standalone',  // 启用standalone输出
}

export default nextConfig
```

**构建和运行**：

```bash
# 构建镜像
docker build -t my-nextjs-app .

# 运行容器
docker run -p 3000:3000 my-nextjs-app

# 使用docker-compose
# docker-compose.yml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
```

### 6.3 Node.js自托管

```bash
# 构建
npm run build

# 启动（需要设置PORT环境变量）
PORT=3000 npm run start

# 使用PM2管理进程
npm install -g pm2
pm2 start npm --name "nextjs-app" -- start
pm2 save
pm2 startup
```

### 6.4 静态导出

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'export',
  images: {
    unoptimized: true,  // 静态导出需要禁用图片优化
  },
}

export default nextConfig
```

```bash
# 构建静态文件
npm run build

# 输出到out目录
# 可部署到任何静态文件服务器
```

---

## 七、学习路径

```
Next.js基础 → 路由系统 → 数据获取 → 渲染模式 → 部署
```

### 7.1 Next.js基础

**学习内容**：
- 项目创建
- 文件结构
- 页面组件

**实践项目**：创建Next.js项目，实现首页

### 7.2 路由系统

**学习内容**：
- App Router文件路由
- 动态路由
- API路由
- 布局系统

**实践项目**：实现多页面博客应用

### 7.3 数据获取

**学习内容**：
- 服务器组件数据获取
- 客户端数据获取
- 缓存策略

**实践项目**：实现数据渲染和实时更新

### 7.4 渲染模式

**学习内容**：
- SSR、SSG、ISR区别
- 选择合适的渲染模式

**实践项目**：优化页面性能

### 7.5 部署

**学习内容**：
- Vercel部署
- Docker部署
- 环境变量管理

**实践项目**：部署到生产环境

---

## 八、常见问题

### 8.1 App Router vs Pages Router

| 特性 | App Router | Pages Router |
|------|------------|--------------|
| 推荐程度 | ✅ 推荐 | 传统方式 |
| 服务器组件 | ✅ 支持 | ❌ 不支持 |
| 布局嵌套 | ✅ 支持 | 有限支持 |
| 流式渲染 | ✅ 支持 | ❌ 不支持 |
| 学习曲线 | 较陡 | 较平缓 |

### 8.2 Turbopack vs Webpack

> ⚠️ **注意**：Turbopack从Next.js 16开始成为默认打包器。

| 特性 | Turbopack | Webpack |
|------|-----------|---------|
| 构建速度 | 2-5倍更快 | 基准 |
| 开发启动 | 10倍更快 | 基准 |
| 配置复杂度 | 零配置 | 需要配置 |
| 生态兼容 | 大部分兼容 | 完全兼容 |

**切换到Webpack**：

```bash
# 开发模式使用Webpack
next dev --webpack

# 构建使用Webpack
next build --webpack
```

---

## 九、学习资源

- [Next.js官网](https://nextjs.org/)
- [Next.js官方教程](https://nextjs.org/learn)
- [Next.js GitHub](https://github.com/vercel/next.js)
- [Vercel部署平台](https://vercel.com/)

---

[← 上一篇](02-React Router与状态管理.md) | [返回目录](../README.md) | [下一篇 →](04-Vue框架.md)
