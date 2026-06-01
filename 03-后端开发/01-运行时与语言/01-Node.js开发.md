# Node.js开发

> **Node.js开发**：基于V8引擎的JavaScript服务端运行时

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[Node.js官网](https://nodejs.org/)

Node.js是基于V8引擎的JavaScript运行时，使JavaScript可以在服务端运行。

---

## 一、是什么

Node.js是一个基于Chrome V8引擎的JavaScript运行环境，使用事件驱动、非阻塞I/O模型。

### 应用场景

| 场景 | 说明 |
|------|------|
| Web服务器 | API服务、网站后端 |
| 实时应用 | 聊天、游戏 |
| 命令行工具 | 脚本、CLI工具 |
| 微服务 | 服务端应用 |
| 桌面应用 | Electron |

### 版本信息 ⚠️

| 软件 | 当前版本 | 要求 |
|------|----------|------|
| Node.js | v24.12.0 LTS (Active LTS) | - |
| Express | 5.2.1 | Node.js 18+ |
| Koa | 3.2.0 | Node.js 18+ |

---

## 二、环境安装与配置

### 2.1 使用nvm安装Node.js ⚠️

nvm (Node Version Manager) 是Node.js版本管理工具，推荐使用。

#### Windows安装nvm-windows

1. 下载nvm-windows：https://github.com/coreybutler/nvm-windows/releases
2. 下载 `nvm-setup.exe` 并安装
3. 配置镜像源（可选，加速下载）：

```bash
nvm node_mirror https://npmmirror.com/mirrors/node/
nvm npm_mirror https://npmmirror.com/mirrors/npm/
```

#### Mac/Linux安装nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
```

#### nvm常用命令

```bash
nvm list                    nvm install 24             nvm use 24                 nvm alias default 24      nvm current                nvm run 24 app.js         nvm uninstall 18           
```

#### 验证安装

```bash
node -v
npm -v
```

### 2.2 包管理器安装与使用

#### npm (Node Package Manager)

npm随Node.js自动安装。

**常用命令**：

```bash
npm init                      npm init -y                  npm install                  npm install express          npm install -D typescript    npm install -g nodemon       npm uninstall express        npm update                    npm list                      npm list -g --depth=0        npm outdated                  npm run build                npm config set registry https://registry.npmmirror.com
```

**package.json配置说明**：

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "项目描述",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest"
  },
  "dependencies": {
    "express": "^5.2.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

#### yarn安装与使用

```bash
npm install -g yarn           yarn --version               yarn init                    yarn                         yarn add express             yarn add -D typescript       yarn remove express          yarn upgrade                 yarn list                    yarn run build              
```

#### pnpm安装与使用 ⚠️

pnpm使用硬链接节省磁盘空间，推荐用于大型项目。

```bash
npm install -g pnpm           pnpm --version               pnpm init                    pnpm install                  pnpm add express             pnpm add -D typescript       pnpm remove express          pnpm update                   pnpm list                     pnpm run build               
```

**pnpm优势**：
- 节省磁盘空间（全局存储，硬链接引用）
- 安装速度快
- 严格的依赖管理，避免幽灵依赖

---

## 三、Node.js基础

### 3.1 模块系统

#### CommonJS模块

```javascript
const http = require('http');
const { readFile } = require('fs');

module.exports = {
  myFunction: () => {}
};

exports.helper = () => {};
```

#### ES Modules

```javascript
import http from 'http';
import { readFile } from 'fs';

export function myFunction() {}
export default { myFunction };
```

**package.json启用ES Modules**：

```json
{
  "type": "module"
}
```

### 3.2 内置模块

| 模块 | 说明 |
|------|------|
| fs | 文件系统操作 |
| path | 路径处理 |
| http/https | HTTP服务器/客户端 |
| url | URL解析 |
| crypto | 加密 |
| events | 事件处理 |
| stream | 流处理 |
| buffer | 二进制数据 |

### 3.3 创建HTTP服务器示例

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  const { method, url } = req;
  
  res.setHeader('Content-Type', 'application/json; charset=utf-8');
  
  if (url === '/' && method === 'GET') {
    res.statusCode = 200;
    res.end(JSON.stringify({ message: 'Hello Node.js!' }));
  } else if (url === '/users' && method === 'GET') {
    res.statusCode = 200;
    res.end(JSON.stringify({ users: ['Alice', 'Bob'] }));
  } else {
    res.statusCode = 404;
    res.end(JSON.stringify({ error: 'Not Found' }));
  }
});

const PORT = 3000;
server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});
```

---

## 四、Express 5.x框架 ⚠️

> **版本**：5.2.1 | **要求**：Node.js 18+
> **官方文档**：https://expressjs.com/en/5x/api.html

### 4.1 项目创建

```bash
mkdir my-express-app
cd my-express-app
npm init -y
npm install express
```

### 4.2 基础服务器

```javascript
import express from 'express';

const app = express();
const PORT = 3000;

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get('/', (req, res) => {
  res.json({ message: 'Hello Express 5!' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});
```

### 4.3 路由系统

```javascript
import express from 'express';

const app = express();
app.use(express.json());

const router = express.Router();

router.get('/users', (req, res) => {
  res.json({ users: [] });
});

router.get('/users/:id', (req, res) => {
  const { id } = req.params;
  res.json({ id, name: `User ${id}` });
});

router.post('/users', (req, res) => {
  const { name, email } = req.body;
  res.status(201).json({ id: Date.now(), name, email });
});

router.put('/users/:id', (req, res) => {
  const { id } = req.params;
  const { name } = req.body;
  res.json({ id, name, updated: true });
});

router.delete('/users/:id', (req, res) => {
  const { id } = req.params;
  res.json({ id, deleted: true });
});

app.use('/api', router);

app.listen(3000);
```

### 4.4 中间件

#### 应用级中间件

```javascript
import express from 'express';

const app = express();

app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  next();
});

app.use((req, res, next) => {
  req.requestTime = Date.now();
  next();
});

app.get('/', (req, res) => {
  res.json({ 
    message: 'Hello',
    requestTime: req.requestTime 
  });
});
```

#### 路由级中间件

```javascript
import express from 'express';
const app = express();
const router = express.Router();

const authMiddleware = (req, res, next) => {
  const token = req.headers['authorization'];
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  req.user = { id: 1, name: 'Admin' };
  next();
};

router.get('/profile', authMiddleware, (req, res) => {
  res.json({ user: req.user });
});

app.use('/api', router);
```

#### 错误处理中间件

```javascript
import express from 'express';

const app = express();

app.get('/error', (req, res, next) => {
  const error = new Error('Something went wrong');
  error.status = 400;
  next(error);
});

app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(err.status || 500).json({
    error: {
      message: err.message,
      stack: process.env.NODE_ENV === 'development' ? err.stack : undefined
    }
  });
});
```

### 4.5 Express 5.x新特性 ⚠️

Express 5引入了Promise支持，异步错误会自动捕获：

```javascript
import express from 'express';

const app = express();

app.get('/async', async (req, res) => {
  const data = await fetchData();
  res.json(data);
});

app.get('/async-error', async (req, res) => {
  throw new Error('Async error handled automatically');
});

async function fetchData() {
  return { data: 'success' };
}

app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});

app.listen(3000);
```

### 4.6 RESTful API完整示例

```javascript
import express from 'express';

const app = express();
app.use(express.json());

let users = [
  { id: 1, name: 'Alice', email: 'alice@example.com' },
  { id: 2, name: 'Bob', email: 'bob@example.com' }
];

const loggerMiddleware = (req, res, next) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.path}`);
  next();
};

