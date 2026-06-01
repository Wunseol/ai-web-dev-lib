# Fastify框架学习文档

> **Fastify框架**：高性能Node.js Web框架

## 技术概述

Fastify是一个高性能的Node.js Web框架，专注于提供最佳的开发体验和卓越的性能。其核心特点包括：

- **高性能**：每秒可处理数万请求，性能优于Express
- **低开销**：核心框架极简，按需加载插件
- **Schema验证**：内置JSON Schema验证，自动优化性能
- **日志系统**：集成Pino日志库，高性能结构化日志
- **插件生态**：丰富的插件系统，易于扩展
- **TypeScript支持**：完善的类型定义和智能提示

### 性能对比

| 框架 | 请求/秒 | 延迟(ms) |
|------|---------|----------|
| Fastify | ~75k | ~2.1 |
| Express | ~15k | ~6.5 |
| Koa | ~25k | ~4.0 |
| Hapi | ~12k | ~8.2 |

## 安装方法

### 创建新项目

使用Fastify CLI创建项目：

```bash
npm install -g fastify-cli
fastify generate my-project
cd my-project
npm install
```

### 手动安装

```bash
npm install fastify
```

```bash
yarn add fastify
```

```bash
pnpm add fastify
```

## 基本使用

### Hello World

```javascript
const fastify = require("fastify")({ logger: true });

fastify.get("/", async (request, reply) => {
  return { hello: "world" };
});

const start = async () => {
  try {
    await fastify.listen({ port: 3000 });
    console.log(`Server running at http://localhost:3000`);
  } catch (err) {
    fastify.log.error(err);
    process.exit(1);
  }
};

start();
```

### TypeScript版本

```typescript
import Fastify from "fastify";

const fastify = Fastify({ logger: true });

fastify.get("/", async (request, reply) => {
  return { hello: "world" };
});

const start = async () => {
  try {
    await fastify.listen({ port: 3000 });
  } catch (err) {
    fastify.log.error(err);
    process.exit(1);
  }
};

start();
```

## 路由

### 基本路由

```javascript
fastify.get("/users", async (request, reply) => {
  return { users: [] };
});

fastify.post("/users", async (request, reply) => {
  return { created: true };
});

fastify.put("/users/:id", async (request, reply) => {
  return { updated: request.params.id };
});

fastify.delete("/users/:id", async (request, reply) => {
  return { deleted: request.params.id };
});

fastify.patch("/users/:id", async (request, reply) => {
  return { patched: request.params.id };
});
```

### 路由选项

```javascript
fastify.route({
  method: "GET",
  url: "/users/:id",
  schema: {
    params: {
      type: "object",
      properties: {
        id: { type: "integer" },
      },
    },
    response: {
      200: {
        type: "object",
        properties: {
          id: { type: "integer" },
          name: { type: "string" },
        },
      },
    },
  },
  handler: async (request, reply) => {
    return { id: request.params.id, name: "User" };
  },
});
```

### 路由参数

```javascript
fastify.get("/posts/:id/comments/:commentId", async (request, reply) => {
  const { id, commentId } = request.params;
  return { postId: id, commentId };
});
```

### 查询参数

```javascript
fastify.get("/search", async (request, reply) => {
  const { q, page = 1, limit = 10 } = request.query;
  return { query: q, page, limit };
});
```

### 请求体

```javascript
fastify.post("/users", async (request, reply) => {
  const { name, email } = request.body;
  return { created: { name, email } };
});
```

### 请求头

```javascript
fastify.get("/headers", async (request, reply) => {
  const auth = request.headers.authorization;
  return { authorization: auth };
});
```

## Schema验证

### 输入验证

```javascript
const userSchema = {
  body: {
    type: "object",
    required: ["name", "email"],
    properties: {
      name: { type: "string", minLength: 2 },
      email: { type: "string", format: "email" },
      age: { type: "integer", minimum: 0 },
    },
  },
  params: {
    type: "object",
    properties: {
      id: { type: "integer" },
    },
  },
  querystring: {
    type: "object",
    properties: {
      page: { type: "integer", default: 1 },
      limit: { type: "integer", default: 10 },
    },
  },
};

fastify.post("/users/:id", { schema: userSchema }, async (request, reply) => {
  return { params: request.params, body: request.body, query: request.query };
});
```

### 响应Schema

```javascript
const responseSchema = {
  response: {
    200: {
      type: "object",
      properties: {
        id: { type: "integer" },
        name: { type: "string" },
        email: { type: "string" },
      },
    },
  },
};

fastify.get("/users/:id", { schema: responseSchema }, async (request, reply) => {
  return { id: 1, name: "Alice", email: "alice@example.com" });
});
```

### 使用JSON Schema类型

```javascript
fastify.get("/products", {
  schema: {
    response: {
      200: {
        type: "array",
        items: {
          type: "object",
          properties: {
            id: { type: "integer" },
            name: { type: "string" },
            price: { type: "number" },
          },
        },
      },
    },
  },
}, async (request, reply) => {
  return [
    { id: 1, name: "Product 1", price: 99.99 },
    { id: 2, name: "Product 2", price: 149.99 },
  ];
});
```

## 插件

### 注册插件

```javascript
const fastify = require("fastify")();

