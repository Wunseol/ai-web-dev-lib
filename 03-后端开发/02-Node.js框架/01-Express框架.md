# Express框架学习文档

> **Express框架**：Node.js最主流Web框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Express

Express是Node.js最流行的Web框架，提供简洁灵活的API来构建Web应用和API服务。

### 1.2 版本信息

| 版本 | 状态 | 说明 |
|------|------|------|
| Express 5.2.1 | Current | 最新版本，需Node.js 18+ |
| Express 4.x | Maintenance | 维护中版本 |

> ⚠️ **Express 5.x 重要变更**：部分API已废弃，详见[迁移指南](https://expressjs.com/en/guide/migrating-5.html)。

---

## 二、安装与创建项目

### 2.1 安装

```bash
npm install express
```

### 2.2 最简服务器

```javascript
import express from 'express'

const app = express()
const PORT = 3000

app.get('/', (req, res) => {
  res.json({ message: 'Hello Express!' })
})

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`)
})
```

---

## 三、路由系统

### 3.1 基本路由

```javascript
app.get('/users', (req, res) => { res.json(users) })
app.post('/users', (req, res) => { res.status(201).json(newUser) })
app.put('/users/:id', (req, res) => { res.json(updatedUser) })
app.delete('/users/:id', (req, res) => { res.status(204).send() })
```

### 3.2 路由参数

```javascript
app.get('/users/:id', (req, res) => {
  const { id } = req.params
  res.json({ id })
})

app.get('/search', (req, res) => {
  const { q, page = '1' } = req.query
  res.json({ query: q, page })
})
```

### 3.3 Router模块化

```javascript
import { Router } from 'express'

const router = Router()

router.get('/', (req, res) => { res.json({ list: [] }) })
router.post('/', (req, res) => { res.status(201).json({}) })
router.get('/:id', (req, res) => { res.json({ id: req.params.id }) })

export default router
```

```javascript
import usersRouter from './routes/users'
app.use('/api/users', usersRouter)
```

---

## 四、中间件

### 4.1 内置中间件

```javascript
app.use(express.json())
app.use(express.urlencoded({ extended: true }))
app.use(express.static('public'))
```

### 4.2 自定义中间件

```javascript
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url} - ${new Date().toISOString()}`)
  next()
}

app.use(logger)
```

### 4.3 常用第三方中间件

```bash
npm install cors helmet morgan compression
```

```javascript
import cors from 'cors'
import helmet from 'helmet'
import morgan from 'morgan'
import compression from 'compression'

app.use(cors())
app.use(helmet())
app.use(morgan('combined'))
app.use(compression())
```

---

## 五、错误处理

```javascript
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(err.status || 500).json({
    error: {
      message: err.message,
      status: err.status || 500,
    },
  })
})
```

---

## 六、学习路径

```
1. 创建基本服务器 → 2. 学习路由 → 3. 使用中间件
→ 4. 模块化路由 → 5. 错误处理 → 6. 实战项目
```

---

## 七、学习资源

| 资源 | 链接 |
|------|------|
| Express官网 | https://expressjs.com/ |
| Express 5.x API | https://expressjs.com/en/5x/api.html |
| Express中文 | https://www.expressjs.com.cn/ |

---

---

[返回目录](../README.md) | [下一篇 →](02-NestJS框架.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
