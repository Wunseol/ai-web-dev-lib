# 案例：OAuth2.0第三方登录

> **OAuth2.0 + Passport.js + Express 5.x 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

实现一个完整的OAuth2.0第三方登录系统，支持GitHub和Google账户登录，涵盖授权码模式全流程、Passport.js策略配置、Session管理和安全加固。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| OAuth2.0 | RFC 6749 | 授权框架 | [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) | 标准 |
| Passport.js | 0.6.x | 认证中间件 | [passportjs.org](http://www.passportjs.org/) | 稳定维护 |
| passport-github2 | 0.1.12 | GitHub OAuth策略 | [GitHub](https://github.com/cfsghost/passport-github2) | 稳定维护 |
| passport-google-oauth20 | 2.0.0 | Google OAuth2.0策略 | [GitHub](https://github.com/jaredhanson/passport-google-oauth2) | 稳定维护 |
| Express | 5.x | Web框架 | [expressjs.com](https://expressjs.com/) | 稳定维护 |
| express-session | 1.18.x | Session中间件 | [GitHub](https://github.com/expressjs/session) | 稳定维护 |
| Node.js | ≥20.x | 运行时 | [nodejs.org](https://nodejs.org/) | LTS |

> ⚠️ **版本注意**：Passport.js 0.6.x 与 0.5.x 在策略注册方式上有差异，请确认使用 0.6.x 版本。passport-github2 和 passport-google-oauth20 的 API 可能随上游 OAuth 提供方变更而调整。

---

## 二、OAuth2.0流程详解

### 2.1 授权码模式（Authorization Code Grant）

授权码模式是OAuth2.0中最安全、最常用的模式，适用于有后端服务器的Web应用。

**完整流程图：**

```
┌──────────┐                         ┌──────────┐                         ┌──────────────┐
│          │                         │          │                         │              │
│  用户    │                         │  客户端  │                         │  授权服务器  │
│ (浏览器) │                         │ (后端)   │                         │ (GitHub等)   │
│          │                         │          │                         │              │
└────┬─────┘                         └────┬─────┘                         └──────┬───────┘
     │                                    │                                    │
     │  1. 点击"GitHub登录"               │                                    │
     │ ─────────────────────────────────>│                                    │
     │                                    │                                    │
     │  2. 302重定向到授权服务器           │                                    │
     │ <─────────────────────────────────│                                    │
     │                                    │                                    │
     │  3. 用户在授权服务器登录并授权       │                                    │
     │ ─────────────────────────────────────────────────────────────────────>│
     │                                    │                                    │
     │  4. 授权服务器返回授权码(code)       │                                    │
     │ <─────────────────────────────────────────────────────────────────────│
     │                                    │                                    │
     │  5. 携带code重定向到回调URL         │                                    │
     │ ─────────────────────────────────>│                                    │
     │                                    │                                    │
     │                                    │  6. 用code换取access_token          │
     │                                    │ ─────────────────────────────────>│
     │                                    │                                    │
     │                                    │  7. 返回access_token               │
     │                                    │ <─────────────────────────────────│
     │                                    │                                    │
     │                                    │  8. 用access_token获取用户信息      │
     │                                    │ ─────────────────────────────────>│
     │                                    │                                    │
     │                                    │  9. 返回用户信息                    │
     │                                    │ <─────────────────────────────────│
     │                                    │                                    │
     │  10. 创建本地Session，登录成功      │                                    │
     │ <─────────────────────────────────│                                    │
     │                                    │                                    │
```

**流程说明：**

| 步骤 | 说明 | 关键参数 |
|------|------|----------|
| 1 | 用户点击登录按钮 | - |
| 2 | 后端构造授权URL并重定向 | `response_type=code`, `client_id`, `redirect_uri`, `scope`, `state` |
| 3 | 用户在授权方页面完成认证和授权 | - |
| 4-5 | 授权方重定向回回调URL，携带授权码 | `code`, `state` |
| 6 | 后端用授权码向授权方换取令牌 | `grant_type=authorization_code`, `code`, `client_id`, `client_secret`, `redirect_uri` |
| 7 | 授权方返回访问令牌 | `access_token`, `token_type`, `expires_in`, `refresh_token` |
| 8-9 | 后端用令牌访问资源服务器获取用户信息 | `Authorization: Bearer <access_token>` |
| 10 | 后端创建本地Session完成登录 | - |

**为什么使用授权码模式？**

授权码模式通过后端服务器交换令牌，`client_secret` 不会暴露给浏览器，是最安全的OAuth2.0模式。授权码只使用一次且有效期极短，即使被截获也无法重复使用。

### 2.2 PKCE扩展（Proof Key for Code Exchange）

PKCE是授权码模式的增强扩展（RFC 7636），专为公共客户端（如SPA、移动应用）设计，防止授权码截击攻击。

```
客户端                                                授权服务器
  │                                                      │
  │  1. 生成 code_verifier (随机字符串)                    │
  │  2. 计算 code_challenge = BASE64URL(SHA256(verifier)) │
  │                                                      │
  │  3. 授权请求 (携带 code_challenge + code_challenge_method)  │
  │ ────────────────────────────────────────────────────>│
  │                                                      │
  │  4. 返回授权码 (授权服务器存储 code_challenge)          │
  │ <────────────────────────────────────────────────────│
  │                                                      │
  │  5. 令牌请求 (携带 code_verifier)                     │
  │ ────────────────────────────────────────────────────>│
  │                                                      │
  │  6. 服务器验证 SHA256(code_verifier) == code_challenge │
  │     返回 access_token                                 │
  │ <────────────────────────────────────────────────────│
  │                                                      │
```

**PKCE关键参数：**

| 参数 | 说明 |
|------|------|
| `code_verifier` | 客户端生成的随机字符串，长度43-128字符，字符集 `[A-Z] / [a-z] / [0-9] / - / . / _ / ~` |
| `code_challenge` | `BASE64URL(SHA256(code_verifier))` 的结果 |
| `code_challenge_method` | 固定为 `S256`（不推荐使用 `plain`） |

> ⚠️ **PKCE注意**：Google OAuth2.0 自2019年起要求所有原生应用使用PKCE。GitHub OAuth App 目前对Web应用不强制PKCE，但推荐使用。

### 2.3 隐式模式（Implicit Grant）——已不推荐

```
┌──────────┐                    ┌──────────────┐
│  浏览器  │                    │  授权服务器   │
└────┬─────┘                    └──────┬───────┘
     │                                 │
     │  1. 授权请求 (response_type=token) │
     │ ───────────────────────────────>│
     │                                 │
     │  2. 重定向，token在URL片段中返回   │
     │ <───────────────────────────────│
     │                                 │
```

**不推荐原因：**

- Access Token 直接暴露在URL片段中，容易被截获
- 无法刷新令牌
- 无法对客户端进行身份验证
- OAuth 2.1 草案已移除此模式

**替代方案：** 使用授权码模式 + PKCE。

### 2.4 客户端凭证模式（Client Credentials）

```
客户端                         授权服务器
  │                               │
  │  POST /token                  │
  │  grant_type=client_credentials│
  │  client_id + client_secret    │
  │ ─────────────────────────────>│
  │                               │
  │  返回 access_token            │
  │ <─────────────────────────────│
  │                               │
```

**适用场景：** 服务器对服务器（M2M）通信，无用户参与。不适用于第三方登录场景。

### 2.5 刷新令牌（Refresh Token）

| 特性 | Access Token | Refresh Token |
|------|-------------|---------------|
| 有效期 | 短（通常1-2小时） | 长（通常30-90天） |
| 用途 | 访问资源 | 获取新的Access Token |
| 存储 | 内存/Session | 安全存储（HttpOnly Cookie或加密存储） |
| 可撤销 | 通常不可撤销 | 可在授权方撤销 |

**刷新流程：**

```
客户端                                授权服务器
  │                                      │
  │  POST /token                         │
  │  grant_type=refresh_token            │
  │  refresh_token=<token>               │
  │ ────────────────────────────────────>│
  │                                      │
  │  返回新的 access_token               │
  │  (可能返回新的 refresh_token)         │
  │ <────────────────────────────────────│
  │                                      │
```

> ⚠️ **刷新令牌注意**：Google OAuth2.0 在用户撤销权限或长期未使用时会失效刷新令牌。GitHub 不提供刷新令牌，Access Token 默认不过期。

---

## 三、环境准备

### 3.1 Node.js安装验证

```bash
node --version
# 期望输出: v20.x.x 或更高

npm --version
# 期望输出: 10.x.x 或更高
```

**为什么要求Node.js ≥20？** Node.js 20是当前LTS版本，提供长期安全更新支持，且包含最新的V8引擎优化和安全补丁。

### 3.2 GitHub OAuth App注册

1. 登录 [GitHub](https://github.com/)
2. 进入 **Settings** → **Developer settings** → **OAuth Apps** → **New OAuth App**
3. 填写应用信息：

| 字段 | 填写内容 | 说明 |
|------|----------|------|
| Application name | `oauth-demo` | 应用名称 |
| Homepage URL | `http://localhost:3000` | 开发环境使用localhost |
| Authorization callback URL | `http://localhost:3000/auth/github/callback` | 回调地址 |

4. 点击 **Register application**
5. 记录 **Client ID**
6. 点击 **Generate a new client secret**，记录 **Client Secret**

> ⚠️ **Client Secret安全**：Client Secret 只在生成时显示一次，务必安全保存。如果泄露，立即重新生成。生产环境必须通过环境变量注入，绝不硬编码。

### 3.3 Google OAuth Client注册

1. 访问 [Google Cloud Console](https://console.cloud.google.com/)
2. 创建新项目或选择已有项目
3. 进入 **APIs & Services** → **Credentials** → **Create Credentials** → **OAuth client ID**
4. 如果首次创建，需先配置 **OAuth consent screen**：
   - User Type: External
   - 填写应用名称、邮箱等必要信息
   - 添加测试用户（开发阶段）
5. 创建OAuth客户端：

| 字段 | 填写内容 |
|------|----------|
| Application type | Web application |
| Name | `oauth-demo` |
| Authorized JavaScript origins | `http://localhost:3000` |
| Authorized redirect URIs | `http://localhost:3000/auth/google/callback` |

6. 记录 **Client ID** 和 **Client Secret**

> ⚠️ **Google OAuth注意**：Google的OAuth consent screen配置可能随政策更新变化。发布状态为"Testing"时，仅添加的测试用户可使用。生产环境需提交Google审核。

---

## 四、从零搭建

### 4.1 初始化项目

```bash
mkdir oauth-demo
cd oauth-demo
npm init -y
```

**为什么使用 `npm init -y`？** 快速生成默认的 `package.json`，后续手动修改即可。

### 4.2 安装依赖

```bash
npm install express@5 express-session passport@0.6 passport-github2 passport-google-oauth20 dotenv
npm install -D nodemon
```

**各依赖作用：**

| 依赖 | 作用 |
|------|------|
| `express@5` | Web框架，5.x版本支持异步错误处理 |
| `express-session` | Session管理中间件 |
| `passport@0.6` | 认证中间件核心 |
| `passport-github2` | GitHub OAuth2.0策略 |
| `passport-google-oauth20` | Google OAuth2.0策略 |
| `dotenv` | 环境变量管理 |
| `nodemon` | 开发热重载 |

### 4.3 项目结构

```
oauth-demo/
├── .env
├── package.json
├── app.js
├── config/
│   └── passport.js
├── routes/
│   └── auth.js
├── middleware/
│   └── auth.js
└── views/
    ├── login.html
    └── profile.html
```

### 4.4 创建环境变量文件

创建 `.env` 文件：

```
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_google_client_secret
SESSION_SECRET=your_random_secret_at_least_32-chars
PORT=3000
```

**为什么使用 `.env` 文件？** 将敏感配置与代码分离，避免密钥泄露到版本控制系统。`.env` 文件必须添加到 `.gitignore`。

创建 `.gitignore` 文件：

```
node_modules/
.env
```

### 4.5 配置Passport策略

创建 `config/passport.js`：

```javascript
const passport = require('passport')
const GitHubStrategy = require('passport-github2').Strategy
const GoogleStrategy = require('passport-google-oauth20').Strategy

const users = []

passport.serializeUser((user, done) => {
  done(null, user.id)
})

passport.deserializeUser((id, done) => {
  const user = users.find(u => u.id === id)
  done(null, user || null)
})

passport.use(new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: 'http://localhost:3000/auth/github/callback',
}, (accessToken, refreshToken, profile, done) => {
  let user = users.find(u => u.provider === 'github' && u.providerId === profile.id)
  if (!user) {
    user = {
      id: `github-${profile.id}`,
      provider: 'github',
      providerId: profile.id,
      displayName: profile.displayName || profile.username,
      email: profile.emails?.[0]?.value,
      avatar: profile.photos?.[0]?.value,
      accessToken,
    }
    users.push(user)
  } else {
    user.accessToken = accessToken
  }
  return done(null, user)
}))

passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: 'http://localhost:3000/auth/google/callback',
}, (accessToken, refreshToken, profile, done) => {
  let user = users.find(u => u.provider === 'google' && u.providerId === profile.id)
  if (!user) {
    user = {
      id: `google-${profile.id}`,
      provider: 'google',
      providerId: profile.id,
      displayName: profile.displayName,
      email: profile.emails?.[0]?.value,
      avatar: profile.photos?.[0]?.value,
      accessToken,
    }
    users.push(user)
  } else {
    user.accessToken = accessToken
  }
  return done(null, user)
}))

module.exports = { passport, users }
```

**为什么需要序列化和反序列化？**

- `serializeUser`：将用户对象序列化为一个标识（通常为用户ID），存储到Session中。这样Session只存储轻量标识，而非完整用户对象。
- `deserializeUser`：每次请求时，从Session中取出标识，还原为完整用户对象挂载到 `req.user`。

**为什么使用内存数组存储？** 这是演示用简化方案。生产环境应使用数据库（如PostgreSQL、MongoDB），并确保用户可关联多个第三方账号。

### 4.6 创建认证中间件

创建 `middleware/auth.js`：

```javascript
function isAuthenticated(req, res, next) {
  if (req.isAuthenticated()) {
    return next()
  }
  res.redirect('/login')
}

function attachUser(req, res, next) {
  res.locals.user = req.user || null
  next()
}

module.exports = { isAuthenticated, attachUser }
```

**为什么拆分两个中间件？**

- `isAuthenticated`：强制要求登录，未登录重定向到登录页
- `attachUser`：可选地将用户信息注入模板变量，不强制登录

### 4.7 创建认证路由

创建 `routes/auth.js`：

```javascript
const { Router } = require('express')
const passport = require('passport')
const { isAuthenticated } = require('../middleware/auth')

const router = Router()

router.get('/github', passport.authenticate('github', { scope: ['user:email'] }))

router.get('/github/callback',
  passport.authenticate('github', { failureRedirect: '/login' }),
  (req, res) => {
    res.redirect('/profile')
  }
)

router.get('/google', passport.authenticate('google', { scope: ['profile', 'email'] }))

router.get('/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  (req, res) => {
    res.redirect('/profile')
  }
)

router.post('/logout', (req, res, next) => {
  req.logout((err) => {
    if (err) return next(err)
    req.session.destroy(() => {
      res.clearCookie('connect.sid')
      res.redirect('/login')
    })
  })
})

module.exports = router
```

**为什么GitHub scope用 `user:email`？** GitHub默认只返回公开信息，`user:email` 允许读取用户邮箱（包括私有邮箱），这是识别用户的关键信息。

**为什么Google scope用 `profile` 和 `email`？** Google OAuth2.0需要明确声明所需的权限范围。`profile` 获取基本信息，`email` 获取邮箱地址。

**为什么登出要 `req.session.destroy()`？** 仅调用 `req.logout()` 只清除Passport的Session数据，Session本身仍存在。`destroy()` 彻底销毁Session，防止Session Fixation攻击。

### 4.8 创建页面视图

创建 `views/login.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>登录</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; background: #f5f5f5; }
    .login-card { background: white; padding: 40px; border-radius: 12px; box-shadow: 0 2px 12px rgba(0,0,0,0.1); width: 360px; }
    h1 { text-align: center; margin-bottom: 32px; color: #333; font-size: 24px; }
    .btn { display: block; width: 100%; padding: 12px; border: none; border-radius: 8px; font-size: 16px; cursor: pointer; text-decoration: none; text-align: center; margin-bottom: 12px; transition: opacity 0.2s; }
    .btn:hover { opacity: 0.85; }
    .btn-github { background: #24292e; color: white; }
    .btn-google { background: #4285f4; color: white; }
    .divider { text-align: center; color: #999; margin: 16px 0; font-size: 14px; }
  </style>
</head>
<body>
  <div class="login-card">
    <h1>第三方登录</h1>
    <a href="/auth/github" class="btn btn-github">GitHub 登录</a>
    <div class="divider">— 或 —</div>
    <a href="/auth/google" class="btn btn-google">Google 登录</a>
  </div>
</body>
</html>
```

创建 `views/profile.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>用户信息</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; background: #f5f5f5; }
    .profile-card { background: white; padding: 40px; border-radius: 12px; box-shadow: 0 2px 12px rgba(0,0,0,0.1); width: 400px; }
    .avatar { width: 80px; height: 80px; border-radius: 50%; display: block; margin: 0 auto 16px; }
    h1 { text-align: center; margin-bottom: 8px; color: #333; }
    .provider { text-align: center; color: #666; margin-bottom: 24px; font-size: 14px; }
    .info-row { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid #eee; }
    .info-label { color: #666; font-size: 14px; }
    .info-value { color: #333; font-size: 14px; }
    .btn-logout { display: block; width: 100%; padding: 12px; border: none; border-radius: 8px; font-size: 16px; cursor: pointer; background: #dc3545; color: white; margin-top: 24px; transition: opacity 0.2s; }
    .btn-logout:hover { opacity: 0.85; }
  </style>
</head>
<body>
  <div class="profile-card">
    <img class="avatar" src="{{avatar}}" alt="avatar">
    <h1>{{displayName}}</h1>
    <p class="provider">通过 {{provider}} 登录</p>
    <div class="info-row">
      <span class="info-label">邮箱</span>
      <span class="info-value">{{email}}</span>
    </div>
    <div class="info-row">
      <span class="info-label">用户ID</span>
      <span class="info-value">{{id}}</span>
    </div>
    <form action="/auth/logout" method="POST">
      <button type="submit" class="btn-logout">退出登录</button>
    </form>
  </div>
</body>
</html>
```

### 4.9 创建主应用入口

创建 `app.js`：

```javascript
require('dotenv').config()

const express = require('express')
const session = require('express-session')
const { passport } = require('./config/passport')
const { isAuthenticated, attachUser } = require('./middleware/auth')
const authRouter = require('./routes/auth')
const fs = require('fs')
const path = require('path')

const app = express()

app.use(express.urlencoded({ extended: true }))

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 24 * 60 * 60 * 1000,
  },
}))

app.use(passport.initialize())
app.use(passport.session())

app.use(attachUser)

app.use('/auth', authRouter)

app.get('/login', (req, res) => {
  if (req.isAuthenticated()) return res.redirect('/profile')
  const html = fs.readFileSync(path.join(__dirname, 'views', 'login.html'), 'utf-8')
  res.type('html').send(html)
})

app.get('/profile', isAuthenticated, (req, res) => {
  const html = fs.readFileSync(path.join(__dirname, 'views', 'profile.html'), 'utf-8')
  const rendered = html
    .replace('{{avatar}}', req.user.avatar || '')
    .replace('{{displayName}}', req.user.displayName || '未知用户')
    .replace('{{provider}}', req.user.provider || '')
    .replace('{{email}}', req.user.email || '未提供')
    .replace('{{id}}', req.user.id || '')
  res.type('html').send(rendered)
})

app.get('/', (req, res) => {
  res.redirect(req.isAuthenticated() ? '/profile' : '/login')
})

app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).send('服务器内部错误')
})

const PORT = process.env.PORT || 3000
app.listen(PORT, () => {
  console.log(`服务器运行在 http://localhost:${PORT}`)
})
```

**为什么 `passport.initialize()` 和 `passport.session()` 必须在路由之前？**

- `passport.initialize()` 初始化Passport，必须在任何认证路由之前调用
- `passport.session()` 使用Session持久化登录状态，必须在 `passport.initialize()` 之后调用
- 顺序：`session` → `passport.initialize()` → `passport.session()` → 路由

**为什么 `resave: false` 和 `saveUninitialized: false`？**

- `resave: false`：Session未修改时不重新保存，减少存储写入
- `saveUninitialized: false`：未登录的请求不创建Session，减少存储占用

### 4.10 配置启动脚本

修改 `package.json` 中的 `scripts`：

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

---

## 五、工具使用详解

### 5.1 Passport.js核心概念

| 概念 | 说明 | 文档链接 |
|------|------|----------|
| Strategy | 认证策略，定义如何验证用户 | [Strategies](http://www.passportjs.org/packages/) |
| serializeUser | 将用户对象序列化为Session标识 | [Configure](http://www.passportjs.org/docs/configure/) |
| deserializeUser | 从Session标识还原用户对象 | [Configure](http://www.passportjs.org/docs/configure/) |
| authenticate | 路由级认证中间件 | [Authenticate](http://www.passportjs.org/docs/authenticate/) |
| isAuthenticated | 检查用户是否已认证的请求方法 | [Authorize](http://www.passportjs.org/docs/authorize/) |

### 5.2 GitHub策略配置详解

```javascript
new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: 'http://localhost:3000/auth/github/callback',
  scope: ['user:email'],
}, verifyCallback)
```

| 参数 | 说明 |
|------|------|
| `clientID` | GitHub OAuth App的Client ID |
| `clientSecret` | GitHub OAuth App的Client Secret |
| `callbackURL` | 必须与GitHub OAuth App中配置的回调URL完全一致 |
| `scope` | 请求的权限范围，`user:email` 允许读取用户邮箱 |

**GitHub可用scope：**

| Scope | 权限 |
|-------|------|
| `user` | 读取用户个人资料 |
| `user:email` | 读取用户邮箱 |
| `user:follow` | 关注/取消关注用户 |
| `repo` | 完整仓库访问 |
| `public_repo` | 公开仓库访问 |

> ⚠️ **GitHub Scope变更**：GitHub的权限范围可能随API版本更新调整，参考 [GitHub OAuth Scopes](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)。

### 5.3 Google策略配置详解

```javascript
new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: 'http://localhost:3000/auth/google/callback',
  scope: ['profile', 'email'],
}, verifyCallback)
```

| 参数 | 说明 |
|------|------|
| `clientID` | Google OAuth Client ID |
| `clientSecret` | Google OAuth Client Secret |
| `callbackURL` | 必须与Google Cloud Console中配置的回调URL完全一致 |
| `scope` | 请求的权限范围 |

**Google常用scope：**

| Scope | 权限 | 文档 |
|-------|------|------|
| `profile` | 基本个人资料 | [OpenID Connect](https://developers.google.com/identity/protocols/oauth2/openid-connect) |
| `email` | 邮箱地址 | [OpenID Connect](https://developers.google.com/identity/protocols/oauth2/openid-connect) |
| `openid` | OpenID Connect标识 | [OpenID Connect](https://developers.google.com/identity/protocols/oauth2/openid-connect) |

> ⚠️ **Google API变更**：Google OAuth2.0 API和权限策略可能随时更新，参考 [Google Identity](https://developers.google.com/identity)。

### 5.4 序列化与反序列化

```javascript
passport.serializeUser((user, done) => {
  done(null, user.id)
})

passport.deserializeUser((id, done) => {
  const user = users.find(u => u.id === id)
  done(null, user || null)
})
```

**工作原理：**

1. 用户认证成功后，`serializeUser` 将 `user.id` 存入Session的 `passport.user` 字段
2. 后续请求中，`passport.session()` 中间件从Session取出 `id`，调用 `deserializeUser` 还原用户对象
3. 还原的用户对象挂载到 `req.user`，供后续中间件和路由使用

**为什么序列化只存ID？** Session存储应尽量轻量。存完整用户对象不仅浪费存储空间，还可能导致Session中的数据与数据库不同步。

### 5.5 路由配置详解

**发起认证：**

```javascript
router.get('/github', passport.authenticate('github', { scope: ['user:email'] }))
```

Passport拦截请求，自动重定向到GitHub授权页面。`scope` 参数可在此处动态指定。

**处理回调：**

```javascript
router.get('/github/callback',
  passport.authenticate('github', { failureRedirect: '/login' }),
  (req, res) => {
    res.redirect('/profile')
  }
)
```

`passport.authenticate` 作为路由中间件，自动处理授权码交换和用户信息获取。认证失败重定向到 `/login`，成功进入下一个处理函数。

**登出：**

```javascript
router.post('/logout', (req, res, next) => {
  req.logout((err) => {
    if (err) return next(err)
    req.session.destroy(() => {
      res.clearCookie('connect.sid')
      res.redirect('/login')
    })
  })
})
```

> ⚠️ **Express 5.x变化**：`req.logout()` 在Passport 0.6中需要回调函数，不再支持同步调用。

### 5.6 isAuthenticated中间件

```javascript
function isAuthenticated(req, res, next) {
  if (req.isAuthenticated()) {
    return next()
  }
  res.redirect('/login')
}
```

`req.isAuthenticated()` 是Passport注入到请求对象上的方法，检查Session中是否存在已认证的用户。适用于保护需要登录才能访问的路由。

### 5.7 多策略组合

当应用同时支持GitHub和Google登录时，需要处理同一用户使用不同方式登录的账号关联问题：

```javascript
function findOrCreateUser(provider, profile) {
  let user = users.find(u => u.email && u.email === profile.emails?.[0]?.value)
  if (user) {
    if (!user[`${provider}Id`]) {
      user[`${provider}Id`] = profile.id
      user[`${provider}Token`] = profile.accessToken
    }
    return user
  }
  user = {
    id: `${provider}-${profile.id}`,
    email: profile.emails?.[0]?.value,
    displayName: profile.displayName,
    avatar: profile.photos?.[0]?.value,
    [`${provider}Id`]: profile.id,
  }
  users.push(user)
  return user
}
```

**账号关联策略：**

| 策略 | 优点 | 缺点 |
|------|------|------|
| 邮箱关联 | 用户体验好，自动合并 | 邮箱可能不唯一或未提供 |
| 手动关联 | 用户可控 | 流程复杂 |
| 独立账号 | 实现简单 | 用户数据分散 |

---

## 六、Session管理和安全配置

### 6.1 express-session配置详解

```javascript
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 24 * 60 * 60 * 1000,
  },
}))
```

| 参数 | 值 | 说明 |
|------|-----|------|
| `secret` | 环境变量 | 用于签名Session ID，必须足够长且随机（≥32字符） |
| `resave` | `false` | Session未修改时不重新保存到存储 |
| `saveUninitialized` | `false` | 未初始化的Session不保存，减少存储 |
| `cookie.httpOnly` | `true` | 禁止JavaScript访问Cookie，防XSS |
| `cookie.secure` | 生产环境 `true` | 仅HTTPS传输Cookie |
| `cookie.sameSite` | `'lax'` | 防CSRF，允许顶级导航携带Cookie |
| `cookie.maxAge` | `86400000` | Cookie有效期24小时 |

**为什么 `sameSite` 用 `lax` 而不是 `strict`？**

- `strict`：任何跨站请求都不携带Cookie，包括从外部链接点击进入
- `lax`：顶级导航（GET请求）携带Cookie，子请求（POST、iframe等）不携带
- OAuth回调是跨站重定向，`strict` 会导致回调时Session丢失

### 6.2 Session存储方案对比

| 方案 | 适用场景 | 优点 | 缺点 |
|------|----------|------|------|
| 内存（默认） | 开发环境 | 零配置、快速 | 重启丢失、不可扩展、内存泄漏风险 |
| Redis | 生产环境首选 | 高性能、支持过期、可扩展 | 需要Redis服务 |
| 数据库 | 需要持久化 | 数据持久、可查询 | 性能低于Redis |

**Redis存储配置示例：**

```bash
npm install connect-redis
```

```javascript
const RedisStore = require('connect-redis').default
const { createClient } = require('redis')