fastify.register(require("@fastify/cors"), {
  origin: true,
});

fastify.register(require("@fastify/jwt"), {
  secret: "supersecret",
});

fastify.register(require("@fastify/mongodb"), {
  url: "mongodb://localhost:27017/mydb",
});
```

### 自定义插件

```javascript
const myPlugin = async (fastify, options) => {
  fastify.decorate("myUtility", () => {
    return "Hello from plugin";
  });

  fastify.addHook("onRequest", async (request, reply) => {
    request.startTime = Date.now();
  });
};

fastify.register(myPlugin, { prefix: "/api" });
```

### 路由插件

```javascript
const userRoutes = async (fastify, options) => {
  fastify.get("/", async (request, reply) => {
    return { users: [] };
  });

  fastify.post("/", async (request, reply) => {
    return { created: true };
  });

  fastify.get("/:id", async (request, reply) => {
    return { id: request.params.id };
  });
};

fastify.register(userRoutes, { prefix: "/users" });
```

### 插件作用域

```javascript
fastify.register(async (instance, options) => {
  instance.register(require("@fastify/jwt"), { secret: "secret1" });
  instance.get("/route1", async (request, reply) => {
    return { route: 1 };
  });
});

fastify.register(async (instance, options) => {
  instance.register(require("@fastify/jwt"), { secret: "secret2" });
  instance.get("/route2", async (request, reply) => {
    return { route: 2 };
  });
});
```

## 钩子

### 请求生命周期钩子

```javascript
fastify.addHook("onRequest", async (request, reply) => {
  console.log("Request received");
});

fastify.addHook("preParsing", async (request, reply, payload) => {
  console.log("Before parsing");
  return payload;
});

fastify.addHook("preValidation", async (request, reply) => {
  console.log("Before validation");
});

fastify.addHook("preHandler", async (request, reply) => {
  console.log("Before handler");
});

fastify.addHook("onSend", async (request, reply, payload) => {
  console.log("Before sending");
  return payload;
});

fastify.addHook("onResponse", async (request, reply) => {
  console.log("Response sent");
});
```

### 应用生命周期钩子

```javascript
fastify.addHook("onReady", async () => {
  console.log("Server is ready");
});

fastify.addHook("onClose", async (instance) => {
  console.log("Server is closing");
});

fastify.addHook("onRoute", (routeOptions) => {
  console.log("Route registered:", routeOptions.url);
});
```

### 路由级别钩子

```javascript
fastify.get("/protected", {
  preHandler: async (request, reply) => {
    const token = request.headers.authorization;
    if (!token) {
      reply.code(401).send({ error: "Unauthorized" });
      return;
    }
  },
}, async (request, reply) => {
  return { message: "Protected content" };
});
```

## 错误处理

### 全局错误处理

```javascript
fastify.setErrorHandler((error, request, reply) => {
  if (error.validation) {
    reply.code(400).send({
      error: "Validation Error",
      details: error.validation,
    });
    return;
  }

  if (error.statusCode) {
    reply.code(error.statusCode).send({ error: error.message });
    return;
  }

  reply.code(500).send({ error: "Internal Server Error" });
});
```

### 自定义错误

```javascript
class NotFoundError extends Error {
  constructor(message) {
    super(message);
    this.statusCode = 404;
  }
}

fastify.get("/users/:id", async (request, reply) => {
  const user = await findUser(request.params.id);
  if (!user) {
    throw new NotFoundError("User not found");
  }
  return user;
});
```

### 404处理

```javascript
fastify.setNotFoundHandler((request, reply) => {
  reply.code(404).send({
    error: "Not Found",
    path: request.url,
  });
});
```

## 与Express对比

### API差异

| 功能 | Express | Fastify |
|------|---------|---------|
| 创建实例 | `express()` | `fastify()` |
| 路由 | `app.get()` | `app.get()` |
| 中间件 | `app.use()` | `app.register()` |
| 请求体 | `body-parser` | 内置 |
| 响应 | `res.json()` | `return {}` 或 `reply.send()` |
| 异步 | 回调/Promise | async/await |
| 验证 | 需要中间件 | 内置Schema |

### Express迁移

```javascript
const fastify = require("fastify")();

fastify.register(require("@fastify/express"));

fastify.use(require("cors")());
fastify.use(require("helmet")());

fastify.get("/", (req, res) => {
  res.json({ hello: "world" });
});

fastify.listen({ port: 3000 });
```

### 性能对比代码

Express:

```javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.json({ hello: "world" });
});

app.listen(3000);
```

Fastify:

```javascript
const fastify = require("fastify")();

