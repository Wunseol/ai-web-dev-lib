# HTTPS与SSL

> **加密通信**

> **文档版本**：v1.0
> **更新时间**：2026-04-28
> **官方文档**：[Let's Encrypt](https://letsencrypt.org/)

HTTPS是通过SSL/TLS加密的HTTP协议，保护数据传输安全。

---

## 一、是什么

HTTPS（HyperText Transfer Protocol Secure）是HTTP的安全版本，通过SSL/TLS协议加密数据传输。

### 应用场景

| 场景 | 说明 |
|------|------|
| 网站安全 | 加密网站通信 |
| API安全 | 保护API数据 |
| 电商支付 | 支付安全 |
| 用户登录 | 登录信息保护 |

---

## 二、核心内容

### 2.1 SSL/TLS协议

| 内容 | 说明 |
|------|------|
| SSL | 安全套接层（已弃用） |
| TLS | 传输层安全协议 |
| 版本 | TLS 1.2、TLS 1.3 |
| 握手过程 | 证书验证、密钥交换 |

### 2.2 数字证书

| 内容 | 说明 |
|------|------|
| 证书类型 | DV、OV、EV证书 |
| 证书颁发机构 | CA机构 |
| 证书链 | 根证书、中间证书、服务器证书 |
| 证书验证 | 证书有效性验证 |

### 2.3 HTTPS配置

| 内容 | 说明 |
|------|------|
| Nginx配置 | HTTPS服务器配置 |
| Apache配置 | HTTPS服务器配置 |
| 证书部署 | 证书安装配置 |
| 强制HTTPS | HTTP重定向HTTPS |

### 2.4 证书管理

| 内容 | 说明 |
|------|------|
| Let's Encrypt | 免费证书 |
| 自动续期 | 证书自动更新 |
| 证书监控 | 证书到期监控 |

---

## 三、学习路径

```
SSL/TLS协议 → 数字证书 → HTTPS配置 → 证书管理
```

### 3.1 SSL/TLS协议

**学习内容**：
- TLS握手过程
- 加密套件
- 证书验证

**实践项目**：理解TLS工作原理

### 3.2 数字证书

**学习内容**：
- 证书类型
- 证书申请
- 证书部署

**实践项目**：申请和部署证书

### 3.3 HTTPS配置

**学习内容**：
- Nginx HTTPS配置
- 强制HTTPS
- 安全配置

**实践项目**：配置HTTPS服务器

---

## 四、学习资源

- [Let's Encrypt](https://letsencrypt.org/)
- [SSL Labs](https://www.ssllabs.com/)
- [Mozilla SSL配置](https://ssl-config.mozilla.org/)
- [Certbot](https://certbot.eff.org/)


---

[← 上一篇](./04-认证授权技术.md) | [返回目录](../README.md) | [下一篇 →](./06-Passkeys无密码认证.md)

> 文档更新时间：2026-04-28
> 维护者：镜星人工智能科技团队
