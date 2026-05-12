# Windows WSL2 (Ubuntu) 部署 PandaWiki 完整官方实操文档

## 一、前期介绍

Ubuntu（乌班图）是一款以桌面应用为主的开源 Linux 系统，主打简单易用、社区生态完善。

名称源自非洲祖鲁语 / 科萨语，寓意「人性、共生协作」，理念与开源精神高度契合。

---

## 二、整体部署架构（标准正确方案）

运行链路：

**Windows → WSL2 (Ubuntu) → WSL 内部独立安装 Docker → WSL 运行 PandaWiki**

### ⚠️ 核心关键禁忌

❌ 禁止使用 Docker Desktop「共享 Docker Engine 给 WSL」模式

✅ 推荐方案：**WSL 内单独安装原生 Docker**（官方方案、稳定性最强）

---

## 三、环境初始化（仅需执行一次）

### 1. 安装并启用 WSL2

1. 以**管理员身份**打开 PowerShell / Windows Terminal

powershell

```
wsl --install
```

2. 安装完成后**重启电脑**
3. 重启后继续执行：

powershell

```
wsl --set-default-version 2
```

4. 查看 WSL 状态，确认 Ubuntu 为 WSL2：

powershell

```
wsl -l -v
```

正常输出示例：

plaintext

```
NAME    STATE    VERSION
Ubuntu  Running  2
```

### 2. 进入 Ubuntu WSL 系统

终端输入命令进入 Linux 环境：

powershell

```
wsl
```

进入成功标识：终端出现 `用户名@PC:/mnt/c/Users/xxx$` 格式提示符

---

## 四、WSL 内安装 Docker（核心步骤）

### 1. 一键安装官方 Docker

bash

运行

```
curl -fsSL https://get.docker.com | bash
```

### 2. 版本校验要求

安装完成后执行检查：

bash

运行

```
docker --version
docker compose version
```

硬性版本标准：

- Docker ≥ 20.10.14
- Docker Compose ≥ 2.0.0

### 3. 设置 Docker 自启 & 启动服务

bash

运行

```
sudo systemctl enable docker
sudo systemctl start docker
```

### 4. 验证 Docker 正常运行

bash

运行

```
docker run hello-world
```

---

## 五、PandaWiki 安装教程

### 方式一：一键自动安装（强烈推荐）

WSL 终端执行部署脚本：

bash

运行

```
bash -c "$(curl -fsSLk https://release.baizhi.cloud/panda-wiki/manager.sh)"
```

1. 默认安装目录：`/data/pandawiki`（直接回车确认即可）
2. 自动拉取镜像、初始化数据库
3. 部署耗时：3～5 分钟（网络较差环境 5～10 分钟）

#### 安装成功页面信息

plaintext

```
SUCCESS  访问地址(内网): https://172.xx.xx.xx:2443
SUCCESS  访问地址(外网): https://xx.xx.xx.xx:2443
SUCCESS  用户名: admin
SUCCESS  密码: xxxxxxxxxxxx
```

### 方式二：手动部署（进阶可选）

1. 创建安装目录

bash

运行

```
mkdir -p /data/pandawiki
cd /data/pandawiki
```

2. 下载编排配置文件

bash

运行

```
wget https://release.baizhi.cloud/panda-wiki/docker-compose.yml
```

3. 创建环境配置文件

bash

运行

```
nano .env
```

粘贴配置（可自行修改自定义密码）：

ini

```
TIMEZONE=Asia/Shanghai
SUBNET_PREFIX=169.254.15
POSTGRES_PASSWORD=panda123456
NATS_PASSWORD=panda123456
JWT_SECRET=panda123456
S3-SECRET_KEY=panda123456
QDRANT_API_KEY=panda123456
REDIS_PASSWORD=panda123456
ADMIN_PASSWORD=Admin@123456
ADMIN_PORT=2443
```

4. 保存退出：`Ctrl+O` → 回车 → `Ctrl+X`
5. 后台启动服务

bash

运行

```
docker compose up -d
```