const redisClient = createClient({
  url: process.env.REDIS_URL || 'redis://localhost:6379',
})
redisClient.connect().catch(console.error)

app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 24 * 60 * 60 * 1000,
  },
}))
```

> ⚠️ **connect-redis版本**：connect-redis v8+ 使用方式与旧版不同，需使用 `.default` 导出。参考 [connect-redis](https://github.com/tj/connect-redis)。

### 6.3 Cookie安全配置

| 属性 | 推荐值 | 作用 |
|------|--------|------|
| `httpOnly` | `true` | 防止XSS攻击读取Cookie |
| `secure` | 生产环境 `true` | 防止HTTP传输中Cookie被截获 |
| `sameSite` | `'lax'` 或 `'strict'` | 防止CSRF攻击 |
| `maxAge` | 合理值 | 限制Cookie有效期 |
| `domain` | 精确域名 | 限制Cookie作用域 |
| `path` | 精确路径 | 限制Cookie作用路径 |

### 6.4 Session过期和刷新

```javascript
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  rolling: true,
  cookie: {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 30 * 60 * 1000,
  },
}))
```

**`rolling: true` 的作用：** 每次请求时自动重置Cookie的 `maxAge`，实现"活跃用户不过期"的效果。用户30分钟无操作后Session过期。

**绝对过期 vs 滑动过期：**

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| 绝对过期 | 固定时间后过期，无论是否活跃 | 高安全要求（银行、支付） |
| 滑动过期 | 每次请求延长过期时间 | 一般Web应用 |

### 6.5 CSRF防护

OAuth2.0流程中，`state` 参数是防CSRF的关键机制：

```javascript
router.get('/github', passport.authenticate('github', {
  scope: ['user:email'],
  state: crypto.randomBytes(16).toString('hex'),
}))
```

**state参数工作原理：**

1. 客户端生成随机 `state`，存入Session并附加到授权URL
2. 授权服务器原样返回 `state`
3. 客户端比对返回的 `state` 与Session中的值，不匹配则拒绝

Passport.js内部已自动处理 `state` 参数的生成和验证。对于Google策略，`state` 参数默认启用。

**额外CSRF防护（推荐）：**

```bash
npm install csrf-csrf
```

```javascript
const { doubleCsrf } = require('csrf-csrf')