const validateUserMiddleware = (req, res, next) => {
  const { name, email } = req.body;
  if (!name || !email) {
    return res.status(400).json({ error: 'name and email are required' });
  }
  next();
};

app.use(loggerMiddleware);

app.get('/api/users', (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const start = (page - 1) * limit;
  const end = start + parseInt(limit);
  res.json({
    users: users.slice(start, end),
    total: users.length,
    page: parseInt(page),
    limit: parseInt(limit)
  });
});

app.get('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

app.post('/api/users', validateUserMiddleware, (req, res) => {
  const newUser = {
    id: Date.now(),
    name: req.body.name,
    email: req.body.email
  };
  users.push(newUser);
  res.status(201).json(newUser);
});

app.put('/api/users/:id', validateUserMiddleware, (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  users[index] = { ...users[index], ...req.body };
  res.json(users[index]);
});

app.delete('/api/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  users.splice(index, 1);
  res.status(204).send();
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: err.message });
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Express server running at http://localhost:${PORT}/`);
});
```

---

## 五、Koa 3.x框架 ⚠️

> **版本**：3.2.0 | **要求**：Node.js 18+
> **官方文档**：https://koajs.com/

### 5.1 项目创建

```bash
mkdir my-koa-app
cd my-koa-app
npm init -y
npm install koa @koa/router koa-body
```

### 5.2 基础服务器

```javascript
import Koa from 'koa';

