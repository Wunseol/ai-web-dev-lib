# Vercel与Netlify部署平台

> **Vercel与Netlify部署平台**：前端部署平台，JAMstack生态

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Vercel](https://vercel.com/docs) · [Netlify](https://docs.netlify.com/)

---

## 一、Vercel与Netlify是什么

### 1.1 定义

Vercel和Netlify是两大主流前端部署平台，均基于JAMstack理念构建。Vercel是Next.js的官方托管平台，深度优化React/Next.js体验，以边缘渲染和Serverless函数著称；Netlify是JAMstack生态的先驱，以构建插件系统、表单处理和身份认证等全栈功能见长。两者均支持Git集成、自动部署、预览部署和全球CDN分发。

### 1.2 核心特点

| 特点 | Vercel | Netlify |
|------|--------|---------|
| 核心定位 | Next.js首选平台 | JAMstack先驱 |
| 框架优化 | Next.js深度优化 | 多框架平等支持 |
| 边缘渲染 | Edge Runtime | Edge Functions |
| Serverless | Serverless Functions | Netlify Functions |
| 全球CDN | ✅ | ✅ |
| Git集成 | GitHub/GitLab/Bitbucket | GitHub/GitLab/Bitbucket |
| 预览部署 | ✅ 每个PR自动部署 | ✅ 每个PR自动部署 |
| 免费额度 | 100GB带宽/月 | 100GB带宽/月 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 前端项目部署 | React/Vue/Svelte等框架项目 |
| Next.js应用 | SSR/ISR/SSG全模式支持 |
| 静态网站 | 文档站/博客/落地页 |
| 全栈应用 | Serverless API + 前端 |
| 团队协作 | PR预览部署，评审流程 |
| 开源项目 | 免费Pro计划 |

---

## 二、核心概念

### 2.1 Git集成

Vercel和Netlify均支持深度Git集成，连接GitHub/GitLab/Bitbucket仓库后，每次push自动触发构建和部署。分支部署支持生产分支（main/master）自动部署到生产环境，其他分支自动创建预览部署。

| 触发方式 | 说明 |
|----------|------|
| Push到主分支 | 自动部署到生产环境 |
| Pull Request | 自动创建预览部署 |
| 手动触发 | Dashboard手动重新部署 |
| Webhook | 外部事件触发构建 |

### 2.2 自动部署

自动部署是两大平台的核心能力，从Git push到线上可访问的完整流程自动化。

```
Git Push → Webhook触发 → 依赖安装 → 项目构建 → 资源上传 → CDN分发 → 线上可访问
```

| 阶段 | Vercel | Netlify |
|------|--------|---------|
| 构建 | Turborepo加速 | 构建插件系统 |
| 输出 | .next / dist / build | publish目录 |
| 缓存 | 构建缓存 | 构建缓存 |
| 超时 | 免费版10min | 免费版15min |

### 2.3 边缘函数

边缘函数运行在CDN边缘节点，实现全球低延迟响应。

| 平台 | 名称 | 运行时 | 冷启动 |
|------|------|--------|--------|
| Vercel | Edge Functions | V8 Isolate | <5ms |
| Netlify | Edge Functions | Deno | <10ms |

Vercel Edge Function示例：

```typescript
export const config = {
    runtime: "edge",
};

export default function handler(request: Request) {
    const country = request.headers.get("x-vercel-ip-country") || "unknown";
    return new Response(`Hello from ${country}!`, {
        headers: { "content-type": "text/plain" },
    });
}
```

Netlify Edge Function示例：

```typescript
export default async (request: Request, context: Context) => {
    const country = context.geo.country?.name || "unknown";
    return new Response(`Hello from ${country}!`, {
        headers: { "content-type": "text/plain" },
    });
};

export const config = {
    path: "/api/hello",
};
```

### 2.4 预览部署

预览部署为每个Pull Request创建独立的临时部署环境，团队成员可以在合并前预览变更效果，URL格式为`<hash>-<project>.vercel.app`或`<hash>--<project>.netlify.app`。预览部署与生产环境隔离，合并后自动清理。

### 2.5 Serverless

两大平台均提供Serverless函数，用于处理后端逻辑。

| 特性 | Vercel Serverless | Netlify Functions |
|------|-------------------|-------------------|
| 运行时 | Node.js/Go/Python/Ruby | Node.js/Go/Python/Rust |
| 最大时长 | 10s（免费）/ 60s（付费） | 10s（免费）/ 26s（付费） |
| 内存 | 1024MB | 1024MB |
| 路径 | /api/* | /.netlify/functions/* |
| 框架 | 文件系统路由 | 文件系统路由 |

---

## 三、安装与使用

### 3.1 Vercel CLI

```bash
npm install -g vercel

vercel login

vercel

vercel --prod
```

### 3.2 Vercel项目配置（vercel.json）

```json
{
    "framework": "nextjs",
    "buildCommand": "npm run build",
    "outputDirectory": ".next",
    "functions": {
        "api/*.ts": {
            "runtime": "nodejs20.x"
        }
    },
    "rewrites": [
        { "source": "/old-path", "destination": "/new-path" }
    ],
    "headers": [
        {
            "source": "/api/(.*)",
            "headers": [
                { "key": "Cache-Control", "value": "s-maxage=60" }
            ]
        }
    ]
}
```

### 3.3 Vercel Serverless API

```typescript
export default function handler(request: Request) {
    const { searchParams } = new URL(request.url);
    const name = searchParams.get("name") || "World";

    return Response.json({
        message: `Hello, ${name}!`,
        timestamp: new Date().toISOString(),
    });
}
```

### 3.4 Vercel Next.js部署

```bash
npx create-next-app@latest my-app
cd my-app

vercel

vercel --prod
```

### 3.5 Netlify CLI

```bash
npm install -g netlify-cli

netlify login

netlify init

netlify deploy

netlify deploy --prod
```

### 3.6 Netlify项目配置（netlify.toml）

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/old-path"
  to = "/new-path"
  status = 301

[[headers]]
  for = "/api/*"
  [headers.values]
    Cache-Control = "s-maxage=60"

[functions]
  directory = "netlify/functions"
  node_bundler = "esbuild"
```

### 3.7 Netlify Serverless Function

```typescript
import type { Handler, HandlerEvent, HandlerContext } from "@netlify/functions";

const handler: Handler = async (
    event: HandlerEvent,
    context: HandlerContext
) => {
    const name = event.queryStringParameters?.name || "World";

    return {
        statusCode: 200,
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
            message: `Hello, ${name}!`,
            timestamp: new Date().toISOString(),
        }),
    };
};

export { handler };
```

### 3.8 Netlify表单处理

```html
<form name="contact" method="POST" data-netlify="true">
    <input type="text" name="name" required />
    <input type="email" name="email" required />
    <textarea name="message"></textarea>
    <button type="submit">发送</button>
</form>
```

### 3.9 CI/CD集成

Vercel GitHub Actions：

```yaml
name: Deploy to Vercel
on:
    push:
        branches: [main]
jobs:
    deploy:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: amondnet/vercel-action@v25
              with:
                  vercel-token: ${{ secrets.VERCEL_TOKEN }}
                  vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
                  vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
                  vercel-args: "--prod"
```

Netlify GitHub Actions：

```yaml
name: Deploy to Netlify
on:
    push:
        branches: [main]
jobs:
    deploy:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: jsmrcaga/action-netlify-deploy@v2.0.0
              with:
                  NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
                  NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
                  NETLIFY_DEPLOY_TO_PROD: true
```

---

## 四、Vercel与Netlify对比

| 维度 | Vercel | Netlify |
|------|--------|---------|
| 核心优势 | Next.js深度优化 | JAMstack全栈能力 |
| Next.js支持 | ✅ 官方平台，全功能 | ⚠️ 支持但非深度优化 |
| 边缘渲染 | Edge Runtime | Edge Functions |
| Serverless | /api/* 路由 | /.netlify/functions/* |
| 表单处理 | ❌ | ✅ 内置表单 |
| 身份认证 | ❌ | ✅ Netlify Identity |
| 构建插件 | 有限 | ✅ 丰富插件市场 |
| 分析 | Web Analytics | Analytics |
| 图片优化 | next/image | ❌ 需第三方 |
| 域名管理 | ✅ | ✅ |
| 团队协作 | ✅ | ✅ |
| 免费带宽 | 100GB/月 | 100GB/月 |
| 免费构建时长 | 6000min/月 | 300min/月 |
| Pro价格 | $20/人/月 | $19/人/月 |
| 开源支持 | 免费Pro | 免费Pro |

---

## 五、适用场景

| 场景 | 推荐平台 | 说明 |
|------|----------|------|
| Next.js项目 | Vercel | 官方平台，全功能支持 |
| Nuxt/Astro/Svelte | 两者均可 | 均有良好支持 |
| 纯静态网站 | Netlify | 表单/Identity内置 |
| JAMstack全栈 | Netlify | 插件生态丰富 |
| 企业级React应用 | Vercel | Next.js生态深度 |
| 博客/文档站 | 两者均可 | 均支持SSG |
| 电商前端 | Vercel | 边缘渲染+图片优化 |
| 表单收集落地页 | Netlify | 内置表单处理 |

---

## 六、学习资源

- [Vercel官方文档](https://vercel.com/docs)
- [Netlify官方文档](https://docs.netlify.com/)
- [Next.js部署指南](https://nextjs.org/docs/app/building-your-application/deploying)
- [Vercel模板](https://vercel.com/templates)
- [Netlify模板](https://app.netlify.com/templates)
- [JAMstack官网](https://jamstack.org/)

---

[← 上一篇](04-Cloudflare Workers边缘计算.md) | [返回目录](../README.md)
