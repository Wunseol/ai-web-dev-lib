# API测试学习文档

> **API接口功能与性能测试**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是API测试

API测试是验证API接口功能和性能的测试方法，确保接口按照预期工作。

### 1.2 测试类型

| 类型 | 说明 | 工具 |
|------|------|------|
| 功能测试 | 验证接口返回是否正确 | Postman、Supertest |
| 自动化测试 | 批量执行测试用例 | Newman、Postman CLI |
| Mock服务 | 模拟API响应 | Postman Mock、MSW |
| 性能测试 | 接口性能和负载测试 | JMeter、k6 |

---

## 二、REST API测试

### 2.1 GET请求测试

```javascript
const res = await fetch('https://api.example.com/users')
const data = await res.json()
console.log(res.status, data)
```

### 2.2 POST请求测试

```javascript
const res = await fetch('https://api.example.com/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: '张三', email: 'zhangsan@example.com' }),
})
```

### 2.3 Supertest（Node.js）

```javascript
import request from 'supertest'
import app from './app'

describe('User API', () => {
  it('GET /users should return list', async () => {
    const res = await request(app).get('/users')
    expect(res.status).toBe(200)
    expect(Array.isArray(res.body)).toBe(true)
  })

  it('POST /users should create user', async () => {
    const res = await request(app)
      .post('/users')
      .send({ name: '张三', email: 'test@example.com' })
    expect(res.status).toBe(201)
  })
})
```

---

## 三、自动化测试

### 3.1 Newman CLI

```bash
npm install -g newman

newman run collection.json -e environment.json
```

### 3.2 Postman CLI

```bash
postman login --with-api-key YOUR_API_KEY
postman collection run collection.json
```

---

## 四、Mock服务

### 4.1 Postman Mock

1. 创建Mock服务器
2. 添加Mock响应
3. 使用Mock URL进行测试

### 4.2 MSW Mock

```javascript
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([{ id: 1, name: '张三' }])
  }),
]
```

---

## 五、学习路径

```
1. 手动API测试 → 2. 编写测试脚本 → 3. 自动化测试
→ 4. Mock服务 → 5. 集成到CI/CD
```

---

## 六、学习资源

| 资源 | 链接 |
|------|------|
| Postman文档 | https://learning.postman.com/ |
| Supertest | https://github.com/visionmedia/supertest |
| Newman | https://github.com/postmanlabs/newman |


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./03-E2E测试.md) | [返回目录](../README.md) | [下一篇 →](./05-移动端测试.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
