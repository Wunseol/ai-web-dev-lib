# 案例：RESTful API服务

> **Node.js 24.x + Express 5.2 + Prisma 7.x + PostgreSQL 18.x + JWT + Zod 4.x 实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

构建一个用户管理 RESTful API 服务，包含用户注册/登录、JWT 认证、CRUD 操作、请求验证、错误处理，串联后端核心技术栈。

### 1.2 技术栈

| 技术 | 版本 | 官方文档 | 维护状态 |
|------|------|----------|----------|
| Node.js | 24.x LTS Krypton | [nodejs.org](https://nodejs.org/docs/latest/api/) | 活跃维护 |
| Express | 5.2.1 | [expressjs.com](https://expressjs.com/en/5x/api.html) | 活跃维护 ⚠️ 5.x 与 4.x 有差异 |
| Prisma | 7.x | [prisma.io](https://www.prisma.io/docs) | 活跃维护 ⚠️ 7.x 默认无 Rust Client |
| PostgreSQL | 18.x | [postgresql.org](https://www.postgresql.org/docs/18/) | 活跃维护 |
| Zod | 4.3.6 | [zod.dev](https://zod.dev) | 活跃维护 ⚠️ 4.x 导入方式变化 |
| jsonwebtoken | 9.0.3 | [github.com/auth0/node-jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | 稳定维护 |
| bcryptjs | 3.0.3 | [github.com/dcodeIO/bcrypt.js](https://github.com/dcodeIO/bcrypt.js) | 稳定维护 |

> ⚠️ **Express 5.x** 与 4.x 关键差异：`app.del()` 已移除，统一使用 `app.delete()`；路由参数匹配更严格，正则路由语法变化；`res.redirect()` 不再支持双参数调用。
>
> ⚠️ **Prisma 7.x** 默认使用无 Rust 的 Prisma Client，包大小缩小约 90%，查询速度提升 3 倍。如需回退到 Rust 引擎，需在 schema 中配置 `previewFeatures = ["rustEngine"]`。
>

> ⚠️ **Zod 4.x** 从 3.x 升级有破坏性变更，导入方式从 `import { z } from "zod"` 变为 `import * as z from "zod"`，部分 API 签名也有调整。

---

## 二、环境准备

### 2.1 Node.js 安装与验证

访问 [nodejs.org](https://nodejs.org) 下载 24.x LTS 安装包，或使用 nvm 管理：

```bash
nvm install 24
nvm use 24
```

验证安装：

```bash
node --version
# 期望输出：v24.x.x

npm --version
# 期望输出：10.x.x 或更高
```

### 2.2 PostgreSQL 安装

访问 [postgresql.org/download](https://www.postgresql.org/download/) 下载 18.x 安装包。

安装完成后验证：

```bash
psql --version
# 期望输出：psql (PostgreSQL) 18.x

pg_isready
# 期望输出：accepting connections
```

创建项目数据库：

```bash
psql -U postgres
```

```sql
CREATE DATABASE userapi;
CREATE USER apiuser WITH PASSWORD 'yourpassword';
GRANT ALL PRIVILEGES ON DATABASE userapi TO apiuser;
\q
```

### 2.3 版本检查命令汇总

```bash
node --version
npm --version
psql --version
npx prisma --version
```

---

## 三、从零搭建

### 3.1 初始化项目

```bash
mkdir user-api && cd user-api
npm init -y
```

**为什么这样做**：`npm init -y` 生成 `package.json`，使用默认值快速初始化，后续手动修改。

修改 `package.json`，添加 type 字段以支持 ES Module：

```json
{
  "name": "user-api",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "db:migrate": "prisma migrate dev",
    "db:seed": "prisma db seed",
    "db:studio": "prisma studio"
  }
}
```

**为什么这样做**：设置 `"type": "module"` 使 Node.js 原生支持 ES Module 的 `import/export` 语法；`tsx watch` 支持热重载开发。

### 3.2 安装依赖

```bash
npm install express @prisma/client bcryptjs jsonwebtoken zod
npm install -D prisma typescript @types/node @types/express @types/bcryptjs @types/jsonwebtoken tsx
```

**为什么这样做**：

- 生产依赖：Express（Web 框架）、Prisma Client（数据库操作）、bcryptjs（密码加密）、jsonwebtoken（JWT 令牌）、Zod（请求验证）
- 开发依赖：Prisma CLI（迁移管理）、TypeScript 及类型定义、tsx（TypeScript 执行器）

### 3.3 初始化 TypeScript

```bash
npx tsc --init
```

修改 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**为什么这样做**：`target: ES2024` 匹配 Node.js 24.x 支持的 ECMAScript 特性；`moduleResolution: bundler` 适配现代打包工具和 tsx 的模块解析方式；`strict: true` 启用全部严格类型检查。

### 3.4 初始化 Prisma

```bash
npx prisma init
```

**为什么这样做**：`prisma init` 生成 `prisma/schema.prisma` 文件和 `.env` 环境变量文件，是 Prisma 项目的起点。

配置 `.env`：

```bash
DATABASE_URL="postgresql://apiuser:yourpassword@localhost:5432/userapi"
JWT_SECRET="your-jwt-secret-change-in-production"
PORT=3000
```

**为什么这样做**：`DATABASE_URL` 遵循 Prisma 连接字符串格式；`JWT_SECRET` 用于签名和验证 JWT 令牌，生产环境必须使用强随机字符串。

### 3.5 定义 Prisma Schema

编辑 `prisma/schema.prisma`：

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  password  String
  role      Role     @default(USER)
  posts     Post[]
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("users")
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  Int      @map("author_id")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("posts")
}

enum Role {
  USER
  ADMIN
}
```

**为什么这样做**：

- `@map("column_name")` 将字段映射到数据库的 snake_case 列名，保持数据库命名规范
- `@@map("table_name")` 将模型映射到数据库表名
- `@unique` 保证邮箱唯一性
- `@relation` 定义一对多关系，`onDelete: Cascade` 表示删除用户时级联删除其文章
- `Role` 枚举在 PostgreSQL 中生成原生 ENUM 类型

### 3.6 执行数据库迁移

```bash
npx prisma migrate dev --name init
```

**为什么这样做**：`migrate dev` 会根据 schema 生成 SQL 迁移文件并执行，同时自动运行 `prisma generate` 生成类型安全的 Client。开发环境使用此命令，生产环境使用 `prisma migrate deploy`。

### 3.7 添加种子数据

创建 `prisma/seed.ts`：

```typescript
import { PrismaClient } from "@prisma/client";
import bcrypt from "bcryptjs";

const prisma = new PrismaClient();

async function main() {
  const hashedPassword = await bcrypt.hash("admin123", 10);

  const admin = await prisma.user.upsert({
    where: { email: "admin@example.com" },
    update: {},
    create: {
      email: "admin@example.com",
      name: "管理员",
      password: hashedPassword,
      role: "ADMIN",
    },
  });

  await prisma.post.createMany({
    data: [
      { title: "第一篇文章", content: "这是管理员的测试文章", authorId: admin.id, published: true },
      { title: "第二篇文章", content: "另一篇测试文章", authorId: admin.id, published: false },
    ],
    skipDuplicates: true,
  });

  console.log("种子数据已插入");
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

在 `package.json` 中添加种子配置：

```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

执行种子：

```bash
npx prisma db seed
```

**为什么这样做**：种子数据为开发和测试提供初始数据；`upsert` 避免重复插入；`skipDuplicates` 跳过已存在的记录。

### 3.8 创建项目目录结构

```bash
mkdir -p src/routes src/middleware src/utils src/types
```

最终目录结构：

```
user-api/
├── prisma/
│   ├── schema.prisma
│   ├── seed.ts
│   └── migrations/
├── src/
│   ├── index.ts
│   ├── routes/
│   │   ├── auth.ts
│   │   ├── users.ts
│   │   └── posts.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   └── errorHandler.ts
│   ├── utils/
│   │   └── prisma.ts
│   └── types/
│       └── express.d.ts
├── .env
├── package.json
└── tsconfig.json
```

**为什么这样做**：按职责分层组织代码，路由、中间件、工具、类型各归其位，便于维护和扩展。

### 3.9 Prisma Client 单例

创建 `src/utils/prisma.ts`：

```typescript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export default prisma;
```

**为什么这样做**：在开发环境中避免热重载时创建过多数据库连接，统一导出一个 PrismaClient 实例供全局使用。

### 3.10 Express 类型扩展

创建 `src/types/express.d.ts`：

```typescript
import "express";

declare module "express" {
  interface Request {
    user?: {
      userId: number;
      role: string;
    };
  }
}
```

**为什么这样做**：扩展 Express 的 Request 类型，使 `req.user` 具有类型提示，避免使用 `any`。

### 3.11 入口文件

创建 `src/index.ts`：

```typescript
import express from "express";
import prisma from "./utils/prisma.js";
import authRouter from "./routes/auth.js";
import userRouter from "./routes/users.js";
import postRouter from "./routes/posts.js";
import { errorHandler } from "./middleware/errorHandler.js";

const app = express();

app.use(express.json());

app.use("/api/auth", authRouter);
app.use("/api/users", userRouter);
app.use("/api/posts", postRouter);

app.get("/api/health", (_req, res) => {
  res.json({ status: "ok", timestamp: new Date().toISOString() });
});

app.use(errorHandler);

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});

process.on("SIGINT", async () => {
  await prisma.$disconnect();
  process.exit(0);
});

```

**为什么这样做**：

- `express.json()` 解析请求体 JSON，必须在路由之前挂载
- 健康检查端点 `/api/health` 用于监控和负载均衡器探活
- `process.on("SIGINT")` 优雅关闭数据库连接
- ES Module 中导入本地文件必须带 `.js` 后缀

### 3.12 认证路由

创建 `src/routes/auth.ts`：

```typescript
import { Router } from "express";
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";
import * as z from "zod";
import prisma from "../utils/prisma.js";

const router = Router();

const JWT_SECRET = process.env.JWT_SECRET || "fallback-secret";
const ACCESS_TOKEN_EXPIRES = "15m";
const REFRESH_TOKEN_EXPIRES = "7d";

const registerSchema = z.object({
  email: z.string().email("邮箱格式不正确"),
  name: z.string().min(2, "名称至少2个字符").max(50, "名称最多50个字符"),
  password: z.string().min(6, "密码至少6个字符").max(100, "密码最多100个字符"),
});

const loginSchema = z.object({
  email: z.string().email("邮箱格式不正确"),
  password: z.string().min(1, "密码不能为空"),
});

const refreshSchema = z.object({
  refreshToken: z.string().min(1, "刷新令牌不能为空"),
});

function generateAccessToken(userId: number, role: string): string {
  return jwt.sign({ userId, role }, JWT_SECRET, { expiresIn: ACCESS_TOKEN_EXPIRES });
}

function generateRefreshToken(userId: number): string {
  return jwt.sign({ userId, type: "refresh" }, JWT_SECRET, { expiresIn: REFRESH_TOKEN_EXPIRES });
}

router.post("/register", async (req, res, next) => {
  try {
    const parsed = registerSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({
        error: "验证失败",
        details: parsed.error.issues.map((i) => ({
          field: i.path.join("."),
          message: i.message,
        })),
      });
    }

    const { email, name, password } = parsed.data;

    const existing = await prisma.user.findUnique({ where: { email } });
    if (existing) {
      return res.status(409).json({ error: "该邮箱已注册" });
    }

    const hashedPassword = await bcrypt.hash(password, 10);
    const user = await prisma.user.create({
      data: { email, name, password: hashedPassword },
    });

    const accessToken = generateAccessToken(user.id, user.role);
    const refreshToken = generateRefreshToken(user.id);

    res.status(201).json({
      accessToken,
      refreshToken,
      user: { id: user.id, email: user.email, name: user.name, role: user.role },
    });
  } catch (error) {
    next(error);
  }
});

router.post("/login", async (req, res, next) => {
  try {
    const parsed = loginSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({
        error: "验证失败",
        details: parsed.error.issues.map((i) => ({
          field: i.path.join("."),
          message: i.message,
        })),
      });
    }

    const { email, password } = parsed.data;

    const user = await prisma.user.findUnique({ where: { email } });
    if (!user || !(await bcrypt.compare(password, user.password))) {
      return res.status(401).json({ error: "邮箱或密码错误" });
    }

    const accessToken = generateAccessToken(user.id, user.role);
    const refreshToken = generateRefreshToken(user.id);

    res.json({
      accessToken,
      refreshToken,
      user: { id: user.id, email: user.email, name: user.name, role: user.role },
    });
  } catch (error) {
    next(error);
  }
});

router.post("/refresh", async (req, res, next) => {
  try {
    const parsed = refreshSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({ error: "刷新令牌不能为空" });
    }

    const { refreshToken } = parsed.data;

    const decoded = jwt.verify(refreshToken, JWT_SECRET) as { userId: number; type: string };
    if (decoded.type !== "refresh") {
      return res.status(401).json({ error: "无效的刷新令牌" });
    }

    const user = await prisma.user.findUnique({ where: { id: decoded.userId } });
    if (!user) {
      return res.status(401).json({ error: "用户不存在" });
    }

    const accessToken = generateAccessToken(user.id, user.role);
    const newRefreshToken = generateRefreshToken(user.id);

    res.json({ accessToken, refreshToken: newRefreshToken });
  } catch (error) {
    if (error instanceof jwt.JsonWebTokenError) {
      return res.status(401).json({ error: "无效或过期的刷新令牌" });
    }
    next(error);
  }
});

export default router;
```

**为什么这样做**：

- `safeParse` 不抛异常，返回验证结果对象，适合在路由中手动处理错误
- 访问令牌 15 分钟过期，刷新令牌 7 天过期，实现双令牌机制
- 注册时先检查邮箱是否已存在，返回 409 Conflict
- 刷新令牌中包含 `type: "refresh"` 字段，防止访问令牌被当作刷新令牌使用

### 3.13 用户路由

创建 `src/routes/users.ts`：

```typescript
import { Router } from "express";
import * as z from "zod";
import prisma from "../utils/prisma.js";
import { authMiddleware } from "../middleware/auth.js";

const router = Router();

const updateUserSchema = z.object({
  name: z.string().min(2).max(50).optional(),
  email: z.string().email().optional(),
});

router.get("/", authMiddleware, async (_req, res, next) => {
  try {
    const users = await prisma.user.findMany({
      select: { id: true, email: true, name: true, role: true, createdAt: true },
    });
    res.json(users);
  } catch (error) {
    next(error);
  }
});

router.get("/:id", authMiddleware, async (req, res, next) => {
  try {
    const user = await prisma.user.findUnique({
      where: { id: Number(req.params.id) },
      select: { id: true, email: true, name: true, role: true, createdAt: true, posts: { select: { id: true, title: true, published: true } } },
    });
    if (!user) return res.status(404).json({ error: "用户不存在" });
    res.json(user);
  } catch (error) {
    next(error);
  }
});

router.patch("/:id", authMiddleware, async (req, res, next) => {
  try {
    if (req.user!.userId !== Number(req.params.id) && req.user!.role !== "ADMIN") {
      return res.status(403).json({ error: "无权修改其他用户信息" });
    }

    const parsed = updateUserSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({
        error: "验证失败",
        details: parsed.error.issues.map((i) => ({
          field: i.path.join("."),
          message: i.message,
        })),
      });
    }

    const user = await prisma.user.update({
      where: { id: Number(req.params.id) },
      data: parsed.data,
      select: { id: true, email: true, name: true, role: true },
    });
    res.json(user);
  } catch (error) {
    next(error);
  }
});

router.delete("/:id", authMiddleware, async (req, res, next) => {
  try {
    if (req.user!.role !== "ADMIN") {
      return res.status(403).json({ error: "仅管理员可删除用户" });
    }

    await prisma.user.delete({ where: { id: Number(req.params.id) } });
    res.status(204).send();
  } catch (error) {
    next(error);
  }
});

export default router;
```

**为什么这样做**：

- `select` 明确指定返回字段，始终排除 `password`
- 权限控制：普通用户只能修改自己，管理员可以删除用户
- `PATCH` 用于部分更新（`optional()` 字段），`DELETE` 需要管理员权限
- 关联查询 `posts` 展示 Prisma 的 include 能力

### 3.14 文章路由

创建 `src/routes/posts.ts`：

```typescript
import { Router } from "express";
import * as z from "zod";
import prisma from "../utils/prisma.js";
import { authMiddleware } from "../middleware/auth.js";

const router = Router();

const createPostSchema = z.object({
  title: z.string().min(1, "标题不能为空").max(200, "标题最多200个字符"),
  content: z.string().max(10000, "内容最多10000个字符").optional(),
  published: z.boolean().optional(),
});

const updatePostSchema = z.object({
  title: z.string().min(1).max(200).optional(),
  content: z.string().max(10000).optional(),
  published: z.boolean().optional(),
});

router.get("/", async (req, res, next) => {
  try {
    const published = req.query.published === "true" ? true : undefined;
    const posts = await prisma.post.findMany({
      where: published !== undefined ? { published } : undefined,
      include: { author: { select: { id: true, name: true } } },
      orderBy: { createdAt: "desc" },
    });
    res.json(posts);
  } catch (error) {
    next(error);
  }
});

router.get("/:id", async (req, res, next) => {
  try {
    const post = await prisma.post.findUnique({
      where: { id: Number(req.params.id) },
      include: { author: { select: { id: true, name: true, email: true } } },
    });
    if (!post) return res.status(404).json({ error: "文章不存在" });
    res.json(post);
  } catch (error) {
    next(error);
  }
});

router.post("/", authMiddleware, async (req, res, next) => {
  try {
    const parsed = createPostSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({
        error: "验证失败",
        details: parsed.error.issues.map((i) => ({
          field: i.path.join("."),
          message: i.message,
        })),
      });
    }

    const post = await prisma.post.create({
      data: { ...parsed.data, authorId: req.user!.userId },
      include: { author: { select: { id: true, name: true } } },
    });
    res.status(201).json(post);
  } catch (error) {
    next(error);
  }
});

router.patch("/:id", authMiddleware, async (req, res, next) => {
  try {
    const existing = await prisma.post.findUnique({ where: { id: Number(req.params.id) } });
    if (!existing) return res.status(404).json({ error: "文章不存在" });
    if (existing.authorId !== req.user!.userId && req.user!.role !== "ADMIN") {
      return res.status(403).json({ error: "无权修改此文章" });
    }

    const parsed = updatePostSchema.safeParse(req.body);
    if (!parsed.success) {
      return res.status(400).json({
        error: "验证失败",
        details: parsed.error.issues.map((i) => ({
          field: i.path.join("."),
          message: i.message,
        })),
      });
    }

    const post = await prisma.post.update({
      where: { id: Number(req.params.id) },
      data: parsed.data,
      include: { author: { select: { id: true, name: true } } },
    });
    res.json(post);
  } catch (error) {
    next(error);
  }
});

router.delete("/:id", authMiddleware, async (req, res, next) => {
  try {
    const existing = await prisma.post.findUnique({ where: { id: Number(req.params.id) } });
    if (!existing) return res.status(404).json({ error: "文章不存在" });
    if (existing.authorId !== req.user!.userId && req.user!.role !== "ADMIN") {
      return res.status(403).json({ error: "无权删除此文章" });
    }

    await prisma.post.delete({ where: { id: Number(req.params.id) } });
    res.status(204).send();
  } catch (error) {
    next(error);
  }
});

export default router;
```

**为什么这样做**：

- 文章列表支持 `?published=true` 查询参数过滤
- 创建文章自动关联当前登录用户
- 修改和删除需要作者本人或管理员权限
- `orderBy: { createdAt: "desc" }` 按创建时间倒序排列

### 3.15 认证中间件

创建 `src/middleware/auth.ts`：

```typescript
import { Request, Response, NextFunction } from "express";
import jwt from "jsonwebtoken";

const JWT_SECRET = process.env.JWT_SECRET || "fallback-secret";

export function authMiddleware(req: Request, res: Response, next: NextFunction) {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ error: "未提供认证令牌" });
  }

  const token = authHeader.split(" ")[1];

  try {
    const decoded = jwt.verify(token, JWT_SECRET) as { userId: number; role: string };
    req.user = decoded;
    next();
  } catch {
    return res.status(401).json({ error: "无效或过期的认证令牌" });
  }
}
```

**为什么这样做**：

- 严格校验 `Authorization: Bearer <token>` 格式
- 解码后将用户信息挂载到 `req.user`，后续路由可直接使用
- 令牌过期或无效统一返回 401

### 3.16 错误处理中间件

创建 `src/middleware/errorHandler.ts`：

```typescript
import { Request, Response, NextFunction } from "express";
import { Prisma } from "@prisma/client";

