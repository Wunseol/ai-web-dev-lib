# Docker容器化

> **容器化部署技术**

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Docker文档](https://docs.docker.com/)

Docker是一个开源的容器化平台，可以将应用程序及其依赖打包成轻量级、可移植的容器，是AI应用部署的重要工具。

---

## 一、是什么

Docker通过容器技术实现应用的标准化打包和部署，解决"在我机器上能运行"的问题，是现代软件开发和AI应用部署的基础设施。

### 核心概念

| 概念             | 说明          |
| -------------- | ----------- |
| 镜像(Image)      | 只读模板，包含运行环境 |
| 容器(Container)  | 镜像的运行实例     |
| Dockerfile     | 构建镜像的脚本     |
| Docker Compose | 多容器编排工具     |
| 仓库(Registry)   | 存储和分发镜像     |

### 为什么学习Docker

| 场景     | 说明      |
| ------ | ------- |
| AI应用部署 | 统一运行环境  |
| 依赖管理   | 隔离项目依赖  |
| 团队协作   | 环境一致性   |
| 云端部署   | 容器化部署标准 |

---

## 二、安装配置

### 2.1 安装Docker

**Windows/macOS**：

- 下载Docker Desktop：https://www.docker.com/products/docker-desktop
- 安装并启动

**Linux (Ubuntu)**：

```bash
# 更新包索引
sudo apt-get update

# 安装依赖
sudo apt-get install ca-certificates curl gnupg

# 添加Docker官方GPG密钥
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 安装Docker
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 验证安装
sudo docker run hello-world
```

### 2.2 配置镜像加速

```json
// /etc/docker/daemon.json
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com"
  ]
}
```

```bash
# 重启Docker服务
sudo systemctl restart docker
```

---

## 三、基本命令

### 3.1 镜像操作

```bash
# 搜索镜像
docker search python

# 拉取镜像
docker pull python:3.11

# 查看本地镜像
docker images

# 删除镜像
docker rmi python:3.11

# 构建镜像
docker build -t myapp:latest .
```

### 3.2 容器操作

```bash
# 运行容器
docker run -d --name myapp python:3.11

# 查看运行中的容器
docker ps

# 查看所有容器
docker ps -a

# 停止容器
docker stop myapp

# 启动容器
docker start myapp

# 删除容器
docker rm myapp

# 进入容器
docker exec -it myapp bash
```

### 3.3 日志和调试

```bash
# 查看日志
docker logs myapp

# 实时查看日志
docker logs -f myapp

# 查看容器详情
docker inspect myapp
```

---

## 四、Dockerfile编写

### 4.1 基本结构

```dockerfile
# 基础镜像
FROM python:3.11-slim

# 设置工作目录
WORKDIR /app

# 复制依赖文件
COPY requirements.txt .

# 安装依赖
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用代码
COPY . .

# 暴露端口
EXPOSE 8000

# 启动命令
CMD ["python", "app.py"]
```

### 4.2 常用指令

| 指令      | 说明   | 示例                       |
| ------- | ---- | ------------------------ |
| FROM    | 基础镜像 | FROM python:3.11         |
| WORKDIR | 工作目录 | WORKDIR /app             |
| COPY    | 复制文件 | COPY . .                 |
| RUN     | 执行命令 | RUN pip install xxx      |
| ENV     | 环境变量 | ENV PORT=8000            |
| EXPOSE  | 暴露端口 | EXPOSE 8000              |
| CMD     | 启动命令 | CMD ["python", "app.py"] |

### 4.3 多阶段构建

```dockerfile
# 构建阶段
FROM python:3.11-slim as builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 运行阶段
FROM python:3.11-slim

WORKDIR /app
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY . .

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 4.4 AI应用示例

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# 安装Python依赖
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用
COPY . .

# 设置环境变量
ENV TRANSFORMERS_CACHE=/app/.cache

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 五、Docker Compose

### 5.1 基本语法

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/mydb
      - API_KEY=${API_KEY}
    volumes:
      - ./data:/app/data
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 5.2 常用命令

| 命令                                   | 说明      |
| ------------------------------------ | ------- |
| `docker compose up -d`               | 启动服务    |
| `docker compose down`                | 停止服务    |
| `docker compose logs -f`             | 查看日志    |
| `docker compose ps`                  | 查看状态    |
| `docker compose restart`             | 重启服务    |
| `docker compose up -d --build`       | 重新构建并启动 |
| `docker compose up -d --scale web=3` | 扩展服务    |

### 5.3 AI应用示例

```yaml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    depends_on:
      - ollama

volumes:
  ollama_data:
```

---

## 六、AI应用部署示例

### 6.1 FastAPI应用

**Dockerfile**：

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir fastapi uvicorn

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml**：

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DEEPSEEK_API_KEY=${DEEPSEEK_API_KEY}
```

### 6.2 Ollama部署

```yaml
version: '3.8'

services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

volumes:
  ollama_data:
```

### 6.3 Open WebUI部署

```yaml
version: '3.8'

services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    volumes:
      - open_webui_data:/app/backend/data

volumes:
  open_webui_data:
```

---

## 七、学习资源

- [Docker官方文档](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose文档](https://docs.docker.com/compose/)
- [Docker教程](https://yeasy.gitbook.io/docker_practice/)


---

[返回目录](../README.md) | [下一篇 →](./02-容器编排.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
