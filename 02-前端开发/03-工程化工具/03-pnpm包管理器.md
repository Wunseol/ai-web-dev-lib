# pnpm包管理器

> **pnpm包管理器**：快速节省磁盘空间的包管理器

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[pnpm官网](https://pnpm.io/zh/)
> **pnpm版本**：10.12

pnpm是一个快速、节省磁盘空间的JavaScript包管理器，通过硬链接和符号链接管理依赖，大幅减少磁盘占用。

---

## 一、是什么

pnpm是npm的替代品，使用内容寻址存储方式管理依赖，所有项目共享同一份依赖存储，节省磁盘空间并提高安装速度。

### 核心特点

| 特点 | 说明 |
|------|------|
| 节省磁盘空间 | 所有项目共享依赖存储 |
| 安装速度快 | 并行安装、硬链接 |
| 严格的依赖管理 | 防止幽灵依赖 |
| Monorepo支持 | 内置workspace支持 |
| 兼容npm | 支持npm生态 |

### 与npm/yarn对比

| 特性 | pnpm | npm | yarn |
|------|------|-----|------|
| 磁盘占用 | 最少 | 多 | 中等 |
| 安装速度 | 快 | 慢 | 快 |
| 幽灵依赖 | 防止 | 允许 | 允许 |
| Monorepo | 内置 | 需workspaces | 需workspaces |
| 依赖存储 | 硬链接 | 复制 | 复制 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 日常开发 | 替代npm进行包管理 |
| Monorepo | 多包仓库管理 |
| CI/CD | 快速安装依赖 |
| 企业项目 | 节省磁盘空间 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://pnpm.io/zh/)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| pnpm 10.12 | 2026年4月 | 性能优化、新特性 |
| pnpm 10.0 | 2025年10月 | Node.js 22支持 |
| pnpm 9.0 | 2024年3月 | 新的lockfile格式 |
| pnpm 8.0 | 2023年2月 | 性能改进 |

---

## 二、安装方法

### 2.1 全局安装

**使用npm安装**：

```bash
npm install -g pnpm
```

**使用独立脚本安装**：

```bash
# Windows (PowerShell)
iwr https://get.pnpm.io/install.ps1 -useb | iex

# macOS/Linux
curl -fsSL https://get.pnpm.io/install.sh | sh -

# 使用Homebrew (macOS)
brew install pnpm

# 使用winget (Windows)
winget install pnpm
```

### 2.2 使用Corepack

Node.js 16.13+内置Corepack，可直接启用：

```bash
# 启用Corepack
corepack enable

# 启用pnpm
corepack prepare pnpm@latest --activate
```

### 2.3 验证安装

```bash
# 查看版本
pnpm --version

# 查看帮助
pnpm --help
```

---

## 三、常用命令

### 3.1 项目初始化

```bash
# 初始化package.json
pnpm init

# 创建项目（交互式）
pnpm create

# 使用模板创建项目
pnpm create vite my-app
pnpm create next-app my-app
pnpm create astro my-app
```

### 3.2 安装依赖

```bash
# 安装所有依赖
pnpm install

# 安装生产依赖
pnpm add <package>

# 安装开发依赖
pnpm add -D <package>

# 安装全局依赖
pnpm add -g <package>

# 安装特定版本
pnpm add <package>@<version>
pnpm add <package>@latest

# 安装多个包
pnpm add react react-dom
```

### 3.3 移除依赖

```bash
# 移除依赖
pnpm remove <package>

# 移除开发依赖
pnpm remove -D <package>

# 移除全局依赖
pnpm remove -g <package>

# 移除多个包
pnpm remove react react-dom
```

### 3.4 更新依赖

```bash
# 检查过期依赖
pnpm outdated

# 更新依赖
pnpm update

# 更新到最新版本
pnpm update --latest

# 更新特定包
pnpm update <package>

# 更新交互式
pnpm update --interactive
```

### 3.5 运行脚本

```bash
# 运行package.json中的脚本
pnpm run <script>

# 运行开发服务器
pnpm dev
pnpm run dev

# 运行构建
pnpm build

# 运行测试
pnpm test

# 直接执行命令
pnpm exec <command>
pnpm dlx <command>
```

### 3.6 其他命令

```bash
# 查看包信息
pnpm info <package>

# 搜索包
pnpm search <keyword>

# 列出已安装的包
pnpm list
pnpm list --depth=0

# 清理缓存
pnpm store prune

# 检查依赖问题
pnpm audit

# 修复依赖问题
pnpm audit --fix
```

---

## 四、配置文件

### 4.1 .npmrc配置

```ini
# 设置镜像源
registry=https://registry.npmmirror.com

# 设置存储位置
store-dir=~/.pnpm-store

# 设置缓存位置
cache-dir=~/.pnpm-cache

# 设置代理
proxy=http://127.0.0.1:7890

# 严格对等依赖
strict-peer-dependencies=true

# 自动安装对等依赖
auto-install-peers=true

# shamefully-hoist（提升依赖）
shamefully-hoist=true
```

### 4.2 常用配置命令

```bash
# 设置镜像源
pnpm config set registry https://registry.npmmirror.com

# 查看配置
pnpm config list

# 删除配置
pnpm config delete <key>
```

---

## 五、Workspace配置

### 5.1 创建Monorepo

**pnpm-workspace.yaml**：

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
  - 'shared/*'
```

**项目结构**：

```
my-monorepo/
├── packages/
│   ├── ui/
│   │   ├── package.json
│   │   └── src/
│   └── utils/
│       ├── package.json
│       └── src/
├── apps/
│   ├── web/
│   │   ├── package.json
│   │   └── src/
│   └── admin/
│       ├── package.json
│       └── src/
├── pnpm-workspace.yaml
├── package.json
└── pnpm-lock.yaml
```

### 5.2 Workspace命令

```bash
# 安装所有workspace依赖
pnpm install

# 在特定包中运行命令
pnpm --filter <package-name> <command>

# 在所有包中运行命令
pnpm -r <command>

# 在特定包中添加依赖
pnpm --filter <package-name> add <dependency>

# 添加workspace内部依赖
pnpm --filter @myorg/web add @myorg/ui

# 构建特定包
pnpm --filter @myorg/ui build

# 运行所有包的测试
pnpm -r test
```

### 5.3 包间依赖

**package.json**：

```json
{
  "name": "@myorg/web",
  "dependencies": {
    "@myorg/ui": "workspace:*",
    "@myorg/utils": "workspace:^"
  }
}
```

**workspace协议**：

| 协议 | 说明 |
|------|------|
| `workspace:*` | 使用最新版本 |
| `workspace:^` | 使用兼容版本 |
| `workspace:~` | 使用相近版本 |
| `workspace:./path` | 使用相对路径 |

### 5.4 根目录package.json

```json
{
  "name": "my-monorepo",
  "private": true,
  "scripts": {
    "dev": "pnpm -r dev",
    "build": "pnpm -r build",
    "test": "pnpm -r test"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

---

## 六、与npm对比

### 6.1 命令对照

| npm | pnpm |
|-----|------|
| `npm install` | `pnpm install` |
| `npm install <pkg>` | `pnpm add <pkg>` |
| `npm install -D <pkg>` | `pnpm add -D <pkg>` |
| `npm install -g <pkg>` | `pnpm add -g <pkg>` |
| `npm uninstall <pkg>` | `pnpm remove <pkg>` |
| `npm update` | `pnpm update` |
| `npm run <script>` | `pnpm <script>` |
| `npx <cmd>` | `pnpm dlx <cmd>` |
| `npm init` | `pnpm init` |

### 6.2 依赖结构差异

**npm结构**：

```
node_modules/
├── react/
├── react-dom/
└── lodash/
    └── node_modules/
        └── 其他依赖/
```

**pnpm结构**：

```
node_modules/
├── .pnpm/              # 硬链接存储
│   ├── react@18.0.0/
│   ├── react-dom@18.0.0/
│   └── lodash@4.0.0/
├── react/              # 符号链接
├── react-dom/          # 符号链接
└── lodash/             # 符号链接
```

### 6.3 幽灵依赖

**npm允许**：

```js
// 即使没有在package.json中声明
// 也可以使用（幽灵依赖）
import lodash from 'lodash';
```

**pnpm防止**：

```js
// 必须在package.json中声明才能使用
// 否则会报错
import lodash from 'lodash'; // Error!
```

**解决方案**：

```bash
# 使用shamefully-hoist提升依赖
pnpm config set shamefully-hoist true
```

---

## 七、最佳实践

### 7.1 镜像源配置

```bash
# 使用淘宝镜像
pnpm config set registry https://registry.npmmirror.com

# 临时使用镜像
pnpm install --registry=https://registry.npmmirror.com
```

### 7.2 锁文件管理

```bash
# 提交lock文件到版本控制
git add pnpm-lock.yaml

# 从lock文件安装
pnpm install --frozen-lockfile
```

### 7.3 CI/CD配置

```yaml
# GitHub Actions
- name: Setup pnpm
  uses: pnpm/action-setup@v2
  with:
    version: 10

- name: Install dependencies
  run: pnpm install --frozen-lockfile

- name: Build
  run: pnpm build
```

### 7.4 清理存储

```bash
# 清理未使用的包
pnpm store prune

# 清理项目依赖
rm -rf node_modules
pnpm install
```

---

## 八、常见问题

### 8.1 依赖找不到

**问题**：`Cannot find module 'xxx'`

**解决**：

```bash
# 添加缺失的依赖
pnpm add xxx

# 或使用shamefully-hoist
pnpm config set shamefully-hoist true
```

### 8.2 对等依赖警告

**问题**：`WARN Issues with peer dependencies found`

**解决**：

```bash
# 自动安装对等依赖
pnpm config set auto-install-peers true

# 或忽略对等依赖
pnpm install --ignore-scripts
```

### 8.3 迁移到pnpm

```bash
# 删除现有依赖
rm -rf node_modules package-lock.json yarn.lock

# 创建pnpm-workspace.yaml（如果需要）
echo "packages:\n  - 'packages/*'" > pnpm-workspace.yaml

# 安装依赖
pnpm import  # 从lock文件导入
pnpm install
```

---

## 九、学习资源

- [pnpm官网](https://pnpm.io/zh/)
- [pnpm文档](https://pnpm.io/zh/motivation)
- [pnpm GitHub](https://github.com/pnpm/pnpm)
- [Workspace文档](https://pnpm.io/zh/workspaces)

---

[← 上一篇](02-前端工程化.md) | [返回目录](../README.md) | [下一篇 →](04-Biome代码工具.md)
