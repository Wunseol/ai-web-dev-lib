# Web安全基础

> **常见Web攻击防护**

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[OWASP](https://owasp.org/)

Web安全基础是保护Web应用免受常见攻击的技术知识。

---

## 一、是什么

Web安全是指保护Web应用免受各种网络攻击的技术和方法。

### 应用场景

| 场景 | 说明 |
|------|------|
| 网站防护 | 防止网站被攻击 |
| 用户数据保护 | 保护用户隐私数据 |
| API安全 | 保护API接口安全 |
| 后台安全 | 保护管理系统安全 |

---

## 二、XSS攻击防护

### 2.1 攻击原理

XSS（Cross-Site Scripting）跨站脚本攻击，攻击者在网页中注入恶意脚本。

**攻击类型**：

| 类型 | 说明 | 示例 |
|------|------|------|
| 反射型 | URL参数直接输出 | `?name=<script>alert(1)</script>` |
| 存储型 | 恶意代码存储在数据库 | 评论、留言板 |
| DOM型 | 前端JavaScript动态渲染 | `location.hash` |

### 2.2 防护方法

**1. 输出编码（最重要）**

```javascript
// Node.js - 使用escape-html库
import escape from 'escape-html';

app.get('/search', (req, res) => {
  const keyword = req.query.q;
  // 编码后输出
  res.send(`<p>搜索: ${escape(keyword)}</p>`);
});

// React自动转义
function Search({ keyword }) {
  return <p>搜索: {keyword}</p>;  // 自动转义
}

// Vue自动转义
<template>
  <p>搜索: {{ keyword }}</p>  <!-- 自动转义 -->
</template>
```

**2. 内容安全策略（CSP）**

```javascript
// Express设置CSP
app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' https://cdn.example.com; style-src 'self' 'unsafe-inline'"
  );
  next();
});

// HTML meta标签
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'">
```

**3. 输入验证**

```javascript
// 白名单验证
function sanitizeInput(input) {
  // 只允许字母、数字、中文
  return input.replace(/[^a-zA-Z0-9\u4e00-\u9fa5]/g, '');
}

// 使用validator库
import validator from 'validator';

const cleanInput = validator.escape(userInput);
```

---

## 三、CSRF攻击防护

### 3.1 攻击原理

CSRF（Cross-Site Request Forgery）跨站请求伪造，攻击者诱导用户在已登录状态下执行非预期操作。

### 3.2 防护方法

**1. CSRF Token**

```javascript
// Express + csurf
import csurf from 'csurf';

const csrfProtection = csurf({ cookie: true });

// 生成Token
app.get('/form', csrfProtection, (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});

// 验证Token
app.post('/submit', csrfProtection, (req, res) => {
  res.send('提交成功');
});

// 前端表单
<form action="/submit" method="POST">
  <input type="hidden" name="_csrf" value="{{csrfToken}}">
  <button type="submit">提交</button>
</form>
```

**2. SameSite Cookie**

```javascript
// Express设置SameSite
app.use(session({
  secret: 'secret',
  cookie: {
    httpOnly: true,
    secure: true,        // HTTPS
    sameSite: 'strict'   // 或 'lax'
  }
}));
```

**3. 验证Referer**

```javascript
app.post('/api/action', (req, res) => {
  const referer = req.get('Referer');
  if (!referer || !referer.startsWith('https://example.com')) {
    return res.status(403).json({ error: 'Invalid referer' });
  }
  // 处理请求
});
```

---

## 四、SQL注入防护

### 4.1 攻击原理

SQL注入是通过用户输入构造恶意SQL语句的攻击方式。

```sql
-- 恶意输入
username: ' OR '1'='1' --
password: anything

-- 生成的SQL
SELECT * FROM users WHERE username = '' OR '1'='1' --' AND password = 'anything'
-- 这会返回所有用户
```

### 4.2 防护方法

**1. 参数化查询（最重要）**

```javascript
// Node.js + mysql2
import mysql from 'mysql2/promise';

const connection = await mysql.createConnection(config);

// 安全 - 参数化查询
const [rows] = await connection.execute(
  'SELECT * FROM users WHERE username = ? AND password = ?',
  [username, password]
);

// 危险 - 字符串拼接（不要这样做！）
// const [rows] = await connection.execute(
//   `SELECT * FROM users WHERE username = '${username}'`
// );
```

**2. 使用ORM**

```javascript
// Prisma
const user = await prisma.user.findFirst({
  where: {
    username: username,
    password: password
  }
});

// TypeORM
const user = await userRepository.findOne({
  where: { username, password }
});

// Sequelize
const user = await User.findOne({
  where: { username, password }
});
```

**3. 输入验证**

```javascript
import Joi from 'joi';

const schema = Joi.object({
  username: Joi.string().alphanum().min(3).max(30).required(),
  password: Joi.string().pattern(/^[a-zA-Z0-9]{8,30}$/).required()
});

const { error, value } = schema.validate(req.body);
if (error) {
  return res.status(400).json({ error: error.details[0].message });
}
```

---

## 五、文件上传安全

### 5.1 防护方法

```javascript
import multer from 'multer';
import path from 'path';

// 配置上传
const storage = multer.diskStorage({
  destination: './uploads/',
  filename: (req, file, cb) => {
    // 重命名文件
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
    cb(null, uniqueSuffix + path.extname(file.originalname));
  }
});

const upload = multer({
  storage: storage,
  limits: {
    fileSize: 5 * 1024 * 1024  // 5MB限制
  },
  fileFilter: (req, file, cb) => {
    // 白名单验证
    const allowedTypes = /jpeg|jpg|png|gif/;
    const extname = allowedTypes.test(path.extname(file.originalname).toLowerCase());
    const mimetype = allowedTypes.test(file.mimetype);

    if (extname && mimetype) {
      return cb(null, true);
    }
    cb(new Error('只允许图片文件'));
  }
});

app.post('/upload', upload.single('file'), (req, res) => {
  res.json({ file: req.file });
});
```

---

## 六、安全响应头

```javascript
// Express - helmet
import helmet from 'helmet';

app.use(helmet());

// 或单独设置
app.use((req, res, next) => {
  // 防止点击劫持
  res.setHeader('X-Frame-Options', 'DENY');
  // 防止MIME类型嗅探
  res.setHeader('X-Content-Type-Options', 'nosniff');
  // XSS保护
  res.setHeader('X-XSS-Protection', '1; mode=block');
  // HSTS
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  next();
});
```

---

## 七、学习路径

```
XSS防护 → CSRF防护 → SQL注入防护 → 文件上传安全 → 安全响应头
```

### 7.1 XSS防护（3天）

**学习内容**：
- XSS攻击原理和类型
- 输出编码方法
- CSP配置

**实践项目**：实现XSS防护

### 7.2 CSRF防护（2天）

**学习内容**：
- CSRF攻击原理
- Token验证
- SameSite Cookie

**实践项目**：实现CSRF防护

### 7.3 SQL注入防护（3天）

**学习内容**：
- SQL注入原理
- 参数化查询
- ORM使用

**实践项目**：实现安全的数据库操作

---

## 八、学习资源

- [OWASP](https://owasp.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [Web安全学习](https://web.dev/learn/)
- [PortSwigger Web Security](https://portswigger.net/web-security)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[返回目录](../README.md) | [下一篇 →](./02-API安全.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
