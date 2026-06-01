# Terminal/SSH工具学习文档

> **运维基础：终端与远程连接**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Terminal和SSH

Terminal（终端）是运维工作的基础工具，用于执行命令行操作。SSH（Secure Shell）是加密的网络协议，用于安全地远程连接服务器。

### 1.2 核心工具

| 工具类型 | Windows | macOS | Linux |
|----------|---------|-------|-------|
| 终端 | Windows Terminal | Terminal / iTerm2 | GNOME Terminal |
| SSH客户端 | 内置OpenSSH / PuTTY | 内置OpenSSH | 内置OpenSSH |
| 多功能工具 | MobaXterm | - | - |

---

## 二、终端工具安装与配置

### 2.1 Windows Terminal

**安装方法**：
1. 打开Microsoft Store
2. 搜索"Windows Terminal"
3. 点击"获取"安装

**基本配置**：

打开设置（Ctrl+,），可配置：
- 默认配置文件（PowerShell / CMD / WSL）
- 主题和配色方案
- 字体和字号
- 快捷键

**常用快捷键**：

| 功能 | 快捷键 |
|------|--------|
| 新建标签页 | Ctrl+Shift+T |
| 关闭标签页 | Ctrl+Shift+W |
| 切换标签页 | Ctrl+Tab |
| 垂直分屏 | Alt+Shift++ |
| 水平分屏 | Alt+Shift+- |
| 备用分屏 | Alt+Shift+D |
| 复制 | Ctrl+Shift+C |
| 粘贴 | Ctrl+Shift+V |

### 2.2 iTerm2（macOS）

**安装方法**：
```bash
brew install --cask iterm2
```

**常用快捷键**：

| 功能 | 快捷键 |
|------|--------|
| 新建标签页 | Cmd+T |
| 关闭标签页 | Cmd+W |
| 垂直分屏 | Cmd+D |
| 水平分屏 | Cmd+Shift+D |
| 切换分屏 | Cmd+[ / Cmd+] |
| 搜索 | Cmd+F |
| 清屏 | Cmd+K |

---

## 三、SSH基本使用

### 3.1 连接服务器

```bash
ssh username@hostname

ssh username@192.168.1.100

ssh -p 2222 username@hostname
```

### 3.2 SSH密钥管理

**生成密钥对**：
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"

ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**复制公钥到服务器**：
```bash
ssh-copy-id username@hostname

ssh-copy-id -i ~/.ssh/id_ed25519.pub username@hostname
```

**手动复制公钥**：
```bash
cat ~/.ssh/id_ed25519.pub | ssh username@hostname "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### 3.3 SSH配置文件

创建或编辑 `~/.ssh/config`：

```
Host myserver
    HostName 192.168.1.100
    User username
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host prod-*
    User deploy
    IdentityFile ~/.ssh/deploy_key

Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_key
```

使用配置别名连接：
```bash
ssh myserver
```

### 3.4 SCP文件传输

```bash
scp file.txt username@hostname:/path/to/destination/

scp username@hostname:/path/to/file.txt ./

scp -r directory/ username@hostname:/path/to/destination/

scp -P 2222 file.txt username@hostname:/path/
```

### 3.5 SSH高级用法

**端口转发（本地）**：
```bash
ssh -L 8080:localhost:80 username@hostname
```

**端口转发（远程）**：
```bash
ssh -R 9090:localhost:3000 username@hostname
```

**SSH跳板机**：
```bash
ssh -J jumpuser@jumphost destinationuser@destinationhost
```

**保持连接**：
```bash
ssh -o ServerAliveInterval=60 username@hostname
```

在 `~/.ssh/config` 中配置：
```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

---

## 四、常用终端命令

### 4.1 文件操作