const { generateToken, doubleCsrfProtection } = doubleCsrf({
  getSecret: () => process.env.SESSION_SECRET,
  cookieName: '__Host-psifi.x-csrf-token',
  cookieOptions: {
    sameSite: 'lax',
    path: '/',
    secure: process.env.NODE_ENV === 'production',
  },
  size: 64,
  ignoredMethods: ['GET', 'HEAD', 'OPTIONS'],
})

app.use(doubleCsrfProtection)
```

---

## 七、运行与验证

### 7.1 启动应用

```bash
npm run dev
```

期望输出：

```
服务器运行在 http://localhost:3000
```

### 7.2 验证GitHub登录

1. 浏览器访问 `http://localhost:3000`
2. 自动重定向到 `/login`
3. 点击 **GitHub 登录**
4. 跳转到GitHub授权页面，点击 **Authorize**
5. 重定向回 `/profile`，显示用户信息

### 7.3 验证Google登录

1. 点击 **退出登录**
2. 点击 **Google 登录**
3. 选择Google账号并授权
4. 重定向回 `/profile`，显示用户信息

### 7.4 验证Session持久化

1. 登录成功后，关闭浏览器标签
2. 重新打开 `http://localhost:3000`
3. 应直接显示 `/profile`（Cookie未过期时）