export function errorHandler(err: Error, req: Request, res: Response, next: NextFunction) {
  console.error(`[${new Date().toISOString()}] ${err.message}`);

  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === "P2002") {
      return res.status(409).json({ error: "数据唯一性冲突", field: (err.meta?.target as string[])?.[0] });
    }
    if (err.code === "P2025") {
      return res.status(404).json({ error: "记录不存在" });
    }
  }

  if (err.name === "SyntaxError") {
    return res.status(400).json({ error: "请求体格式错误" });
  }

  res.status(500).json({ error: "服务器内部错误" });
}
```

**为什么这样做**：

- Prisma 错误码映射到 HTTP 状态码：P2002（唯一约束冲突）→ 409，P2025（记录不存在）→ 404
- JSON 解析错误返回 400
- 其他未预期错误返回 500，不暴露内部细节
- Express 5.x 中错误处理中间件签名与 4.x 一致，仍为 4 个参数

---

## 四、工具使用详解

### 4.1 Express 5.x 使用详解

> 官方文档：[expressjs.com/en/5x/api.html](https://expressjs.com/en/5x/api.html)

#### 4.1.1 路由定义

**Router 模块化路由**：

```typescript
import { Router } from "express";

const router = Router();

router.get("/", handler);
router.post("/", handler);
router.get("/:id", handler);
router.patch("/:id", handler);
router.delete("/:id", handler);

