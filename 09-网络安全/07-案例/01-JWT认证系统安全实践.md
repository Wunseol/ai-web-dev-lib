# 案例：JWT认证系统安全实践

> **JWT + Express + bcrypt + Helmet + Rate Limit + Zod + CORS 全栈安全实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

从零搭建一个生产级JWT认证系统，覆盖用户注册登录、双Token刷新机制、密码安全哈希、速率限制、安全HTTP头、CORS策略、输入验证等核心安全实践，并对照OWASP Top 10进行安全检查。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| jsonwebtoken | 9.0.3 | JWT令牌生成与验证 | [github.com/auth0/node-jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | 稳定维护 |
| Express | 5.2.1 | Web框架 | [expressjs.com](https://expressjs.com/) | 活跃维护 |
| bcrypt | 6.0.0 | 密码安全哈希 | [github.com/kelektiv/node.bcrypt.js](https://github.com/kelektiv/node.bcrypt.js) | 活跃维护 ⚠️ 6.x需要Node 18+ |
| helmet | 8.1.0 | HTTP安全头中间件 | [helmetjs.github.io](https://helmetjs.github.io/) | 活跃维护 ⚠️ 8.x与7.x配置有差异 |
| express-rate-limit | 7.5.0 | API速率限制 | [github.com/express-rate-limit/express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) | 稳定维护 |
| Zod | 4.3.6 | 输入数据验证 | [zod.dev](https://zod.dev/) | 活跃维护 |
| cors | 2.8.5 | 跨域资源共享 | [github.com/expressjs/cors](https://github.com/expressjs/cors) | 稳定维护 |

> ⚠️ 以上版本号为本文档编写时的验证结果，实际安装时可能获取更新版本，请以 `npm ls <包名>` 确认。

---

## 二、环境准备

### 2.1 Node.js 安装与验证

bcrypt 6.x 要求 Node.js 18+，请确保环境满足最低版本要求。

```bash
node --version
npm --version
```

预期输出（示例）：

```
v20.11.0
10.2.4
```

如果 Node.js 版本低于 18，请前往 [nodejs.org](https://nodejs.org/) 下载 LTS 版本，或使用 nvm 管理：

```bash
nvm install 20
nvm use 20
```

### 2.2 创建项目目录

```bash
mkdir jwt-auth-demo
cd jwt-auth-demo
npm init -y
```

### 2.3 安装依赖

```bash
npm install express@5 jsonwebtoken@9 bcrypt@6 helmet@8 express-rate-limit@7 zod@4 cors
```

安装完成后验证版本：

```bash
npm ls express jsonwebtoken bcrypt helmet express-rate-limit zod cors
```

### 2.4 安装开发依赖

```bash
npm install -D typescript @types/express @types/jsonwebtoken @types/cors tsx
```

### 2.5 初始化 TypeScript

```bash
npx tsc --init
```

修改 `tsconfig.json` 关键配置：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

**为什么这样做**：`ES2022` 目标支持顶层 `await` 和类字段；`NodeNext` 模块解析与 Node.js 原生 ESM 兼容；`strict` 开启所有严格类型检查，避免隐式 `any` 等安全隐患。

---

## 三、从零搭建

### 3.1 项目结构

```
jwt-auth-demo/
├── src/
│   ├── app.ts
│   ├── config/
│   │   └── index.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   ├── rateLimiter.ts
│   │   ├── security.ts
│   │   └── validate.ts
│   ├── routes/
│   │   └── auth.ts
│   ├── services/
│   │   └── token.ts
│   └── utils/
│       └── blacklist.ts
├── .env
├── .env.example
├── tsconfig.json
├── package.json
└── README.md
```

### 3.2 环境变量配置

创建 `.env.example`：

```
PORT=3000
NODE_ENV=development
JWT_ACCESS_SECRET=your-access-secret-at-least-32-chars
JWT_REFRESH_SECRET=your-refresh-secret-at-least-32-chars
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
BCRYPT_SALT_ROUNDS=12
CORS_ORIGIN=http://localhost:5173
```

创建 `.env`（开发用，生产环境通过部署平台注入）：

```
PORT=3000
NODE_ENV=development
JWT_ACCESS_SECRET=dev-access-secret-change-in-production-32chars
JWT_REFRESH_SECRET=dev-refresh-secret-change-in-production-32chars
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
BCRYPT_SALT_ROUNDS=10
CORS_ORIGIN=http://localhost:5173
```

**为什么这样做**：密钥和配置必须通过环境变量注入，绝不能硬编码。Access Token 设为 15 分钟短期有效，Refresh Token 设为 7 天长期有效，这是双 Token 策略的核心。`.env.example` 提交到仓库供团队参考，`.env` 加入 `.gitignore` 防止泄露。

创建 `.gitignore`：

```
node_modules/
dist/
.env
```

### 3.3 配置模块

创建 `src/config/index.ts`：

```typescript
import dotenv from 'dotenv'
import { z } from 'zod'

dotenv.config()

const envSchema = z.object({
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  JWT_ACCESS_SECRET: z.string().min(32),
  JWT_REFRESH_SECRET: z.string().min(32),
  JWT_ACCESS_EXPIRES_IN: z.string().default('15m'),
  JWT_REFRESH_EXPIRES_IN: z.string().default('7d'),
  BCRYPT_SALT_ROUNDS: z.coerce.number().int().min(10).max(14).default(12),
  CORS_ORIGIN: z.string().default('*'),
})

const parsed = envSchema.safeParse(process.env)

if (!parsed.success) {
  console.error('环境变量验证失败:', parsed.error.format())
  process.exit(1)
}

export const config = parsed.data
export const isProduction = config.NODE_ENV === 'production'
```

**为什么这样做**：使用 Zod 在启动时验证环境变量，确保所有必需配置存在且格式正确。密钥最少 32 字符防止暴力破解，salt rounds 限制在 10-14 之间平衡安全与性能。启动时验证失败直接退出，避免带病运行。

### 3.4 Token 服务

创建 `src/services/token.ts`：

```typescript
import jwt from 'jsonwebtoken'
import { config } from '../config/index.js'

interface AccessPayload {
  userId: string
  role: string
}

interface RefreshPayload {
  userId: string
  tokenFamily: string
}

export function generateAccessToken(payload: AccessPayload): string {
  return jwt.sign(payload, config.JWT_ACCESS_SECRET, {
    expiresIn: config.JWT_ACCESS_EXPIRES_IN,
    algorithm: 'HS256',
  })
}

export function generateRefreshToken(payload: RefreshPayload): string {
  return jwt.sign(payload, config.JWT_REFRESH_SECRET, {
    expiresIn: config.JWT_REFRESH_EXPIRES_IN,
    algorithm: 'HS256',
  })
}

export function verifyAccessToken(token: string): AccessPayload {
  return jwt.verify(token, config.JWT_ACCESS_SECRET, {
    algorithms: ['HS256'],
  }) as AccessPayload
}

export function verifyRefreshToken(token: string): RefreshPayload {
  return jwt.verify(token, config.JWT_REFRESH_SECRET, {
    algorithms: ['HS256'],
  }) as RefreshPayload
}
```

**为什么这样做**：`algorithms` 参数显式指定为 `['HS256']`，这是防范 `alg: none` 攻击的关键措施——即使攻击者篡改了 header 中的 algorithm 字段，服务端也只会接受 HS256。Access 和 Refresh 使用不同的密钥，即使其中一个泄露，另一个仍然安全。`tokenFamily` 用于 Refresh Token 轮换检测（详见后文）。

### 3.5 Token 黑名单

创建 `src/utils/blacklist.ts`：

```typescript
const blacklist = new Map<string, number>()

export function addToBlacklist(tokenId: string, expiresAt: number): void {
  blacklist.set(tokenId, expiresAt)
}

export function isBlacklisted(tokenId: string): boolean {
  return blacklist.has(tokenId)
}

export function cleanExpired(): void {
  const now = Date.now()
  for (const [id, expiresAt] of blacklist) {
    if (expiresAt <= now) {
      blacklist.delete(id)
    }
  }
}

setInterval(cleanExpired, 60 * 60 * 1000)
```

**为什么这样做**：JWT 本身是无状态的，一旦签发无法撤销。黑名单机制在需要强制登出或检测到异常时，可以将 Token 加入黑名单拒绝访问。生产环境应使用 Redis 替代内存 Map，以支持分布式部署和持久化。定时清理过期条目避免内存泄漏。

### 3.6 认证中间件

创建 `src/middleware/auth.ts`：

```typescript
import { Request, Response, NextFunction } from 'express'
import { verifyAccessToken } from '../services/token.js'
import { isBlacklisted } from '../utils/blacklist.js'

declare global {
  namespace Express {
    interface Request {
      user?: { userId: string; role: string }
    }
  }
}

export function authMiddleware(req: Request, res: Response, next: NextFunction): void {
  const authHeader = req.headers.authorization
  if (!authHeader?.startsWith('Bearer ')) {
    res.status(401).json({ error: '未提供认证令牌' })
    return
  }

  const token = authHeader.slice(7)

  try {
    const payload = verifyAccessToken(token)
    if (isBlacklisted(payload.userId)) {
      res.status(401).json({ error: '令牌已撤销' })
      return
    }
    req.user = payload
    next()
  } catch {
    res.status(401).json({ error: '无效或过期的令牌' })
  }
}

export function roleMiddleware(...roles: string[]) {
  return (req: Request, res: Response, next: NextFunction): void => {
    if (!req.user || !roles.includes(req.user.role)) {
      res.status(403).json({ error: '权限不足' })
      return
    }
    next()
  }
}
```

**为什么这样做**：`Bearer ` 前缀是 RFC 6750 标准格式，`slice(7)` 跳过 "Bearer " 提取纯 Token。黑名单检查在验证之后，避免无效 Token 触发黑名单查询。`roleMiddleware` 实现基于角色的访问控制（RBAC），与认证中间件配合使用。

### 3.7 速率限制中间件

创建 `src/middleware/rateLimiter.ts`：

```typescript
import rateLimit from 'express-rate-limit'
import { Request, Response } from 'express'

export const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: '请求过于频繁，请15分钟后再试' },
  keyGenerator: (req: Request) => req.ip ?? 'unknown',
})

export const apiLimiter = rateLimit({
  windowMs: 1 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: '请求过于频繁，请稍后再试' },
  keyGenerator: (req: Request) => req.ip ?? 'unknown',
})

export const refreshLimiter = rateLimit({
  windowMs: 60 * 60 * 1000,
  max: 20,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: '刷新请求过于频繁' },
  keyGenerator: (req: Request) => req.ip ?? 'unknown',
})
```

**为什么这样做**：分级限制策略——登录接口最严格（15分钟5次），防止暴力破解；刷新接口中等（1小时20次），防止 Token 滥用；普通 API 宽松（1分钟100次），保证正常使用。`standardHeaders: true` 在响应中返回 `RateLimit-*` 标准头，`legacyHeaders: false` 移除旧的 `X-RateLimit-*` 头。

### 3.8 安全头中间件

创建 `src/middleware/security.ts`：

```typescript
import helmet from 'helmet'
import cors from 'cors'
import { config, isProduction } from '../config/index.js'

export function applySecurity(app: import('express').Express): void {
  app.use(helmet({
    contentSecurityPolicy: isProduction ? {
      directives: {
        defaultSrc: ["'self'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        scriptSrc: ["'self'"],
        imgSrc: ["'self'", 'data:'],
        connectSrc: ["'self'"],
        frameAncestors: ["'none'"],
      },
    } : false,
    crossOriginEmbedderPolicy: isProduction,
    crossOriginOpenerPolicy: isProduction ? { policy: 'same-origin' } : false,
    crossOriginResourcePolicy: isProduction ? { policy: 'same-origin' } : false,
    referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
  }))

  app.use(cors({
    origin: isProduction ? config.CORS_ORIGIN.split(',') : true,
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    credentials: true,
    maxAge: 86400,
  }))
}
```

**为什么这样做**：Helmet 8.x 默认启用所有安全头，但 `contentSecurityPolicy` 在开发环境可能干扰调试，因此开发环境关闭。CORS 在开发环境允许所有来源（`origin: true`），生产环境严格限制到指定域名。`maxAge: 86400` 缓存预检请求 24 小时，减少 OPTIONS 请求次数。

### 3.9 输入验证中间件

创建 `src/middleware/validate.ts`：

```typescript
import { Request, Response, NextFunction } from 'express'
import { ZodSchema, ZodError } from 'zod'

export function validate(schema: ZodSchema) {
  return (req: Request, res: Response, next: NextFunction): void => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      const errors = result.error.errors.map((e) => ({
        field: e.path.join('.'),
        message: e.message,
      }))
      res.status(400).json({ error: '输入验证失败', details: errors })
      return
    }
    req.body = result.data
    next()
  }
}
```

**为什么这样做**：统一的验证中间件避免在每个路由中重复验证逻辑。`safeParse` 不抛异常而是返回结果对象，更适合中间件模式。错误信息格式化后返回，不暴露内部 Zod 错误结构。验证通过后用 `result.data` 替换 `req.body`，确保后续处理的是经过清洗的数据（Zod 会执行类型转换和 trim 等操作）。

### 3.10 认证路由

创建 `src/routes/auth.ts`：

```typescript
import { Router, Request, Response } from 'express'
import bcrypt from 'bcrypt'
import crypto from 'crypto'
import { config } from '../config/index.js'
import { generateAccessToken, generateRefreshToken, verifyRefreshToken } from '../services/token.js'
import { authMiddleware, roleMiddleware } from '../middleware/auth.js'
import { validate } from '../middleware/validate.js'
import { z } from 'zod'

const router = Router()

const users = new Map<string, { id: string; email: string; passwordHash: string; name: string; role: string }>()
const refreshTokens = new Map<string, { userId: string; tokenFamily: string; expiresAt: number }>()

const registerSchema = z.object({
  email: z.string().email('邮箱格式不正确'),
  password: z.string().min(8, '密码至少8位').max(128, '密码不超过128位'),
  name: z.string().min(1, '姓名不能为空').max(100, '姓名不超过100位'),
})

const loginSchema = z.object({
  email: z.string().email('邮箱格式不正确'),
  password: z.string().min(1, '密码不能为空'),
})

const refreshSchema = z.object({
  refreshToken: z.string().min(1, '刷新令牌不能为空'),
})

router.post('/register', validate(registerSchema), async (req: Request, res: Response) => {
  const { email, password, name } = req.body

  if (users.has(email)) {
    res.status(409).json({ error: '该邮箱已注册' })
    return
  }

  const passwordHash = await bcrypt.hash(password, config.BCRYPT_SALT_ROUNDS)
  const id = crypto.randomUUID()
  users.set(email, { id, email, passwordHash, name, role: 'user' })

  const accessToken = generateAccessToken({ userId: id, role: 'user' })
  const tokenFamily = crypto.randomUUID()
  const refreshToken = generateRefreshToken({ userId: id, tokenFamily })

  refreshTokens.set(refreshToken, { userId: id, tokenFamily, expiresAt: Date.now() + 7 * 24 * 60 * 60 * 1000 })

  res.status(201).json({
    user: { id, email, name, role: 'user' },
    accessToken,
    refreshToken,
  })
})

router.post('/login', validate(loginSchema), async (req: Request, res: Response) => {
  const { email, password } = req.body

  const user = users.get(email)
  if (!user) {
    res.status(401).json({ error: '邮箱或密码错误' })
    return
  }

  const valid = await bcrypt.compare(password, user.passwordHash)
  if (!valid) {
    res.status(401).json({ error: '邮箱或密码错误' })
    return
  }

  const accessToken = generateAccessToken({ userId: user.id, role: user.role })
  const tokenFamily = crypto.randomUUID()
  const refreshToken = generateRefreshToken({ userId: user.id, tokenFamily })

  refreshTokens.set(refreshToken, { userId: user.id, tokenFamily, expiresAt: Date.now() + 7 * 24 * 60 * 60 * 1000 })

  res.json({
    user: { id: user.id, email: user.email, name: user.name, role: user.role },
    accessToken,
    refreshToken,
  })
})

router.post('/refresh', validate(refreshSchema), (req: Request, res: Response) => {
  const { refreshToken } = req.body

  const stored = refreshTokens.get(refreshToken)
  if (!stored) {
    for (const [token, data] of refreshTokens) {
      if (data.userId === stored?.userId) {
        refreshTokens.delete(token)
      }
    }
    res.status(401).json({ error: '无效的刷新令牌，请重新登录' })
    return
  }

  try {
    const payload = verifyRefreshToken(refreshToken)

    if (payload.tokenFamily !== stored.tokenFamily) {
      for (const [token, data] of refreshTokens) {
        if (data.userId === stored.userId) {
          refreshTokens.delete(token)
        }
      }
      res.status(401).json({ error: '检测到令牌重放攻击，请重新登录' })
      return
    }

    refreshTokens.delete(refreshToken)

    const user = Array.from(users.values()).find((u) => u.id === payload.userId)
    if (!user) {
      res.status(401).json({ error: '用户不存在' })
      return
    }

    const newAccessToken = generateAccessToken({ userId: user.id, role: user.role })
    const newTokenFamily = crypto.randomUUID()
    const newRefreshToken = generateRefreshToken({ userId: user.id, tokenFamily: newTokenFamily })

    refreshTokens.set(newRefreshToken, { userId: user.id, tokenFamily: newTokenFamily, expiresAt: Date.now() + 7 * 24 * 60 * 60 * 1000 })

    res.json({
      accessToken: newAccessToken,
      refreshToken: newRefreshToken,
    })
  } catch {
    refreshTokens.delete(refreshToken)
    res.status(401).json({ error: '刷新令牌已过期，请重新登录' })
  }
})

router.post('/logout', authMiddleware, (req: Request, res: Response) => {
  const userId = req.user!.userId
  for (const [token, data] of refreshTokens) {
    if (data.userId === userId) {
      refreshTokens.delete(token)
    }
  }
  res.json({ message: '已成功登出' })
})

router.get('/profile', authMiddleware, (req: Request, res: Response) => {
  const user = Array.from(users.values()).find((u) => u.id === req.user!.userId)
  if (!user) {
    res.status(404).json({ error: '用户不存在' })
    return
  }
  res.json({ id: user.id, email: user.email, name: user.name, role: user.role })
})

router.get('/admin', authMiddleware, roleMiddleware('admin'), (req: Request, res: Response) => {
  res.json({ message: '管理员接口访问成功', userCount: users.size })
})

export default router
```

**为什么这样做**：

- **登录错误信息统一**：无论邮箱不存在还是密码错误，都返回"邮箱或密码错误"，防止攻击者枚举用户
- **bcrypt 异步 API**：`bcrypt.hash` 和 `bcrypt.compare` 使用异步版本，避免阻塞事件循环
- **Refresh Token 轮换**：每次刷新时旧 Token 失效，签发新 Token 和新的 tokenFamily。如果检测到已使用的 Refresh Token 再次被使用（tokenFamily 不匹配），说明存在重放攻击，立即撤销该用户所有 Refresh Token
- **登出清除所有 Token**：确保用户主动登出后，所有已签发的 Refresh Token 失效

### 3.11 应用入口

创建 `src/app.ts`：

```typescript
import express from 'express'
import { config } from './config/index.js'
import { applySecurity } from './middleware/security.js'
import { authLimiter, apiLimiter, refreshLimiter } from './middleware/rateLimiter.js'
import authRoutes from './routes/auth.js'

const app = express()

app.use(express.json({ limit: '10kb' }))

applySecurity(app)

app.use('/api/auth/register', authLimiter)
app.use('/api/auth/login', authLimiter)
app.use('/api/auth/refresh', refreshLimiter)
app.use('/api', apiLimiter)

app.use('/api/auth', authRoutes)

app.use((_req, res) => {
  res.status(404).json({ error: '接口不存在' })
})

app.use((err: Error, _req: express.Request, res: express.Response, _next: express.NextFunction) => {
  console.error(err.message)
  res.status(500).json({ error: '服务器内部错误' })
})

app.listen(config.PORT, () => {
  console.log(`服务器运行在 http://localhost:${config.PORT}`)
  console.log(`环境: ${config.NODE_ENV}`)
})
```

**为什么这样做**：`express.json({ limit: '10kb' })` 限制请求体大小防止大载荷攻击。安全中间件在路由之前加载确保所有请求都经过安全处理。速率限制按路由粒度配置，不同接口不同策略。错误处理中间件不暴露内部错误详情，生产环境尤其重要。

### 3.12 添加启动脚本

修改 `package.json` 的 `scripts` 部分：

```json
{
  "scripts": {
    "dev": "tsx watch src/app.ts",
    "build": "tsc",
    "start": "node dist/app.js"
  }
}
```

---

## 四、工具使用详解

### 4.1 JWT 最佳实践详解

#### 4.1.1 算法选择：RS256 vs HS256

| 对比项 | HS256（对称） | RS256（非对称） |
|--------|--------------|----------------|
| 密钥类型 | 单一共享密钥 | 公钥/私钥对 |
| 签名方 | 持有密钥的任何人 | 仅持有私钥的一方 |
| 验证方 | 持有密钥的任何人 | 持有公钥的任何人 |
| 适用场景 | 单服务架构 | 微服务/第三方验证 |
| 密钥泄露影响 | 所有服务受影响 | 仅签名能力泄露，验证不受影响 |

**推荐 RS256 的原因**：微服务架构中，认证服务用私钥签发 Token，其他服务只需公钥验证，无需共享密钥。即使验证服务被攻破，攻击者也无法伪造 Token。

RS256 签发示例：

```typescript
import jwt from 'jsonwebtoken'
import fs from 'fs'

const privateKey = fs.readFileSync('./keys/private.pem')
const publicKey = fs.readFileSync('./keys/public.pem')

const token = jwt.sign({ userId: '123' }, privateKey, { algorithm: 'RS256', expiresIn: '15m' })
const decoded = jwt.verify(token, publicKey, { algorithms: ['RS256'] })
```

生成 RSA 密钥对：

```bash
openssl genrsa -out keys/private.pem 2048
openssl rsa -in keys/private.pem -pubout -out keys/public.pem
```

> ⚠️ 本案例使用 HS256 简化演示，生产环境推荐 RS256。

#### 4.1.2 密钥管理

```typescript
const JWT_ACCESS_SECRET = process.env.JWT_ACCESS_SECRET
```

**密钥管理原则**：

- 密钥长度至少 256 位（32 字节），使用 `openssl rand -base64 48` 生成
- 不同环境使用不同密钥（开发/测试/生产）
- 定期轮换密钥，建议每 90 天更换一次
- 密钥存储使用密钥管理服务（AWS KMS / HashiCorp Vault），不要存储在代码或配置文件中
- 支持多密钥验证实现无缝轮换：

```typescript
import jwt from 'jsonwebtoken'

const keyRotation = {
  current: process.env.JWT_ACCESS_SECRET!,
  previous: process.env.JWT_ACCESS_SECRET_PREVIOUS || '',
}

function verifyWithRotation(token: string) {
  try {
    return jwt.verify(token, keyRotation.current, { algorithms: ['HS256'] })
  } catch {
    if (keyRotation.previous) {
      return jwt.verify(token, keyRotation.previous, { algorithms: ['HS256'] })
    }
    throw new Error('令牌验证失败')
  }
}
```

#### 4.1.3 Token 刷新策略

```
┌──────────┐                    ┌──────────┐
│  Client  │                    │  Server  │
└────┬─────┘                    └────┬─────┘
     │  POST /login                  │
     │──────────────────────────────>│
     │  { accessToken, refreshToken }│
     │<──────────────────────────────│
     │                               │
     │  GET /api/profile             │
     │  Authorization: Bearer <AT>   │
     │──────────────────────────────>│
     │  200 OK                       │
     │<──────────────────────────────│
     │                               │
     │  ... AT过期 ...               │
     │                               │
     │  GET /api/profile             │
     │  Authorization: Bearer <AT>   │
     │──────────────────────────────>│
     │  401 Unauthorized             │
     │<──────────────────────────────│
     │                               │
     │  POST /auth/refresh           │
     │  { refreshToken }             │
     │──────────────────────────────>│
     │  { accessToken, refreshToken }│
     │<──────────────────────────────│
```

**双 Token 策略核心**：

| Token 类型 | 有效期 | 用途 | 存储 |
|------------|--------|------|------|
| Access Token | 15分钟 | API请求认证 | 内存（前端） |
| Refresh Token | 7天 | 刷新Access Token | HttpOnly Cookie 或安全存储 |

**Refresh Token 轮换**：每次使用 Refresh Token 获取新 Access Token 时，旧 Refresh Token 立即失效，签发新 Refresh Token。如果检测到已失效的 Refresh Token 被重复使用，说明存在 Token 泄露，立即撤销该用户所有 Refresh Token。

#### 4.1.4 Token 黑名单/撤销

JWT 无状态特性意味着签发后无法撤回，以下场景需要黑名单：

- 用户主动登出
- 管理员强制下线
- 密码修改后旧 Token 失效
- 检测到异常活动

本案例使用内存 Map 实现，生产环境推荐 Redis：

```typescript
import Redis from 'ioredis'
const redis = new Redis(process.env.REDIS_URL!)

export async function addToBlacklist(jti: string, expiresIn: number): Promise<void> {
  await redis.set(`blacklist:${jti}`, '1', 'EX', expiresIn)
}

export async function isBlacklisted(jti: string): Promise<boolean> {
  const result = await redis.get(`blacklist:${jti}`)
  return result !== null
}
```

> ⚠️ 使用黑名单后 JWT 不再完全无状态，需要在认证中间件中查询黑名单，增加了延迟和依赖。

#### 4.1.5 JWT 安全漏洞防范

| 漏洞 | 攻击方式 | 防护措施 |
|------|----------|----------|
| alg: none | 篡改header为 `{"alg":"none"}` | 验证时显式指定 `algorithms` 参数 |
| 算法混淆 | 将RS256的Token用HS256和公钥验证 | 验证时显式指定 `algorithms` 参数 |
| 密钥泄露 | 硬编码密钥或提交到代码仓库 | 环境变量 + 密钥管理服务 |
| 密钥爆破 | 弱密钥被暴力破解 | 使用 256 位以上随机密钥 |
| Token 重放 | 截获 Token 重复使用 | 短期有效期 + HTTPS + Token 绑定 |
| JWK注入 | 篡改 header 嵌入公钥 | 不信任 header 中的 jwk/jku 字段 |

**关键防护代码**：

```typescript
jwt.verify(token, secret, {
  algorithms: ['HS256'],
  ignoreExpiration: false,
  ignoreNotBefore: false,
})
```

> ⚠️ `algorithms` 参数是防范算法攻击的最重要措施，永远不要省略。

### 4.2 bcrypt 配置详解

#### 4.2.1 salt rounds 选择

| Salt Rounds | 哈希耗时（约） | 适用场景 |
|-------------|---------------|----------|
| 8 | ~40ms | 开发测试 |
| 10 | ~100ms | 一般应用 |
| 12 | ~400ms | 推荐生产环境 |
| 14 | ~1.5s | 高安全要求 |

**选择原则**：salt rounds 每增加 1，计算时间翻倍。推荐 10-12，在安全性和用户体验之间取得平衡。登录时 100-400ms 的延迟用户几乎无感知，但能显著增加暴力破解成本。

#### 4.2.2 同步 vs 异步 API

```typescript
const hash1 = await bcrypt.hash(password, 12)
const hash2 = bcrypt.hashSync(password, 12)

const valid1 = await bcrypt.compare(password, hash1)
const valid2 = bcrypt.compareSync(password, hash2)
```

**推荐异步 API**：bcrypt 是 CPU 密集型操作，同步 API 会阻塞 Node.js 事件循环，在高并发场景下导致整个服务卡顿。异步 API 使用 `libuv` 线程池执行，不阻塞主线程。

#### 4.2.3 bcrypt vs bcryptjs

| 对比项 | bcrypt | bcryptjs |
|--------|--------|----------|
| 实现 | C++ 原生绑定 | 纯 JavaScript |
| 性能 | 快 3-5 倍 | 较慢 |
| 安装 | 需要 node-gyp + 编译工具 | 无依赖，直接安装 |
| 跨平台 | 可能有编译问题 | 完全兼容 |
| Docker | 需要额外依赖 | 开箱即用 |

**选择建议**：生产环境优先使用 bcrypt（性能更好），Docker 或 CI 环境缺少编译工具时使用 bcryptjs 作为备选。

> ⚠️ bcrypt 6.x 要求 Node.js 18+，低版本 Node 请使用 bcryptjs。

### 4.3 速率限制策略详解

#### 4.3.1 固定窗口 vs 滑动窗口

| 策略 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| 固定窗口 | 从首次请求开始计时，窗口内计数 | 实现简单，内存占用低 | 窗口边界突发流量（2倍突发） |
| 滑动窗口 | 基于时间加权计算，平滑过渡 | 无边界突发问题 | 实现复杂，内存占用略高 |

express-rate-limit 7.x 默认使用固定窗口。如需滑动窗口：

```typescript
import RedisStore from 'rate-limit-redis'
import Redis from 'ioredis'

const redis = new Redis(process.env.REDIS_URL!)

const slidingLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.sendCommand(args),
  }),
  windowMs: 15 * 60 * 1000,
  max: 5,
})
```

> ⚠️ `rate-limit-redis` 需要额外安装，且版本需与 express-rate-limit 7.x 兼容。

#### 4.3.2 分级限制策略

| 接口类型 | 窗口时间 | 最大请求数 | 理由 |
|----------|---------|-----------|------|
| 登录 | 15分钟 | 5 | 防暴力破解，最严格 |
| 注册 | 60分钟 | 3 | 防批量注册 |
| Token刷新 | 60分钟 | 20 | 防Token滥用 |
| 普通API | 1分钟 | 100 | 保证正常使用 |
| 公开API | 1分钟 | 200 | 查询类，最宽松 |

#### 4.3.3 Redis 存储（分布式场景）

默认的内存存储在单进程下工作正常，但多实例部署时各实例独立计数，限制效果大打折扣。使用 Redis 作为共享存储：

```typescript
import RedisStore from 'rate-limit-redis'
import Redis from 'ioredis'

const redis = new Redis(process.env.REDIS_URL!)

const limiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.sendCommand(args),
  }),
  windowMs: 15 * 60 * 1000,
  max: 5,
})
```

> ⚠️ Redis Store 配置方式随 express-rate-limit 版本变化，7.x 使用 `sendCommand` 模式，请参考 [express-rate-limit 文档](https://github.com/express-rate-limit/express-rate-limit)。

#### 4.3.4 自定义响应

```typescript
const customLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  handler: (req: Request, res: Response) => {
    res.status(429).json({
      error: '请求过于频繁',
      retryAfter: Math.ceil(req.rateLimit.resetTime / 1000),
      limit: req.rateLimit.limit,
      remaining: req.rateLimit.remaining,
    })
  },
})
```

### 4.4 Helmet 和 CORS 配置详解

#### 4.4.1 Helmet 安全头详解

| 安全头 | 默认值 | 作用 | 风险 |
|--------|--------|------|------|
| Content-Security-Policy | 默认启用 | 控制资源加载来源，防XSS | 不当配置可能破坏前端功能 |
| X-Frame-Options | DENY | 防止页面被iframe嵌入（防点击劫持） | 需要嵌入时需调整为SAMEORIGIN |
| X-Content-Type-Options | nosniff | 阻止浏览器MIME类型嗅探 | 无明显副作用 |
| X-XSS-Protection | 0 | 关闭浏览器XSS过滤器（现代浏览器已弃用，CSP替代） | 无 |
| Strict-Transport-Security | max-age=15552000; includeSubDomains | 强制HTTPS连接 | 首次访问仍可能HTTP |
| Referrer-Policy | strict-origin-when-cross-origin | 控制Referer头泄露信息 | 无明显副作用 |
| X-Permitted-Cross-Domain-Policies | none | 限制Flash/PDF跨域访问 | 无 |
| X-Download-Options | noopen | 防止IE直接打开下载文件 | 仅影响IE |
| Cross-Origin-Embedder-Policy | require-corp | 控制跨域资源嵌入 | ⚠️ 可能影响第三方资源加载 |
| Cross-Origin-Opener-Policy | same-origin | 隔离跨域窗口 | ⚠️ 可能影响OAuth弹窗 |
| Cross-Origin-Resource-Policy | same-origin | 防止跨域资源读取 | ⚠️ 可能影响CDN资源 |

> ⚠️ Helmet 8.x 与 7.x 的主要差异：8.x 默认启用更多跨域策略头，可能导致第三方资源加载失败。升级时需逐项测试。

#### 4.4.2 CORS 配置选项

```typescript
import cors from 'cors'