### 7.5 验证登出

1. 在 `/profile` 页面点击 **退出登录**
2. 应重定向到 `/login`
3. 访问 `/profile` 应重定向到 `/login`

### 7.6 使用curl验证

```bash
curl -v http://localhost:3000/profile
# 期望: 302重定向到 /login

curl -v http://localhost:3000/auth/github
# 期望: 302重定向到 github.com/login/oauth/authorize
```

---

## 八、常见问题

### 8.1 GitHub回调返回 `error=redirect_uri_mismatch`

**原因：** 回调URL与GitHub OAuth App中配置的不一致。

**解决：** 确保 `callbackURL` 与GitHub OAuth App设置中的 **Authorization callback URL** 完全一致，包括协议（http/https）、域名、端口和路径。

### 8.2 Google回调返回 `redirect_uri_mismatch`

**原因：** 同上，Google对回调URL的匹配更严格。

**解决：** 在Google Cloud Console的 **Authorized redirect URIs** 中添加精确的回调URL，注意末尾不能有 `/`。

### 8.3 Session丢失，登录后仍显示未登录

**可能原因：**

1. `cookie.secure` 设为 `true` 但使用HTTP（非HTTPS）
2. `cookie.sameSite` 设为 `strict`，OAuth回调时Cookie不发送
3. Session存储未正确配置