export default router;
```

在入口文件中挂载：

```typescript
app.use("/api/users", userRouter);
```

**路由参数**：

```typescript
router.get("/users/:id", (req, res) => {
  const id = req.params.id;
});
```

⚠️ Express 5.x 路由参数匹配更严格，不再支持正则表达式作为路径参数（如 `/:id(\\d+)`），需在处理函数中手动验证。

**路由匹配**：

```typescript
router.get("/posts/:id/comments/:commentId", handler);
```

#### 4.1.2 中间件

**应用级中间件**（对所有路由生效）：

```typescript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

**路由级中间件**（对特定路由生效）：

```typescript
app.use("/api", authMiddleware);
```

**路由内中间件**（对单个路由生效）：

```typescript
router.get("/profile", authMiddleware, handler);
```

**错误处理中间件**（4 个参数，必须放最后）：

```typescript
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  res.status(500).json({ error: "服务器内部错误" });
});
```

#### 4.1.3 Express 5.x 与 4.x 关键差异

| 特性 | Express 4.x | Express 5.x |
|------|-------------|-------------|
| 删除路由 | `app.del()` 可用 | `app.del()` 已移除，使用 `app.delete()` |
| 路由参数正则 | `/:id(\\d+)` 支持 | ⚠️ 不再支持，需手动验证 |
| `res.redirect()` | `res.redirect(301, '/new')` | ⚠️ 不再支持双参数，使用 `res.redirect('/new', 301)` 或 `res.redirect(301, '/new')` |
| `app.param()` | 支持数组 | ⚠️ 不再支持数组参数 |
| `req.host` | 不含端口号 | 包含端口号 |
| `req.query` | 可修改 | ⚠️ 只读属性，修改会抛错 |
| 废弃方法 | `app.configure()` 等 | 全部移除 |

