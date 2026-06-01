# Bun运行时学习文档

> **Bun运行时**：现代化JavaScript与TypeScript高性能运行时

## 技术概述

Bun是一个现代化的JavaScript和TypeScript运行时，由Jarred Sumner创建，于2022年发布。Bun的设计目标是提供更快的执行速度和更好的开发体验，它集成了多个工具于一体：

- **运行时**：执行JavaScript和TypeScript代码
- **打包器**：打包前端应用
- **测试框架**：内置测试运行器
- **包管理器**：兼容npm的包管理工具

Bun使用Zig语言编写，基于JavaScriptCore引擎（Safari使用的JS引擎），相比Node.js基于V8引擎，启动速度更快，内存占用更低。

### 核心特性

- **原生TypeScript支持**：无需配置即可直接运行.ts文件
- **内置打包器**：支持打包前端应用，替代Webpack/Vite
- **内置测试框架**：兼容Jest API的测试运行器
- **内置包管理器**：bun install比npm快数倍
- **原生支持JSX/TSX**：无需配置即可使用React
- **内置环境变量**：自动加载.env文件
- **内置热重载**：开发模式下自动重载

## 安装方法

### Windows安装

使用PowerShell运行以下命令：

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

### macOS/Linux安装

使用curl安装：

```bash
curl -fsSL https://bun.sh/install | bash
```

或使用npm安装：

```bash
npm install -g bun
```

### 验证安装

```bash
bun --version
```

### 升级Bun

```bash
bun upgrade
```

## 基本命令

### 运行文件

```bash
bun run index.js
bun run index.ts
bun index.js
```

### 运行package.json脚本

```bash
bun run dev
bun run build
bun dev
```

### 包管理

```bash
bun install
bun add react
bun add -d typescript
bun remove react
bun update
```

### 测试

```bash
bun test
bun test --watch
bun test --coverage
```

测试文件示例：

```typescript
import { test, expect, describe } from "bun:test";

describe("Math operations", () => {
  test("addition", () => {
    expect(1 + 1).toBe(2);
  });

  test("async test", async () => {
    const result = await Promise.resolve(42);
    expect(result).toBe(42);
  });
});
```

### 打包

```bash
bun build ./index.ts --outdir ./dist
bun build ./index.ts --outdir ./dist --minify
bun build ./index.ts --outdir ./dist --target node
```

### 创建项目

```bash
bun init
bun create react my-app
bun create next my-app
```

## 与Node.js兼容性

### npm包兼容性

Bun高度兼容npm生态系统：

```bash
bun install lodash
bun install express
```

大多数npm包可以直接在Bun中使用。

### 内置API差异

#### 相同的API

```javascript
console.log("Hello");
setTimeout(() => {}, 1000);
Buffer.from("hello");
process.env.NODE_ENV;
```

#### Bun特有API

```javascript
Bun.serve({
  port: 3000,
  fetch(request) {
    return new Response("Hello from Bun!");
  },
});

Bun.file("./data.txt").text();
Bun.write("./output.txt", "Hello");
```

#### 文件系统操作

```javascript
const file = Bun.file("./data.json");
const content = await file.json();
```

### Node.js兼容层

Bun实现了大部分Node.js API：

```javascript
import { readFileSync } from "fs";
import { join } from "path";
import http from "http";

const server = http.createServer((req, res) => {
  res.writeHead(200);
  res.end("Hello");
});

server.listen(3000);
```

### 不兼容的部分

- 部分Node.js原生模块可能不支持
- 一些依赖Node.js特定实现的包可能需要调整
- C++原生模块需要重新编译

## HTTP服务器

### 使用Bun.serve

```typescript
const server = Bun.serve({
  port: 3000,
  fetch(request) {
    const url = new URL(request.url);
    
    if (url.pathname === "/api/users") {
      return Response.json({ users: ["Alice", "Bob"] });
    }
    
    return new Response("Hello World");
  },
});

console.log(`Server running at http://localhost:${server.port}`);
```

### WebSocket支持

```typescript
const server = Bun.serve({
  port: 3000,
  fetch(request, server) {
    if (server.upgrade(request)) {
      return;
    }
    return new Response("WebSocket upgrade failed");
  },
  websocket: {
    open(ws) {
      console.log("Client connected");
    },
    message(ws, message) {
      ws.send(`Echo: ${message}`);
    },
    close(ws) {
      console.log("Client disconnected");
    },
  },
});
```

## 数据库操作

### 内置SQLite

```typescript
import { Database } from "bun:sqlite";

const db = new Database("mydb.sqlite");

db.run(`
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    email TEXT
  )
`);

db.run("INSERT INTO users (name, email) VALUES (?, ?)", ["Alice", "alice@example.com"]);

const users = db.query("SELECT * FROM users").all();
console.log(users);

db.close();
```

## 性能对比

| 操作 | Node.js | Bun |
|------|---------|-----|
| 启动时间 | ~200ms | ~10ms |
| 包安装 | npm: ~30s | bun: ~1s |
| 测试运行 | Jest: ~5s | bun test: ~0.5s |
| HTTP请求 | ~50k req/s | ~100k req/s |

## 项目配置

### bunfig.toml

```toml
[install]
auto = "auto"

[run]
bun = true

[test]
preload = ["./setup.ts"]
```

### tsconfig.json

Bun自动处理TypeScript配置，支持大部分tsconfig选项：

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "types": ["bun-types"]
  }
}
```

## 热重载开发

```bash
bun --hot run server.ts
```

```typescript
Bun.serve({
  port: 3000,
  development: true,
  fetch(request) {
    return new Response("Hot reload enabled!");
  },
});
```

## 常见问题

### 1. 包安装失败

```bash
bun install --force
rm -rf node_modules bun.lockb && bun install
```

### 2. TypeScript类型问题

```bash
bun add -d bun-types
```

```json
{
  "compilerOptions": {
    "types": ["bun-types"]
  }
}
```

### 3. Node.js模块兼容

```javascript
import { createRequire } from "module";
const require = createRequire(import.meta.url);
const package = require("some-commonjs-package");
```

## 最佳实践

1. **使用TypeScript**：Bun原生支持，无需额外配置
2. **利用内置工具**：减少依赖，使用Bun内置的测试和打包
3. **使用bun:前缀**：访问Bun特有模块
4. **环境变量**：直接使用process.env，无需dotenv
5. **文件操作**：使用Bun.file和Bun.write获得更好性能

## 官方文档链接

- 官方网站：https://bun.sh/
- 官方文档：https://bun.sh/docs
- GitHub仓库：https://github.com/oven-sh/bun
- Discord社区：https://bun.sh/discord

## 时效性标注

- 文档版本：Bun 1.3.13 (2026年4月)
- 最后更新：2026年4月
- 注意：Bun发展迅速，API可能有所变化，请以官方文档为准

---

[← 上一篇](04-Java后端开发.md) | [返回目录](../README.md)