const app = new Koa();
const PORT = 3000;

app.use(async (ctx) => {
  ctx.body = { message: 'Hello Koa 3!' };
});

app.listen(PORT, () => {
  console.log(`Koa server running at http://localhost:${PORT}/`);
});
```

### 5.3 中间件（洋葱模型）

```javascript
import Koa from 'koa';

const app = new Koa();

app.use(async (ctx, next) => {
  console.log('Middleware 1 - Before');
  const start = Date.now();
  await next();
  const ms = Date.now() - start;
  console.log(`Middleware 1 - After (${ms}ms)`);
  ctx.set('X-Response-Time', `${ms}ms`);
});

app.use(async (ctx, next) => {
  console.log('Middleware 2 - Before');
  await next();
  console.log('Middleware 2 - After');
});

app.use(async (ctx) => {
  console.log('Handler');
  ctx.body = { message: 'Hello from Koa!' };
});

app.listen(3000);
```

**执行顺序**：
```
Middleware 1 - Before
Middleware 2 - Before
Handler
Middleware 2 - After
Middleware 1 - After
```

### 5.4 路由系统

```javascript
import Koa from 'koa';
import Router from '@koa/router';

const app = new Koa();
const router = new Router();

router
  .get('/', (ctx) => {
    ctx.body = { message: 'Home Page' };
  })
  .get('/users', (ctx) => {
    ctx.body = { users: ['Alice', 'Bob'] };
  })
  .get('/users/:id', (ctx) => {
    ctx.body = { id: ctx.params.id, name: `User ${ctx.params.id}` };
  })
  .post('/users', (ctx) => {
    const { name, email } = ctx.request.body;
    ctx.status = 201;
    ctx.body = { id: Date.now(), name, email };
  })
  .put('/users/:id', (ctx) => {
    ctx.body = { id: ctx.params.id, ...ctx.request.body };
  })
  .delete('/users/:id', (ctx) => {
    ctx.status = 204;
  });

app
  .use(router.routes())
  .use(router.allowedMethods());

app.listen(3000);
```

### 5.5 请求体解析

```javascript
import Koa from 'koa';
import { koaBody } from 'koa-body';

const app = new Koa();

app.use(koaBody({
  multipart: true,
  formidable: {
    maxFileSize: 10 * 1024 * 1024
  }
}));

app.use(async (ctx) => {
  if (ctx.method === 'POST') {
    ctx.body = {
      body: ctx.request.body,
      files: ctx.request.files
    };
  }
});

app.listen(3000);
```

### 5.6 错误处理

```javascript
import Koa from 'koa';

const app = new Koa();

app.use(async (ctx, next) => {
  try {
    await next();
  } catch (err) {
    ctx.status = err.status || 500;
    ctx.body = {
      error: {
        message: err.message,
        details: process.env.NODE_ENV === 'development' ? err.stack : undefined
      }
    };
    ctx.app.emit('error', err, ctx);
  }
});

