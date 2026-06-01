# Hono框架学习文档

> **Hono框架**：超快速轻量级多运行时Web框架

## 技术概述

Hono（日语意为"火焰"）是一个超快速、轻量级的Web框架，专为现代Web开发设计。它的核心特点是：

- **超快速**：基于Web标准API，性能卓越
- **多运行时支持**：支持Cloudflare Workers、Deno、Bun、Node.js等
- **零依赖**：核心包无外部依赖
- **TypeScript原生**：完整的类型推断和智能提示
- **中间件丰富**：内置大量实用中间件
- **体积小**：压缩后仅约14KB

### 适用场景

- 边缘计算应用（Cloudflare Workers、Vercel Edge）
- Serverless函数
- 微服务API
- 全栈应用后端
- 轻量级Web服务

## 安装方法

### 创建新项目

使用Hono CLI快速创建项目：

```bash
npm create hono@latest my-app
```

选择运行时环境：
- Cloudflare Workers
- Deno
- Bun
- Node.js
- Vercel
- Netlify
- AWS Lambda

### 手动安装

```bash
npm install hono
```

```bash
yarn add hono
```

```bash
pnpm add hono
```

```bash
bun add hono
```

## 基本使用

### Hello World

```typescript
import { Hono } from "hono";

const app = new Hono();

app.get("/", (c) => {
  return c.text("Hello Hono!");
});

export default app;
```

### 路由定义

```typescript
import { Hono } from "hono";

const app = new Hono();

app.get("/users", (c) => c.json({ users: [] }));
app.post("/users", async (c) => {
  const body = await c.req.json();
  return c.json({ created: body }, 201);
});
app.put("/users/:id", (c) => {
  const id = c.req.param("id");
  return c.json({ id });
});
app.delete("/users/:id", (c) => {
  return c.text("Deleted", 200);
});

export default app;
```

### 路由参数

```typescript
app.get("/posts/:id", (c) => {
  const id = c.req.param("id");
  return c.json({ postId: id });
});

app.get("/posts/:id/comments/:commentId", (c) => {
  const { id, commentId } = c.req.param();
  return c.json({ postId: id, commentId });
});
```

### 查询参数

```typescript
app.get("/search", (c) => {
  const q = c.req.query("q");
  const page = c.req.query("page") || "1";
  return c.json({ query: q, page });
});

app.get("/filter", (c) => {
  const { category, sort } = c.req.queries();
  return c.json({ category, sort });
});
```

### 请求体处理

```typescript
app.post("/json", async (c) => {
  const data = await c.req.json();
  return c.json(data);
});

app.post("/form", async (c) => {
  const formData = await c.req.parseBody();
  return c.json(formData);
});

app.post("/text", async (c) => {
  const text = await c.req.text();
  return c.text(text);
});

app.post("/blob", async (c) => {
  const blob = await c.req.blob();
  return new Response(blob);
});
```

### 响应类型

```typescript
app.get("/text", (c) => c.text("Plain text"));

app.get("/html", (c) => c.html("<h1>Hello</h1>"));

app.get("/json", (c) => c.json({ message: "Hello" }));

app.get("/xml", (c) => {
  return c.xml("<message>Hello</message>");
});

app.get("/redirect", (c) => c.redirect("/new-path"));

app.get("/stream", (c) => {
  const stream = new ReadableStream({
    start(controller) {
      controller.enqueue("Hello ");
      controller.enqueue("World!");
      controller.close();
    },
  });
  return c.stream(stream);
});
```

## 中间件

### 内置中间件

```typescript
import { Hono } from "hono";
import { cors, logger, compress, etag } from "hono/middleware";

const app = new Hono();

app.use("*", logger());
app.use("*", cors());
app.use("*", compress());
app.use("*", etag());
```

### CORS中间件

```typescript
import { cors } from "hono/middleware";

app.use(
  "/api/*",
  cors({
    origin: "https://example.com",
    allowMethods: ["GET", "POST", "PUT", "DELETE"],
    allowHeaders: ["Content-Type", "Authorization"],
    exposeHeaders: ["X-Custom-Header"],
    maxAge: 600,
    credentials: true,
  })
);
```

### 日志中间件

```typescript
import { logger } from "hono/middleware";

app.use(
  "*",
  logger((message) => {
    console.log(`[${new Date().toISOString()}] ${message}`);
  })
);
```

### 认证中间件

```typescript
import { basicAuth } from "hono/middleware";

app.use(
  "/admin/*",
  basicAuth({
    username: "admin",
    password: "secret",
  })
);
```

### 自定义中间件

```typescript
app.use("*", async (c, next) => {
  const start = Date.now();
  await next();
  const end = Date.now();
  c.header("X-Response-Time", `${end - start}ms`);
});

app.use("/api/*", async (c, next) => {
  const auth = c.req.header("Authorization");
  if (!auth) {
    return c.json({ error: "Unauthorized" }, 401);
  }
  await next();
});
```

## 处理函数

### Context对象

```typescript
app.get("/context", (c) => {
  c.var.customProperty;
  c.set("user", { id: 1, name: "Alice" });
  const user = c.get("user");
  c.header("X-Custom", "value");
  c.status(201);
  return c.json({ user });
});
```

### 类型安全的Context

```typescript
type Variables = {
  user: { id: number; name: string };
};

const app = new Hono<{ Variables: Variables }>();

app.use("*", async (c, next) => {
  c.set("user", { id: 1, name: "Alice" });
  await next();
});

app.get("/user", (c) => {
  const user = c.get("user");
  return c.json(user);
});
```

## 路由分组

### 使用Hono实例

