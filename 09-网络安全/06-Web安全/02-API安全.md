# API安全学习文档

> **API接口安全防护**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是API安全

API安全是保护API接口免受攻击的技术措施，包括认证、授权、速率限制、输入验证等。

### 1.2 OWASP API Security Top 10

| 风险 | 说明 |
|------|------|
| API1 | 对象级别授权失效 |
| API2 | 认证失效 |
| API3 | 对象属性级别授权失效 |
| API4 | 资源消耗不受限 |
| API5 | 功能级别授权失效 |
| API6 | 不可限制地访问数据流 |
| API7 | 服务端请求伪造 |
| API8 | 安全配置错误 |
| API9 | 库存管理不当 |
| API10 | 不安全的API消费 |

---

## 二、API认证

### 2.1 API Key

```javascript
app.use((req, res, next) => {
  const apiKey = req.headers['x-api-key']
  if (!apiKey || apiKey !== process.env.API_KEY) {
    return res.status(401).json({ error: 'Invalid API key' })
  }
  next()
})
```

### 2.2 JWT认证

```javascript
import jwt from 'jsonwebtoken'

function authMiddleware(req, res, next) {
  const token = req.headers.authorization?.replace('Bearer ', '')
  if (!token) return res.status(401).json({ error: 'No token' })
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET)
    req.user = decoded
    next()
  } catch {
    res.status(401).json({ error: 'Invalid token' })
  }
}
```

---

## 三、速率限制

```javascript
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: '请求过于频繁，请稍后再试',
})

app.use('/api/', limiter)
```

---

## 四、输入验证

```javascript
import { z } from 'zod'

const UserSchema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
  age: z.number().int().min(0).max(150).optional(),
})

app.post('/users', (req, res) => {
  const result = UserSchema.safeParse(req.body)
  if (!result.success) {
    return res.status(400).json({ errors: result.error.errors })
  }
})
```

---

## 五、API网关

| 网关 | 说明 |
|------|------|
| Kong | 开源API网关 |
| APISIX | Apache API网关 |
| Nginx | 反向代理网关 |

---

## 六、安全最佳实践

| 实践 | 说明 |
|------|------|
| HTTPS强制 | 所有API使用HTTPS |
| 认证授权 | 每个接口验证权限 |
| 输入验证 | 验证所有输入参数 |
| 速率限制 | 防止暴力攻击 |
| 日志审计 | 记录所有API访问 |
| 版本管理 | API版本控制 |

---

## 七、学习资源

| 资源 | 链接 |
|------|------|
| OWASP API Security | https://owasp.org/www-project-api-security/ |
| API安全最佳实践 | https://apisecurity.io/ |


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./01-Web安全基础.md) | [返回目录](../README.md) | [下一篇 →](./03-数据加密.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