app.use(async (ctx) => {
  if (ctx.path === '/error') {
    const err = new Error('Custom error');
    err.status = 400;
    throw err;
  }
  ctx.body = { ok: true };
});

app.on('error', (err, ctx) => {
  console.error('Server error:', err);
});

app.listen(3000);
```

### 5.7 Koa完整示例

```javascript
import Koa from 'koa';
import Router from '@koa/router';
import { koaBody } from 'koa-body';

const app = new Koa();
const router = new Router();

let users = [
  { id: 1, name: 'Alice', email: 'alice@example.com' },
  { id: 2, name: 'Bob', email: 'bob@example.com' }
];

app.use(async (ctx, next) => {
  const start = Date.now();
  await next();
  const ms = Date.now() - start;
  console.log(`${ctx.method} ${ctx.url} - ${ms}ms`);
});

app.use(async (ctx, next) => {
  try {
    await next();
  } catch (err) {
    ctx.status = err.status || 500;
    ctx.body = { error: err.message };
  }
});

app.use(koaBody());

router
  .get('/api/users', (ctx) => {
    const { page = 1, limit = 10 } = ctx.query;
    ctx.body = {
      users: users.slice(0, parseInt(limit)),
      total: users.length,
      page: parseInt(page)
    };
  })
  .get('/api/users/:id', (ctx) => {
    const user = users.find(u => u.id === parseInt(ctx.params.id));
    if (!user) {
      const err = new Error('User not found');
      err.status = 404;
      throw err;
    }
    ctx.body = user;
  })
  .post('/api/users', (ctx) => {
    const { name, email } = ctx.request.body;
    if (!name || !email) {
      const err = new Error('name and email required');
      err.status = 400;
      throw err;
    }
    const newUser = { id: Date.now(), name, email };
    users.push(newUser);
    ctx.status = 201;
    ctx.body = newUser;
  })
  .put('/api/users/:id', (ctx) => {
    const index = users.findIndex(u => u.id === parseInt(ctx.params.id));
    if (index === -1) {
      const err = new Error('User not found');
      err.status = 404;
      throw err;
    }
    users[index] = { ...users[index], ...ctx.request.body };
    ctx.body = users[index];
  })
  .delete('/api/users/:id', (ctx) => {
    const index = users.findIndex(u => u.id === parseInt(ctx.params.id));
    if (index === -1) {
      const err = new Error('User not found');
      err.status = 404;
      throw err;
    }
    users.splice(index, 1);
    ctx.status = 204;
  });

app
  .use(router.routes())
  .use(router.allowedMethods());

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Koa server running at http://localhost:${PORT}/`);
});
```

---

## 六、数据库操作

### 6.1 MySQL连接（mysql2） ⚠️

#### 安装

```bash
npm install mysql2
```

#### 连接配置

```javascript
import mysql from 'mysql2/promise';

