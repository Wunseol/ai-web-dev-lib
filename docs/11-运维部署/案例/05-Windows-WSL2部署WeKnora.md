**Windows + WSL2 (Ubuntu) 部署 WeKnora（腾讯开源知识库 RAG 框架）官方标准部署文档**，完全按你上面习惯的结构来写，直接照着做就能成功。

---

# Windows WSL2 (Ubuntu) 部署 WeKnora 官方标准文档

## 一、WeKnora 简介

WeKnora 是腾讯混元团队开源的**企业级文档理解 + RAG 检索框架**，支持 PDF/Word/Excel 等多格式文档入库、向量检索、对接大模型（混元、ChatGLM、Ollama 本地模型等）。

官方推荐部署方式：

**Docker Compose 容器化部署（WSL2 / Linux 原生）**

---

## 二、整体部署架构（官方推荐）

**Windows → WSL2 (Ubuntu) → WSL 内独立安装 Docker → 部署 WeKnora**

⚠️ 重点（和 PandaWiki 一样）

❌ 不要用 Docker Desktop「共享 Docker Engine 给 WSL」

✅ WSL 内自己装 Docker（官方最稳）

---

## 三、环境准备（只需一次，和之前一样）

### 1. 启用 WSL2（管理员 PowerShell）

powershell

```
wsl --install
```

重启电脑后：

powershell

```
wsl --set-default-version 2
wsl -l -v
```

看到 Ubuntu 状态为 Running、版本 2 即可。

### 2. 进入 WSL

powershell

```
wsl
```

提示符变成 `username@PC:/mnt/c/Users/xxx$` 就对了。

---

## 四、WSL 内安装 Docker（关键，和之前一样）

bash

运行

```
curl -fsSL https://get.docker.com | bash
```

校验版本：

bash

运行

```
docker --version
docker compose version
```

要求：

- Docker ≥ 20.10
- Docker Compose ≥ 2.0

启动并开机自启：

bash

运行

```
sudo systemctl enable docker
sudo systemctl start docker
```

测试：

bash

运行

```
docker run hello-world
```

---

## 五、官方部署 WeKnora（两种方式，强烈推荐一键脚本）

### 方式一：官方一键部署（推荐，3–5 分钟）

#### 1. 克隆官方仓库

bash

运行

```
git clone https://github.com/Tencent/WeKnora.git
cd WeKnora
```

#### 2. 生成环境配置文件

bash

运行

```
cp .env.example .env
```

你可以直接用默认配置，也可以 nano .env 改密码 / 端口。

#### 3. 一键启动所有服务（官方标准）

bash

运行

```
./scripts/start_all.sh
```

- 自动拉取 PostgreSQL、Redis、MinIO、后端、前端等镜像
- 自动初始化数据库、创建账号
- 首次约 3–5 分钟（看网速）

#### 启动成功后会输出

plaintext

```
Web UI: http://localhost
API:    http://localhost:8080
```

---

### 方式二：手动部署（进阶）

#### 1. 准备目录与文件

bash

运行

```
git clone https://github.com/Tencent/WeKnora.git
cd WeKnora
cp .env.example .env
```

#### 2. 启动基础版（不含 Ollama）

bash

运行

```
docker compose up -d
```

#### 3. 启动全功能版（含知识图谱 / MinIO）

bash

运行

```
docker compose --profile full up -d
```

#### 4. 查看状态

bash

运行

```
docker compose ps
```

所有容器为 Up 即正常。

---

## 六、浏览器访问 WeKnora

### 1. 拿到 WSL IP

bash

运行

```
hostname -I
```

第一个 IP 就是你的地址，例如：`192.168.105.250`

### 2. 访问地址

- 前端：`http://192.168.105.250`（默认 80 端口）
- 后端 API：`http://192.168.105.250:8080`

### 3. 默认账号密码（官方默认）

- 账号：`admin`
- 密码：`admin123`（首次登录强制修改）

---

## 七、常用查询：IP / 端口 / 账号密码

### 1. 查看访问 IP

bash

运行

```
hostname -I
```

### 2. 查看端口（默认 80/8080）

bash

运行

```
cat .env | grep -E "FRONTEND_PORT|APP_PORT"
```

默认：

- FRONTEND_PORT=80
- APP_PORT=8080

### 3. 查看 / 重置管理员密码

进入 WeKnora 目录：

bash

运行

```
cd WeKnora
docker exec -it weknora-app /bin/bash
# 内部重置密码（官方脚本）
./scripts/reset_admin_pwd.sh
```

---

## 八、服务启停（和 PandaWiki 一样）

### 1. 停止服务（保留数据）

bash

运行

```
cd WeKnora
docker compose down
```

### 2. 彻底关闭（关机前）

bash

运行

```
cd WeKnora
docker compose down
sudo service docker stop
```

### 3. 重启后启动

bash

运行

```
sudo service docker start
cd WeKnora
docker compose up -d
```

### 4. 彻底卸载（删所有数据）

bash

运行

```
cd WeKnora
docker compose down -v
cd .. && rm -rf WeKnora
```

---

## 九、常见问题

### 1. 访问不了 80/8080

放行防火墙：

bash

运行

```
sudo ufw allow 80/tcp
sudo ufw allow 8080/tcp
```

### 2. 与 Docker Desktop 冲突

Docker Desktop → Settings → Resources → WSL Integration

取消勾选：

- Use the WSL2 based engine
- Enable integration with my default WSL distro

然后重启 WSL：

powershell

```
wsl --shutdown
```

### 3. 内存不够

最低：**4GB 内存**

推荐：**8GB+**（本地大模型用 16GB+）

---

## 十、部署完成后可以做什么

- 创建知识库 → 上传 PDF/Word → 自动切分 + 向量化
- 对接大模型：Ollama（本地）、混元、OpenAI 等
- 开启文档问答、智能检索、引用溯源

---

如果你愿意，我可以**下一步直接带你：

1）部署时直接绑定 Ollama 本地模型；2）创建第一个知识库并上传文档测试问答**。

你只要告诉我：**你想先用本地 Ollama 还是直接用云端模型？**
