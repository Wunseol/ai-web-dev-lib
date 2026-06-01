# Linux基础

> **服务器操作系统**

> **文档版本**：v2.0
> **更新时间**：2026-04-29

Linux是服务器端最流行的操作系统，是运维和后端开发的必备技能。

---

## 一、是什么

Linux是一种开源的类Unix操作系统，具有稳定、安全、高效的特点，广泛应用于服务器领域。

### 应用场景

| 场景 | 说明 |
|------|------|
| Web服务器 | Nginx、Apache |
| 数据库服务器 | MySQL、MongoDB |
| 应用服务器 | Java、Node.js |
| 容器宿主机 | Docker |
| 云服务器 | 阿里云、腾讯云 |

---

## 二、环境搭建

### 2.1 本地学习环境

**Windows用户**：
- WSL2（Windows Subsystem for Linux）
- 虚拟机（VirtualBox + Ubuntu）
- Docker Desktop

**Mac用户**：
- 终端（内置）
- Homebrew包管理器

### 2.2 WSL2安装（Windows）

```powershell
# 启用WSL
wsl --install

# 安装Ubuntu
wsl --install -d Ubuntu-22.04

# 进入Linux
wsl
```

---

## 三、文件系统

### 3.1 目录结构

| 目录 | 说明 |
|------|------|
| / | 根目录 |
| /etc | 系统配置文件 |
| /var | 可变数据（日志等） |
| /home | 用户主目录 |
| /usr | 用户程序 |
| /tmp | 临时文件 |
| /root | root用户主目录 |
| /opt | 可选软件包 |

### 3.2 文件权限

```bash
# 查看文件权限
ls -la
# -rwxr-xr-- 1 user group 1234 Jan 1 12:00 file.txt
#  [类型][所有者][组][其他]

# 修改权限
chmod 755 file.txt      # 数字方式
chmod +x script.sh      # 添加执行权限
chmod u+w file.txt      # 所有者添加写权限

# 修改所有者
chown user:group file.txt
chown -R user:group directory/
```

---

## 四、常用命令详解

### 4.1 文件操作命令

```bash
# 列出目录内容
ls                  # 列出当前目录
ls -la              # 详细列表（含隐藏文件）
ls -lh              # 人类可读大小

# 切换目录
cd /home            # 切换到/home
cd ~                # 切换到主目录
cd ..               # 切换到上级目录
cd -                # 切换到上一个目录

# 创建目录
mkdir dir1          # 创建目录
mkdir -p a/b/c      # 创建多级目录

# 复制文件
cp file1.txt file2.txt      # 复制文件
cp -r dir1 dir2             # 复制目录

# 移动/重命名
mv file1.txt file2.txt      # 重命名
mv file.txt /tmp/           # 移动文件

# 删除文件
rm file.txt         # 删除文件
rm -r directory     # 删除目录
rm -rf directory    # 强制删除目录（慎用！）

# 查看文件
cat file.txt        # 查看全部内容
less file.txt       # 分页查看
head -n 20 file.txt # 查看前20行
tail -n 20 file.txt # 查看后20行
tail -f log.txt     # 实时查看日志
```

### 4.2 文本处理命令

```bash
# 搜索文本
grep "error" log.txt            # 搜索包含error的行
grep -r "error" /var/log/       # 递归搜索
grep -i "ERROR" log.txt         # 忽略大小写
grep -v "debug" log.txt         # 排除包含debug的行

# 查找文件
find /home -name "*.txt"        # 按名称查找
find /home -type d              # 查找目录
find /home -size +100M          # 查找大于100M的文件

# 文本处理
wc -l file.txt                  # 统计行数
sort file.txt                   # 排序
uniq file.txt                   # 去重
awk '{print $1}' file.txt       # 提取第一列
sed 's/old/new/g' file.txt      # 替换文本
```

### 4.3 管道和重定向

```bash
# 管道 - 将前一个命令的输出作为后一个命令的输入
cat log.txt | grep "error" | wc -l

# 重定向
command > output.txt    # 输出到文件（覆盖）
command >> output.txt   # 输出到文件（追加）
command 2>&1 log.txt    # 错误输出也重定向

# 示例：查找并统计错误
cat /var/log/syslog | grep -i error | wc -l
```