### 4.2 Prisma ORM 使用详解

> 官方文档：[prisma.io/docs](https://www.prisma.io/docs)

#### 4.2.1 Schema 定义

**模型与映射**：

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  password  String
  role      Role     @default(USER)
  posts     Post[]
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("users")
}
```

- `@id` 主键，`@default(autoincrement())` 自增
- `@unique` 唯一约束
- `@map("column_name")` 字段到列的映射
- `@@map("table_name")` 模型到表的映射
- `posts Post[]` 反向关联（一对多中的"多"方）

**关系定义**：

```prisma
model Post {
  author    User  @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId  Int   @map("author_id")
}
```

- `@relation` 定义外键关系
- `fields` 当前模型的关联字段
- `references` 目标模型的被引用字段
- `onDelete: Cascade` 级联删除

**枚举**：

```prisma
enum Role {
  USER
  ADMIN
}
```

PostgreSQL 中生成原生 ENUM 类型。

#### 4.2.2 迁移

**开发环境迁移**：

```bash
npx prisma migrate dev --name init
```

创建迁移文件并执行，自动运行 `prisma generate`。

**生产环境迁移**：

```bash
npx prisma migrate deploy
```

只执行未应用的迁移，不会重置数据库。

**数据种子**：

```bash
npx prisma db seed
```

执行 `package.json` 中 `prisma.seed` 指定的脚本。

**其他常用命令**：

```bash
npx prisma studio
npx prisma migrate reset
npx prisma db push
```

⚠️ `prisma db push` 不生成迁移文件，仅同步 schema 到数据库，适合原型开发阶段。

#### 4.2.3 CRUD 操作

**查询多条**：

```typescript
const users = await prisma.user.findMany({
  where: { role: "USER" },
  select: { id: true, email: true, name: true },
  orderBy: { createdAt: "desc" },
  take: 10,
  skip: 0,
});
```

**查询单条**：

```typescript
const user = await prisma.user.findUnique({
  where: { id: 1 },
});
```

`findUnique` 只能用于 `@unique` 或 `@@unique` 字段。

**创建**：

```typescript
const user = await prisma.user.create({
  data: {
    email: "test@example.com",
    name: "张三",
    password: hashedPassword,
  },
});
```

**更新**：

```typescript
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: "李四" },
});
```

**删除**：

```typescript
await prisma.user.delete({
  where: { id: 1 },
});
```

#### 4.2.4 关联查询

**include（包含关联）**：

```typescript
const posts = await prisma.post.findMany({
  include: {
    author: {
      select: { id: true, name: true },
    },
  },
});
```

**select（选择字段）**：

```typescript
const user = await prisma.user.findUnique({
  where: { id: 1 },
  select: {
    id: true,
    name: true,
    posts: {
      select: { id: true, title: true },
      where: { published: true },
    },
  },
});
```

`include` 和 `select` 不能同时用于同一层级，但 `select` 内部可以嵌套 `include`。

#### 4.2.5 事务操作

**交互式事务**：

```typescript
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: { email, name, password: hashedPassword },
  });

  await tx.post.create({
    data: { title: "欢迎文章", authorId: user.id },
  });

  return user;
});
```

**批量操作**：

```typescript
await prisma.$transaction([
  prisma.user.update({ where: { id: 1 }, data: { name: "新名字" } }),
  prisma.post.deleteMany({ where: { authorId: 1 } }),
]);
```

⚠️ Prisma 7.x 交互式事务超时默认为 5 秒，可通过 `{ maxWait: 10000, timeout: 30000 }` 调整。

### 4.3 Zod 4.x 验证详解

> 官方文档：[zod.dev](https://zod.dev)

⚠️ Zod 4.x 导入方式：`import * as z from "zod"`（3.x 为 `import { z } from "zod"`）

#### 4.3.1 Schema 定义

**基础类型**：

```typescript
import * as z from "zod";

