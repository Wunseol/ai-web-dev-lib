# VS Code运维开发

> **最新版本**：1.99
> **官方文档**：[VS Code官网](https://code.visualstudio.com/)

---

## 一、工具简介

VS Code通过扩展支持运维开发，可以远程连接服务器、管理Docker容器、编辑配置文件。它是运维开发的轻量级选择。

### 核心功能

| 功能 | 说明 |
|------|------|
| 远程SSH | 远程连接服务器开发 |
| 远程容器 | 在Docker容器中开发 |
| Docker管理 | 图形化管理容器和镜像 |
| YAML支持 | 配置文件编辑 |
| 终端集成 | 内置终端操作 |

---

## 二、安装扩展

### 必备扩展

```bash
# 安装远程开发扩展包
code --install-extension ms-vscode-remote.remote-ssh
code --install-extension ms-vscode-remote.remote-containers
code --install-extension ms-azuretools.vscode-docker

# 安装配置文件支持
code --install-extension redhat.vscode-yaml
code --install-extension ms-azuretools.vscode-docker

# 安装SSH扩展
code --install-extension ms-vscode-remote.remote-ssh-edit
```

---

## 三、远程SSH

### 配置SSH

**SSH配置文件（~/.ssh/config）：**
```
Host myserver
    HostName 192.168.1.100
    User username
    Port 22
    IdentityFile ~/.ssh/id_rsa
```

### 连接服务器

**方法一：命令面板**
1. 按 F1 或 `Ctrl+Shift+P`
2. 输入"Remote-SSH: Connect to Host"
3. 选择配置的主机或输入地址
4. 输入密码或使用密钥

**方法二：远程资源管理器**
1. 点击左侧远程资源管理器图标
2. 点击"+"添加主机
3. 输入SSH连接字符串
4. 选择配置文件

### 远程开发

**功能：**
- 在远程服务器上编辑文件
- 在远程服务器上运行代码
- 使用远程服务器的终端

**操作：**
- 打开远程文件夹：File → Open Folder
- 打开远程终端：Terminal → New Terminal
- 运行远程代码：使用远程终端

### SSH密钥配置

**生成密钥：**
```bash
ssh-keygen -t rsa -b 4096
```

**复制公钥到服务器：**
```bash
ssh-copy-id username@hostname
```

**配置免密登录：**
1. 将私钥放在 `~/.ssh/id_rsa`
2. 设置权限：`chmod 600 ~/.ssh/id_rsa`
3. 在SSH配置中指定密钥路径

---

## 四、Docker管理

### Docker扩展功能

**查看容器：**
1. 点击左侧Docker图标
2. 展开Containers查看运行中的容器

**容器操作：**
| 操作 | 方法 |
|------|------|
| 启动 | 右键容器 → Start |
| 停止 | 右键容器 → Stop |
| 重启 | 右键容器 → Restart |
| 删除 | 右键容器 → Remove |
| 查看日志 | 右键容器 → View Logs |
| 进入容器 | 右键容器 → Attach Shell |

**镜像操作：**
| 操作 | 方法 |
|------|------|
| 拉取镜像 | 右键Images → Pull |
| 删除镜像 | 右键镜像 → Remove |
| 查看详情 | 点击镜像查看层信息 |

### Docker Compose

**启动服务：**
1. 打开docker-compose.yml
2. 右键 → Compose Up

**停止服务：**
1. 右键 → Compose Down

### Dockerfile支持

**语法高亮：**
- 自动识别Dockerfile
- 语法高亮和补全

**构建镜像：**
1. 右键Dockerfile → Build Image
2. 输入镜像名称
3. 等待构建完成

---

## 五、远程容器开发

### 连接容器

**在容器中打开：**
1. 按 F1
2. 输入"Dev Containers: Open Folder in Container"
3. 选择文件夹
4. 选择容器配置

### devcontainer.json配置

**配置示例：**
```json
{
  "name": "My Dev Container",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {},
    "ghcr.io/devcontainers/features/python:1": {}
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "ms-python.python"
      ]
    }
  },
  "forwardPorts": [3000, 8080],
  "postCreateCommand": "npm install"
}
```

### 使用场景

- 统一开发环境
- 隔离项目依赖
- 复现生产环境

---

## 六、终端使用

### 内置终端

**打开终端：**
- 快捷键：`Ctrl+` ` / `Cmd+` `
- 菜单：Terminal → New Terminal

**终端操作：**
| 操作 | 快捷键 |
|------|--------|
| 新建终端 | Ctrl+Shift+` |
| 分割终端 | Ctrl+Shift+5 |
| 切换终端 | Ctrl+PageDown/PageUp |

### SSH终端

**在远程服务器上：**
1. 连接SSH后打开终端
2. 自动连接到远程服务器
3. 执行远程命令

### 常用命令

```bash
# 查看系统信息
uname -a
cat /etc/os-release

# 查看资源使用
top
htop
df -h
free -m

# 查看进程
ps aux
ps aux | grep nginx

# 查看端口
netstat -tlnp
ss -tlnp

# 查看日志
tail -f /var/log/nginx/access.log
journalctl -u nginx -f
```

---

## 七、配置文件编辑

### YAML支持

**功能：**
- 语法高亮
- 格式验证
- 自动补全

**Kubernetes配置：**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

### JSON支持

**功能：**
- 语法高亮
- 格式化：`Shift+Alt+F`
- JSON Schema验证

---

## 八、常用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 打开终端 | Ctrl+` | Cmd+` |
| 新建终端 | Ctrl+Shift+` | Cmd+Shift+` |
| 远程连接 | F1 → Remote-SSH | F1 → Remote-SSH |
| 格式化文件 | Shift+Alt+F | Shift+Option+F |
| 查找文件 | Ctrl+P | Cmd+P |

---

## 九、实用技巧

### 多服务器管理

**配置多个Host：**
```
Host server1
    HostName 192.168.1.100
    User user1

Host server2
    HostName 192.168.1.101
    User user2

Host production
    HostName prod.example.com
    User deploy
    IdentityFile ~/.ssh/prod_key
```

### SSH隧道

**配置端口转发：**
```
Host tunnel
    HostName 192.168.1.100
    User username
    LocalForward 8080 localhost:80
```

### 批量操作

**使用终端多行输入：**
1. 分割终端
2. 在多个终端同时输入
3. 批量执行命令

---

## 十、常见问题

### Q: SSH连接超时怎么办？

1. 检查服务器是否可达
2. 检查防火墙设置
3. 检查SSH服务状态
4. 增加连接超时时间

### Q: 如何保存SSH密码？

推荐使用SSH密钥认证：
1. 生成密钥对
2. 复制公钥到服务器
3. 配置SSH config使用密钥

### Q: Docker扩展无法连接？

1. 确保Docker Desktop正在运行
2. 检查Docker权限
3. 重启VS Code

---

## 十一、学习资源

- [VS Code远程开发](https://code.visualstudio.com/docs/remote/remote-overview)
- [VS Code Docker](https://code.visualstudio.com/docs/containers/overview)
- [Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照VS Code官网最新发布*


---

[← 上一篇](./01-云服务部署.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