---

## 五、用户管理

```bash
# 添加用户
useradd -m username       # 创建用户并创建主目录
passwd username           # 设置密码

# 删除用户
userdel username          # 删除用户
userdel -r username       # 删除用户和主目录

# 用户组
groupadd developers       # 创建组
usermod -aG developers username  # 添加用户到组

# 切换用户
su - username             # 切换用户
sudo command              # 以管理员执行

# sudo配置
visudo                    # 编辑sudoers文件
# 添加：username ALL=(ALL) NOPASSWD: ALL
```

---

## 六、进程管理

```bash
# 查看进程
ps aux                    # 查看所有进程
ps aux | grep nginx       # 查找特定进程

# 进程监控
top                       # 实时进程监控
htop                      # 增强版进程监控（需安装）

# 终止进程
kill PID                  # 发送TERM信号
kill -9 PID               # 强制终止
killall nginx             # 按名称终止

# 后台运行
nohup python app.py &     # 后台运行
nohup python app.py > log.txt 2>&1 &

# 服务管理（systemd）
systemctl start nginx     # 启动服务
systemctl stop nginx      # 停止服务
systemctl restart nginx   # 重启服务
systemctl status nginx    # 查看状态
systemctl enable nginx    # 开机自启
systemctl disable nginx   # 禁用自启
```

---

## 七、网络配置

```bash
# 查看网络配置
ip addr                   # 查看IP地址
ifconfig                  # 查看网络接口（旧命令）

# 测试网络
ping google.com           # 测试连通性
ping -c 4 google.com      # 发送4个包

# 查看端口
netstat -tlnp             # 查看监听端口
ss -tlnp                  # 新版命令

# HTTP请求
curl https://example.com  # GET请求
curl -X POST -d "data" https://api.example.com

# 远程连接
ssh user@192.168.1.100    # SSH连接
scp file.txt user@server:/path/  # 远程复制
```

---

## 八、Shell脚本

### 8.1 基本语法

```bash
#!/bin/bash

# 变量
NAME="World"
echo "Hello, $NAME!"

# 条件判断
if [ -f "/etc/passwd" ]; then
    echo "File exists"
fi

# 循环
for i in 1 2 3; do
    echo "Number: $i"
done

# 函数
greet() {
    echo "Hello, $1!"
}
greet "World"
```

### 8.2 实用脚本示例

```bash
#!/bin/bash
# backup.sh - 自动备份脚本

BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d)
SOURCE="/var/www"

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份文件
tar -czf $BACKUP_DIR/backup_$DATE.tar.gz $SOURCE

# 删除7天前的备份
find $BACKUP_DIR -name "backup_*.tar.gz" -mtime +7 -delete

echo "Backup completed: $BACKUP_DIR/backup_$DATE.tar.gz"
```

### 8.3 定时任务

```bash
# 编辑定时任务
crontab -e

# 每天凌晨2点执行备份
0 2 * * * /home/user/backup.sh

# 每5分钟检查服务
*/5 * * * * /home/user/check_service.sh

# 每周一早上8点清理日志
0 8 * * 1 /home/user/clean_logs.sh
```

---

## 九、学习路径

```
文件系统 → 常用命令 → 用户管理 → 进程管理 → 网络配置 → Shell脚本 → 实战项目
```

### 9.1 文件系统（3天）

**学习内容**：
- 目录结构
- 文件权限
- 文件操作命令

**实践项目**：管理服务器文件

### 9.2 常用命令（1周）

**学习内容**：
- 文件操作命令
- 文本处理命令
- 管道和重定向

**实践项目**：日常运维操作

### 9.3 Shell脚本（1周）

**学习内容**：
- 脚本语法
- 条件和循环
- 定时任务

**实践项目**：编写自动化脚本

---

## 十、学习资源

- [Linux教程](https://www.runoob.com/linux/)
- [Linux命令大全](https://man.linuxde.net/)
- [鸟哥的Linux私房菜](https://linux.vbird.org/)
- [Linux中国](https://linux.cn/)
- [Linux命令行大全](https://billie66.github.io/TLCL/)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[返回目录](../README.md) | [下一篇 →](./02-Terminal-SSH工具.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