const userSchema = z.object({
  email: z.string().email("邮箱格式不正确"),
  name: z.string().min(2, "名称至少2个字符").max(50, "名称最多50个字符"),
  age: z.number().int().min(0).max(150).optional(),
  role: z.enum(["USER", "ADMIN"]).default("USER"),
  password: z.string().min(6).max(100),
});
```

**嵌套对象**：

```typescript
const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().max(10000).optional(),
  metadata: z.object({
    tags: z.array(z.string()).max(10).optional(),
    category: z.string().optional(),
  }).optional(),
});
```

**部分更新（Partial）**：

```typescript
const updatePostSchema = createPostSchema.partial();
```

`partial()` 将所有字段变为 `optional()`。

#### 4.3.2 safeParse 和 parse

**safeParse**（推荐，不抛异常）：

```typescript
const result = userSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    error: "验证失败",
    details: result.error.issues.map((i) => ({
      field: i.path.join("."),
      message: i.message,
    })),
  });
}

const validatedData = result.data;
```

**parse**（验证失败抛出 ZodError）：

```typescript
try {
  const validatedData = userSchema.parse(req.body);
} catch (error) {
  if (error instanceof z.ZodError) {
    return res.status(400).json({
      error: "验证失败",
      details: error.issues.map((i) => ({
        field: i.path.join("."),
        message: i.message,
      })),
    });
  }
}
```

#### 4.3.3 错误处理

Zod 4.x 的错误对象结构：

```typescript
{
  success: false,
  error: {
    issues: [
      {
        code: "too_small",
        path: ["password"],
        message: "密码至少6个字符",
        minimum: 6,
        type: "string",
      }
    ]
  }
}
```

- `path`：错误字段的路径数组，支持嵌套（如 `["metadata", "tags"]`）
- `message`：自定义或默认的错误消息
- `code`：错误类型码

### 4.4 JWT 认证详解

> 官方文档：[github.com/auth0/node-jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)

#### 4.4.1 注册流程

1. 接收并验证请求体（Zod）
2. 检查邮箱是否已存在
3. 使用 bcryptjs 加密密码（salt rounds = 10）
4. 写入数据库
5. 生成 Access Token（15 分钟）和 Refresh Token（7 天）
6. 返回令牌和用户信息

```typescript
const hashedPassword = await bcrypt.hash(password, 10);