**解决：** 开发环境确保 `secure: false`，`sameSite` 使用 `lax`。

### 8.4 `req.user` 为 `undefined`

**可能原因：**

1. `passport.initialize()` 或 `passport.session()` 未调用
2. 中间件顺序错误
3. `deserializeUser` 中 `done` 传入了错误参数

**解决：** 检查中间件顺序：`session` → `passport.initialize()` → `passport.session()` → 路由。

### 8.5 Google OAuth consent screen审核不通过

**原因：** Google对敏感权限（如Gmail、Drive）有严格审核。

**解决：** 仅请求必要的scope（`profile`、`email`），填写详细的隐私政策和使用说明。

### 8.6 `req.logout is not a function`

**原因：** `passport.initialize()` 未调用或版本不兼容。

**解决：** 确保Passport 0.6.x，且 `passport.initialize()` 在路由之前调用。

### 8.7 生产环境Cookie不工作

**原因：** `secure: true` 要求HTTPS，HTTP下Cookie不会被浏览器保存。

**解决：** 生产环境必须配置HTTPS。可使用Nginx反向代理 + Let's Encrypt证书。

> ⚠️ **HTTPS要求**：现代浏览器对 `Secure` Cookie的要求越来越严格，Chrome已计划默认阻止非HTTPS的Cookie。

