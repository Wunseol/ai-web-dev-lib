# DevContainer开发容器学习文档

> **开发环境容器化技术**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是DevContainer

DevContainer（开发容器）是将开发环境容器化的技术，通过Docker容器提供一致的开发环境，确保团队成员使用相同的工具、依赖和配置。

### 1.2 核心优势

| 优势 | 说明 |
|------|------|
| 环境一致性 | 所有开发者使用相同的开发环境 |
| 快速上手 | 新成员可快速搭建开发环境 |
| 环境隔离 | 避免本地环境污染和冲突 |
| 可复现性 | 开发环境可版本化，问题可复现 |
| 团队协作 | 统一的开发工具和配置 |

### 1.3 工作原理

```
开发者 → VS Code Remote → DevContainer → Docker容器 → 开发环境
```

---

## 二、快速开始

### 2.1 前置要求

| 要求 | 说明 |
|------|------|
| Docker Desktop | 安装并运行Docker |
| VS Code | 安装VS Code编辑器 |
| Remote - Containers | 安装VS Code扩展 |

### 2.2 安装扩展

```bash
# 安装Remote - Containers扩展
code --install-extension ms-vscode-remote.remote-containers
```

### 2.3 创建DevContainer

**方法一：从模板创建**

1. 打开VS Code
2. 按 F1 → 输入 "Dev Containers: Add Dev Container Configuration Files"
3. 选择模板（如Node.js、Python、Go等）
4. 自动生成配置文件

**方法二：手动创建**

在项目根目录创建`.devcontainer/devcontainer.json`文件。

---

## 三、配置文件详解

### 3.1 基础配置

```json
{
  "name": "My Dev Container",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:20"
}
```

### 3.2 完整配置示例

```json
{
  "name": "Node.js Dev Container",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:20",
  
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "20.x"
    },
    "ghcr.io/devcontainers/features/git:1": {}
  },
  
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "ms-vscode.vscode-typescript-next"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "esbenp.prettier-vscode"
      }
    }
  },
  
  "forwardPorts": [3000, 8080],
  
  "postCreateCommand": "npm install",
  
  "remoteUser": "node",
  
  "mounts": [
    "source=${localEnv:HOME}/.ssh,target=/home/node/.ssh,type=bind,consistency=cached"
  ]
}
```

### 3.3 配置项说明

| 配置项 | 说明 |
|--------|------|
| name | 容器名称 |
| image | 基础镜像 |
| build | 使用Dockerfile构建 |
| features | 安装额外功能 |
| customizations | VS Code自定义配置 |
| extensions | 自动安装的扩展 |
| settings | VS Code设置 |
| forwardPorts | 转发的端口 |
| postCreateCommand | 容器创建后执行的命令 |
| postStartCommand | 容器启动后执行的命令 |
| remoteUser | 容器内用户 |
| mounts | 挂载卷 |
| env | 环境变量 |

---

## 四、使用Dockerfile

### 4.1 项目结构

```
project/
├── .devcontainer/
│   ├── devcontainer.json
│   ├── Dockerfile
│   └── docker-compose.yml
├── src/
└── package.json
```

### 4.2 Dockerfile示例

```dockerfile
FROM node:20-bullseye

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y git curl

WORKDIR /workspace

RUN chown -R node:node /workspace

USER node

RUN npm install -g pnpm

CMD [ "sleep", "infinity" ]
```

### 4.3 devcontainer.json引用Dockerfile

```json
{
  "name": "Custom Dev Container",
  "build": {
    "dockerfile": "Dockerfile",
    "context": ".."
  },
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  }
}
```

---

## 五、Docker Compose配置

### 5.1 多容器开发环境

