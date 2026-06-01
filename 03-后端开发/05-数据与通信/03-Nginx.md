# Nginx

> **Nginx**：高性能Web服务器与反向代理

> **文档版本**：v2.0  
> **更新时间**：2026-04-28  
> **官方文档**：[Nginx官网](https://nginx.org/) | [Nginx文档](https://nginx.org/en/docs/)

Nginx是高性能的Web服务器和反向代理服务器。

---

## 一、是什么

Nginx是一个高性能的HTTP和反向代理服务器，也是一个IMAP/POP3/SMTP代理服务器。

### 应用场景

| 场景 | 说明 |
|------|------|
| Web服务器 | 静态资源服务 |
| 反向代理 | 代理后端服务 |
| 负载均衡 | 流量分发 |
| HTTPS配置 | SSL终端 |
| 缓存服务 | 静态资源缓存 |

### 版本信息

⚠️ **当前稳定版本**：Nginx 1.30.0（2026-04-14发布）

> Nginx稳定版每年4月发布，主线版持续更新。版本号可能随时间变化，请以官网最新发布为准。

---

## 二、安装方法

### 2.1 Windows安装

**方法一：下载安装包**

```powershell
# 1. 下载Nginx Windows版本
# 访问 https://nginx.org/en/download.html 下载稳定版

# 2. 解压到目标目录（如 D:\nginx）

# 3. 启动Nginx
cd D:\nginx
start nginx

# 4. 常用命令
nginx -s stop     # 快速停止
nginx -s quit     # 优雅停止
nginx -s reload   # 重新加载配置
nginx -s reopen   # 重新打开日志

# 5. 验证安装
nginx -v
```

**方法二：使用Chocolatey**

```powershell
# 安装Chocolatey后执行
choco install nginx
```

### 2.2 macOS安装

**方法一：使用Homebrew（推荐）**

```bash
# 安装Nginx
brew install nginx

# 启动服务
brew services start nginx

# 停止服务
brew services stop nginx

# 重启服务
brew services restart nginx

# 验证安装
nginx -v
```

**配置文件位置**：`/opt/homebrew/etc/nginx/nginx.conf`（Apple Silicon）或 `/usr/local/etc/nginx/nginx.conf`（Intel）

### 2.3 Linux安装

**Ubuntu/Debian**

```bash
# 更新包索引
sudo apt update

# 安装Nginx
sudo apt install nginx -y

# 启动服务
sudo systemctl start nginx
sudo systemctl enable nginx

# 常用命令
sudo systemctl stop nginx      # 停止
sudo systemctl restart nginx   # 重启
sudo systemctl reload nginx    # 重新加载配置
sudo systemctl status nginx    # 查看状态

# 验证安装
nginx -v
```

**CentOS/RHEL**

```bash
# 安装EPEL源
sudo yum install epel-release -y

# 安装Nginx
sudo yum install nginx -y

# 启动服务
sudo systemctl start nginx
sudo systemctl enable nginx

# 验证安装
nginx -v
```

**Docker方式（跨平台）**

```bash
# 拉取镜像
docker pull nginx:1.30.0

# 运行容器
docker run -d --name nginx -p 80:80 nginx:1.30.0

# 挂载配置文件运行
docker run -d --name nginx \
  -p 80:80 \
  -p 443:443 \
  -v /path/to/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /path/to/html:/usr/share/nginx/html:ro \
  nginx:1.30.0
```

---

## 三、配置文件结构

### 3.1 nginx.conf基本结构

```nginx
# 全局配置
user  nginx;                    # 运行用户
worker_processes  auto;         # 工作进程数（auto=CPU核心数）
error_log  /var/log/nginx/error.log notice;  # 错误日志
pid        /var/run/nginx.pid;  # PID文件位置

events {
    worker_connections  1024;   # 每个进程最大连接数
}

http {
    include       /etc/nginx/mime.types;     # MIME类型
    default_type  application/octet-stream;

    # 日志格式
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;          # 启用sendfile
    keepalive_timeout  65;       # 长连接超时

    # 包含其他配置文件
    include /etc/nginx/conf.d/*.conf;

    # 虚拟主机配置
    server {
        listen       80;
        server_name  localhost;

        location / {
            root   /usr/share/nginx/html;
            index  index.html index.htm;
        }
    }
}
```

### 3.2 配置指令说明

| 指令 | 作用域 | 说明 |
|------|--------|------|
| worker_processes | main | 工作进程数 |
| worker_connections | events | 单进程最大连接数 |
| include | any | 包含其他配置文件 |
| server | http | 虚拟主机配置 |
| location | server | 路径匹配规则 |
| upstream | http | 负载均衡组定义 |
| listen | server | 监听端口 |
| server_name | server | 域名/主机名 |
| root | location, server | 根目录 |
| index | location, server | 默认首页 |

### 3.3 location匹配规则

```nginx
location = /exact {
    # 精确匹配，只匹配 /exact
}

location /prefix {
    # 前缀匹配，匹配 /prefix 及 /prefix/*
}

location ~ /regex {
    # 正则匹配（区分大小写）
}

location ~* /regex {
    # 正则匹配（不区分大小写）
}

location ^~ /priority {
    # 前缀匹配，优先级高于正则
}

location / {
    # 通用匹配，匹配所有请求
}
```

**匹配优先级**：`=` 精确匹配 > `^~` 前缀匹配 > `~` 和 `~*` 正则匹配 > 普通前缀匹配

---

## 四、反向代理配置

### 4.1 基本反向代理

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;  # 后端服务地址
        proxy_set_header Host $host;        # 传递原始Host头
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 4.2 请求头处理

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://localhost:8080;

        # 请求头设置
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # 隐藏响应头
        proxy_hide_header X-Powered-By;
        proxy_hide_header Server;

        # 添加自定义响应头
        add_header X-Proxy-By "Nginx";
    }
}
```

### 4.3 WebSocket代理

```nginx
server {
    listen 80;
    server_name ws.example.com;

    location /ws {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400;  # 长连接超时
    }
}
```

### 4.4 超时配置

```nginx
location / {
    proxy_pass http://backend;

    # 连接超时
    proxy_connect_timeout 60s;

    # 发送请求超时
    proxy_send_timeout 60s;

    # 读取响应超时
    proxy_read_timeout 60s;

    # 响应缓冲
    proxy_buffering on;
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
}
```

---

## 五、负载均衡配置

### 5.1 upstream定义

```nginx
http {
    upstream backend {
        server 192.168.1.101:8080;
        server 192.168.1.102:8080;
        server 192.168.1.103:8080;
    }

    server {
        listen 80;
        server_name lb.example.com;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

### 5.2 负载均衡算法

**轮询（默认）**

```nginx
upstream backend {
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
    server 192.168.1.103:8080;
}
```

**加权轮询**

```nginx
upstream backend {
    server 192.168.1.101:8080 weight=3;  # 权重3
    server 192.168.1.102:8080 weight=2;  # 权重2
    server 192.168.1.103:8080 weight=1;  # 权重1
}
```

**IP哈希**

```nginx
upstream backend {
    ip_hash;  # 同一IP请求分发到同一服务器
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
}
```

**最少连接**

```nginx
upstream backend {
    least_conn;  # 请求分发到连接数最少的服务器
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
}
```

**URL哈希（第三方模块）**

```nginx
upstream backend {
    hash $request_uri consistent;  # 根据URL哈希分发
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
}
```

### 5.3 健康检查

**被动健康检查**

```nginx
upstream backend {
    server 192.168.1.101:8080 max_fails=3 fail_timeout=30s;
    server 192.168.1.102:8080 max_fails=3 fail_timeout=30s;

    # max_fails: 最大失败次数
    # fail_timeout: 失败后暂停时间
}
```

**主动健康检查（Nginx Plus或第三方模块）**

```nginx
# ⚠️ 需要nginx-plus或ngx_http_healthcheck_module模块
upstream backend {
    zone backend 64k;

    server 192.168.1.101:8080;
    server 192.168.1.102:8080;

    # 主动健康检查（Nginx Plus）
    health_check interval=5s fails=3 passes=2;
}
```

### 5.4 服务器状态

```nginx
upstream backend {
    server 192.168.1.101:8080;
    server 192.168.1.102:8080 backup;   # 备用服务器
    server 192.168.1.103:8080 down;     # 下线服务器
    server 192.168.1.104:8080 weight=5;
}
```

---

## 六、HTTPS配置

### 6.1 SSL证书配置

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    # SSL证书
    ssl_certificate      /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key  /etc/nginx/ssl/example.com.key;

    # SSL协议版本
    ssl_protocols TLSv1.2 TLSv1.3;

    # 加密套件
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers on;

    # SSL会话缓存
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

### 6.2 HTTP重定向到HTTPS

```nginx
# HTTP服务器，重定向到HTTPS
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$server_name$request_uri;
}

# HTTPS服务器
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    ssl_certificate      /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key  /etc/nginx/ssl/example.com.key;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

### 6.3 SSL安全配置

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate      /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key  /etc/nginx/ssl/example.com.key;

    # ⚠️ TLS 1.0和1.1已不安全，建议使用TLS 1.2+
    ssl_protocols TLSv1.2 TLSv1.3;

    # 推荐加密套件
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # HSTS（HTTP严格传输安全）
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    location / {
        root /usr/share/nginx/html;
    }
}
```

### 6.4 Let's Encrypt免费证书

```bash
# 安装Certbot
# Ubuntu/Debian
sudo apt install certbot python3-certbot-nginx

# CentOS/RHEL
sudo yum install certbot python3-certbot-nginx

# 获取证书
sudo certbot --nginx -d example.com -d www.example.com

# 自动续期测试
sudo certbot renew --dry-run

# ⚠️ Let's Encrypt证书有效期90天，需要定期续期
```

---

## 七、完整配置示例

### 7.1 静态网站配置

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /var/www/static;
    index index.html;

    # 静态资源缓存
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # HTML不缓存
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Gzip压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
    gzip_min_length 1000;

    # 防盗链
    location ~* \.(jpg|jpeg|png|gif)$ {
        valid_referers none blocked static.example.com *.example.com;
        if ($invalid_referer) {
            return 403;
        }
    }

    # 错误页面
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
}
```

### 7.2 反向代理配置示例

```nginx
upstream api_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}

