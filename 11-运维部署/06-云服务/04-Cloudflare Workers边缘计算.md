# Cloudflare Workers边缘计算

> **Cloudflare Workers边缘计算**：边缘计算平台，全球300+节点部署

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Cloudflare Workers](https://developers.cloudflare.com/workers/)

---

## 一、Cloudflare Workers是什么

### 1.1 定义

Cloudflare Workers是Cloudflare推出的边缘计算平台，基于V8 JavaScript引擎的轻量级隔离环境，在全球300+数据中心节点运行。结合Pages（静态托管）、D1（SQL数据库）、R2（对象存储）、KV（键值存储）等服务，提供完整的边缘应用开发栈，实现毫秒级冷启动和全球低延迟响应。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| V8隔离 | 基于V8 Isolate，非容器/虚拟机 |
| 全球部署 | 300+节点，就近响应 |
| 毫秒冷启动 | V8 Isolate冷启动<5ms |
| 多语言 | JavaScript/TypeScript/WASM/Rust |
| KV存储 | 全球分布式键值存储 |
| D1数据库 | 边缘SQLite数据库 |
| R2存储 | S3兼容对象存储，无出站费 |
| Pages | 静态网站和全栈应用托管 |
| Cron Triggers | 定时任务调度 |
| 免费额度 | 10万请求/天免费 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 全球API | 低延迟全球API服务 |
| 边缘渲染 | SSR/ISR边缘页面渲染 |
| A/B测试 | 边缘请求分流 |
| 缓存代理 | 自定义缓存策略 |
| 图片处理 | 边缘图片转换和优化 |
| 身份验证 | JWT验证、权限检查 |
| 重定向 | SEO友好的URL重定向 |
| Webhook | 事件处理和转发 |

---

## 二、核心概念

### 2.1 V8隔离环境

Workers基于V8 Isolate运行，而非传统的容器或虚拟机。V8 Isolate是Chrome浏览器中JavaScript运行时的隔离单元，启动速度极快（<5ms），内存占用极小（约5MB），每个请求在独立Isolate中执行，安全隔离且高效。

| 运行时 | 冷启动 | 内存 | 隔离方式 |
|--------|--------|------|----------|
| Workers (V8 Isolate) | <5ms | ~5MB | Isolate |
| AWS Lambda (容器) | 100ms-1s | 128MB+ | 容器 |
| 传统VM | 分钟级 | GB级 | 虚拟机 |

### 2.2 边缘部署

Workers代码部署到Cloudflare全球300+数据中心，用户请求自动路由到最近的节点处理，无需配置CDN或负载均衡。全球平均响应时间<50ms，相比传统中心化部署提升数倍。

### 2.3 KV存储

Workers KV是Cloudflare提供的全球分布式键值存储，数据自动复制到所有边缘节点，读取延迟极低（<10ms）。适合读多写少的场景，如配置数据、特征标志、静态内容缓存。

| 特性 | 说明 |
|------|------|
| 最终一致性 | 写入后60秒内全球同步 |
| 读取延迟 | <10ms |
| 存储容量 | 免费版1GB，付费无限 |
| 请求量 | 免费版10万读/天 |
| 适用场景 | 配置、特征标志、缓存 |

### 2.4 D1数据库

D1是Cloudflare的边缘SQL数据库，基于SQLite，提供全球分布式读写能力。支持SQL查询、事务、索引等标准数据库功能，适合需要结构化查询的边缘应用。

| 特性 | 说明 |
|------|------|
| 引擎 | SQLite |
| 读写 | 边缘就近读取，主库写入 |
| 存储容量 | 免费版5GB |
| 查询量 | 免费版500万读/天 |
| 兼容性 | 标准SQL |

### 2.5 R2存储

R2是Cloudflare的对象存储服务，兼容S3 API，最大优势是零出站带宽费用。适合存储和分发大文件、图片、视频等静态资源。

| 特性 | 说明 |
|------|------|
| S3兼容 | ✅ 兼容S3 API |
| 出站费用 | 零 |
| 存储费用 | $0.015/GB/月 |
| 免费额度 | 10GB存储 + 1000万读/月 |
| 适用场景 | 图片/视频/大文件存储分发 |

---

## 三、安装与使用

### 3.1 安装Wrangler CLI

```bash
npm install -g wrangler
```

### 3.2 登录认证

```bash
wrangler login
```

### 3.3 创建项目

```bash
wrangler init my-worker
```

### 3.4 基本Worker

```typescript
export default {
    async fetch(request, env, ctx) {
        const url = new URL(request.url);

        if (url.pathname === "/api/hello") {
            return Response.json({
                message: "Hello from Cloudflare Workers!",
                timestamp: Date.now(),
                region: request.cf?.region || "unknown",
            });
        }

        return new Response("Not Found", { status: 404 });
    },
};
```

### 3.5 KV存储使用

```bash
wrangler kv namespace create "MY_KV"
```

wrangler.toml配置：

```toml
name = "my-worker"
main = "src/index.ts"

[[kv_namespaces]]
binding = "MY_KV"
id = "your_kv_namespace_id"
```

Worker代码：

```typescript
export default {
    async fetch(request, env, ctx) {
        const url = new URL(request.url);

        if (request.method === "GET" && url.pathname === "/config") {
            const value = await env.MY_KV.get("app_config", "json");
            return Response.json(value);
        }

        if (request.method === "POST" && url.pathname === "/config") {
            const body = await request.json();
            await env.MY_KV.put("app_config", JSON.stringify(body));
            return Response.json({ success: true });
        }

        return new Response("Not Found", { status: 404 });
    },
};
```

### 3.6 D1数据库使用

```bash
wrangler d1 create my-database
```

wrangler.toml配置：

```toml
[[d1_databases]]
binding = "DB"
database_name = "my-database"
database_id = "your_database_id"
```

Worker代码：

```typescript
export default {
    async fetch(request, env, ctx) {
        const url = new URL(request.url);

        if (url.pathname === "/api/users") {
            const results = await env.DB.prepare(
                "SELECT * FROM users LIMIT 10"
            ).all();
            return Response.json(results.results);
        }

        if (url.pathname === "/api/users" && request.method === "POST") {
            const { name, email } = await request.json();
            await env.DB.prepare(
                "INSERT INTO users (name, email) VALUES (?, ?)"
            )
                .bind(name, email)
                .run();
            return Response.json({ success: true });
        }

        return new Response("Not Found", { status: 404 });
    },
};
```

### 3.7 R2存储使用

```bash
wrangler r2 bucket create my-bucket
```

wrangler.toml配置：

```toml
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "my-bucket"
```

Worker代码：

```typescript
export default {
    async fetch(request, env, ctx) {
        const url = new URL(request.url);

        if (url.pathname.startsWith("/upload") && request.method === "POST") {
            const formData = await request.formData();
            const file = formData.get("file") as File;
            await env.BUCKET.put(file.name, file.stream());
            return Response.json({ uploaded: file.name });
        }

        if (url.pathname.startsWith("/download/")) {
            const key = url.pathname.replace("/download/", "");
            const object = await env.BUCKET.get(key);
            if (!object) {
                return new Response("Not Found", { status: 404 });
            }
            return new Response(object.body, {
                headers: { "Content-Type": object.httpMetadata.contentType },
            });
        }

        return new Response("Not Found", { status: 404 });
    },
};
```

### 3.8 定时任务

wrangler.toml配置：

```toml
[triggers]
crons = ["*/5 * * * *"]
```

Worker代码：

```typescript
export default {
    async scheduled(event, env, ctx) {
        const count = await env.MY_KV.get("visit_count");
        const newCount = (parseInt(count || "0") + 1).toString();
        await env.MY_KV.put("visit_count", newCount);
        console.log(`Visit count updated: ${newCount}`);
    },
};
```

### 3.9 部署

```bash
wrangler deploy
```

---

## 四、与AWS Lambda对比

| 维度 | Cloudflare Workers | AWS Lambda |
|------|-------------------|------------|
| 运行时 | V8 Isolate | 容器/Firecracker |
| 冷启动 | <5ms | 100ms-1s |
| 部署位置 | 全球300+边缘节点 | 单区域 |
| 全球延迟 | <50ms | 依赖区域 |
| CPU限制 | 10ms-30s | 15min |
| 内存限制 | 128MB | 10GB |
| 执行时长 | 30s（免费）/ 15min（付费） | 15min |
| 出站带宽 | 免费 | $0.09/GB |
| 免费额度 | 10万请求/天 | 100万请求/月 |
| 语言 | JS/TS/WASM/Rust | 多语言 |
| 数据库 | D1（边缘SQLite） | DynamoDB/RDS |
| 对象存储 | R2（零出站费） | S3（出站收费） |
| 定价模式 | 请求量 | 请求量+执行时长 |
| 适用场景 | 全球低延迟API | 复杂计算任务 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 全球API | Workers | 300+节点就近响应 |
| 静态网站 | Workers + Pages | 全栈边缘应用 |
| 图片处理 | Workers + R2 | 边缘转换+零出站费 |
| 缓存代理 | Workers + KV | 自定义缓存策略 |
| 长时间计算 | AWS Lambda | 支持长时任务 |
| 复杂业务 | AWS Lambda | 多语言、大内存 |
| 实时通信 | Workers + Durable Objects | WebSocket支持 |
| 定时任务 | Workers Cron Triggers | 无需额外调度服务 |

---

## 六、学习资源

- [Cloudflare Workers文档](https://developers.cloudflare.com/workers/)
- [Workers示例](https://developers.cloudflare.com/workers/examples/)
- [Wrangler CLI文档](https://developers.cloudflare.com/workers/wrangler/)
- [Cloudflare开发者平台](https://developers.cloudflare.com/)
- [Workers GitHub](https://github.com/cloudflare/workers-sdk)
- [Awesome Cloudflare Workers](https://github.com/irazasyed/awesome-cloudflare-workers)

---

[← 上一篇](03-Modal Serverless GPU.md) | [返回目录](../README.md) | [下一篇 →](05-Vercel与Netlify部署平台.md)