const corsOptions = {
  origin: (origin: string | undefined, callback: (err: Error | null, allow?: boolean) => void) => {
    const allowed = ['https://yourdomain.com', 'https://admin.yourdomain.com']
    if (!origin || allowed.includes(origin)) {
      callback(null, true)
    } else {
      callback(new Error('CORS策略不允许此来源'), false)
    }
  },
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  exposedHeaders: ['RateLimit-Limit', 'RateLimit-Remaining'],
  credentials: true,
  maxAge: 86400,
  preflightContinue: false,
  optionsSuccessStatus: 204,
}

app.use(cors(corsOptions))
```

| 选项 | 说明 | 安全建议 |
|------|------|----------|
| origin | 允许的来源域名 | 生产环境必须指定具体域名，禁止 `*` |
| methods | 允许的HTTP方法 | 只开放必要方法 |
| allowedHeaders | 允许的请求头 | 只开放必要头 |
| exposedHeaders | 暴露给前端的响应头 | 仅暴露必要头 |
| credentials | 是否允许携带Cookie | 需要Cookie时设为true，此时origin不能为`*` |
| maxAge | 预检请求缓存时间 | 较大值减少OPTIONS请求 |

#### 4.4.3 生产环境 vs 开发环境配置

```typescript
const corsConfig = isProduction
  ? {
      origin: config.CORS_ORIGIN.split(','),
      methods: ['GET', 'POST', 'PUT', 'DELETE'],
      credentials: true,
      maxAge: 86400,
    }
  : {
      origin: true,
      methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
      credentials: true,
    }