fastify.get("/", async (request, reply) => {
  return { hello: "world" };
});

fastify.listen({ port: 3000 });
```

## 常用插件

### CORS

```bash
npm install @fastify/cors
```

```javascript
await fastify.register(require("@fastify/cors"), {
  origin: ["https://example.com"],
  methods: ["GET", "POST"],
});
```

### JWT认证

```bash
npm install @fastify/jwt
```

```javascript
await fastify.register(require("@fastify/jwt"), {
  secret: "your-secret-key",
});

fastify.post("/login", async (request, reply) => {
  const token = fastify.jwt.sign({ userId: 1 });
  return { token };
});

fastify.get("/protected", {
  preHandler: async (request, reply) => {
    await request.jwtVerify();
  },
}, async (request, reply) => {
  return { user: request.user };
});
```

### 静态文件

```bash
npm install @fastify/static
```

```javascript
await fastify.register(require("@fastify/static"), {
  root: path.join(__dirname, "public"),
  prefix: "/static/",
});
```

### 表单解析

```bash
npm install @fastify/formbody
```

```javascript
await fastify.register(require("@fastify/formbody"));
```

### 文件上传

```bash
npm install @fastify/multipart
```

```javascript
await fastify.register(require("@fastify/multipart"));

fastify.post("/upload", async (request, reply) => {
  const data = await request.file();
  return { filename: data.filename };
});
```

### Cookie

```bash
npm install @fastify/cookie
```

```javascript
await fastify.register(require("@fastify/cookie"), {
  secret: "my-secret",
});

fastify.get("/set-cookie", (request, reply) => {
  reply.setCookie("session", "value", { signed: true });
  return { success: true };
});
```

### Rate Limiting

```bash
npm install @fastify/rate-limit
```

```javascript
await fastify.register(require("@fastify/rate-limit"), {
  max: 100,
  timeWindow: "1 minute",
});
```

## 测试

### 使用Node内置测试

```javascript
const { test } = require("node:test");
const assert = require("node:assert");
const build = require("./app");

test("GET / should return hello", async (t) => {
  const app = build();

  const response = await app.inject({
    method: "GET",
    url: "/",
  });

  assert.strictEqual(response.statusCode, 200);
  assert.deepStrictEqual(JSON.parse(response.payload), { hello: "world" });
});
```

### 使用Vitest

```javascript
import { test, expect } from "vitest";
import build from "./app";

test("GET /users returns array", async () => {
  const app = build();

  const response = await app.inject({
    method: "GET",
    url: "/users",
  });

  expect(response.statusCode).toBe(200);
  expect(JSON.parse(response.payload)).toBeInstanceOf(Array);
});
```

## 完整示例

```javascript
const Fastify = require("fastify");
const cors = require("@fastify/cors");
const jwt = require("@fastify/jwt");

const build = async () => {
  const fastify = Fastify({ logger: true });

  await fastify.register(cors, { origin: true });
  await fastify.register(jwt, { secret: process.env.JWT_SECRET });

  const users = [
    { id: 1, name: "Alice", email: "alice@example.com" },
    { id: 2, name: "Bob", email: "bob@example.com" },
  ];

  fastify.get("/", async (request, reply) => {
    return { message: "API is running" };
  });

  fastify.post("/login", async (request, reply) => {
    const { email, password } = request.body;
    const user = users.find((u) => u.email === email);
    if (!user) {
      reply.code(401);
      return { error: "Invalid credentials" };
    }
    const token = fastify.jwt.sign({ userId: user.id });
    return { token };
  });

  fastify.get("/users", {
    preHandler: async (request, reply) => {
      try {
        await request.jwtVerify();
      } catch (err) {
        reply.code(401);
        return { error: "Unauthorized" };
      }
    },
  }, async (request, reply) => {
    return users;
  });

  fastify.get("/users/:id", {
    schema: {
      params: {
        type: "object",
        properties: {
          id: { type: "integer" },
        },
      },
    },
  }, async (request, reply) => {
    const user = users.find((u) => u.id === request.params.id);
    if (!user) {
      reply.code(404);
      return { error: "User not found" };
    }
    return user;
  });

  return fastify;
};

const start = async () => {
  const fastify = await build();
  try {
    await fastify.listen({ port: 3000 });
  } catch (err) {
    fastify.log.error(err);
    process.exit(1);
  }
};

start();
```

## 官方文档链接

- 官方网站：https://fastify.dev/
- 官方文档：https://fastify.dev/docs/latest/
- GitHub仓库：https://github.com/fastify/fastify
- 插件生态：https://fastify.dev/ecosystem/

## 时效性标注

- 文档版本：Fastify 5.x
- 最后更新：2026年4月
- 注意：Fastify持续更新中，API可能有所变化，请以官方文档为准

---

[← 上一篇](02-NestJS框架.md) | [返回目录](../README.md) | [下一篇 →](04-Hono框架.md)
