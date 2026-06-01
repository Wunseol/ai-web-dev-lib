# Docker部署实战

> **Docker部署实战**：AI应用Dockerfile编写、镜像优化与部署流程

> **官方文档**：[Docker文档](https://docs.docker.com/) · [Docker Compose](https://docs.docker.com/compose/) · [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
> **GitHub**：[NVIDIA/nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit)
> **最新版本**：Docker v28.0 · NVIDIA Container Toolkit v1.17
> **文档版本**：v1.0
> **更新时间**：2026-05-06

📌 **版本要求**：
- Docker >= 24.0
- Docker Compose >= 2.20
- NVIDIA Container Toolkit >= 1.14（GPU部署）
- NVIDIA Driver >= 525.0（GPU部署）

---

## 一、AI应用Dockerfile

### 1.1 基础镜像选择

| 基础镜像 | 大小 | 适用场景 |
|----------|------|----------|
| python:3.11-slim | ~150MB | 纯Python应用 |
| nvidia/cuda:12.4-base | ~500MB | GPU推理 |
| nvidia/cuda:12.4-devel | ~3GB | GPU训练/编译 |
| pytorch/pytorch:2.5-cuda12 | ~5GB | PyTorch应用 |

### 1.2 FastAPI应用Dockerfile

```dockerfile
FROM python:3.11-slim AS builder

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /root/.local /root/.local
COPY . .

ENV PATH=/root/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 1.3 GPU推理Dockerfile

```dockerfile
FROM nvidia/cuda:12.4.1-base-ubuntu22.04

RUN apt-get update && apt-get install -y \
    python3 python3-pip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt

COPY . .

ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

EXPOSE 8000

CMD ["python3", "-m", "vllm.entrypoints.openai.api_server", \
     "--model", "/models/qwen-7b", \
     "--host", "0.0.0.0", "--port", "8000"]
```

### 1.4 多阶段构建

```dockerfile
FROM python:3.11 AS builder

WORKDIR /build
COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /install /usr/local
COPY src/ ./src/
COPY config/ ./config/

ENV PYTHONPATH=/app
ENV PYTHONUNBUFFERED=1

RUN useradd -m appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 二、镜像优化

### 2.1 镜像大小优化

| 优化手段 | 效果 | 说明 |
|----------|------|------|
| 多阶段构建 | 减少50-70% | 编译依赖不进入最终镜像 |
| slim镜像 | 减少40-60% | 使用slim/alpine基础镜像 |
| .dockerignore | 减少10-30% | 排除不必要文件 |
| 层合并 | 减少10-20% | 合并RUN指令 |
| 清理缓存 | 减少5-15% | 安装后清理apt/pip缓存 |

### 2.2 .dockerignore

```
.git
.github
__pycache__
*.pyc
*.pyo
.pytest_cache
.mypy_cache
.venv
venv
.env
*.md
docs/
tests/
.dockerignore
Dockerfile
docker-compose*.yml
```

### 2.3 构建缓存优化

```dockerfile
# 依赖层（变化少，缓存命中高）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 应用层（变化多，缓存命中低）
COPY . .
```

---

## 三、Docker Compose部署

### 3.1 AI应用编排

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - REDIS_URL=redis://redis:6379
      - QDRANT_URL=http://qdrant:6333
    depends_on:
      - redis
      - qdrant
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 4G

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped

  qdrant:
    image: qdrant/qdrant:v1.12
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
    restart: unless-stopped

  llm:
    image: vllm/vllm-openai:v0.8.5
    ports:
      - "8001:8000"
    volumes:
      - ./models:/models
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    command: >
      --model /models/qwen-7b
      --gpu-memory-utilization 0.9
      --max-model-len 4096
    restart: unless-stopped

volumes:
  redis_data:
  qdrant_data:
```

### 3.2 启动与管理

```bash
# 启动所有服务
docker compose up -d

# 查看日志
docker compose logs -f api

# 重启单个服务
docker compose restart api

# 扩容
docker compose up -d --scale api=3

# 停止
docker compose down
```

---

## 四、GPU容器部署

### 4.1 NVIDIA Container Toolkit安装

```bash
# Ubuntu
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### 4.2 验证GPU访问

```bash
docker run --rm --gpus all nvidia/cuda:12.4-base-ubuntu22.04 nvidia-smi
```

---

## 五、部署流程

### 5.1 CI/CD集成

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /app
            docker compose pull
            docker compose up -d
```

---

## 六、学习资源

- [Docker文档](https://docs.docker.com/)
- [Docker Compose文档](https://docs.docker.com/compose/)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
- [Docker最佳实践](https://docs.docker.com/develop/dev-best-practices/)

---

> **详细学习请参考**: [Docker容器化](./01-Docker容器化.md) · [容器编排](./02-容器编排.md) · [GitHub Actions实战](../../12-项目管理/04-CI-CD/02-GitHub Actions实战.md)


---

[← 上一篇](./02-容器编排.md) | [返回目录](../README.md) | [下一篇 →](./04-故障排查手册.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