const accessToken = jwt.sign({ userId: user.id, role: user.role }, JWT_SECRET, { expiresIn: "15m" });
const refreshToken = jwt.sign({ userId: user.id, type: "refresh" }, JWT_SECRET, { expiresIn: "7d" });
```

#### 4.4.2 登录流程

1. 接收并验证请求体（Zod）
2. 根据邮箱查找用户
3. 使用 bcryptjs 验证密码
4. 生成双令牌
5. 返回令牌和用户信息

```typescript
const user = await prisma.user.findUnique({ where: { email } });
const valid = await bcrypt.compare(password, user.password);
```

#### 4.4.3 Token 刷新机制

1. 客户端发送 Refresh Token
2. 验证 Refresh Token 有效性
3. 检查 `type` 字段是否为 `"refresh"`
4. 查找用户是否存在
5. 生成新的 Access Token 和 Refresh Token
6. 返回新令牌

```typescript
const decoded = jwt.verify(refreshToken, JWT_SECRET) as { userId: number; type: string };
if (decoded.type !== "refresh") {
  return res.status(401).json({ error: "无效的刷新令牌" });
}
const newAccessToken = generateAccessToken(decoded.userId, user.role);
const newRefreshToken = generateRefreshToken(decoded.userId);
```

#### 4.4.4 认证中间件

```typescript
export function authMiddleware(req: Request, res: Response, next: NextFunction) {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ error: "未提供认证令牌" });
  }

  const token = authHeader.split(" ")[1];

  try {
    const decoded = jwt.verify(token, JWT_SECRET) as { userId: number; role: string };
    req.user = decoded;
    next();
  } catch {
    return res.status(401).json({ error: "无效或过期的认证令牌" });
  }
}
```

使用方式：

```typescript
router.get("/profile", authMiddleware, (req, res) => {
  res.json({ user: req.user });
});
```

---

## 五、运行与验证

### 5.1 启动开发服务器

```bash
npm run dev
```

输出：

```
Server running at http://localhost:3000
```

### 5.2 健康检查

```bash
curl http://localhost:3000/api/health
```

期望响应：

```json
{
  "status": "ok",
  "timestamp": "2026-04-30T12:00:00.000Z"
}
```

### 5.3 注册用户

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"name\":\"张三\",\"password\":\"123456\"}"
```