6. 查看运行状态

bash

运行

```
docker compose ps
```

---

## 六、浏览器访问 & 登录说明

1. 复制部署成功的访问地址：`https://本机IP:2443`
2. 首次访问提示**自签 HTTPS 证书警告**，选择「继续访问」
3. 固定登录信息：
- 管理员账号：`admin`（永久固定，无需查询）
- 登录密码：部署生成 /`.env`配置文件内 `ADMIN_PASSWORD`

---

## 七、常用查询：IP、端口、密码 查看方法

### 1. 查看 WSL 访问 IP

bash

运行

```
hostname -I
```

输出第一个地址即为 WSL 内网 IP

### 2. 查看运行端口（默认 2443）

bash

运行

```
cat .env | grep ADMIN_PORT
```

端口配置来源：`.env` 文件内 `ADMIN_PORT=2443`

端口映射确认：

bash

运行

```
cat docker-compose.yml | grep -A 3 "ports:"
```

### 3. 查看登录密码

#### 服务正常运行时

bash

运行

```
docker exec panda-wiki-app cat /app/.env | grep ADMIN_PASSWORD
```

#### 服务停止也能查（通用）

bash

运行

```
cat .env | grep ADMIN_PASSWORD
```

---

## 八、服务启停完整操作

### 1. 停止 PandaWiki 服务

进入安装目录执行：

bash

运行

```
cd /data/pandawiki
docker compose down
```

- 仅关闭容器，**保留所有数据、知识库、配置**

### 2. 彻底关闭（关机前推荐）

bash

运行

```
cd /data/pandawiki
docker compose down
sudo service docker stop
```

### 3. 重启电脑后，重新启动服务

bash

运行

```
# 1. 启动Docker
sudo service docker start

# 2. 启动PandaWiki
cd /data/pandawiki && docker compose up -d
```

### 4. 查看服务运行状态

bash

运行

```
cd /data/pandawiki && docker compose ps
```

容器全部显示 `Up` 即为正常运行

### 5. 彻底卸载（清空所有数据）

> ⚠️ 谨慎操作，删除后数据无法恢复

bash

运行

```
cd /data/pandawiki
docker compose down -v
cd .. && sudo rm -rf /data/pandawiki
```

---

## 九、重装修复操作（异常卡死 / 部署失败使用）

1. PowerShell 输入命令进入 WSL

powershell

```
wsl
```

2. 检查 Docker 运行状态

bash

运行

```
sudo service docker status
```

未运行则启动：

bash

运行

```
sudo service docker start
```

3. 清理旧容器，避免冲突

bash

运行

```
docker rm -f $(docker ps -aq --filter "name=panda-wiki") 2>/dev/null || true
```

4. 重新执行部署脚本

bash

运行

```
sudo bash -c "$(curl -fsSLk https://release.baizhi.cloud/panda-wiki/manager.sh)"
```

5. 根据提示选择安装选项、默认安装目录，等待部署完成

### 补充：终端分页卡死退出

查看日志 / 服务状态时进入分页浏览模式，直接按键盘：

👉 **按 q 键** 即可退出

---

## 十、常见问题排错

### 1. 2443 端口无法访问

放行防火墙：

bash

运行

```
sudo ufw allow 2443/tcp
```

临时关闭防火墙测试：

bash

运行

```
sudo ufw disable
```

### 2. 与 Docker Desktop 冲突

1. 打开 Docker Desktop → 设置 → Resources → WSL Integration

2. 取消两项勾选：
- Use the WSL 2 based engine

- Enable integration with my default WSL distro
3. PowerShell 重启 WSL：

powershell

```
wsl --shutdown
```

### 3. 内存不足要求

- WSL 分配内存 ≥ 4GB
- Windows 空闲内存 ≥ 6GB

---

## 十一、部署完成后续操作

1. 登录 PandaWiki 后台
2. 对接配置大模型（DeepSeek、OpenAI、Ollama 等）
3. 创建专属个人知识库
4. 批量导入文档、开启 AI 智能问答