```

| 配置项 | 开发环境 | 生产环境 |
|--------|---------|----------|
| origin | true（允许所有） | 指定域名白名单 |
| methods | 全部允许 | 仅必要方法 |
| maxAge | 不设置 | 86400（24小时） |
| Helmet CSP | 关闭 | 启用 |
| COEP/COOP | 关闭 | 启用 |

---

## 五、运行与验证

### 5.1 启动开发服务器

```bash
npm run dev
```

预期输出：

```
服务器运行在 http://localhost:3000
环境: development
```

### 5.2 功能验证

**注册用户**：

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SecurePass123","name":"Test User"}'
```

预期响应：

```json
{
  "user": {
    "id": "...",
    "email": "test@example.com",
    "name": "Test User",
    "role": "user"
  },
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci..."
}
```

**登录**：

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"SecurePass123"}'
```

**访问受保护接口**：

```bash
curl http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer <accessToken>"
```

**刷新 Token**：

```bash
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"<refreshToken>"}'
```

**登出**：

```bash
curl -X POST http://localhost:3000/api/auth/logout \
  -H "Authorization: Bearer <accessToken>"
```

**验证输入校验**：

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"invalid","password":"123","name":""}'
```

预期响应：

```json
{
  "error": "输入验证失败",
  "details": [
    { "field": "email", "message": "邮箱格式不正确" },
    { "field": "password", "message": "密码至少8位" },
    { "field": "name", "message": "姓名不能为空" }
  ]
}
```