期望响应（201）：

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": 2,
    "email": "test@example.com",
    "name": "张三",
    "role": "USER"
  }
}
```

### 5.4 登录

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"123456\"}"
```

### 5.5 刷新令牌

```bash
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refreshToken\":\"你的刷新令牌\"}"
```

### 5.6 访问受保护资源

```bash
curl http://localhost:3000/api/users \
  -H "Authorization: Bearer 你的访问令牌"
```

### 5.7 创建文章

```bash
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 你的访问令牌" \
  -d "{\"title\":\"我的第一篇文章\",\"content\":\"文章内容\",\"published\":true}"
```

### 5.8 验证错误处理

**无效请求体**：

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"invalid\",\"name\":\"A\",\"password\":\"1\"}"
```

期望响应（400）：

```json
{
  "error": "验证失败",
  "details": [
    { "field": "email", "message": "邮箱格式不正确" },
    { "field": "name", "message": "名称至少2个字符" },
    { "field": "password", "message": "密码至少6个字符" }
  ]
}
```

**未认证访问**：

```bash
curl http://localhost:3000/api/users
```

期望响应（401）：

```json
{
  "error": "未提供认证令牌"
}
```

---

## 六、常见问题

### 6.1 Prisma Client 未生成

**现象**：运行时报错 `Cannot find module '@prisma/client'`

**解决**：

```bash
npx prisma generate
```

每次修改 `schema.prisma` 后都需要重新生成 Client。

### 6.2 数据库连接失败

**现象**：`P1001: Can't reach database server`

