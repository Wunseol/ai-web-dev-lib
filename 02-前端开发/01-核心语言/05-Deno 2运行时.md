# Deno 2运行时

> **Deno 2运行时**：安全优先的 JS/TS 运行时，原生 TypeScript 支持，Ryan Dahl（Node.js 创始人）开发

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Deno](https://deno.com/) · [Deno Manual](https://docs.deno.com/)

---

## 一、Deno是什么

### 1.1 定义
Deno 是由 Ryan Dahl（Node.js 创始人）开发的 JavaScript/TypeScript 运行时，基于 V8 引擎和 Rust 构建。Deno 2 延续了安全优先的设计理念，同时带来了 npm 兼容性、标准库增强等重大改进，使 Deno 成为 Node.js 的现代替代方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 安全沙箱 | 默认无文件系统、网络、环境变量访问权限，需显式授权 |
| 原生 TypeScript | 无需 tsc 编译或额外配置，直接运行 .ts 文件 |
| npm 兼容 | Deno 2 原生支持 npm 包，可通过 `npm:` 前缀导入 |
| 内置工具链 | 内置 fmt（格式化）、lint（检查）、test（测试）、bench（基准） |
| 标准库 | 官方维护的高质量标准库，覆盖 HTTP、文件、加密等常用功能 |
| Web API 兼容 | 优先实现浏览器标准 API（fetch、WebSocket、URL 等） |
| 单文件部署 | 可将项目编译为单个可执行文件，零依赖部署 |
| Rust 底层 | 运行时核心使用 Rust 编写，内存安全且高性能 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 安全服务端 | 需要严格权限控制的 CLI 工具和服务端应用 |
| TypeScript 项目 | 纯 TS 开发无需编译步骤，开箱即用 |
| 脚本工具 | 快速编写和分发命令行工具，单文件部署 |
| 全栈开发 | 配合 Fresh 框架进行全栈 Web 开发 |
| 教学场景 | 简洁的 API 和安全模型，适合编程教学 |
| 边缘计算 | Deno Deploy 云平台，全球边缘运行 |

---

## 二、核心概念

### 2.1 安全沙箱
Deno 默认禁止访问文件系统、网络、环境变量等敏感资源，必须通过命令行标志显式授权：

```bash
deno run --allow-net server.ts
deno run --allow-read --allow-write file-ops.ts
deno run --allow-env --allow-sys sys-info.ts
deno run -A full-access.ts
```

| 权限标志 | 说明 |
|----------|------|
| --allow-net | 允许网络访问（可指定域名） |
| --allow-read | 允许文件读取（可指定路径） |
| --allow-write | 允许文件写入（可指定路径） |
| --allow-env | 允许访问环境变量 |
| --allow-run | 允许运行子进程 |
| --allow-sys | 允许访问系统信息 |
| --allow-ffi | 允许 FFI（外部函数接口） |
| -A | 允许所有权限 |

### 2.2 原生 TypeScript
Deno 原生支持 TypeScript，无需 ts-node、tsconfig 等额外工具：

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

function greet(user: User): string {
  return `Hello, ${user.name}!`;
}

const user: User = { id: 1, name: "张三", email: "zhangsan@example.com" };
console.log(greet(user));
```

### 2.3 npm 兼容
Deno 2 原生支持 npm 包，通过 `npm:` 前缀导入：

```typescript
import express from "npm:express@4";
import { z } from "npm:zod";
import lodash from "npm:lodash-es";

const app = express();
app.get("/", (req, res) => {
  res.send("Hello from Deno + Express!");
});

app.listen(3000);
```

也支持 `node:` 前缀导入 Node.js 内置模块：

```typescript
import { readFileSync } from "node:fs";
import { join } from "node:path";
import { createServer } from "node:http";
```

### 2.4 标准库
Deno 提供官方维护的标准库，覆盖常用功能：

| 模块 | 说明 |
|------|------|
| @std/assert | 断言工具 |
| @std/http | HTTP 服务器与工具 |
| @std/fs | 文件系统操作 |
| @std/path | 路径处理 |
| @std/json | JSON 解析与处理 |
| @std/crypto | 加密与哈希 |
| @std/datetime | 日期时间处理 |
| @std/encoding | 编码解码（Base64、Hex 等） |
| @std/cli | 命令行参数解析 |
| @std/testing | 测试工具 |

```typescript
import { serve } from "@std/http/server";
import { assertEquals } from "@std/assert";

serve(() => new Response("Hello Deno!"), { port: 8000 });

Deno.test("加法测试", () => {
  assertEquals(1 + 1, 2);
});
```

---

## 三、安装与使用

### 3.1 安装
```bash
irm https://deno.land/install.ps1 | iex
```

```bash
curl -fsSL https://deno.land/install.sh | sh
```

```bash
brew install deno
```

验证安装：
```bash
deno --version
```

### 3.2 运行脚本
```bash
deno run hello.ts
deno run --allow-net --allow-read server.ts
deno run --watch dev.ts
```

### 3.3 内置工具

```bash
deno fmt src/
deno lint src/
deno test
deno test --coverage=coverage
deno bench
```

### 3.4 项目管理
Deno 2 引入了 `deno.json` 作为项目配置文件：

```json
{
  "tasks": {
    "dev": "deno run --watch --allow-all src/main.ts",
    "build": "deno compile --allow-all src/main.ts",
    "test": "deno test --allow-all",
    "lint": "deno lint",
    "fmt": "deno fmt"
  },
  "imports": {
    "@std/http": "jsr:@std/http@^1.0",
    "@oak": "jsr:@oak/oak@^17"
  },
  "compilerOptions": {
    "strict": true
  }
}
```

运行任务：
```bash
deno task dev
deno task test
```

### 3.5 编译可执行文件
```bash
deno compile --allow-net --allow-read --output my-app src/main.ts
./my-app
```

跨平台编译：
```bash
deno compile --target x86_64-pc-windows-msvc --output my-app.exe src/main.ts
deno compile --target x86_64-apple-darwin --output my-app-mac src/main.ts
deno compile --target aarch64-unknown-linux-gnu --output my-app-linux src/main.ts
```

---

## 四、与Node.js对比

| 特性 | Deno 2 | Node.js |
|------|--------|---------|
| 安全模型 | 默认沙箱，需显式授权 | 默认全权限 |
| TypeScript | 原生支持，无需编译 | 需 tsc 或 ts-node |
| 包管理 | 无 node_modules，URL/JSR 导入 | npm + node_modules |
| 模块系统 | ESM 优先，支持 URL 导入 | CJS + ESM 双模式 |
| 内置工具 | fmt/lint/test/bench/compile | 需第三方工具（ESLint、Jest 等） |
| 标准库 | 官方标准库 @std/* | 无官方标准库 |
| Web API | 优先兼容浏览器 API | 部分兼容 |
| 配置文件 | deno.json | package.json |
| npm 兼容 | 支持 npm: 前缀导入 | 原生支持 |
| 单文件部署 | deno compile 原生支持 | 需 pkg/nexe 等工具 |
| 运行时底层 | Rust | C++ |
| 创建者 | Ryan Dahl | Ryan Dahl |

---

## 五、适用场景

### 5.1 HTTP 服务器
```typescript
import { serve } from "@std/http/server";

serve(async (req: Request) => {
  const url = new URL(req.url);

  if (url.pathname === "/api/users" && req.method === "GET") {
    const users = [
      { id: 1, name: "张三" },
      { id: 2, name: "李四" },
    ];
    return Response.json(users);
  }

  if (url.pathname === "/api/users" && req.method === "POST") {
    const body = await req.json();
    return Response.json({ success: true, data: body }, { status: 201 });
  }

  return new Response("Not Found", { status: 404 });
}, { port: 8000 });
```

### 5.2 CLI 工具
```typescript
const name = prompt("请输入你的名字:");
console.log(`你好, ${name}!`);

const files = Array.from(Deno.readDir("."));
for (const file of files) {
  console.log(file.name);
}
```

### 5.3 文件操作
```typescript
const data = await Deno.readTextFile("./data.json");
const json = JSON.parse(data);
json.updatedAt = new Date().toISOString();
await Deno.writeTextFile("./data.json", JSON.stringify(json, null, 2));
```

### 5.4 测试
```typescript
import { assertEquals } from "@std/assert";

function add(a: number, b: number): number {
  return a + b;
}

Deno.test("加法运算", () => {
  assertEquals(add(1, 2), 3);
  assertEquals(add(-1, 1), 0);
});

Deno.test("异步操作", async () => {
  const response = await fetch("https://api.example.com/data");
  assertEquals(response.status, 200);
});
```

---

## 六、学习资源

- [Deno 官方文档](https://docs.deno.com/)
- [Deno 标准库](https://jsr.io/@std)
- [Deno by Example](https://examples.deno.land/)
- [Fresh 框架](https://fresh.deno.dev/)
- [Deno Deploy](https://deno.com/deploy)
- [Deno GitHub](https://github.com/denoland/deno)

---

[← 上一篇](04-WebAssembly详解.md) | [返回目录](../README.md)
