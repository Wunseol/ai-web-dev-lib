# 案例：API集成测试

> **Vitest 4.1 + Supertest 7.1 + Testcontainers 11.x + Express 5.x + PostgreSQL 18.x 实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

为一个Express 5.x RESTful API应用编写完整的集成测试体系，使用Vitest作为测试运行器、Supertest进行HTTP请求断言、Testcontainers启动真实的PostgreSQL数据库容器，覆盖CRUD端点测试、数据库集成测试、认证中间件测试、错误处理测试和并发测试，确保API在真实数据库交互下的正确性。

### 1.2 技术栈

| 技术 | 版本 | 官方文档 | 维护状态 |
|------|------|----------|----------|
| Vitest | 4.1.2 | [vitest.dev](https://vitest.dev/) | 活跃维护 ⚠️ 4.x与3.x有破坏性变更：配置项重命名、默认行为变化 |
| Supertest | 7.1.3 | [github.com/ladjs/supertest](https://github.com/ladjs/supertest) | 稳定维护 |
| Testcontainers | 11.14.0 | [testcontainers.com](https://testcontainers.com/) | 活跃维护 |
| Express | 5.x | [expressjs.com](https://expressjs.com/) | 活跃维护 ⚠️ 5.x与4.x有破坏性变更：路由匹配、错误处理机制变化 |
| PostgreSQL | 18.x | [postgresql.org/docs](https://www.postgresql.org/docs/) | 活跃维护 |
| TypeScript | 5.x | [typescriptlang.org](https://www.typescriptlang.org/) | 活跃维护 |
| pg | 8.x | [node-postgres.com](https://node-postgres.com/) | 活跃维护 |
| bcryptjs | 2.x | [github.com/dcodeIO/bcrypt.js](https://github.com/dcodeIO/bcrypt.js) | 稳定维护 |
| jsonwebtoken | 9.x | [github.com/auth0/node-jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) | 稳定维护 |

---

## 二、环境准备

### 2.1 Node.js 安装

要求 Node.js >= 20.0.0（Vitest 4.x 最低要求）。

```bash
node -v
```

如果版本不满足，前往 [nodejs.org](https://nodejs.org/) 下载LTS版本。

### 2.2 Docker 安装

Testcontainers依赖Docker运行数据库容器，必须安装Docker。

**Windows：**

前往 [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) 下载Docker Desktop。

安装后验证：

```bash
docker -v
docker compose version
```

确保Docker Desktop正在运行：

```bash
docker info
```

⚠️ Docker必须处于运行状态，否则Testcontainers无法启动容器。

### 2.3 版本检查

```bash
node -v
npm -v
docker -v
```

预期输出：

```
v20.x.x 或更高
10.x.x 或更高
27.x.x 或更高
```

---

## 三、从零搭建

### 3.1 初始化项目

```bash
mkdir api-integration-testing-demo
cd api-integration-testing-demo
npm init -y
```

### 3.2 安装依赖

```bash
npm install express@5 pg bcryptjs jsonwebtoken
npm install -D vitest@4 supertest@7 @types/supertest @testcontainers/postgresql testcontainers typescript @types/node @types/express @types/pg @types/bcryptjs @types/jsonwebtoken tsx
```

**为什么分开安装？** Express、pg、bcryptjs、jsonwebtoken是运行时依赖，Vitest、Supertest、Testcontainers是测试时依赖，明确区分 `dependencies` 和 `devDependencies` 有助于生产环境精简安装。

### 3.3 版本检查

```bash
npx vitest --version
npm ls supertest
npm ls testcontainers
```

预期输出：

```
4.1.2
supertest@7.1.3
testcontainers@11.14.0
```

### 3.4 初始化TypeScript配置

```bash
npx tsc --init
```

修改 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "types": ["node"]
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

**为什么这样配置？** `target: "ES2022"` 支持顶层await（Testcontainers需要）；`moduleResolution: "bundler"` 适配现代打包工具；`rootDir` 和 `outDir` 明确源码和编译输出目录。

### 3.5 创建Express应用

创建 `src/app.ts`：

```typescript
import express from 'express'
import { router as userRouter } from './routes/users'
import { router as authRouter } from './routes/auth'
import { authMiddleware } from './middleware/auth'
import { errorHandler } from './middleware/errorHandler'

const app = express()

app.use(express.json())

app.use('/api/auth', authRouter)
app.use('/api/users', authMiddleware, userRouter)

app.use(errorHandler)

export { app }
```

**为什么将app导出而非直接监听端口？** Supertest可以直接使用app实例发送HTTP请求，无需启动真实HTTP服务器，测试更快更稳定。将app与服务器启动分离是测试友好的架构模式。

创建 `src/server.ts`：

```typescript
import { app } from './app'

const PORT = process.env.PORT || 3000

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`)
})
```

### 3.6 创建数据库连接

创建 `src/db.ts`：

```typescript
import { Pool, PoolConfig } from 'pg'

let pool: Pool | null = null

export function getPool(config?: PoolConfig): Pool {
  if (!pool) {
    pool = new Pool(config || {
      host: process.env.DB_HOST || 'localhost',
      port: Number(process.env.DB_PORT) || 5432,
      database: process.env.DB_NAME || 'testdb',
      user: process.env.DB_USER || 'postgres',
      password: process.env.DB_PASSWORD || 'postgres',
    })
  }
  return pool
}

export async function closePool(): Promise<void> {
  if (pool) {
    await pool.end()
    pool = null
  }
}

export async function initSchema(pool: Pool): Promise<void> {
  await pool.query(`
    CREATE TABLE IF NOT EXISTS users (
      id SERIAL PRIMARY KEY,
      username VARCHAR(50) UNIQUE NOT NULL,
      email VARCHAR(100) UNIQUE NOT NULL,
      password_hash VARCHAR(255) NOT NULL,
      role VARCHAR(20) DEFAULT 'user',
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
  `)

  await pool.query(`
    CREATE TABLE IF NOT EXISTS posts (
      id SERIAL PRIMARY KEY,
      title VARCHAR(200) NOT NULL,
      content TEXT NOT NULL,
      user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
  `)
}

export async function cleanTables(pool: Pool): Promise<void> {
  await pool.query('TRUNCATE TABLE posts, users RESTART IDENTITY CASCADE')
}
```

**为什么使用Pool而非Client？** Pool管理连接池，自动分配和回收连接，在高并发测试中性能更好。`cleanTables` 使用 `TRUNCATE ... RESTART IDENTITY CASCADE` 清空数据并重置自增序列，确保测试间数据隔离。

### 3.7 创建认证中间件

创建 `src/middleware/auth.ts`：

```typescript
import { Request, Response, NextFunction } from 'express'
import jwt from 'jsonwebtoken'

const JWT_SECRET = process.env.JWT_SECRET || 'test-secret-key'

export interface AuthRequest extends Request {
  userId?: number
  userRole?: string
}

export function authMiddleware(req: AuthRequest, res: Response, next: NextFunction): void {
  const authHeader = req.headers.authorization

  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    res.status(401).json({ error: '未提供认证令牌' })
    return
  }

  const token = authHeader.split(' ')[1]

  try {
    const decoded = jwt.verify(token, JWT_SECRET) as { userId: number; role: string }
    req.userId = decoded.userId
    req.userRole = decoded.role
    next()
  } catch {
    res.status(401).json({ error: '无效或过期的令牌' })
  }
}

export function generateToken(userId: number, role: string): string {
  return jwt.sign({ userId, role }, JWT_SECRET, { expiresIn: '24h' })
}
```

### 3.8 创建错误处理中间件

创建 `src/middleware/errorHandler.ts`：

```typescript
import { Request, Response, NextFunction } from 'express'

export function errorHandler(err: Error, req: Request, res: Response, next: NextFunction): void {
  console.error(err.stack)

  if (err.name === 'ValidationError') {
    res.status(400).json({ error: err.message })
    return
  }

  if (err.name === 'UnauthorizedError') {
    res.status(401).json({ error: '未授权' })
    return
  }

  res.status(500).json({ error: '服务器内部错误' })
}
```

### 3.9 创建路由

创建 `src/routes/auth.ts`：

```typescript
import { Router, Request, Response } from 'express'
import bcrypt from 'bcryptjs'
import { getPool } from '../db'
import { generateToken } from '../middleware/auth'

export const router = Router()

router.post('/register', async (req: Request, res: Response) => {
  const { username, email, password } = req.body

  if (!username || !email || !password) {
    res.status(400).json({ error: '用户名、邮箱和密码不能为空' })
    return
  }

  try {
    const pool = getPool()
    const existing = await pool.query(
      'SELECT id FROM users WHERE username = $1 OR email = $2',
      [username, email]
    )

    if (existing.rows.length > 0) {
      res.status(409).json({ error: '用户名或邮箱已存在' })
      return
    }

    const passwordHash = await bcrypt.hash(password, 10)
    const result = await pool.query(
      'INSERT INTO users (username, email, password_hash) VALUES ($1, $2, $3) RETURNING id, username, email, role',
      [username, email, passwordHash]
    )

    const user = result.rows[0]
    const token = generateToken(user.id, user.role)

    res.status(201).json({ user: { id: user.id, username: user.username, email: user.email, role: user.role }, token })
  } catch (error) {
    res.status(500).json({ error: '注册失败' })
  }
})

router.post('/login', async (req: Request, res: Response) => {
  const { username, password } = req.body

  if (!username || !password) {
    res.status(400).json({ error: '用户名和密码不能为空' })
    return
  }

  try {
    const pool = getPool()
    const result = await pool.query(
      'SELECT id, username, email, password_hash, role FROM users WHERE username = $1',
      [username]
    )

    if (result.rows.length === 0) {
      res.status(401).json({ error: '用户名或密码错误' })
      return
    }

    const user = result.rows[0]
    const valid = await bcrypt.compare(password, user.password_hash)

    if (!valid) {
      res.status(401).json({ error: '用户名或密码错误' })
      return
    }

    const token = generateToken(user.id, user.role)

    res.json({ user: { id: user.id, username: user.username, email: user.email, role: user.role }, token })
  } catch (error) {
    res.status(500).json({ error: '登录失败' })
  }
})
```

创建 `src/routes/users.ts`：

```typescript
import { Router, Response } from 'express'
import { getPool } from '../db'
import { AuthRequest } from '../middleware/auth'

export const router = Router()

router.get('/', async (req: AuthRequest, res: Response) => {
  try {
    const pool = getPool()
    const result = await pool.query('SELECT id, username, email, role, created_at FROM users ORDER BY id')

    res.json({ users: result.rows })
  } catch (error) {
    res.status(500).json({ error: '获取用户列表失败' })
  }
})

router.get('/:id', async (req: AuthRequest, res: Response) => {
  try {
    const pool = getPool()
    const result = await pool.query(
      'SELECT id, username, email, role, created_at FROM users WHERE id = $1',
      [req.params.id]
    )

    if (result.rows.length === 0) {
      res.status(404).json({ error: '用户不存在' })
      return
    }

    res.json({ user: result.rows[0] })
  } catch (error) {
    res.status(500).json({ error: '获取用户失败' })
  }
})

router.put('/:id', async (req: AuthRequest, res: Response) => {
  const { email } = req.body

  if (!email) {
    res.status(400).json({ error: '邮箱不能为空' })
    return
  }

  try {
    const pool = getPool()
    const result = await pool.query(
      'UPDATE users SET email = $1, updated_at = CURRENT_TIMESTAMP WHERE id = $2 RETURNING id, username, email, role',
      [email, req.params.id]
    )

    if (result.rows.length === 0) {
      res.status(404).json({ error: '用户不存在' })
      return
    }

    res.json({ user: result.rows[0] })
  } catch (error) {
    res.status(500).json({ error: '更新用户失败' })
  }
})

router.delete('/:id', async (req: AuthRequest, res: Response) => {
  try {
    const pool = getPool()
    const result = await pool.query('DELETE FROM users WHERE id = $1 RETURNING id', [req.params.id])

    if (result.rows.length === 0) {
      res.status(404).json({ error: '用户不存在' })
      return
    }

    res.status(204).send()
  } catch (error) {
    res.status(500).json({ error: '删除用户失败' })
  }
})
```

### 3.10 配置Vitest

创建 `vitest.config.ts`：

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    setupFiles: ['./tests/setup.ts'],
    testTimeout: 60-000,
    hookTimeout: 60-000,
    include: ['tests/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      include: ['src/**/*.ts'],
      exclude: ['src/server.ts', 'src/**/*.d.ts'],
      thresholds: {
        branches: 70,
        functions: 70,
        lines: 70,
        statements: 70,
      },
    },
    pool: 'forks',
    poolOptions: {
      forks: {
        singleFork: true,
      },
    },
  },
})
```

**配置项详解：**

| 配置项 | 含义 |
|--------|------|
| `globals` | 启用全局API（describe/it/expect等），无需手动导入 |
| `environment` | 测试运行环境，`node` 适用于后端测试 |
| `setupFiles` | 每个测试文件执行前运行的配置文件 |
| `testTimeout` | 单个测试用例超时时间（毫秒），Testcontainers启动需要较长时间 ⚠️ |
| `hookTimeout` | 生命周期钩子超时时间（毫秒），beforeAll中启动容器需要较长时间 ⚠️ |
| `include` | 测试文件匹配模式 |
| `coverage.provider` | 覆盖率收集引擎，`v8` 使用V8内置覆盖率API，性能优于 `istanbul` |
| `coverage.reporter` | 覆盖率报告格式 |
| `coverage.include` | 纳入覆盖率统计的源码范围 |
| `coverage.exclude` | 排除覆盖率统计的文件 |
| `coverage.thresholds` | 覆盖率阈值，低于此值测试失败 |
| `pool` | 测试隔离策略，`forks` 使用子进程隔离 |
| `poolOptions.forks.singleFork` | 所有测试在同一个子进程中运行，共享Testcontainers容器实例 |

**为什么设置 `singleFork: true`？** Testcontainers启动容器耗时较长（通常5-15秒），如果每个测试文件都启动新进程和新容器，测试速度会极慢。`singleFork` 确保所有测试共享同一个进程和容器实例。

### 3.11 创建Testcontainers全局Setup

创建 `tests/setup.ts`：

```typescript
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from '@testcontainers/postgresql'
import { getPool, initSchema, closePool, cleanTables } from '../src/db'

let container: StartedPostgreSqlContainer

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:18-alpine')
    .withDatabase('testdb')
    .withUsername('postgres')
    .withPassword('postgres')
    .start()

  process.env.DB_HOST = container.getHost()
  process.env.DB_PORT = String(container.getMappedPort(5432))
  process.env.DB_NAME = 'testdb'
  process.env.DB_USER = 'postgres'
  process.env.DB_PASSWORD = 'postgres'

  const pool = getPool()
  await initSchema(pool)
}, 60-000)

afterEach(async () => {
  const pool = getPool()
  await cleanTables(pool)
})

afterAll(async () => {
  await closePool()
  await container.stop()
}, 30-000)
```

**为什么这样配置？** `beforeAll` 中启动PostgreSQL容器并设置环境变量，所有测试共享同一个容器；`afterEach` 清空表数据确保测试间隔离；`afterAll` 关闭连接池并停止容器释放资源。60秒超时是因为Docker镜像拉取和容器启动可能较慢。

### 3.12 创建测试辅助工具

创建 `tests/helpers.ts`：

```typescript
import request from 'supertest'
import { app } from '../src/app'
import { getPool } from '../src/db'
import { generateToken } from '../src/middleware/auth'

export function api() {
  return request(app)
}

export async function createUser(username = 'testuser', email = 'test@example.com', password = 'password123') {
  const pool = getPool()
  const result = await pool.query(
    'INSERT INTO users (username, email, password_hash) VALUES ($1, $2, $3) RETURNING id, username, email, role',
    [username, email, '$2a$10$dummyhashvaluefortestingpurpose']
  )
  return result.rows[0]
}

export function getAuthHeader(userId: number, role = 'user') {
  const token = generateToken(userId, role)
  return { Authorization: `Bearer ${token}` }
}

export async function registerAndLogin(username = 'testuser', email = 'test@example.com', password = 'password123') {
  const res = await api()
    .post('/api/auth/register')
    .send({ username, email, password })

  return {
    token: res.body.token,
    user: res.body.user,
    authHeader: { Authorization: `Bearer ${res.body.token}` },
  }
}
```

**为什么需要辅助函数？** 注册/登录是多数测试的前置条件，抽取为辅助函数避免重复代码。`createUser` 直接插入数据库（跳过bcrypt哈希），用于不需要测试注册流程的场景，速度更快。

### 3.13 添加npm脚本

在 `package.json` 中添加：

```json
{
  "scripts": {
    "dev": "tsx src/server.ts",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:ui": "vitest --ui"
  }
}
```

### 3.14 项目目录结构

```
api-integration-testing-demo/
├── vitest.config.ts
├── tsconfig.json
├── package.json
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── db.ts
│   ├── middleware/
│   │   ├── auth.ts
│   │   └── errorHandler.ts
│   └── routes/
│       ├── auth.ts
│       └── users.ts
└── tests/
    ├── setup.ts
    ├── helpers.ts
    ├── auth.test.ts
    ├── users.test.ts
    ├── middleware.test.ts
    ├── error-handling.test.ts
    └── concurrency.test.ts
```

---

## 四、工具使用详解

### 4.1 Vitest 配置和使用详解

#### 4.1.1 vitest.config.ts 完整配置

已在 [3.10节](#310-配置vitest) 中详细说明，此处补充高级配置要点。

**覆盖率配置：**

```typescript
coverage: {
  provider: 'v8',
  reporter: ['text', 'html', 'lcov'],
  include: ['src/**/*.ts'],
  exclude: ['src/server.ts', 'src/**/*.d.ts'],
  thresholds: {
    branches: 70,
    functions: 70,
    lines: 70,
    statements: 70,
  },
}
```

| 配置项 | 含义 |
|--------|------|
| `provider` | 覆盖率引擎，`v8` 基于V8内置API，`istanbul` 基于代码插桩 |
| `reporter` | 报告格式：`text` 终端输出，`html` 浏览器查看，`lcov` CI集成 |
| `include` | 纳入覆盖率统计的源码范围 |
| `exclude` | 排除覆盖率统计的文件（入口文件、类型声明等） |
| `thresholds` | 覆盖率阈值，未达标时测试命令返回非零退出码 ⚠️ 阈值过高会拖慢开发节奏 |

⚠️ `provider: 'v8'` 需要安装 `@vitest/coverage-v8`，`provider: 'istanbul'` 需要安装 `@vitest/coverage-istanbul`。

```bash
npm install -D @vitest/coverage-v8
```

**测试隔离配置：**

```typescript
pool: 'forks',
poolOptions: {
  forks: {
    singleFork: true,
  },
},
```

| 配置项 | 含义 |
|--------|------|
| `pool: 'forks'` | 使用子进程隔离测试，比 `threads` 更安全（避免原生模块问题） |
| `pool: 'threads'` | 使用线程隔离，速度更快但可能与原生模块不兼容 |
| `singleFork: true` | 所有测试在同一子进程中运行，共享容器实例 |

⚠️ Testcontainers使用Docker API等原生模块，推荐使用 `forks` 模式避免线程安全问题。

#### 4.1.2 测试生命周期

```typescript
describe('用户API', () => {
  beforeAll(async () => {
    // 所有测试前执行一次：初始化数据
  })

  afterAll(async () => {
    // 所有测试后执行一次：清理资源
  })

  beforeEach(async () => {
    // 每个测试前执行：重置状态
  })

  afterEach(async () => {
    // 每个测试后执行：清理临时数据
  })

  it('测试用例', () => {
    // ...
  })
})
```

| 生命周期 | 执行时机 | 典型用途 |
|----------|----------|----------|
| `beforeAll` | describe块内所有测试前执行一次 | 创建共享数据、建立连接 |
| `afterAll` | describe块内所有测试后执行一次 | 关闭连接、释放资源 |
| `beforeEach` | 每个测试前执行 | 重置状态、插入基础数据 |
| `afterEach` | 每个测试后执行 | 清理临时数据、重置mock |

**全局生命周期（setup文件）：**

在 `tests/setup.ts` 中定义的 `beforeAll`/`afterEach`/`afterAll` 对所有测试文件生效，用于管理Testcontainers容器的启动、数据清理和停止。

#### 4.1.3 快照测试

```typescript
import { describe, it, expect } from 'vitest'

describe('API响应快照', () => {
  it('用户列表响应结构匹配快照', async () => {
    const res = await api().get('/api/users').set(authHeader)

    expect(res.body).toMatchSnapshot()
  })

  it('错误响应结构匹配快照', async () => {
    const res = await api().get('/api/users/99999').set(authHeader)

    expect(res.body).toMatchSnapshot()
  })
})
```

⚠️ 快照包含动态数据（如时间戳、自增ID）时需要使用属性匹配器：

```typescript
expect(res.body).toMatchSnapshot({
  created_at: expect.any(String),
  id: expect.any(Number),
})
```

**快照管理命令：**

```bash
npx vitest run --update
```

⚠️ 仅在确认快照变更合理时更新。

#### 4.1.4 与Jest的差异对比

| 特性 | Vitest | Jest |
|------|--------|------|
| 配置文件 | `vitest.config.ts` | `jest.config.ts` |
| ESM支持 | 原生支持 | 需要 `--experimental-vm-modules` ⚠️ |
| 转换器 | 内置esbuild/Vite转换 | 需要ts-jest或babel-jest |
| 覆盖率引擎 | v8/istanbul（可选） | istanbul（内置） |
| 监听模式 | 默认HMR，极快 | 文件变更重跑 |
| 全局API | 需配置 `globals: true` | 默认启用 |
| Mock API | 兼容Jest + `vi` 对象 | `jest` 对象 |
| 快照测试 | 兼容Jest格式 | 原生支持 |
| 测试环境 | node/jsdom/happy-dom | jsdom |
| 配置项名称 | 部分与Jest不同 ⚠️ | 成熟稳定 |

⚠️ Vitest 4.x 相对于 3.x 的破坏性变更：
- 部分配置项重命名（如 `testTimeout` 行为调整）
- 默认池策略变化
- 覆盖率API调整

**Vitest独有的 `vi` 对象：**

```typescript
import { vi } from 'vitest'

vi.fn()
vi.spyOn(obj, 'method')
vi.mock('module')
vi.stubEnv('NODE_ENV', 'test')
vi.useFakeTimers()
vi.setSystemTime(new Date('2026-01-01'))
```

### 4.2 Supertest 使用详解

#### 4.2.1 HTTP断言

```typescript
import request from 'supertest'
import { app } from '../src/app'

describe('HTTP断言', () => {
  it('expect(status) - 状态码断言', async () => {
    const res = await request(app).get('/api/users')
    expect(res.status).toBe(200)
  })

  it('expect(body) - 响应体断言', async () => {
    const res = await request(app).get('/api/users')
    expect(res.body).toHaveProperty('users')
    expect(res.body.users).toBeInstanceOf(Array)
  })

  it('expect(header) - 响应头断言', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({ username: 'test', email: 'test@test.com', password: '123456' })

    expect(res.headers['content-type']).toMatch(/json/)
  })

  it('组合断言', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({ username: 'test', email: 'test@test.com', password: '123456' })

    expect(res.status).toBe(201)
    expect(res.body).toHaveProperty('token')
    expect(res.body.user).toMatchObject({
      username: 'test',
      email: 'test@test.com',
    })
  })
})
```

| 断言方式 | 用途 | 示例 |
|----------|------|------|
| `expect(res.status)` | HTTP状态码 | `toBe(200)`、`toBe(404)` |
| `expect(res.body)` | 响应体（自动解析JSON） | `toHaveProperty('users')` |
| `expect(res.headers)` | 响应头 | `toMatch(/json/)` |
| `expect(res.text)` | 原始响应文本 | `toContain('error')` |
| `expect(res.type)` | 内容类型 | `toBe('application/json')` |

#### 4.2.2 请求方法

```typescript
describe('HTTP请求方法', () => {
  it('GET - 获取资源', async () => {
    const res = await request(app).get('/api/users')
    expect(res.status).toBe(200)
  })

  it('POST - 创建资源', async () => {
    const res = await request(app)
      .post('/api/auth/register')
      .send({ username: 'newuser', email: 'new@test.com', password: '123456' })
    expect(res.status).toBe(201)
  })

  it('PUT - 全量更新资源', async () => {
    const { authHeader } = await registerAndLogin()
    const res = await request(app)
      .put('/api/users/1')
      .set(authHeader)
      .send({ email: 'updated@test.com' })
    expect(res.status).toBe(200)
  })

  it('DELETE - 删除资源', async () => {
    const { authHeader } = await registerAndLogin()
    const res = await request(app)
      .delete('/api/users/1')
      .set(authHeader)
    expect(res.status).toBe(204)
  })

  it('PATCH - 部分更新资源', async () => {
    const res = await request(app)
      .patch('/api/users/1')
      .send({ email: 'patched@test.com' })
    expect(res.status).toBe(200)
  })
})
```

| 方法 | HTTP动词 | 语义 | 典型用途 |
|------|----------|------|----------|
| `.get(path)` | GET | 获取 | 查询资源列表/详情 |
| `.post(path)` | POST | 创建 | 新建资源/提交表单 |
| `.put(path)` | PUT | 全量更新 | 替换整个资源 |
| `.patch(path)` | PATCH | 部分更新 | 修改部分字段 |
| `.delete(path)` | DELETE | 删除 | 删除资源 |

#### 4.2.3 文件上传测试

```typescript
import path from 'path'
import fs from 'fs'

describe('文件上传', () => {
  it('上传单个文件', async () => {
    const filePath = path.join(__dirname, 'fixtures', 'test-avatar.png')
    const res = await request(app)
      .post('/api/upload')
      .attach('avatar', filePath)
    expect(res.status).toBe(200)
  })

  it('上传文件并附带字段', async () => {
    const filePath = path.join(__dirname, 'fixtures', 'test-avatar.png')
    const res = await request(app)
      .post('/api/upload')
      .field('description', '用户头像')
      .attach('avatar', filePath)
    expect(res.status).toBe(200)
  })

  it('上传多个文件', async () => {
    const file1 = path.join(__dirname, 'fixtures', 'file1.png')
    const file2 = path.join(__dirname, 'fixtures', 'file2.png')
    const res = await request(app)
      .post('/api/upload/multiple')
      .attach('files', file1)
      .attach('files', file2)
    expect(res.status).toBe(200)
  })
})
```

| 方法 | 用途 |
|------|------|
| `.attach(field, file)` | 上传文件，field为表单字段名 |
| `.field(name, value)` | 添加表单字段（与attach配合使用） |

#### 4.2.4 Cookie和认证

```typescript
describe('Cookie和认证', () => {
  it('发送Bearer Token', async () => {
    const { authHeader } = await registerAndLogin()
    const res = await request(app)
      .get('/api/users')
      .set(authHeader)
    expect(res.status).toBe(200)
  })

  it('手动设置Cookie', async () => {
    const res = await request(app)
      .get('/api/users')
      .set('Cookie', ['sessionId=abc123; token=xyz789'])
    expect(res.status).toBe(200)
  })

  it('读取响应Cookie', async () => {
    const loginRes = await request(app)
      .post('/api/auth/login')
      .send({ username: 'testuser', password: '123456' })

    const cookies = loginRes.headers['set-cookie']

    const res = await request(app)
      .get('/api/users')
      .set('Cookie', cookies)
    expect(res.status).toBe(200)
  })

  it('无Token访问受保护端点返回401', async () => {
    const res = await request(app).get('/api/users')
    expect(res.status).toBe(401)
  })

  it('无效Token返回401', async () => {
    const res = await request(app)
      .get('/api/users')
      .set('Authorization', 'Bearer invalid-token')
    expect(res.status).toBe(401)
  })
})
```

#### 4.2.5 超时设置

```typescript
describe('超时设置', () => {
  it('设置请求超时', async () => {
    const res = await request(app)
      .get('/api/slow-endpoint')
      .timeout({ deadline: 5000 })
    expect(res.status).toBe(200)
  })

  it('Vitest测试级别超时', async () => {
    const res = await request(app).get('/api/users')
    expect(res.status).toBe(200)
  }, 10-000)
})
```

| 超时方式 | 作用范围 | 用途 |
|----------|----------|------|
| `.timeout({ deadline: ms })` | 单个HTTP请求 | 控制Supertest请求超时 |
| `it('...', fn, ms)` | 单个测试用例 | 控制Vitest测试超时 |
| `vitest.config.ts` 中 `testTimeout` | 全局所有测试 | 全局默认超时 ⚠️ |

⚠️ Testcontainers场景下全局超时建议设为60秒，因为首次启动需要拉取Docker镜像。

### 4.3 Testcontainers 使用详解

#### 4.3.1 数据库容器

**PostgreSQLContainer（专用容器）：**

```typescript
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from '@testcontainers/postgresql'

let container: StartedPostgreSqlContainer

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:18-alpine')
    .withDatabase('testdb')
    .withUsername('postgres')
    .withPassword('postgres')
    .start()
})

afterAll(async () => {
  await container.stop()
})
```

| 方法 | 含义 |
|------|------|
| `new PostgreSqlContainer(image)` | 创建容器实例，指定Docker镜像 |
| `.withDatabase(name)` | 设置数据库名 |
| `.withUsername(user)` | 设置用户名 |
| `.withPassword(pass)` | 设置密码 |
| `.start()` | 启动容器，返回 `StartedPostgreSqlContainer` |
| `.stop()` | 停止并删除容器 |

**GenericContainer（通用容器）：**

```typescript
import { GenericContainer, type StartedTestContainer } from 'testcontainers'

let container: StartedTestContainer

beforeAll(async () => {
  container = await new GenericContainer('redis:7-alpine')
    .withExposedPorts(6379)
    .start()
})

afterAll(async () => {
  await container.stop()
})
```

| 方法 | 含义 |
|------|------|
| `new GenericContainer(image)` | 创建通用容器实例 |
| `.withExposedPorts(...ports)` | 暴露容器端口 |
| `.withEnvironment(env)` | 设置环境变量 |
| `.withCommand(cmd)` | 覆盖默认启动命令 |
| `.withWaitStrategy(strategy)` | 设置就绪等待策略 |

**PostgreSQLContainer vs GenericContainer：**

| 特性 | PostgreSQLContainer | GenericContainer |
|------|---------------------|------------------|
| 专用方法 | ✅ withDatabase/withUsername/withPassword | ❌ 需手动配置 |
| 连接信息 | ✅ getHost/getPort/getConnectionString | ❌ 需手动获取 |
| 就绪检测 | ✅ 自动等待数据库就绪 | ❌ 需手动配置等待策略 |
| 推荐场景 | PostgreSQL数据库 | 其他服务（Redis、Kafka等） |

#### 4.3.2 容器生命周期管理

```typescript
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from '@testcontainers/postgresql'

let container: StartedPostgreSqlContainer

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:18-alpine')
    .withDatabase('testdb')
    .withUsername('postgres')
    .withPassword('postgres')
    .start()

  console.log(`PostgreSQL started at ${container.getHost()}:${container.getMappedPort(5432)}`)
})

afterAll(async () => {
  await container.stop()
  console.log('PostgreSQL container stopped')
})
```

| 生命周期阶段 | 操作 | 说明 |
|-------------|------|------|
| 启动 | `container.start()` | 拉取镜像（首次）、创建容器、等待就绪 |
| 使用 | `container.getHost()` / `container.getMappedPort()` | 获取连接信息 |
| 停止 | `container.stop()` | 停止容器、删除容器、清理资源 |

⚠️ `container.stop()` 会删除容器及其中所有数据，确保测试环境干净。

**容器复用（加速重复测试）：**

```typescript
import { PostgreSqlContainer } from '@testcontainers/postgresql'

const container = await new PostgreSqlContainer('postgres:18-alpine')
  .withReuse()
  .start()
```

⚠️ `withReuse()` 使容器在测试结束后不被删除，下次运行时复用。需要在Docker Desktop中启用Testcontainers的Reuse模式。此功能可显著加速重复测试运行，但需要手动清理容器。

#### 4.3.3 端口映射和连接

```typescript
const container = await new PostgreSqlContainer('postgres:18-alpine').start()

const host = container.getHost()
const port = container.getMappedPort(5432)
const connectionString = container.getConnectionUri()

const pool = new Pool({
  host,
  port,
  database: 'testdb',
  user: 'postgres',
  password: 'postgres',
})
```

| 方法 | 返回值 | 说明 |
|------|--------|------|
| `container.getHost()` | `string` | 容器宿主机地址（通常为 `localhost`） |
| `container.getMappedPort(5432)` | `number` | 容器内部端口映射到宿主机的随机端口 |
| `container.getConnectionUri()` | `string` | 完整的数据库连接URI |

**为什么使用随机端口？** Docker将容器内部端口（5432）映射到宿主机的随机可用端口，避免端口冲突。`getMappedPort(5432)` 返回映射后的宿主机端口。

#### 4.3.4 与Vitest集成（全局setup/teardown）

**方式一：setup文件（推荐）**

已在 [3.11节](#311-创建testcontainers全局setup) 中实现。在 `vitest.config.ts` 的 `setupFiles` 中指定，对所有测试文件生效。

**方式二：全局setup/teardown文件**

创建 `tests/globalSetup.ts`：

```typescript
import { PostgreSqlContainer, type StartedPostgreSqlContainer } from '@testcontainers/postgresql'

let container: StartedPostgreSqlContainer

export default async function setup() {
  container = await new PostgreSqlContainer('postgres:18-alpine')
    .withDatabase('testdb')
    .withUsername('postgres')
    .withPassword('postgres')
    .start()

  process.env.DB_HOST = container.getHost()
  process.env.DB_PORT = String(container.getMappedPort(5432))
  process.env.DB_NAME = 'testdb'
  process.env.DB_USER = 'postgres'
  process.env.DB_PASSWORD = 'postgres'

  return async () => {
    await container.stop()
  }
}
```

在 `vitest.config.ts` 中配置：

```typescript
export default defineConfig({
  test: {
    globalSetup: ['./tests/globalSetup.ts'],
  },
})
```

| 方式 | 优点 | 缺点 |
|------|------|------|
| setupFiles | 可访问测试上下文，支持beforeEach/afterEach | 每个测试文件都会执行（需配合singleFork） |
| globalSetup | 仅执行一次，更高效 | 无法访问测试上下文，不支持afterEach |

⚠️ 推荐使用setupFiles方式，因为需要在 `afterEach` 中清理表数据。

---

## 五、测试场景覆盖

### 5.1 API端点测试（CRUD操作）

创建 `tests/users.test.ts`：

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { api, registerAndLogin, createUser } from './helpers'

describe('用户CRUD端点', () => {
  let authHeader: { Authorization: string }

  beforeEach(async () => {
    const result = await registerAndLogin()
    authHeader = result.authHeader
  })

  describe('GET /api/users', () => {
    it('返回用户列表', async () => {
      const res = await api().get('/api/users').set(authHeader)

      expect(res.status).toBe(200)
      expect(res.body).toHaveProperty('users')
      expect(res.body.users).toBeInstanceOf(Array)
    })

    it('未认证返回401', async () => {
      const res = await api().get('/api/users')

      expect(res.status).toBe(401)
    })
  })

  describe('GET /api/users/:id', () => {
    it('返回指定用户', async () => {
      const res = await api().get('/api/users/1').set(authHeader)

      expect(res.status).toBe(200)
      expect(res.body.user).toHaveProperty('id', 1)
      expect(res.body.user).toHaveProperty('username')
      expect(res.body.user).toHaveProperty('email')
    })

    it('用户不存在返回404', async () => {
      const res = await api().get('/api/users/99999').set(authHeader)

      expect(res.status).toBe(404)
      expect(res.body).toHaveProperty('error')
    })
  })

  describe('PUT /api/users/:id', () => {
    it('更新用户邮箱', async () => {
      const res = await api()
        .put('/api/users/1')
        .set(authHeader)
        .send({ email: 'updated@test.com' })

      expect(res.status).toBe(200)
      expect(res.body.user.email).toBe('updated@test.com')
    })

    it('邮箱为空返回400', async () => {
      const res = await api()
        .put('/api/users/1')
        .set(authHeader)
        .send({})

      expect(res.status).toBe(400)
    })

    it('用户不存在返回404', async () => {
      const res = await api()
        .put('/api/users/99999')
        .set(authHeader)
        .send({ email: 'test@test.com' })

      expect(res.status).toBe(404)
    })
  })

  describe('DELETE /api/users/:id', () => {
    it('删除用户返回204', async () => {
      const user = await createUser('deleteuser', 'delete@test.com')
      const res = await api()
        .delete(`/api/users/${user.id}`)
        .set(authHeader)

      expect(res.status).toBe(204)
    })

    it('用户不存在返回404', async () => {
      const res = await api()
        .delete('/api/users/99999')
        .set(authHeader)

      expect(res.status).toBe(404)
    })
  })
})
```

### 5.2 数据库集成测试（真实数据库容器）

创建 `tests/database.test.ts`：

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { getPool, initSchema, cleanTables, closePool } from '../src/db'
import { registerAndLogin, api } from './helpers'

describe('数据库集成测试', () => {
  let authHeader: { Authorization: string }

  beforeEach(async () => {
    const result = await registerAndLogin()
    authHeader = result.authHeader
  })

  it('数据持久化：注册后可以查询到用户', async () => {
    const registerRes = await api()
      .post('/api/auth/register')
      .send({ username: 'persistuser', email: 'persist@test.com', password: '123456' })

    expect(registerRes.status).toBe(201)

    const listRes = await api().get('/api/users').set(authHeader)
    const users = listRes.body.users
    const found = users.some((u: { username: string }) => u.username === 'persistuser')

    expect(found).toBe(true)
  })

  it('唯一约束：重复用户名注册返回409', async () => {
    await api()
      .post('/api/auth/register')
      .send({ username: 'dupuser', email: 'dup1@test.com', password: '123456' })

    const res = await api()
      .post('/api/auth/register')
      .send({ username: 'dupuser', email: 'dup2@test.com', password: '123456' })

    expect(res.status).toBe(409)
  })

  it('唯一约束：重复邮箱注册返回409', async () => {
    await api()
      .post('/api/auth/register')
      .send({ username: 'user1', email: 'same@test.com', password: '123456' })

    const res = await api()
      .post('/api/auth/register')
      .send({ username: 'user2', email: 'same@test.com', password: '123456' })

    expect(res.status).toBe(409)
  })

  it('级联删除：删除用户后关联数据清除', async () => {
    const pool = getPool()
    const userResult = await pool.query(
      'INSERT INTO users (username, email, password_hash) VALUES ($1, $2, $3) RETURNING id',
      ['cascadeuser', 'cascade@test.com', 'hash']
    )
    const userId = userResult.rows[0].id

    await pool.query(
      'INSERT INTO posts (title, content, user_id) VALUES ($1, $2, $3)',
      ['测试文章', '文章内容', userId]
    )

    await pool.query('DELETE FROM users WHERE id = $1', [userId])

    const posts = await pool.query('SELECT * FROM posts WHERE user_id = $1', [userId])
    expect(posts.rows.length).toBe(0)
  })

  it('参数化查询防止SQL注入', async () => {
    const res = await api()
      .get('/api/users/1; DROP TABLE users;--')
      .set(authHeader)

    expect(res.status).toBe(404)

    const pool = getPool()
    const result = await pool.query('SELECT COUNT(*) FROM users')
    expect(Number(result.rows[0].count)).toBeGreaterThan(0)
  })
})
```

### 5.3 认证中间件测试

创建 `tests/middleware.test.ts`：

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { api, registerAndLogin, createUser, getAuthHeader } from './helpers'
import jwt from 'jsonwebtoken'

describe('认证中间件', () => {
  let authHeader: { Authorization: string }

  beforeEach(async () => {
    const result = await registerAndLogin()
    authHeader = result.authHeader
  })

  it('有效Token可以访问受保护端点', async () => {
    const res = await api().get('/api/users').set(authHeader)

    expect(res.status).toBe(200)
  })

  it('无Token返回401', async () => {
    const res = await api().get('/api/users')

    expect(res.status).toBe(401)
    expect(res.body.error).toBe('未提供认证令牌')
  })

  it('无效Token格式返回401', async () => {
    const res = await api()
      .get('/api/users')
      .set('Authorization', 'InvalidFormat token123')

    expect(res.status).toBe(401)
  })

  it('过期Token返回401', async () => {
    const expiredToken = jwt.sign(
      { userId: 1, role: 'user' },
      process.env.JWT_SECRET || 'test-secret-key',
      { expiresIn: '-1s' }
    )

    const res = await api()
      .get('/api/users')
      .set('Authorization', `Bearer ${expiredToken}`)

    expect(res.status).toBe(401)
    expect(res.body.error).toBe('无效或过期的令牌')
  })

  it('伪造Token返回401', async () => {
    const fakeToken = jwt.sign(
      { userId: 1, role: 'admin' },
      'wrong-secret-key',
      { expiresIn: '1h' }
    )

    const res = await api()
      .get('/api/users')
      .set('Authorization', `Bearer ${fakeToken}`)

    expect(res.status).toBe(401)
  })

  it('注册和登录流程完整验证', async () => {
    const registerRes = await api()
      .post('/api/auth/register')
      .send({ username: 'flowuser', email: 'flow@test.com', password: '123456' })

    expect(registerRes.status).toBe(201)
    expect(registerRes.body).toHaveProperty('token')
    expect(registerRes.body.user.username).toBe('flowuser')

    const loginRes = await api()
      .post('/api/auth/login')
      .send({ username: 'flowuser', password: '123456' })

    expect(loginRes.status).toBe(200)
    expect(loginRes.body).toHaveProperty('token')
    expect(loginRes.body.user.username).toBe('flowuser')
  })

  it('登录失败：错误密码', async () => {
    await api()
      .post('/api/auth/register')
      .send({ username: 'loginuser', email: 'login@test.com', password: '123456' })

    const res = await api()
      .post('/api/auth/login')
      .send({ username: 'loginuser', password: 'wrongpassword' })

    expect(res.status).toBe(401)
    expect(res.body.error).toBe('用户名或密码错误')
  })

  it('登录失败：不存在的用户', async () => {
    const res = await api()
      .post('/api/auth/login')
      .send({ username: 'nonexistent', password: '123456' })

    expect(res.status).toBe(401)
  })
})
```

### 5.4 错误处理测试

创建 `tests/error-handling.test.ts`：

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { api, registerAndLogin } from './helpers'

describe('错误处理', () => {
  let authHeader: { Authorization: string }

  beforeEach(async () => {
    const result = await registerAndLogin()
    authHeader = result.authHeader
  })

  it('400 - 请求参数缺失', async () => {
    const res = await api()
      .post('/api/auth/register')
      .send({ username: 'test' })

    expect(res.status).toBe(400)
    expect(res.body).toHaveProperty('error')
  })

  it('401 - 未认证访问', async () => {
    const res = await api().get('/api/users')

    expect(res.status).toBe(401)
  })

  it('404 - 资源不存在', async () => {
    const res = await api()
      .get('/api/users/99999')
      .set(authHeader)

    expect(res.status).toBe(404)
    expect(res.body).toHaveProperty('error')
  })

  it('409 - 资源冲突', async () => {
    await api()
      .post('/api/auth/register')
      .send({ username: 'conflictuser', email: 'conflict@test.com', password: '123456' })

    const res = await api()
      .post('/api/auth/register')
      .send({ username: 'conflictuser', email: 'conflict2@test.com', password: '123456' })

    expect(res.status).toBe(409)
  })

  it('请求体非JSON格式', async () => {
    const res = await api()
      .post('/api/auth/register')
      .set('Content-Type', 'text/plain')
      .send('not json')

    expect(res.status).toBeGreaterThanOrEqual(400)
  })

  it('响应格式一致性：错误响应包含error字段', async () => {
    const testCases = [
      { method: 'get', path: '/api/users', expectedStatus: 401 },
      { method: 'get', path: '/api/users/99999', expectedStatus: 404 },
    ]

    for (const tc of testCases) {
      const res = await api()[tc.method](tc.path)
      expect(res.status).toBe(tc.expectedStatus)
      expect(res.body).toHaveProperty('error')
      expect(typeof res.body.error).toBe('string')
    }
  })
})
```

### 5.5 并发测试

创建 `tests/concurrency.test.ts`：

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { api, registerAndLogin, createUser } from './helpers'

describe('并发测试', () => {
  let authHeader: { Authorization: string }

  beforeEach(async () => {
    const result = await registerAndLogin()
    authHeader = result.authHeader
  })

  it('并发注册不同用户全部成功', async () => {
    const promises = Array.from({ length: 5 }, (_, i) =>
      api()
        .post('/api/auth/register')
        .send({
          username: `concurrent${i}`,
          email: `concurrent${i}@test.com`,
          password: '123456',
        })
    )

    const results = await Promise.all(promises)
    const successCount = results.filter((r) => r.status === 201).length

    expect(successCount).toBe(5)
  })

  it('并发注册相同用户名仅一个成功', async () => {
    const promises = Array.from({ length: 5 }, () =>
      api()
        .post('/api/auth/register')
        .send({
          username: 'sameuser',
          email: 'sameuser@test.com',
          password: '123456',
        })
    )

    const results = await Promise.all(promises)
    const successCount = results.filter((r) => r.status === 201).length
    const conflictCount = results.filter((r) => r.status === 409).length

    expect(successCount).toBe(1)
    expect(conflictCount).toBe(4)
  })

  it('并发读取用户列表数据一致', async () => {
    for (let i = 0; i < 10; i++) {
      await createUser(`reader${i}`, `reader${i}@test.com`)
    }

    const promises = Array.from({ length: 10 }, () =>
      api().get('/api/users').set(authHeader)
    )

    const results = await Promise.all(promises)

    results.forEach((res) => {
      expect(res.status).toBe(200)
      expect(res.body.users.length).toBeGreaterThanOrEqual(10)
    })

    const firstCount = results[0].body.users.length
    results.forEach((res) => {
      expect(res.body.users.length).toBe(firstCount)
    })
  })

  it('并发更新同一用户不丢失数据', async () => {
    const user = await createUser('updateuser', 'update@test.com')

    const promises = Array.from({ length: 5 }, (_, i) =>
      api()
        .put(`/api/users/${user.id}`)
        .set(authHeader)
        .send({ email: `updated${i}@test.com` })
    )

    const results = await Promise.all(promises)
    const successCount = results.filter((r) => r.status === 200).length

    expect(successCount).toBe(5)
  })
})
```

---

## 六、运行与验证

### 6.1 运行全部测试

```bash
npm test
```

### 6.2 运行特定测试文件

```bash
npx vitest run tests/auth.test.ts
npx vitest run --testNamePattern="认证中间件"
```

### 6.3 监听模式

```bash
npm run test:watch
```

监听模式下，文件变更时自动重新运行相关测试。

### 6.4 生成覆盖率报告

```bash
npm run test:coverage
```

覆盖率报告输出到 `coverage/` 目录，打开 `coverage/index.html` 查看HTML报告。

### 6.5 UI模式

```bash
npm run test:ui
```

⚠️ 需要安装 `@vitest/ui`：

```bash
npm install -D @vitest/ui
```

### 6.6 验证清单

| 检查项 | 命令 | 预期结果 |
|--------|------|----------|
| Vitest版本 | `npx vitest --version` | 4.1.2 |
| Docker运行 | `docker info` | 无错误 |
| 全部测试通过 | `npm test` | 所有测试绿色 |
| 覆盖率达标 | `npm run test:coverage` | 各项≥70% |
| 容器清理 | `docker ps` | 测试结束后无残留容器 |

---

## 七、常见问题

### 7.1 Vitest 4.x 与 3.x 的破坏性变更

**问题**：从Vitest 3.x升级到4.x后配置报错。

**原因**：Vitest 4.x有以下破坏性变更：
- 部分配置项重命名 ⚠️
- 默认测试池策略变化
- 覆盖率API调整
- 类型定义变化

**解决**：参考 [Vitest 迁移指南](https://vitest.dev/guide/migration.html) 逐项检查配置。

### 7.2 Testcontainers启动超时

**问题**：`Error: Timed out waiting for container to start`。

**原因**：
- Docker未运行
- 首次拉取PostgreSQL镜像耗时过长
- 网络问题导致镜像拉取失败

**解决**：
- 确认Docker Desktop正在运行：`docker info`
- 提前拉取镜像：`docker pull postgres:18-alpine`
- 增加超时时间：`testTimeout: 120-000`
- 配置Docker镜像加速器

### 7.3 端口冲突

**问题**：`Error: bind: address already in use`。

**原因**：本地已运行PostgreSQL服务占用5432端口。

**解决**：Testcontainers使用随机端口映射，不应与本地服务冲突。如果仍有问题，检查是否有残留容器：

```bash
docker ps -a
docker rm -f $(docker ps -aq -f name=testcontainers)
```

### 7.4 测试间数据污染

**问题**：前一个测试的数据影响后一个测试的结果。

**原因**：`afterEach` 中的 `cleanTables` 未正确执行，或测试绕过了数据清理。

**解决**：
- 确认 `tests/setup.ts` 中的 `afterEach` 正确清空表
- 检查 `cleanTables` 中的表名和级联关系是否正确
- 使用 `TRUNCATE ... RESTART IDENTITY CASCADE` 重置自增序列

### 7.5 Supertest请求挂起

**问题**：测试请求一直不返回，最终超时。

**原因**：
- Express路由未调用 `next()` 或未发送响应
- 异步路由处理函数缺少 `await`
- Express 5.x的异步错误处理行为变化 ⚠️

**解决**：
- 确认每个路由都调用了 `res.json()` 或 `res.send()`
- 确认异步操作使用 `await`
- Express 5.x中异步路由函数抛出错误会自动传递给错误处理中间件

### 7.6 Docker资源不足

**问题**：`Error: no space left on device`。

**原因**：Docker磁盘空间不足，残留镜像和容器占用空间。

**解决**：

```bash
docker system prune -a
docker volume prune
```

⚠️ 清理操作会删除所有未使用的镜像和容器，请确认不影响其他项目。

### 7.7 Windows下Testcontainers连接问题

**问题**：Windows上Testcontainers无法连接Docker。

**原因**：Docker Desktop的WSL2后端配置问题。

**解决**：
- 确认Docker Desktop使用WSL2后端（Settings → General → Use the WSL 2 based engine）
- 确认WSL2已安装：`wsl --status`
- 重启Docker Desktop

---

## 八、学习要点总结

### 8.1 核心知识点

| 技术点 | 本案例中的使用 | 关键要点 |
|--------|---------------|----------|
| Vitest配置 | vitest.config.ts | globals、testTimeout、pool策略、覆盖率 |
| Vitest生命周期 | beforeAll/afterEach/afterAll | 容器启动、数据清理、资源释放 |
| Vitest快照 | toMatchSnapshot | API响应结构验证 |
| Supertest HTTP断言 | expect(status/body/headers) | 状态码、响应体、响应头验证 |
| Supertest请求方法 | get/post/put/delete/patch | 覆盖完整CRUD操作 |
| Supertest认证 | .set('Authorization', ...) | Bearer Token和Cookie测试 |
| Testcontainers容器 | PostgreSQLContainer | 真实数据库容器，非模拟 |
| Testcontainers生命周期 | start/stop | 容器启动、连接获取、清理 |
| Testcontainers端口映射 | getHost/getMappedPort | 随机端口避免冲突 |
| 数据库集成 | pg Pool | 参数化查询、唯一约束、级联删除 |
| 认证测试 | JWT签发/验证 | Token有效性、过期、伪造 |
| 并发测试 | Promise.all | 并发注册、读取一致性 |

### 8.2 集成测试最佳实践

1. **使用真实数据库而非模拟**：Testcontainers提供真实的PostgreSQL实例，能发现SQL语法错误、约束冲突、连接池问题等模拟无法发现的问题
2. **测试间数据隔离**：每个测试后清空表数据，确保测试独立、可重复、无顺序依赖
3. **共享容器实例**：容器启动耗时较长，所有测试共享同一个容器，通过数据清理而非重启容器实现隔离
4. **测试行为而非实现**：通过HTTP请求验证API行为，不直接调用内部函数
5. **覆盖错误路径**：不仅测试成功场景，还要测试参数缺失、认证失败、资源冲突、资源不存在等错误场景
6. **并发安全验证**：使用 `Promise.all` 模拟并发请求，验证唯一约束和数据一致性
7. **超时配置合理**：Testcontainers场景需要较长超时，但单个测试不应依赖超时来"通过"
8. **辅助函数抽取**：注册/登录/创建用户等重复操作抽取为辅助函数，减少测试代码重复

### 8.3 官方文档索引

| 工具 | 文档链接 |
|------|----------|
| Vitest | [vitest.dev/guide](https://vitest.dev/guide/) |
| Vitest配置 | [vitest.dev/config](https://vitest.dev/config/) |
| Vitest API | [vitest.dev/api](https://vitest.dev/api/) |
| Supertest | [github.com/ladjs/supertest#readme](https://github.com/ladjs/supertest#readme) |
| Testcontainers | [testcontainers.com](https://testcontainers.com/) |
| Testcontainers PostgreSQL | [testcontainers.com/modules/postgresql](https://testcontainers.com/modules/postgresql/) |
| Express | [expressjs.com/en/guide/routing](https://expressjs.com/en/guide/routing.html) |
| Express 5.x迁移 | [expressjs.com/en/guide/migrating-5](https://expressjs.com/en/guide/migrating-5.html) |
| PostgreSQL | [postgresql.org/docs](https://www.postgresql.org/docs/) |
| node-postgres | [node-postgres.com/docs](https://node-postgres.com/docs) |
| jsonwebtoken | [github.com/auth0/node-jsonwebtoken#readme](https://github.com/auth0/node-jsonwebtoken#readme) |
| bcryptjs | [github.com/dcodeIO/bcrypt.js#readme](https://github.com/dcodeIO/bcrypt.js#readme) |


---

[← 上一篇](./01-React组件测试.md) | [返回目录](../README.md) | [下一篇 →](./03-测试保障实战案例.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