**排查**：

1. 确认 PostgreSQL 服务已启动：`pg_isready`
2. 检查 `.env` 中 `DATABASE_URL` 格式是否正确
3. 确认数据库已创建：`psql -U apiuser -d userapi -c "SELECT 1"`
4. 检查防火墙和端口（默认 5432）

### 6.3 Zod 4.x 导入报错

**现象**：`import { z } from "zod"` 报错 `z is not defined`

**解决**：Zod 4.x 导入方式已变更，使用：

```typescript
import * as z from "zod";
```

### 6.4 Express 5.x 路由参数正则不生效

**现象**：`/:id(\\d+)` 无法匹配纯数字

**解决**：Express 5.x 不再支持路径参数中的正则表达式，改为在处理函数中手动验证：

```typescript
router.get("/:id", (req, res, next) => {
  const id = Number(req.params.id);
  if (isNaN(id)) {
    return res.status(400).json({ error: "ID 必须为数字" });
  }
});
```

### 6.5 JWT_SECRET 未设置

**现象**：使用默认 fallback 密钥，生产环境不安全

**解决**：在 `.env` 中设置强随机密钥：

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

将输出写入 `.env` 的 `JWT_SECRET`。

### 6.6 端口被占用

**现象**：`EADDRINUSE: address already in use :::3000`

**解决**：

```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# 或修改 .env 中的 PORT
PORT=3001
```

### 6.7 Prisma 迁移冲突

**现象**：`P3005` 迁移失败，数据库与迁移状态不一致

**解决**：

开发环境可重置：

```bash
npx prisma migrate reset
```

⚠️ 此命令会删除所有数据，仅限开发环境使用。

### 6.8 bcryptjs 加密速度慢

**现象**：注册/登录接口响应慢

**说明**：bcryptjs 是纯 JavaScript 实现，比原生 bcrypt 慢。如果性能是瓶颈，可安装原生 `bcrypt`（需要编译环境）：

```bash
npm install bcrypt
```

导入改为 `import bcrypt from "bcrypt"`，其余 API 完全一致。

---

## 七、学习要点总结

| 技术点 | 本案例中的使用 | 核心概念 |
|--------|---------------|----------|
| Express 5.x | 路由定义、中间件链、错误处理 | Router 模块化、中间件洋葱模型、5.x 与 4.x 差异 |
| Prisma 7.x | Schema 建模、迁移、CRUD、关联查询、事务 | 声明式 Schema、类型安全查询、交互式事务 |
| Zod 4.x | 请求体验证、错误格式化 | safeParse、schema 组合、4.x 导入变更 |
| JWT | 注册/登录令牌生成、刷新机制、认证中间件 | 双令牌机制、Bearer 认证、令牌过期策略 |
| bcryptjs | 密码哈希、密码验证 | salt rounds、单向哈希、不可逆加密 |
| TypeScript | 类型扩展、严格模式、类型推导 | express.d.ts 扩展、Prisma 类型生成 |
| PostgreSQL | 数据库创建、用户权限、ENUM 类型 | 关系型数据库、外键约束、级联删除 |

**关键设计决策回顾**：

1. **双令牌机制**：Access Token 短期（15 分钟）+ Refresh Token 长期（7 天），兼顾安全与体验
2. **Zod safeParse**：不抛异常的验证方式，便于统一错误格式
3. **Prisma Client 单例**：避免热重载时创建多余连接
4. **select 排除密码**：查询时始终显式选择字段，永不返回密码
5. **权限分层**：普通用户操作自己资源，管理员可操作所有资源

---

[返回目录](../README.md) | [下一篇 →](02-Python API服务.md)
