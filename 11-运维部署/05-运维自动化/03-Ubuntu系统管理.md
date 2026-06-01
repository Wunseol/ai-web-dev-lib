# Ubuntu系统管理

> **最流行的Linux发行版，服务器首选**

> **文档版本**：v1.0
> **更新时间**：2026-05-06
> **官方文档**：[Ubuntu Server文档](https://ubuntu.com/server/docs)

---

## 一、项目概述

### 1.1 是什么

Ubuntu是基于Debian的Linux发行版，是世界上最流行的桌面和服务器操作系统之一。Ubuntu Server是企业级服务器的首选操作系统。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 维护状态 |
|------|------|------|----------|
| Ubuntu Server | 24.04 LTS | 长期支持版本 | 活跃维护 |
| systemd | - | 系统服务管理器 | 活跃维护 |
| apt | - | 包管理器 | 活跃维护 |
| netplan | - | 网络配置工具 | 活跃维护 |

> ⚠️ **时效性**：Ubuntu LTS版本每2年发布一次，建议使用LTS版本进行生产部署。

### 1.3 核心优势

| 优势 | 说明 |
|------|------|
| 稳定可靠 | LTS版本提供5年支持 |
| 社区活跃 | 庞大的用户和开发者社区 |
| 软件丰富 | 超过60000个软件包 |
| 云原生友好 | 各大云服务商默认支持 |

---

## 二、环境准备

### 2.1 服务器安装

#### 下载镜像

```bash
# 下载Ubuntu Server 24.04 LTS
wget https://releases.ubuntu.com/24.04/ubuntu-24.04-live-server-amd64.iso
```

#### 安装步骤

1. 制作启动盘（使用Rufus或Etcher）
2. 从启动盘启动服务器
3. 选择语言和地区
4. 配置网络
5. 设置磁盘分区
6. 创建用户
7. 安装OpenSSH Server
8. 完成安装

### 2.2 最小化安装

```bash
# 最小化安装（服务器版默认）
# 仅安装必要组件，减少攻击面
```

### 2.3 远程连接

```bash
# 通过SSH连接
ssh username@server_ip
```

---

## 三、系统配置

### 3.1 软件源配置

#### 查看当前源

```bash
cat /etc/apt/sources.list
```

#### 替换为国内源（阿里云）

```bash
# 备份原文件
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

# 使用阿里云源
cat > /etc/apt/sources.list << EOF
deb http://mirrors.aliyun.com/ubuntu/ noble main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-proposed main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-backports main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ noble main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ noble-security main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ noble-updates main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ noble-proposed main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ noble-backports main restricted universe multiverse
EOF
```

> **为什么这样做**：国内源速度更快，避免下载缓慢的问题。

### 3.2 更新系统

```bash
# 更新软件包列表
sudo apt update

# 升级已安装的软件包
sudo apt upgrade -y

# 升级到新版本
sudo do-release-upgrade
```

### 3.3 用户管理

#### 创建用户

```bash
# 创建用户
sudo useradd -m -s /bin/bash newuser

# 设置密码
sudo passwd newuser

# 添加到sudo组
sudo usermod -aG sudo newuser
```

#### 删除用户

```bash
# 删除用户（保留主目录）
sudo userdel username

# 删除用户和主目录
sudo userdel -r username
```

#### 禁用root登录

```bash
# 修改SSH配置
sudo nano /etc/ssh/sshd_config

# 修改以下配置
PermitRootLogin no

# 重启SSH服务
sudo systemctl restart sshd
```

---

## 四、服务管理

### 4.1 systemd基础

```bash
# 查看服务状态
sudo systemctl status nginx

# 启动服务
sudo systemctl start nginx

# 停止服务
sudo systemctl stop nginx

# 重启服务
sudo systemctl restart nginx

# 重新加载配置（不重启）
sudo systemctl reload nginx

# 设置开机自启
sudo systemctl enable nginx

# 禁用开机自启
sudo systemctl disable nginx
```

### 4.2 查看服务列表

```bash
# 查看所有服务
sudo systemctl list-units --type=service

# 查看运行中的服务
sudo systemctl list-units --type=service --state=running

# 查看失败的服务
sudo systemctl list-units --type=service --state=failed
```

### 4.3 服务日志

```bash
# 查看服务日志
sudo journalctl -u nginx

# 实时查看日志
sudo journalctl -u nginx -f

# 查看最近的日志
sudo journalctl --since "1 hour ago"
```

---

## 五、网络配置

### 5.1 使用netplan配置

```bash
# 查看网络接口
ip addr

# 查看netplan配置文件
ls /etc/netplan/

# 编辑配置文件
sudo nano /etc/netplan/00-installer-config.yaml
```

#### 静态IP配置

```yaml
network:
  ethernets:
    ens33:
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
  version: 2
```

> ⚠️ **注意**：netplan配置文件使用YAML语法，缩进必须正确。

```bash
# 应用配置
sudo netplan apply

# 验证配置
sudo netplan --debug apply
```

### 5.2 防火墙配置

```bash
# 查看防火墙状态
sudo ufw status

# 启用防火墙
sudo ufw enable

# 允许SSH
sudo ufw allow ssh

# 允许HTTP
sudo ufw allow http

# 允许HTTPS
sudo ufw allow https

# 允许特定端口
sudo ufw allow 3000/tcp

# 拒绝所有入站
sudo ufw default deny incoming

# 允许所有出站
sudo ufw default allow outgoing

# 删除规则
sudo ufw delete allow http
```

---

## 六、安全加固

### 6.1 SSH安全

#### 修改SSH端口

```bash
# 修改配置文件
sudo nano /etc/ssh/sshd_config

# 修改端口（建议1024-65535之间）
Port 2222

# 禁止密码登录（使用密钥登录）
PasswordAuthentication no

# 禁止空密码登录
PermitEmptyPasswords no

# 重启SSH服务
sudo systemctl restart sshd
```

#### 创建SSH密钥

```bash
# 在本地生成密钥
ssh-keygen -t ed25519 -C "your_email@example.com"

# 上传公钥到服务器
ssh-copy-id -p 2222 username@server_ip
```

### 6.2 禁用不必要服务

```bash
# 查看所有服务
sudo systemctl list-unit-files --type=service

# 禁用不必要的服务
sudo systemctl disable cups
sudo systemctl disable avahi-daemon
```

### 6.3 定时安全更新

```bash
# 安装unattended-upgrades
sudo apt install unattended-upgrades

# 配置自动更新
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

---

## 七、系统监控

### 7.1 资源监控

```bash
# CPU和内存使用
top

# 增强版监控
htop

# 内存使用
free -h

# 磁盘使用
df -h

# 磁盘IO
iostat

# 网络流量
iftop
```

### 7.2 日志管理

```bash
# 系统日志
/var/log/syslog

# 认证日志
/var/log/auth.log

# 系统启动日志
/var/log/boot.log

# 清理旧日志
sudo journalctl --vacuum-time=7days
```

### 7.3 性能分析

```bash
# 进程分析
ps aux --sort=-%mem | head -10

# 端口监听
ss -tlnp

# 网络连接
netstat -antp
```

---

## 八、存储管理

### 8.1 磁盘分区

```bash
# 查看磁盘
lsblk

# 查看分区表
fdisk -l

# 创建分区
sudo fdisk /dev/sdb

# 格式化分区
sudo mkfs.ext4 /dev/sdb1

# 挂载分区
sudo mkdir /mnt/data
sudo mount /dev/sdb1 /mnt/data

# 设置开机挂载
echo '/dev/sdb1 /mnt/data ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

### 8.2 LVM管理

```bash
# 创建物理卷
sudo pvcreate /dev/sdb

# 创建卷组
sudo vgcreate vg_data /dev/sdb

# 创建逻辑卷
sudo lvcreate -L 100G -n lv_data vg_data

# 格式化逻辑卷
sudo mkfs.ext4 /dev/vg_data/lv_data

# 挂载逻辑卷
sudo mkdir /mnt/data
sudo mount /dev/vg_data/lv_data /mnt/data
```

---

## 九、运行与验证

### 9.1 系统信息

```bash
# 系统版本
lsb_release -a

# 内核版本
uname -r

# CPU信息
cat /proc/cpuinfo

# 内存信息
cat /proc/meminfo
```

### 9.2 服务验证

```bash
# 验证SSH服务
sudo systemctl status ssh

# 验证防火墙
sudo ufw status

# 验证网络配置
ip addr
ping -c 4 google.com
```

### 9.3 安全验证

```bash
# 检查root登录是否禁用
grep "PermitRootLogin" /etc/ssh/sshd_config

# 检查防火墙规则
sudo ufw status verbose
```

---

## 十、常见问题

### Q1: 忘记root密码怎么办

```bash
# 重启服务器，在GRUB菜单选择恢复模式
# 进入root shell
mount -o remount,rw /
passwd root
reboot
```

### Q2: 无法连接到服务器

检查网络、防火墙、SSH配置：
```bash
ping server_ip
telnet server_ip 22
sudo ufw status
```

### Q3: 磁盘空间不足

```bash
# 查看磁盘使用
df -h

# 查找大文件
find / -type f -size +100M

# 清理日志
sudo journalctl --vacuum-time=3days
```

### Q4: 服务无法启动

```bash
# 查看服务状态
sudo systemctl status service_name

# 查看详细日志
sudo journalctl -u service_name
```

### Q5: 时间同步问题

```bash
# 安装chrony
sudo apt install chrony

# 启动服务
sudo systemctl enable --now chronyd

# 同步时间
sudo chronyc sources
```

---

## 十一、学习要点总结

| 技术点 | 掌握程度 | 说明 |
|--------|----------|------|
| 系统安装 | 必学 | Ubuntu Server安装 |
| 软件源配置 | 必学 | 国内源替换 |
| 用户管理 | 必学 | 创建用户、sudo权限 |
| 服务管理 | 必学 | systemd使用 |
| 网络配置 | 必学 | netplan、防火墙 |
| 安全加固 | 必学 | SSH安全、防火墙 |
| 存储管理 | 进阶 | LVM、磁盘分区 |
| 系统监控 | 进阶 | 性能监控、日志管理 |

### 官方文档链接

- [Ubuntu Server文档](https://ubuntu.com/server/docs)
- [Ubuntu安全指南](https://ubuntu.com/security)
- [netplan文档](https://netplan.io/)
- [systemd文档](https://www.freedesktop.org/wiki/Software/systemd/)

### 学习路径

1. 基础：系统安装 → 用户管理 → 服务管理
2. 进阶：网络配置 → 安全加固 → 存储管理
3. 高级：系统监控 → 性能优化 → 自动化运维


---

[← 上一篇](./02-Terminal-SSH工具.md) | [返回目录](../README.md) | [下一篇 →](./04-Terraform基础设施.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