```typescript
const app = new Hono();
const api = new Hono();

api.get("/users", (c) => c.json([]));
api.post("/users", (c) => c.json({}));

app.route("/api", api);

export default app;
```

### 使用app.route

```typescript
const userRoutes = new Hono()
  .get("/", (c) => c.json([]))
  .post("/", (c) => c.json({}))
  .get("/:id", (c) => c.json({ id: c.req.param("id") }));

const postRoutes = new Hono()
  .get("/", (c) => c.json([]))
  .post("/", (c) => c.json({}));

const app = new Hono();
app.route("/users", userRoutes);
app.route("/posts", postRoutes);

export default app;
```

## 错误处理

### 全局错误处理

```typescript
app.onError((err, c) => {
  console.error(err);
  return c.json({ error: err.message }, 500);
});
```

### 404处理

```typescript
app.notFound((c) => {
  return c.json({ error: "Not Found" }, 404);
});
```

### 抛出HTTPException

```typescript
import { HTTPException } from "hono/http-exception";

app.get("/protected", (c) => {
  const authorized = false;
  if (!authorized) {
    throw new HTTPException(401, { message: "Unauthorized" });
  }
  return c.json({ message: "Protected content" });
});
```

## 验证

### 使用Zod验证

```typescript
import { z } from "zod";
import { zValidator } from "@hono/zod-validator";

const schema = z.object({
  name: z.string(),
  email: z.string().email(),
  age: z.number().optional(),
});

app.post("/users", zValidator("json", schema), (c) => {
  const user = c.req.valid("json");
  return c.json({ created: user });
});
```

### 验证查询参数

```typescript
const querySchema = z.object({
  page: z.string().transform(Number).default("1"),
  limit: z.string().transform(Number).default("10"),
});

app.get("/posts", zValidator("query", querySchema), (c) => {
  const { page, limit } = c.req.valid("query");
  return c.json({ page, limit });
});
```

## 部署方法

### Cloudflare Workers

```bash
npm create hono@latest my-app -- --template cloudflare-workers
```

wrangler.toml:

```toml
name = "my-app"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[vars]
ENVIRONMENT = "production"
```

部署：

```bash
npm run deploy
```

### Vercel Edge

```bash
npm create hono@latest my-app -- --template vercel
```

api/index.ts:

```typescript
import { Hono } from "hono";
import { handle } from "hono/vercel";

const app = new Hono().basePath("/api");

app.get("/hello", (c) => c.json({ message: "Hello" }));

export const GET = handle(app);
export const POST = handle(app);
```

### Node.js

```bash
npm create hono@latest my-app -- --template nodejs
```

```typescript
import { Hono } from "hono";
import { serve } from "@hono/node-server";

const app = new Hono();

app.get("/", (c) => c.text("Hello Node.js!"));

serve(app, (info) => {
  console.log(`Server running at http://localhost:${info.port}`);
});
```

### Bun

```bash
npm create hono@latest my-app -- --template bun
```

```typescript
import { Hono } from "hono";

const app = new Hono();

app.get("/", (c) => c.text("Hello Bun!"));

export default app;
```

运行：

```bash
bun run dev
```

### Deno

```bash
npm create hono@latest my-app -- --template deno
```

```typescript
import { Hono } from "https://deno.land/x/hono/mod.ts";

const app = new Hono();

app.get("/", (c) => c.text("Hello Deno!"));

Deno.serve(app.fetch);
```

## 测试

### 使用Vitest测试

```typescript
import { describe, it, expect } from "vitest";
import app from "./index";

describe("API Tests", () => {
  it("GET / should return Hello", async () => {
    const res = await app.request("/");
    expect(res.status).toBe(200);
    expect(await res.text()).toBe("Hello Hono!");
  });

  it("POST /users should create user", async () => {
    const res = await app.request("/users", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ name: "Alice" }),
    });
    expect(res.status).toBe(201);
  });
});
```

## 完整示例

```typescript
import { Hono } from "hono";
import { cors, logger } from "hono/middleware";
import { zValidator } from "@hono/zod-validator";
import { z } from "zod";

type Bindings = {
  DB: D1Database;
};

type Variables = {
  user: { id: string };
};

const app = new Hono<{ Bindings: Bindings; Variables: Variables }>();

app.use("*", logger());
app.use("*", cors());

const userSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
});

app.get("/", (c) => c.json({ message: "API is running" }));

app.get("/users", async (c) => {
  const users = await c.env.DB.prepare("SELECT * FROM users").all();
  return c.json(users.results);
});

app.post("/users", zValidator("json", userSchema), async (c) => {
  const user = c.req.valid("json");
  await c.env.DB.prepare(
    "INSERT INTO users (name, email) VALUES (?, ?)"
  ).bind(user.name, user.email).run();
  return c.json({ created: user }, 201);
});

app.get("/users/:id", async (c) => {
  const id = c.req.param("id");
  const user = await c.env.DB.prepare(
    "SELECT * FROM users WHERE id = ?"
  ).bind(id).first();
  if (!user) {
    return c.json({ error: "User not found" }, 404);
  }
  return c.json(user);
});

app.onError((err, c) => {
  console.error(err);
  return c.json({ error: "Internal Server Error" }, 500);
});

export default app;
```

## 官方文档链接

- 官方网站：https://hono.dev/
- 官方文档：https://hono.dev/docs
- GitHub仓库：https://github.com/honojs/hono
- 示例集合：https://github.com/honojs/middleware

## 时效性标注

- 文档版本：Hono 4.12.9
- 最后更新：2026年4月
- 注意：Hono持续更新中，API可能有所变化，请以官方文档为准

---

[← 上一篇](03-Fastify框架.md) | [返回目录](../README.md) | [下一篇 →](05-tRPC框架.md)