const pool = mysql.createPool({
  host: 'localhost',
  user: 'root',
  password: 'password',
  database: 'test_db',
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

export default pool;
```

#### CRUD操作示例

```javascript
import pool from './db.js';

async function createUser(name, email) {
  const [result] = await pool.execute(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    [name, email]
  );
  return { id: result.insertId, name, email };
}

async function getUserById(id) {
  const [rows] = await pool.execute(
    'SELECT * FROM users WHERE id = ?',
    [id]
  );
  return rows[0];
}

async function getAllUsers(page = 1, limit = 10) {
  const offset = (page - 1) * limit;
  const [rows] = await pool.execute(
    'SELECT * FROM users LIMIT ? OFFSET ?',
    [limit, offset]
  );
  const [countRows] = await pool.execute('SELECT COUNT(*) as total FROM users');
  return { users: rows, total: countRows[0].total };
}

async function updateUser(id, name, email) {
  const [result] = await pool.execute(
    'UPDATE users SET name = ?, email = ? WHERE id = ?',
    [name, email, id]
  );
  return result.affectedRows > 0;
}

async function deleteUser(id) {
  const [result] = await pool.execute(
    'DELETE FROM users WHERE id = ?',
    [id]
  );
  return result.affectedRows > 0;
}

export { createUser, getUserById, getAllUsers, updateUser, deleteUser };
```

#### Express集成MySQL

```javascript
import express from 'express';
import pool from './db.js';

const app = express();
app.use(express.json());

app.get('/api/users', async (req, res) => {
  try {
    const { page, limit } = req.query;
    const result = await getAllUsers(page, limit);
    res.json(result);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await getUserById(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/users', async (req, res) => {
  try {
    const { name, email } = req.body;
    const user = await createUser(name, email);
    res.status(201).json(user);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.listen(3000);
```

### 6.2 MongoDB连接（mongoose） ⚠️

#### 安装

```bash
npm install mongoose
```

#### 连接配置

```javascript
import mongoose from 'mongoose';

const MONGODB_URI = 'mongodb://localhost:27017/test_db';

async function connectDB() {
  try {
    await mongoose.connect(MONGODB_URI);
    console.log('MongoDB connected');
  } catch (error) {
    console.error('MongoDB connection error:', error);
    process.exit(1);
  }
}

export default connectDB;
```

#### Schema与Model定义

```javascript
import mongoose from 'mongoose';

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    trim: true
  },
  age: {
    type: Number,
    min: 0,
    max: 150
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});

userSchema.index({ email: 1 });

const User = mongoose.model('User', userSchema);

export default User;
```

#### CRUD操作示例

```javascript
import User from './models/User.js';

async function createUser(userData) {
  const user = new User(userData);
  return await user.save();
}

async function getUserById(id) {
  return await User.findById(id);
}

async function getUserByEmail(email) {
  return await User.findOne({ email });
}

async function getAllUsers(page = 1, limit = 10) {
  const skip = (page - 1) * limit;
  const users = await User.find()
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });
  const total = await User.countDocuments();
  return { users, total, page, limit };
}

async function updateUser(id, updateData) {
  return await User.findByIdAndUpdate(
    id,
    updateData,
    { new: true, runValidators: true }
  );
}

async function deleteUser(id) {
  return await User.findByIdAndDelete(id);
}

export {
  createUser,
  getUserById,
  getUserByEmail,
  getAllUsers,
  updateUser,
  deleteUser
};
```

#### Express集成MongoDB

```javascript
import express from 'express';
import connectDB from './db.js';
import User from './models/User.js';

const app = express();
app.use(express.json());

await connectDB();

app.get('/api/users', async (req, res) => {
  try {
    const { page = 1, limit = 10 } = req.query;
    const skip = (page - 1) * limit;
    const users = await User.find().skip(skip).limit(parseInt(limit));
    const total = await User.countDocuments();
    res.json({ users, total, page: parseInt(page) });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/users', async (req, res) => {
  try {
    const user = new User(req.body);
    await user.save();
    res.status(201).json(user);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.put('/api/users/:id', async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.delete('/api/users/:id', async (req, res) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.status(204).send();
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});
```

---

## 七、认证授权

### 7.1 JWT认证

#### 安装

```bash
npm install jsonwebtoken bcryptjs
```

#### JWT工具类

```javascript
import jwt from 'jsonwebtoken';

const JWT_SECRET = 'your-secret-key';
const JWT_EXPIRES_IN = '7d';

function generateToken(payload) {
  return jwt.sign(payload, JWT_SECRET, { expiresIn: JWT_EXPIRES_IN });
}

function verifyToken(token) {
  try {
    return jwt.verify(token, JWT_SECRET);
  } catch (error) {
    return null;
  }
}

export { generateToken, verifyToken };
```

#### Express JWT中间件

```javascript
import { verifyToken } from './jwt.js';

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.split(' ')[1];
  const decoded = verifyToken(token);
  
  if (!decoded) {
    return res.status(401).json({ error: 'Invalid token' });
  }
  
  req.user = decoded;
  next();
}

export default authMiddleware;
```

#### 登录注册示例

```javascript
import express from 'express';
import bcrypt from 'bcryptjs';
import { generateToken } from './jwt.js';
import authMiddleware from './authMiddleware.js';
import User from './models/User.js';

const app = express();
app.use(express.json());

app.post('/api/register', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ error: 'Email already registered' });
    }
    
    const hashedPassword = await bcrypt.hash(password, 10);
    
    const user = new User({
      name,
      email,
      password: hashedPassword
    });
    await user.save();
    
    const token = generateToken({ id: user._id, email: user.email });
    
    res.status(201).json({
      user: { id: user._id, name: user.name, email: user.email },
      token
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findOne({ email });
    if (!user) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = generateToken({ id: user._id, email: user.email });
    
    res.json({
      user: { id: user._id, name: user.name, email: user.email },
      token
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/profile', authMiddleware, async (req, res) => {
  try {
    const user = await User.findById(req.user.id).select('-password');
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.listen(3000);
```

---

## 八、异步编程

### 8.1 Promise与async/await

```javascript
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve({ data: 'success' });
    }, 1000);
  });
}

fetchData()
  .then(result => console.log(result))
  .catch(error => console.error(error));

async function main() {
  try {
    const result = await fetchData();
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}

main();
```

### 8.2 并发控制

```javascript
async function fetchAll() {
  const promises = [
    fetch('/api/users'),
    fetch('/api/posts'),
    fetch('/api/comments')
  ];
  
  const [users, posts, comments] = await Promise.all(promises);
  return { users, posts, comments };
}

async function fetchFirst() {
  const promises = [
    fetch('/api/server1'),
    fetch('/api/server2')
  ];
  
  const result = await Promise.race(promises);
  return result;
}

async function fetchAllSettled() {
  const promises = [
    fetch('/api/users'),
    fetch('/api/posts'),
    fetch('/api/comments')
  ];
  
  const results = await Promise.allSettled(promises);
  results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
      console.log(`Request ${index} succeeded:`, result.value);
    } else {
      console.error(`Request ${index} failed:`, result.reason);
    }
  });
}
```

---

## 九、学习路径

```
Node.js基础 → Express框架 → 数据库操作 → 认证授权 → 实战项目
```

### 9.1 Node.js基础

**学习内容**：
- 模块系统（CommonJS、ES Modules）
- 内置模块（fs、path、http、events）
- npm包管理
- 事件机制

**实践项目**：实现简单的HTTP服务器

### 9.2 Express框架

**学习内容**：
- 路由配置
- 中间件机制
- 请求响应处理
- 错误处理

**实践项目**：实现RESTful API

### 9.3 数据库操作

**学习内容**：
- MySQL操作（mysql2）
- MongoDB操作（mongoose）
- Redis缓存
- ORM使用

**实践项目**：实现数据CRUD

### 9.4 认证授权

**学习内容**：
- JWT认证
- Session管理
- 权限控制

**实践项目**：实现用户登录注册

---

## 十、学习资源

- [Node.js官网](https://nodejs.org/)
- [Express 5.x API文档](https://expressjs.com/en/5x/api.html)
- [Koa官网](https://koajs.com/)
- [Mongoose文档](https://mongoosejs.com/)
- [Node.js最佳实践](https://github.com/goldbergyoni/nodebestpractices/blob/master/README.chinese.md)

---

## 十一、项目结构推荐

```
my-nodejs-project/
├── src/
│   ├── controllers/     ├── models/            ├── routes/            ├── middlewares/      ├── utils/             ├── config/            └── app.js
├── tests/
├── package.json
├── .env
├── .gitignore
└── README.md
```

---

[返回目录](../README.md) | [下一篇 →](02-Python后端开发.md)

> **更新时间**：2026-04-28
> **维护者**：互联网开发科技树项目组
> **版本历史**：v1.0 → v2.0（添加详细工具使用方法、代码示例、时效性标注）
