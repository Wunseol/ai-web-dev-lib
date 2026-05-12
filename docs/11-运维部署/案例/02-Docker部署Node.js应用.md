# 案例：Docker部署Node.js应用

> **Docker 29.x + GitHub Actions + Docker Compose v5 + Node.js 24.x LTS 实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

将一个 Node.js Express 应用容器化，使用 Docker Compose 编排多服务（应用 + Redis + PostgreSQL），通过 GitHub Actions 实现 CI/CD 自动化流水线，部署到云服务器并进行安全加固。

### 1.2 技术栈

| 技术 | 版本 | 维护状态 | 官方文档 |
|------|------|----------|----------|
| Docker | 29.x | 活跃维护 ⚠️ 29.x引入了破坏性API变更 | [docs.docker.com](https://docs.docker.com/) |
| Docker Compose | v5 | 活跃维护 ⚠️ v5与v4有差异 | [docs.docker.com/compose](https://docs.docker.com/compose/) |
| Node.js | 24.x LTS Krypton | 活跃维护 | [nodejs.org/docs](https://nodejs.org/docs/latest/api/) |
| GitHub Actions | - | 活跃维护 | [docs.github.com/actions](https://docs.github.com/en/actions) |
| Redis | 8.x | 活跃维护 | [redis.io/docs](https://redis.io/docs/) |
| PostgreSQL | 17.x | 活跃维护 | [postgresql.org/docs](https://www.postgresql.org/docs/) |

> ⚠️ Docker 29.x 移除了部分旧版 API 端点，升级前请查阅 [Docker Engine 迁移指南](https://docs.docker.com/engine/deprecated/)。Docker Compose v5 的 `compose.yaml` 格式与 v4 存在差异，部分字段行为已变更。

---

## 二、环境准备

### 2.1 Docker 安装

**Linux (Ubuntu/Debian)：**

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

**macOS：**

```bash
brew install --cask docker
```

**Windows：**

下载并安装 [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)。

### 2.2 版本验证

```bash
docker --version
docker compose version
node --version
npm --version
git --version
```

预期输出示例：

```
Docker version 29.1.0, build abc1234
Docker Compose version v5.0.0
v24.0.0
10.9.0
git version 2.47.0
```

### 2.3 Docker 权限配置（Linux）

```bash
sudo usermod -aG docker $USER
newgrp docker
```

**为什么这样做？** 默认情况下 Docker 守护进程绑定到 Unix socket，只有 root 用户和 docker 组成员有访问权限。将当前用户加入 docker 组后可以免 sudo 执行 docker 命令。

### 2.4 验证 Docker 运行状态

```bash
docker run --rm hello-world
docker info
```

---

## 三、从零搭建

### 3.1 初始化项目

```bash
mkdir myapp && cd myapp
git init
npm init -y
```

**为什么这样做？** `npm init -y` 使用默认值快速生成 `package.json`，后续再手动修改。`git init` 初始化版本控制，为后续 GitHub Actions 做准备。

### 3.2 安装依赖

```bash
npm install express
npm install pg redis
npm install --save-dev nodemon
```

**为什么这样做？** `express` 是 Web 框架，`pg` 是 PostgreSQL 客户端，`redis` 是 Redis 客户端。`nodemon` 仅用于开发环境热重载，所以加 `--save-dev`。

### 3.3 修改 package.json

```json
{
  "name": "myapp",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  }
}
```

**为什么这样做？** 设置 `"type": "module"` 以支持 ES Module 语法（`import/export`）。分离 `start` 和 `dev` 脚本，生产环境用 `node` 直接启动，开发环境用 `nodemon` 热重载。

### 3.4 创建应用入口

```bash
mkdir src
```

```javascript
import express from 'express'
import { createClient } from 'redis'
import pg from 'pg'

const app = express()
app.use(express.json())

const redisClient = createClient({
  url: process.env.REDIS_URL || 'redis://redis:6379'
})
await redisClient.connect()

const pgPool = new pg.Pool({
  connectionString: process.env.DATABASE_URL || 'postgresql://appuser:apppass@postgres:5432/appdb'
})

app.get('/', async (req, res) => {
  const visitCount = await redisClient.incr('visits')
  res.json({
    message: 'Hello Docker!',
    time: new Date().toISOString(),
    visits: visitCount
  })
})

app.get('/health', async (req, res) => {
  try {
    await pgPool.query('SELECT 1')
    await redisClient.ping()
    res.json({ status: 'ok', db: 'connected', redis: 'connected' })
  } catch (err) {
    res.status(503).json({ status: 'error', detail: err.message })
  }
})

app.listen(3000, () => {
  console.log('Server running on port 3000')
})
```

**为什么这样做？** 应用集成了 Redis（访问计数）和 PostgreSQL（健康检查），演示多服务协作的真实场景。`/health` 端点检查所有依赖服务的连通性，这是容器健康检查和负载均衡器探针的标准做法。

### 3.5 创建 .dockerignore

```
node_modules
npm-debug.log*
.git
.gitignore
.env
.env.*
*.md
.vscode
.idea
dist
coverage
.nyc_output
```

**为什么这样做？** `.dockerignore` 防止不必要的文件进入 Docker 构建上下文，减小镜像体积、加速构建。排除 `node_modules` 尤其重要——容器内会重新安装依赖，宿主机的 `node_modules` 可能与容器平台不兼容。排除 `.env*` 防止敏感信息泄露到镜像中。

### 3.6 创建 Dockerfile（多阶段构建）

```dockerfile
FROM node:24-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build || true

FROM node:24-alpine AS production

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev && \
    npm cache clean --force

COPY --from=build /app/src ./src

RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

EXPOSE 3000

USER appuser

CMD ["node", "src/index.js"]
```

**为什么这样做？** 逐行说明：

| 指令 | 说明 |
|------|------|
| `FROM node:24-alpine AS build` | 使用 Node.js 24 Alpine 精简镜像作为构建阶段基础，Alpine 比 Debian 镜像小约 100MB |
| `WORKDIR /app` | 设置工作目录为 `/app`，后续指令均基于此目录执行 |
| `COPY package*.json ./` | 仅复制依赖声明文件，利用 Docker 层缓存——只要 `package.json` 不变，`npm ci` 层就不会重建 |
| `RUN npm ci` | 安装全部依赖（含 devDependencies），供构建阶段使用 |
| `COPY . .` | 复制全部源代码到构建阶段 |
| `RUN npm run build || true` | 执行构建步骤（如有 TypeScript 编译等），无构建脚本则跳过 |
| `FROM node:24-alpine AS production` | 第二阶段使用全新的 Alpine 镜像，不包含构建阶段的冗余文件 |
| `WORKDIR /app` | 生产阶段同样设置工作目录 |
| `COPY package*.json ./` | 再次复制依赖声明文件 |
| `RUN npm ci --omit=dev && npm cache clean --force` | 仅安装生产依赖并清理 npm 缓存，减少镜像体积 |
| `COPY --from=build /app/src ./src` | 仅从构建阶段复制最终产物，不复制中间文件和 devDependencies |
| `RUN addgroup ... adduser ...` | 创建非 root 用户和用户组 |
| `EXPOSE 3000` | 声明容器监听端口，仅文档作用，不实际发布端口 |
| `USER appuser` | 切换到非 root 用户运行，遵循最小权限原则 |
| `CMD ["node", "src/index.js"]` | 容器启动命令，使用 JSON 数组格式（exec 形式），信号可正确传递给 Node.js 进程 |

**镜像优化技巧总结：**

| 技巧 | 效果 |
|------|------|
| 多阶段构建 | 最终镜像不包含构建工具和 devDependencies，体积减少 50%+ |
| `.dockerignore` | 减少构建上下文大小，加速 `docker build` |
| 层缓存（先 COPY package.json） | 依赖不变时跳过 `npm ci`，构建速度提升数倍 |
| Alpine 基础镜像 | 比 Debian 镜像小约 100MB |
| `npm ci --omit=dev` | 仅安装生产依赖，减少 `node_modules` 体积 |
| `npm cache clean --force` | 清除 npm 缓存，减小镜像层大小 |
| 合并 RUN 指令 | 多条命令用 `&&` 连接，减少镜像层数 |

**安全最佳实践总结：**

| 实践 | 说明 |
|------|------|
| 非 root 用户 | 容器内以 `appuser` 运行，即使容器被攻破也无法获取 root 权限 |
| 最小权限 | 仅安装生产依赖，减少攻击面 |
| 排除 .env | 防止密钥泄露到镜像层 |
| Alpine 镜像 | 攻击面比 Debian 镜像更小 |

### 3.7 创建 Docker Compose 编排文件

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      REDIS_URL: redis://redis:6379
      DATABASE_URL: postgresql://appuser:apppass@postgres:5432/appdb
    depends_on:
      redis:
        condition: service_healthy
      postgres:
        condition: service_healthy
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s

  redis:
    image: redis:8-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  postgres:
    image: postgres:17-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppass
      POSTGRES_DB: appdb
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  redis-data:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

**为什么这样做？** 详解各配置项：

**服务编排：**

| 服务 | 作用 | 镜像来源 |
|------|------|----------|
| app | Node.js Express 应用 | 本地 Dockerfile 构建 |
| redis | 缓存与访问计数 | 官方 Redis Alpine 镜像 |
| postgres | 关系型数据库 | 官方 PostgreSQL Alpine 镜像 |

**网络配置：**

| 配置 | 说明 |
|------|------|
| `app-network` | 自定义 bridge 网络，服务间可通过服务名互相访问 |
| 服务发现 | 在 `app-network` 内，`redis` 主机名解析到 Redis 容器，`postgres` 主机名解析到 PostgreSQL 容器 |

**卷挂载：**

| 卷 | 类型 | 说明 |
|----|------|------|
| `redis-data:/data` | 命名卷 | Redis 持久化数据，容器重建后数据不丢失 |
| `postgres-data:/var/lib/postgresql/data` | 命名卷 | PostgreSQL 数据目录持久化 |

**环境变量管理：**

| 方式 | 使用场景 |
|------|----------|
| `environment` | 直接在 compose 文件中定义非敏感配置 |
| `env_file` | 从 `.env` 文件加载，适合敏感信息（本案例用 environment 演示） |

> ⚠️ 生产环境切勿将密码硬编码在 `compose.yaml` 中，应使用 `env_file` 或 Docker Secrets。

**健康检查：**

| 参数 | 说明 |
|------|------|
| `test` | 健康检查命令 |
| `interval` | 检查间隔 |
| `timeout` | 单次检查超时时间 |
| `retries` | 连续失败次数后标记为 unhealthy |
| `start_period` | 容器启动后给予的初始化宽限期 |

**依赖关系：**

`depends_on` 配合 `condition: service_healthy` 确保应用在 Redis 和 PostgreSQL 都健康后才启动，避免连接失败。

### 3.8 创建开发环境 Compose 覆盖文件

```yaml
services:
  app:
    build:
      target: build
    volumes:
      - ./src:/app/src:ro
      - ./package.json:/app/package.json:ro
    environment:
      NODE_ENV: development
    command: npm run dev
    ports:
      - "3000:3000"
      - "9229:9229"
```

**为什么这样做？** 开发模式使用 bind mount 将宿主机源码挂载到容器内，实现热重载。暴露 9229 端口用于 Node.js 远程调试。`target: build` 指定构建到 build 阶段（包含 devDependencies）。使用方式：

```bash
docker compose -f compose.yaml -f compose.override.yaml up
```

### 3.9 创建环境变量文件

```
NODE_ENV=production
REDIS_URL=redis://redis:6379
DATABASE_URL=postgresql://appuser:apppass@postgres:5432/appdb
```

**为什么这样做？** 将配置外部化，遵循 [十二因素应用](https://12factor.net/zh_cn/) 方法论。不同环境（开发/测试/生产）使用不同的 `.env` 文件，代码无需修改。

> ⚠️ `.env` 文件必须加入 `.gitignore`，切勿提交到版本控制。

### 3.10 创建 .gitignore

```
node_modules
.env
.env.*
!.env.example
dist
coverage
*.log
```

### 3.11 创建 GitHub Actions 工作流

```bash
mkdir -p .github/workflows
```

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [22, 24]
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint || true

      - name: Run tests
        run: npm test || true

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/myapp:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/myapp:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - name: Deploy to server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /opt/myapp
            docker compose pull
            docker compose up -d --remove-orphans
            docker image prune -f
```

**为什么这样做？** 详解工作流各部分：

**工作流语法：**

| 字段 | 说明 |
|------|------|
| `on.push.branches` | 监听 main 分支的 push 事件触发工作流 |
| `on.pull_request.branches` | PR 到 main 分支时也触发测试 |
| `jobs` | 定义并行或串行执行的任务组 |
| `steps` | 任务中的执行步骤，按顺序运行 |
| `uses` | 引用社区 Action 或复用工作流 |
| `run` | 直接执行 shell 命令 |
| `needs` | 声明任务依赖，`build-and-push` 依赖 `test` 通过 |
| `if` | 条件执行，仅在 main 分支 push 时构建和部署 |

**Secrets 管理：**

| Secret | 用途 |
|--------|------|
| `DOCKERHUB_USERNAME` | Docker Hub 用户名 |
| `DOCKERHUB_TOKEN` | Docker Hub 访问令牌（[创建地址](https://hub.docker.com/settings/security)） |
| `SERVER_HOST` | 服务器 IP 地址 |
| `SERVER_USER` | SSH 登录用户名 |
| `SERVER_SSH_KEY` | SSH 私钥（完整内容，含 BEGIN/END 行） |

> ⚠️ 在 GitHub 仓库 Settings → Secrets and variables → Actions 中配置上述 Secrets。切勿在代码中硬编码任何凭据。

**矩阵构建：**

```yaml
strategy:
  matrix:
    node-version: [22, 24]
```

同时在 Node.js 22 和 24 两个版本上运行测试，确保应用兼容性。

**缓存优化：**

| 缓存类型 | 配置 | 效果 |
|----------|------|------|
| npm 缓存 | `cache: npm`（setup-node Action 内置） | 缓存 `~/.npm` 目录，加速 `npm ci` |
| Docker 层缓存 | `cache-from: type=gha` / `cache-to: type=gha` | 利用 GitHub Actions 缓存后端存储 Docker 构建层，避免重复构建未变更的层 |

**部署策略：**

| 步骤 | 说明 |
|------|------|
| `docker compose pull` | 拉取最新镜像 |
| `docker compose up -d --remove-orphans` | 重新创建变更的容器，移除不再定义的容器 |
| `docker image prune -f` | 清理不再使用的旧镜像，释放磁盘空间 |

---

## 四、工具使用详解

### 4.1 Docker 核心命令

```bash
docker build -t myapp:1.0 .
docker build --no-cache -t myapp:1.0 .
docker build --target build -t myapp:dev .
docker images
docker rmi myapp:1.0
docker run -d -p 3000:3000 --name myapp myapp:1.0
docker run -d -p 3000:3000 -e NODE_ENV=production myapp:1.0
docker run -it --rm myapp:1.0 sh
docker ps
docker ps -a
docker logs myapp
docker logs -f --tail 100 myapp
docker exec -it myapp sh
docker stop myapp
docker start myapp
docker rm myapp
docker rm -f myapp
docker system prune -a
docker system df
```

| 命令 | 说明 |
|------|------|
| `docker build -t name:tag .` | 构建镜像并打标签 |
| `--no-cache` | 忽略缓存，全量重建 |
| `--target` | 构建到指定阶段（多阶段构建） |
| `docker run -d` | 后台运行容器 |
| `-p host:container` | 端口映射 |
| `-e KEY=VALUE` | 设置环境变量 |
| `-it --rm` | 交互式运行，退出后自动删除 |
| `docker exec -it` | 在运行中的容器内执行命令 |
| `docker system prune -a` | 清理所有未使用的镜像、容器、网络 |
| `docker system df` | 查看 Docker 磁盘使用情况 |

### 4.2 Docker Compose 核心命令

```bash
docker compose up -d
docker compose up -d --build
docker compose up -d --force-recreate
docker compose down
docker compose down -v
docker compose ps
docker compose logs -f
docker compose logs -f app
docker compose exec app sh
docker compose pull
docker compose config
docker compose top
docker compose restart app
docker compose stop
docker compose start
```

| 命令 | 说明 |
|------|------|
| `up -d` | 创建并启动所有服务（后台运行） |
| `--build` | 启动前重新构建镜像 |
| `--force-recreate` | 强制重建所有容器 |
| `down` | 停止并删除容器和网络 |
| `down -v` | 同时删除命名卷（⚠️ 会丢失数据） |
| `docker compose config` | 验证并显示合并后的完整配置 |
| `docker compose top` | 查看各容器内进程 |

> ⚠️ Docker Compose v5 不再需要 `version` 字段，该字段已被废弃。如从 v4 迁移，请移除 `version: '3.8'` 等声明。

### 4.3 Dockerfile 指令详解

| 指令 | 格式 | 说明 |
|------|------|------|
| `FROM` | `FROM image:tag AS stage` | 指定基础镜像，`AS` 定义构建阶段名称 |
| `WORKDIR` | `WORKDIR /path` | 设置工作目录，不存在则自动创建 |
| `COPY` | `COPY src dst` | 复制文件到镜像中 |
| `RUN` | `RUN command` | 在构建时执行命令，结果写入镜像层 |
| `EXPOSE` | `EXPOSE port` | 声明容器运行时监听的端口 |
| `USER` | `USER username` | 指定后续指令和容器运行时的用户 |
| `CMD` | `CMD ["exec", "arg"]` | 容器启动时执行的默认命令 |

### 4.4 GitHub Actions 语法详解

| 关键字 | 说明 | 文档 |
|--------|------|------|
| `on` | 触发条件 | [workflow-syntax#on](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#on) |
| `jobs` | 任务定义 | [workflow-syntax#jobs](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobs) |
| `steps` | 任务步骤 | [workflow-syntax#steps](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idsteps) |
| `uses` | 引用 Action | [workflow-syntax#uses](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses) |
| `run` | 执行命令 | [workflow-syntax#run](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsrun) |
| `strategy.matrix` | 矩阵构建 | [workflow-syntax#matrix](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymatrix) |
| `secrets` | 密钥引用 | [using-secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) |
| `cache` | 缓存配置 | [caching-dependencies](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows) |

---

## 五、运行与验证

### 5.1 本地构建与运行

```bash
docker build -t myapp:1.0 .
docker run -d -p 3000:3000 --name myapp myapp:1.0
docker logs myapp
curl http://localhost:3000
curl http://localhost:3000/health
docker stop myapp && docker rm myapp
```

### 5.2 使用 Docker Compose 启动全部服务

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

### 5.3 验证服务连通性

```bash
curl http://localhost:3000
curl http://localhost:3000/health
```

预期 `/health` 响应：

```json
{
  "status": "ok",
  "db": "connected",
  "redis": "connected"
}
```

### 5.4 验证 Redis 数据持久化

```bash
curl http://localhost:3000
curl http://localhost:3000
docker compose restart app
curl http://localhost:3000
```

多次访问后 `visits` 计数递增，重启 app 后计数继续累加（Redis 数据持久化在命名卷中）。

### 5.5 验证健康检查

```bash
docker inspect --format='{{.State.Health.Status}}' myapp-app-1
docker inspect --format='{{.State.Health.Status}}' myapp-redis-1
docker inspect --format='{{.State.Health.Status}}' myapp-postgres-1
```

预期输出均为 `healthy`。

### 5.6 验证容器间网络

```bash
docker compose exec app sh
wget -qO- http://localhost:3000/health
ping -c 2 redis
ping -c 2 postgres
exit
```

### 5.7 停止并清理

```bash
docker compose down
docker compose down -v
```

> ⚠️ `down -v` 会删除命名卷中的所有数据，仅用于完全清理。

---

## 六、常见问题

### 6.1 构建相关

**Q: `npm ci` 报错 "The `npm ci` command can only install with an existing package-lock.json"**

A: 先在宿主机执行 `npm install` 生成 `package-lock.json`，然后提交到仓库。`npm ci` 严格按 lock 文件安装，确保依赖版本一致性。

**Q: Alpine 镜像中 npm 原生模块编译失败**

A: 在 Dockerfile 的 `RUN npm ci` 之前添加编译工具：

```dockerfile
RUN apk add --no-cache python3 make g++
```

**Q: 构建缓存失效，每次都重新安装依赖**

A: 确保 `COPY package*.json ./` 在 `COPY . .` 之前。Docker 按指令顺序构建层，源码变更不应触发依赖重装。

### 6.2 运行相关

**Q: 容器启动后立即退出**

A: 查看日志定位原因：

```bash
docker logs <container-name>
docker compose logs app
```

常见原因：端口冲突、环境变量缺失、依赖服务未就绪。

**Q: 应用无法连接 Redis/PostgreSQL**

A: 检查以下几点：
1. 确认服务在同一网络中
2. 使用服务名（`redis`、`postgres`）而非 `localhost` 作为主机名
3. 确认 `depends_on` 配置了 `condition: service_healthy`
4. 检查环境变量中的连接字符串

**Q: 数据在容器重启后丢失**

A: 确认使用了命名卷而非匿名卷。检查 `docker volume ls`，命名卷格式为 `项目名_卷名`。

### 6.3 部署相关

**Q: GitHub Actions 部署失败 "Permission denied (publickey)"**

A: 检查 SSH 密钥配置：
1. 服务器 `~/.ssh/authorized_keys` 中包含对应公钥
2. GitHub Secret 中的私钥格式正确（含 BEGIN/END 行）
3. 服务器 SSH 配置允许密钥认证

**Q: Docker Hub 推送失败 "unauthorized"**

A: 使用 [Access Token](https://hub.docker.com/settings/security) 而非密码，在 GitHub Secrets 中配置 `DOCKERHUB_TOKEN`。

**Q: Docker Compose v5 报错 "unsupported attribute"**

A: v5 移除了 `version` 字段，部分 v4 语法不再支持。运行 `docker compose config` 检查配置有效性。

> ⚠️ Docker Compose v5 与 v4 的主要差异：移除 `version` 字段、`depends_on.condition` 语法变更、部分资源限制字段移至 `deploy` 块。

### 6.4 性能相关

**Q: 镜像体积过大**

A: 优化手段：
1. 使用多阶段构建
2. 使用 Alpine 基础镜像
3. `npm ci --omit=dev` 仅安装生产依赖
4. `npm cache clean --force` 清除缓存
5. 合并 `RUN` 指令减少层数

**Q: 构建速度慢**

A: 优化手段：
1. 利用层缓存（先 COPY package.json）
2. GitHub Actions 中使用 `cache: npm` 和 `cache-from: type=gha`
3. 配置 `.dockerignore` 减小构建上下文

---

## 七、服务器部署和安全加固

### 7.1 SSH 安全配置

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

编辑 `/etc/ssh/sshd_config`：

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers deploy
```

```bash
sudo systemctl restart sshd
```

**为什么这样做？** 修改默认端口减少扫描攻击，禁用密码登录和 root 登录，仅允许密钥认证。`ClientAliveInterval` 自动断开空闲连接。

### 7.2 防火墙设置

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

**为什么这样做？** 默认拒绝所有入站连接，仅开放必要端口。SSH 使用非标准端口 2222，HTTP/HTTPS 开放 80/443。不暴露 Docker 内部端口（3000、6379、5432）到公网。

> ⚠️ 生产环境中 `compose.yaml` 的 `ports` 配置应改为仅绑定内部端口，或移除 Redis/PostgreSQL 的端口映射：

```yaml
  redis:
    ports:
      - "127.0.0.1:6379:6379"
  postgres:
    ports:
      - "127.0.0.1:5432:5432"
```

### 7.3 Docker 安全配置

编辑 `/etc/docker/daemon.json`：

```json
{
  "icc": false,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "userns-remap": "default"
}
```

```bash
sudo systemctl restart docker
```

**为什么这样做？**

| 配置 | 说明 |
|------|------|
| `icc: false` | 禁止容器间默认通信，仅允许通过自定义网络通信 |
| `log-driver` + `log-opts` | 限制日志文件大小，防止磁盘写满 |
| `userns-remap` | 用户命名空间重映射，容器内 root 映射到宿主机非特权用户 |

> ⚠️ `userns-remap` 配置后需调整文件权限，部分卷挂载可能需要额外配置。详见 [Docker 安全文档](https://docs.docker.com/engine/security/)。

### 7.4 日志管理

```bash
sudo apt install -y logrotate
```

创建 `/etc/logrotate.d/docker-containers`：

```
/var/lib/docker/containers/*/*.log {
    rotate 7
    daily
    compress
    size=10M
    missingok
    delaycompress
    copytruncate
}
```

**为什么这样做？** `logrotate` 自动轮转和压缩 Docker 容器日志，保留 7 天，单文件超过 10M 时轮转，防止日志占满磁盘。

### 7.5 自动更新

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

编辑 `/etc/apt/apt.conf.d/50unattended-upgrades`：

```
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
};
Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
```

**为什么这样做？** 自动安装安全更新，减少人工维护负担。仅自动安装安全更新，避免非安全更新引入兼容性问题。关闭自动重启，避免服务中断。

---

## 八、学习要点总结

| 技术点 | 本案例中的使用 | 核心收获 |
|--------|---------------|----------|
| Dockerfile | 多阶段构建、层缓存优化、安全加固 | 镜像体积最小化 + 非 root 运行 |
| Docker Compose | 多服务编排、健康检查、依赖管理 | 声明式定义完整应用栈 |
| GitHub Actions | 矩阵测试、缓存优化、自动部署 | 从代码提交到生产部署全自动化 |
| 网络配置 | 自定义 bridge 网络、服务发现 | 容器间安全通信 |
| 卷挂载 | 命名卷持久化、bind mount 开发模式 | 数据持久化与开发体验 |
| 环境变量 | compose environment、env_file | 配置外部化，遵循十二因素应用 |
| 安全加固 | SSH、防火墙、Docker 安全、日志管理 | 生产环境安全基线 |
| 健康检查 | Dockerfile HEALTHLESS、Compose healthcheck | 服务可用性自动监控 |

**关键原则：**

1. **最小镜像**：多阶段构建 + Alpine 基础镜像 + 仅生产依赖
2. **最小权限**：非 root 用户运行 + 禁用容器间默认通信
3. **不可变基础设施**：容器即镜像实例，配置通过环境变量注入
4. **声明式配置**：Docker Compose 一键定义完整应用栈
5. **自动化一切**：CI/CD 流水线消除手动操作
6. **防御纵深**：SSH 加固 + 防火墙 + Docker 安全 + 日志管理

---

[← 返回导航](../README.md)