---

## 九、学习要点总结

| 技术点 | 本案例中的使用 | 关键理解 |
|--------|---------------|----------|
| OAuth2.0授权码模式 | GitHub/Google登录的核心流程 | 授权码换令牌，后端交换保证安全 |
| PKCE扩展 | 公共客户端安全增强 | Code Verifier/Challenge防止授权码截击 |
| Passport.js策略 | GitHub策略和Google策略 | 策略模式解耦认证逻辑 |
| 序列化/反序列化 | Session用户标识存储 | 轻量存储，按需还原 |
| express-session | Session管理 | Cookie + 服务端存储 |
| Cookie安全 | httpOnly/secure/sameSite | 多层防护XSS和CSRF |
| state参数 | CSRF防护 | OAuth流程内置CSRF保护 |
| 多策略组合 | 同一用户多方式登录 | 账号关联策略选择 |
| Session存储 | 内存→Redis→数据库 | 按规模选择存储方案 |
| 环境变量 | .env管理密钥 | 敏感信息不硬编码 |

**核心收获：**

1. **OAuth2.0授权码模式** 是第三方登录的标准方案，理解其完整流程是安全实现的基础
2. **Passport.js** 通过策略模式将认证逻辑与业务逻辑解耦，支持灵活扩展
3. **Session安全** 是OAuth登录后的关键环节，Cookie属性配置直接影响安全性
4. **state参数** 是OAuth流程中防CSRF的核心机制，不可省略
5. **密钥管理** 是安全底线，Client Secret和Session Secret必须通过环境变量注入


---

[← 上一篇](./01-JWT认证系统安全实践.md) | [返回目录](../README.md) | [下一篇 →](./03-网络安全实战案例.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
