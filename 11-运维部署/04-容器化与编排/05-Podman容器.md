# Podman容器

> **容器技术**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Podman官网](https://podman.io/)
> **时效性标注**：Podman 5.x (2026年3月)

Podman是无守护进程的容器引擎，是Docker的现代替代品。

---

## 一、是什么

Podman（Pod Manager）是一个开源的容器引擎，由Red Hat开发。它不需要守护进程（daemon），支持rootless模式运行，与Docker命令高度兼容。

### 与Docker对比

| 特性 | Podman | Docker |
|------|--------|--------|
| 架构 | 无守护进程 | 需要Docker Daemon |
| Root权限 | 支持rootless模式 | 需要root或docker组 |
| Pod支持 | 原生支持 | 需要Compose/Swarm |
| 安全性 | 更安全（无守护进程） | 守护进程是攻击面 |
| 命令兼容 | 兼容Docker命令 | 原生命令 |
| Systemd集成 | 原生支持 | 需要额外配置 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 容器开发 | 本地开发环境 |
| 生产部署 | 企业级容器运行 |
| 安全容器 | Rootless容器 |
| Pod编排 | 多容器应用 |
| CI/CD | 持续集成部署 |

---

## 二、核心内容

### 2.1 安装方法

#### Windows安装

```powershell
# 方式一：使用安装程序
# 下载地址：https://github.com/containers/podman/releases

# 方式二：使用winget
winget install RedHat.Podman

# 方式三：使用Chocolatey
choco install podman

# 初始化机器
podman machine init
podman machine start
```

#### macOS安装

```bash
# 方式一：使用Homebrew
brew install podman

# 初始化机器
podman machine init
podman machine start

# 方式二：使用MacPorts
sudo port install podman
```

#### Linux安装

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y podman

# Fedora
sudo dnf install -y podman

# CentOS/RHEL
sudo yum install -y podman

# Arch Linux
sudo pacman -S podman

# openSUSE
sudo zypper install podman
```

### 2.2 基本命令

#### 镜像操作

| 命令 | 说明 |
|------|------|
| podman pull <镜像> | 拉取镜像 |
| podman push <镜像> | 推送镜像 |
| podman images | 查看镜像列表 |
| podman rmi <镜像> | 删除镜像 |
| podman build -t <名称> . | 构建镜像 |
| podman tag <镜像> <标签> | 镜像标签 |
| podman search <关键词> | 搜索镜像 |
| podman inspect <镜像> | 查看镜像详情 |

#### 容器操作

| 命令 | 说明 |
|------|------|
| podman run <镜像> | 创建并运行容器 |
| podman start <容器> | 启动容器 |
| podman stop <容器> | 停止容器 |
| podman rm <容器> | 删除容器 |
| podman ps | 查看运行中容器 |
| podman ps -a | 查看所有容器 |
| podman logs <容器> | 查看日志 |
| podman exec -it <容器> bash | 进入容器 |
| podman cp <文件> <容器>:<路径> | 复制文件到容器 |

#### 常用运行示例

```bash
# 运行交互式容器
podman run -it ubuntu bash

# 后台运行容器
podman run -d --name nginx -p 8080:80 nginx

# 挂载卷运行
podman run -d -v /host/path:/container/path nginx

# 设置环境变量
podman run -d -e MYSQL_ROOT_PASSWORD=secret mysql

# 限制资源
podman run -d --memory=512m --cpus=1 nginx

# Rootless模式运行
podman run -d --user 1000:1000 nginx
```

### 2.3 Pod管理

Pod是Kubernetes的核心概念，Podman原生支持Pod功能。

#### Pod命令

| 命令 | 说明 |
|------|------|
| podman pod create | 创建Pod |
| podman pod list | 查看Pod列表 |
| podman pod start <Pod> | 启动Pod |
| podman pod stop <Pod> | 停止Pod |
| podman pod rm <Pod> | 删除Pod |
| podman pod inspect <Pod> | 查看Pod详情 |

#### Pod使用示例

```bash
# 创建Pod
podman pod create --name mypod -p 8080:80

# 在Pod中运行容器
podman run -d --pod mypod --name web nginx
podman run -d --pod mypod --name app myapp

# 查看Pod中的容器
podman ps --pod

# 生成Kubernetes YAML
podman generate kube mypod > mypod.yaml

# 从Kubernetes YAML创建Pod
podman play kube mypod.yaml
```

### 2.4 Docker兼容性

Podman提供了Docker命令别名，可以直接替换Docker使用。

```bash
# 创建别名
alias docker=podman
alias docker-compose=podman-compose

# 兼容Docker命令
podman run -d nginx
podman build -t myimage .
podman push myimage registry.example.com/myimage
```

### 2.5 Rootless模式

Rootless模式允许非特权用户运行容器，提高安全性。

#### 配置Rootless模式

```bash
# 检查是否支持
podman info | grep rootless

# 配置subuid和subgid（Linux）
# /etc/subuid
username:100000:65536

# /etc/subgid
username:100000:65536

# 启用cgroup v2（如需要）
grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=1"
```

#### Rootless运行

```bash
# 以非root用户运行容器
podman run -d --user 1000 nginx

# Rootless Pod
podman pod create --name mypod
podman run -d --pod mypod nginx
```

### 2.6 Systemd集成

Podman原生支持生成Systemd服务文件。

```bash
# 生成Systemd服务文件
podman generate systemd --name nginx --files --new

# 生成的服务文件位于当前目录
# container-nginx.service

# 复制到Systemd目录
cp container-nginx.service ~/.config/systemd/user/

# 启用服务
systemctl --user enable container-nginx
systemctl --user start container-nginx
```

### 2.7 Containerfile

Containerfile与Dockerfile语法相同。

```dockerfile
# Containerfile示例
FROM ubuntu:22.04

LABEL maintainer="admin@example.com"

RUN apt update && apt install -y nginx

COPY index.html /var/www/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```bash
# 构建镜像
podman build -t mynginx .

# 运行容器
podman run -d -p 8080:80 mynginx
```

### 2.8 网络管理

| 命令 | 说明 |
|------|------|
| podman network create | 创建网络 |
| podman network ls | 查看网络列表 |
| podman network inspect <网络> | 查看网络详情 |
| podman network rm <网络> | 删除网络 |

```bash
# 创建自定义网络
podman network create mynetwork

# 容器连接网络
podman run -d --network mynetwork nginx
```

### 2.9 卷管理

| 命令 | 说明 |
|------|------|
| podman volume create | 创建卷 |
| podman volume ls | 查看卷列表 |
| podman volume inspect <卷> | 查看卷详情 |
| podman volume rm <卷> | 删除卷 |

```bash
# 创建卷
podman volume create mydata

# 使用卷
podman run -d -v mydata:/data nginx
```

---

## 三、学习路径

```
基础安装 → 镜像操作 → 容器操作 → Pod管理 → Rootless模式 → 生产实践
```

### 3.1 基础安装

**学习内容**：
- 各平台安装方法
- 机器初始化（Windows/macOS）
- 基本配置

**实践项目**：安装并配置Podman

### 3.2 镜像操作

**学习内容**：
- 镜像拉取和推送
- Containerfile编写
- 镜像构建

**实践项目**：构建自定义镜像

### 3.3 容器操作

**学习内容**：
- 容器运行和管理
- 数据卷和网络
- 日志查看

**实践项目**：运行多容器应用

### 3.4 Pod管理

**学习内容**：
- Pod创建和管理
- 多容器编排
- Kubernetes YAML生成

**实践项目**：创建Pod部署应用

### 3.5 Rootless模式

**学习内容**：
- Rootless配置
- 安全最佳实践
- Systemd集成

**实践项目**：配置Rootless容器服务

---

## 四、学习资源

- [Podman官网](https://podman.io/)
- [Podman官方文档](https://docs.podman.io/)
- [Podman GitHub](https://github.com/containers/podman)
- [Red Hat Podman指南](https://developers.redhat.com/blog/2019/02/21/podman-and-buildah-for-docker-users)
- [Podman中文网](https://podman.org.cn/)


---

[← 上一篇](./04-故障排查手册.md) | [返回目录](../README.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