| 命令 | 说明 | 示例 |
|------|------|------|
| `ls` | 列出文件 | `ls -la` |
| `cd` | 切换目录 | `cd /var/log` |
| `pwd` | 当前目录 | `pwd` |
| `cp` | 复制文件 | `cp file1.txt file2.txt` |
| `mv` | 移动/重命名 | `mv old.txt new.txt` |
| `rm` | 删除文件 | `rm -rf directory/` |
| `mkdir` | 创建目录 | `mkdir -p path/to/dir` |
| `cat` | 查看文件 | `cat file.txt` |
| `head` | 查看文件头部 | `head -n 20 file.txt` |
| `tail` | 查看文件尾部 | `tail -f /var/log/syslog` |
| `less` | 分页查看 | `less file.txt` |
| `find` | 查找文件 | `find / -name "*.log"` |
| `grep` | 搜索文本 | `grep "error" file.txt` |
| `wc` | 统计行数 | `wc -l file.txt` |
| `chmod` | 修改权限 | `chmod 755 script.sh` |
| `chown` | 修改所有者 | `chown user:group file` |

### 4.2 系统管理

| 命令 | 说明 | 示例 |
|------|------|------|
| `ps` | 查看进程 | `ps aux` |
| `top` | 系统监控 | `top` |
| `htop` | 增强监控 | `htop` |
| `kill` | 终止进程 | `kill -9 PID` |
| `df` | 磁盘使用 | `df -h` |
| `du` | 目录大小 | `du -sh /var` |
| `free` | 内存使用 | `free -h` |
| `uptime` | 系统运行时间 | `uptime` |

### 4.3 网络命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `ping` | 网络连通 | `ping google.com` |
| `curl` | HTTP请求 | `curl -I https://example.com` |
| `wget` | 下载文件 | `wget https://example.com/file.tar.gz` |
| `netstat` | 网络连接 | `netstat -tlnp` |
| `ss` | 网络连接(新) | `ss -tlnp` |
| `nslookup` | DNS查询 | `nslookup example.com` |
| `dig` | DNS查询(详细) | `dig example.com` |

### 4.4 压缩解压

```bash
# tar.gz
tar -czf archive.tar.gz directory/
tar -xzf archive.tar.gz

# zip
zip -r archive.zip directory/
unzip archive.zip
```

---

## 五、PuTTY使用（Windows）

### 5.1 安装

1. 访问 https://www.putty.org/
2. 下载安装包
3. 运行安装程序

### 5.2 基本使用

**连接服务器**：
1. 打开PuTTY
2. 输入Host Name（服务器IP）
3. 输入Port（默认22）
4. 点击Open
5. 输入用户名和密码

**保存会话**：
1. 输入连接信息
2. 在Saved Sessions中输入名称
3. 点击Save

**配置SSH密钥**：
1. 打开Pageant（SSH认证代理）
2. 点击Add Key，选择.ppk文件
3. 连接时自动使用密钥认证

---

## 六、MobaXterm使用（Windows）

### 6.1 安装

1. 访问 https://mobaxterm.mobatek.net/
2. 下载Home版（免费）
3. 运行安装程序

### 6.2 核心功能

| 功能 | 说明 |
|------|------|
| SSH客户端 | 远程连接 |
| SFTP浏览器 | 图形化文件传输 |
| X11转发 | 图形界面转发 |
| 多标签终端 | 多会话管理 |
| 内置X Server | 支持远程图形 |

---

## 七、学习路径

```
1. 掌握基本终端命令 → 2. 学习SSH连接 → 3. 配置SSH密钥
→ 4. 使用SCP传输文件 → 5. 配置SSH Config → 6. 学习端口转发
```

---

## 八、学习资源

| 资源 | 链接 |
|------|------|
| SSH教程 | https://www.ssh.com/academy/ssh |
| Linux命令大全 | https://www.runoob.com/linux/linux-command-manual.html |
| Windows Terminal文档 | https://docs.microsoft.com/windows/terminal/ |
| iTerm2文档 | https://iterm2.com/documentation.html |


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./01-Linux基础.md) | [返回目录](../README.md) | [下一篇 →](./03-Ubuntu系统管理.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