```yaml
version: '3.8'

services:
  app:
    build:
      context: ..
      dockerfile: .devcontainer/Dockerfile
    volumes:
      - ../..:/workspaces:cached
    command: sleep infinity
    environment:
      - DATABASE_URL=postgres://user:password@db:5432/mydb
    ports:
      - "3000:3000"

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

### 5.2 devcontainer.json引用Compose

```json
{
  "name": "Dev Container with DB",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspaces/${localWorkspaceFolderBasename}"
}
```

---

## 六、Features功能

### 6.1 什么是Features

Features是预配置的开发功能模块，可以快速安装常用工具。

### 6.2 常用Features

| Feature | 说明 |
|---------|------|
| node | Node.js运行时 |
| python | Python运行时 |
| go | Go语言环境 |
| docker-in-docker | 容器内运行Docker |
| git | Git版本控制 |
| github-cli | GitHub CLI |
| terraform | Terraform工具 |
| aws-cli | AWS CLI |

### 6.3 使用示例

```json
{
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "20"
    },
    "ghcr.io/devcontainers/features/python:1": {
      "version": "3.11"
    },
    "ghcr.io/devcontainers/features/docker-in-docker:2": {}
  }
}
```

---

## 七、VS Code集成

### 7.1 常用命令

| 命令 | 说明 |
|------|------|
| Dev Containers: Reopen in Container | 在容器中重新打开项目 |
| Dev Containers: Rebuild Container | 重建容器 |
| Dev Containers: Stop Container | 停止容器 |
| Dev Containers: Show Logs | 显示容器日志 |

### 7.2 快捷键

| 功能 | 快捷键 |
|------|--------|
| 打开命令面板 | F1 或 Ctrl+Shift+P |
| 新建终端 | Ctrl+Shift+` |

### 7.3 端口转发

DevContainer自动转发配置的端口，也可以手动添加：

1. 打开"端口"面板
2. 点击"添加端口"
3. 输入端口号

---

## 八、GitHub Codespaces

### 8.1 什么是Codespaces

GitHub Codespaces是基于DevContainer的云端开发环境，可以在浏览器或VS Code中使用。

### 8.2 创建Codespace

1. 打开GitHub仓库
2. 点击"Code" → "Codespaces" → "Create codespace"
3. 等待环境启动

### 8.3 配置Codespaces

```json
{
  "name": "My Codespace",
  "image": "mcr.microsoft.com/devcontainers/universal:2",
  "customizations": {
    "codespaces": {
      "openFiles": ["src/index.ts"]
    },
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  }
}
```

### 8.4 Codespaces设置

```json
{
  "codespaces": {
    "machine": "standardLinux32gb",
    "devcontainerPath": ".devcontainer/devcontainer.json"
  }
}
```

---

## 九、常用开发模板

### 9.1 Node.js项目

```json
{
  "name": "Node.js Project",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:20",
  "features": {
    "ghcr.io/devcontainers/features/node:1": { "version": "20" }
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ]
    }
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm install"
}
```

### 9.2 Python项目

```json
{
  "name": "Python Project",
  "image": "mcr.microsoft.com/devcontainers/python:3.11",
  "features": {
    "ghcr.io/devcontainers/features/python:1": { "version": "3.11" }
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  },
  "forwardPorts": [8000],
  "postCreateCommand": "pip install -r requirements.txt"
}
```

### 9.3 全栈项目

```json
{
  "name": "Full Stack Project",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspace",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "ms-python.python",
        "mtxr.sqltools"
      ]
    }
  },
  "forwardPorts": [3000, 8000, 5432]
}
```

---

## 十、常见问题

### 10.1 容器启动慢？

- 使用预构建镜像
- 减少postCreateCommand执行时间
- 使用缓存优化构建

### 10.2 如何调试容器？

```bash
# 进入容器
docker exec -it <container_id> /bin/bash

# 查看日志
docker logs <container_id>
```

### 10.3 如何共享本地文件？

使用mounts配置：

```json
{
  "mounts": [
    "source=${localEnv:HOME}/.ssh,target=/home/node/.ssh,type=bind"
  ]
}
```

---

## 十一、学习路径

```
1. 安装Docker和VS Code扩展 → 2. 使用模板创建DevContainer
→ 3. 学习配置文件 → 4. 自定义开发环境
→ 5. 使用Docker Compose → 6. 配置GitHub Codespaces
```

---

## 十二、学习资源

### 官方文档

| 资源 | 链接 |
|------|------|
| DevContainer规范 | https://containers.dev/ |
| VS Code文档 | https://code.visualstudio.com/docs/devcontainers/containers |
| GitHub Codespaces | https://github.com/features/codespaces |
| Features仓库 | https://github.com/devcontainers/features |

### 模板仓库

| 资源 | 链接 |
|------|------|
| 官方模板 | https://github.com/devcontainers/templates |
| 示例仓库 | https://github.com/devcontainers/template-starter |


---

*文档更新时间：2026-04-29*
*维护者：技术团队*

---

[← 上一篇](./05-AI项目沟通机制.md) | [返回目录](../README.md)