**验证速率限制**：

连续发送 6 次登录请求后：

```json
{
  "error": "请求过于频繁，请15分钟后再试"
}
```

**验证安全头**：

```bash
curl -I http://localhost:3000/api/auth/profile
```

预期包含以下头：

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Strict-Transport-Security: max-age=15552000; includeSubDomains
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; ...
```

**验证无 Token 访问被拒绝**：

```bash
curl http://localhost:3000/api/auth/profile
```

预期响应：

```json
{
  "error": "未提供认证令牌"
}
```

---

## 六、常见问题

### Q1: bcrypt 安装失败，报 node-gyp 错误

**原因**：bcrypt 6.x 需要 C++ 编译工具链。

**解决方案**：

```bash
npm install -g windows-build-tools
npm install -g node-gyp
```

或改用 bcryptjs：

```bash
npm uninstall bcrypt
npm install bcryptjs
```

> ⚠️ bcryptjs API 与 bcrypt 完全兼容，只需修改 import 路径。

### Q2: Helmet 8.x 导致前端资源加载失败

**原因**：8.x 默认启用 `Cross-Origin-Embedder-Policy` 和 `Cross-Origin-Opener-Policy`，阻止跨域资源加载。

**解决方案**：

```typescript
app.use(helmet({
  crossOriginEmbedderPolicy: false,
  crossOriginOpenerPolicy: false,
  crossOriginResourcePolicy: { policy: 'cross-origin' },
}))
```

### Q3: JWT 验证报 "invalid signature" 但密钥正确

**原因**：环境变量中密钥可能包含尾部空格或换行符。

**解决方案**：

```typescript
const JWT_SECRET = process.env.JWT_ACCESS_SECRET!.trim()
```

### Q4: express-rate-limit 在反向代理后所有请求共享同一 IP

**原因**：Express 默认信任代理层，`req.ip` 可能是代理 IP。

**解决方案**：

```typescript
app.set('trust proxy', 1)
```

> ⚠️ `trust proxy` 设置需谨慎，仅在有反向代理（Nginx/Cloudflare）时启用，值设为 1 表示信任第一层代理。

### Q5: CORS 预检请求失败

**原因**：浏览器发送 OPTIONS 请求，但服务端未正确响应。

**解决方案**：确保 cors 中间件在路由之前加载，且 `methods` 和 `allowedHeaders` 包含前端实际使用的值。

### Q6: Refresh Token 轮换导致并发刷新失败

**原因**：多个请求同时发现 Access Token 过期，并发刷新导致第一个成功后旧 Token 被删除，后续请求失败。

**解决方案**：前端实现刷新锁，同一时刻只允许一个刷新请求：

```typescript
let isRefreshing = false
let refreshPromise: Promise<any> | null = null