upstream web_backend {
    server 127.0.0.1:8080;
    keepalive 32;
}

server {
    listen 80;
    server_name app.example.com;

    # API代理
    location /api {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 限流
        limit_req zone=api_limit burst=10 nodelay;
    }

    # Web应用代理
    location / {
        proxy_pass http://web_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # 健康检查端点
    location /health {
        access_log off;
        return 200 "OK";
        add_header Content-Type text/plain;
    }
}

# 限流配置（http块中）
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
```

### 7.3 负载均衡配置示例

```nginx
upstream backend {
    zone backend 64k;

    # 主服务器
    server 192.168.1.101:8080 weight=3 max_fails=3 fail_timeout=30s;
    server 192.168.1.102:8080 weight=2 max_fails=3 fail_timeout=30s;
    server 192.168.1.103:8080 weight=1 max_fails=3 fail_timeout=30s;

    # 备用服务器
    server 192.168.1.104:8080 backup;

    # 长连接缓存
    keepalive 32;
}

server {
    listen 80;
    server_name lb.example.com;

    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # 代理超时
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;

        # 错误处理
        proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
    }

    # 状态监控页面
    location /nginx_status {
        stub_status on;
        access_log off;
        allow 127.0.0.1;
        allow 192.168.1.0/24;
        deny all;
    }
}
```

### 7.4 HTTPS完整配置示例

```nginx
# HTTP重定向
server {
    listen 80;
    server_name example.com www.example.com;

    # Let's Encrypt验证
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # 其他请求重定向到HTTPS
    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS服务器
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    # SSL证书
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # SSL配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;

    # SSL会话
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;

    # 网站根目录
    root /var/www/html;
    index index.html;

    # Gzip压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/json application/xml;

    location / {
        try_files $uri $uri/ =404;
    }

    # 静态资源缓存
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 7.5 性能优化配置示例

```nginx
user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # 日志格式
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main buffer=16k flush=5s;

    # 性能优化
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    # 隐藏版本号
    server_tokens off;

    # Gzip压缩
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/json application/xml application/rss+xml application/atom+xml image/svg+xml;

    # 缓冲配置
    client_body_buffer_size 16k;
    client_header_buffer_size 1k;
    client_max_body_size 20m;
    large_client_header_buffers 4 8k;

    # 文件缓存
    open_file_cache max=10000 inactive=30s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;

    # 限流配置
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    server {
        listen 80;
        server_name optimized.example.com;

        # 限流
        limit_req zone=general burst=20 nodelay;
        limit_conn addr 10;

        root /var/www/html;

        location / {
            try_files $uri $uri/ =404;
        }

        # 静态资源
        location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
            access_log off;
        }
    }
}
```

---

## 八、常用命令速查

| 命令 | 说明 |
|------|------|
| `nginx` | 启动Nginx |
| `nginx -s stop` | 快速停止 |
| `nginx -s quit` | 优雅停止（处理完请求后停止） |
| `nginx -s reload` | 重新加载配置 |
| `nginx -s reopen` | 重新打开日志文件 |
| `nginx -t` | 测试配置文件语法 |
| `nginx -T` | 测试配置并输出内容 |
| `nginx -v` | 显示版本 |
| `nginx -V` | 显示版本和编译参数 |

---

## 九、常见问题

### 9.1 配置文件语法错误

```bash
# 检查配置语法
nginx -t

# 输出示例
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### 9.2 端口被占用

```bash
# Linux查看端口占用
sudo lsof -i :80
sudo netstat -tlnp | grep :80

# Windows查看端口占用
netstat -ano | findstr :80

# 结束占用进程
sudo kill -9 <PID>
```

### 9.3 权限问题

```bash
# 检查Nginx用户
ps aux | grep nginx

# 修改目录权限
sudo chown -R nginx:nginx /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## 十、学习路径

```
基础配置 → 反向代理 → 负载均衡 → HTTPS配置 → 性能优化
```

### 10.1 基础配置

**学习内容**：
- 配置文件结构
- 虚拟主机
- location匹配

**实践项目**：配置静态网站

### 10.2 反向代理

**学习内容**：
- 代理配置
- 请求头处理
- WebSocket代理

**实践项目**：配置反向代理

### 10.3 负载均衡

**学习内容**：
- 负载均衡算法
- 健康检查
- 会话保持

**实践项目**：配置负载均衡

---

## 十一、学习资源

- [Nginx官网](https://nginx.org/)
- [Nginx官方文档](https://nginx.org/en/docs/)
- [Nginx Wiki](https://www.nginx.com/resources/wiki/)
- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
- [Let's Encrypt](https://letsencrypt.org/)

---

## 十二、版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v2.0 | 2026-04-28 | 添加详细工具使用方法和配置示例 |
| v1.0 | 2026-04-28 | 初始版本 |

---

[← 上一篇](02-消息队列.md) | [返回目录](../README.md)

**维护者**：互联网开发科技树项目组  
**最后更新**：2026-04-28