async function refreshAccessToken() {
  if (isRefreshing && refreshPromise) {
    return refreshPromise
  }
  isRefreshing = true
  refreshPromise = fetch('/api/auth/refresh', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ refreshToken: getRefreshToken() }),
  }).finally(() => {
    isRefreshing = false
    refreshPromise = null
  })
  return refreshPromise
}
```

### Q7: Zod 4.x 与 3.x 的主要差异

> ⚠️ Zod 4.x 相比 3.x 有以下变化：
> - `z.coerce` 行为调整，更严格的类型转换
> - 错误格式化方式变化
> - 部分 API 重命名
>
> 详见 [Zod 迁移指南](https://zod.dev/)

### Q8: 生产环境密钥如何管理

**推荐方案**：

1. 使用密钥管理服务（AWS KMS / Azure Key Vault / HashiCorp Vault）
2. 通过 CI/CD 注入环境变量，不存储在代码仓库
3. 定期轮换密钥，支持多密钥验证过渡期
4. 审计密钥访问日志

---

## 七、OWASP 安全检查对照

### OWASP Top 10 (2021) 对照表

| 编号 | 风险 | 本案例防护措施 |
|------|------|---------------|
| A01 | 权限控制失效 | RBAC角色中间件、最小权限原则、Token黑名单 |
| A02 | 加密机制失效 | bcrypt密码哈希(salt rounds 12)、HTTPS传输、JWT签名 |
| A03 | 注入 | Zod输入验证、参数化查询（若使用数据库）、请求体大小限制 |
| A04 | 不安全设计 | 双Token策略、Refresh Token轮换、分级速率限制 |
| A05 | 安全配置错误 | Helmet安全头、CORS白名单、环境变量管理、错误信息脱敏 |
| A06 | 易受攻击和过时的组件 | 版本锁定、定期更新依赖(`npm audit`) |
| A07 | 身份识别和认证失败 | 防暴力破解(速率限制)、安全密码策略(8-128位)、统一错误信息 |
| A08 | 软件和数据完整性失效 | JWT签名验证、算法白名单、依赖完整性检查 |
| A09 | 安全日志和监控失效 | 错误日志记录、速率限制监控（生产环境需接入APM） |
| A10 | 服务端请求伪造 | URL白名单、输入验证、禁止服务端发起用户控制的请求 |

---

## 八、学习要点总结

| 技术点 | 核心要点 | 关键实践 |
|--------|---------|----------|
| JWT | 无状态认证、双Token策略 | Access Token短期 + Refresh Token长期 + Token轮换 |
| JWT安全 | 算法攻击、密钥管理 | 显式指定algorithms、密钥轮换、黑名单机制 |
| bcrypt | 自适应密码哈希 | salt rounds 10-12、异步API、密钥管理 |
| Helmet | HTTP安全头防护 | CSP策略、X-Frame-Options、HSTS |
| CORS | 跨域访问控制 | 生产环境白名单、credentials配置 |
| Rate Limit | 请求频率限制 | 分级策略、Redis分布式存储 |
| Zod | 运行时类型验证 | 启动时验证环境变量、请求时验证输入 |
| OWASP | 安全风险对照 | 逐项检查、持续改进 |

**核心安全原则**：

1. **纵深防御**：不依赖单一安全措施，JWT + bcrypt + 速率限制 + 安全头 + 输入验证层层防护
2. **最小权限**：Access Token 短期有效、角色最小化、CORS 限制来源
3. **安全默认**：Helmet 默认启用所有安全头、CORS 生产环境默认拒绝
4. **失败安全**：验证失败返回 401、Token 过期拒绝访问、异常不暴露内部信息
5. **可观测性**：速率限制响应头、错误日志、审计追踪


---

[返回目录](../README.md) | [下一篇 →](./02-OAuth2.0第三方登录.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
