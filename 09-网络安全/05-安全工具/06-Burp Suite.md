# Burp Suite

> **最新版本**：2026.x
> **维护状态**：活跃
> **官方文档**：[Burp Suite官网](https://portswigger.net/burp)

---

## 一、工具简介

Burp Suite是专业的Web安全测试工具，用于渗透测试和漏洞扫描。它是Web安全领域最流行的工具之一。

### 版本说明

| 版本 | 说明 |
|------|------|
| Community Edition | 免费版，基础功能 |
| Professional | 专业版，完整功能（付费） |
| Enterprise | 企业版，自动化扫描（付费） |

### 核心功能

| 功能 | 说明 |
|------|------|
| Proxy | 拦截和修改HTTP请求 |
| Spider | 爬取网站结构 |
| Scanner | 自动漏洞扫描（专业版） |
| Intruder | 自动化攻击测试 |
| Repeater | 手动重放请求 |
| Decoder | 编码解码工具 |

---

## 二、安装方法

### Windows安装

1. 访问 https://portswigger.net/burp/downloads
2. 下载安装包
3. 运行安装程序
4. 选择安装路径
5. 完成安装

### macOS安装

1. 访问 https://portswigger.net/burp/downloads
2. 下载dmg文件
3. 打开dmg，拖动到Applications

### Linux安装

```bash
# 下载jar包
wget https://portswigger.net/burp/releases/download?product=community&version=2026.1&type=Jar

# 运行
java -jar burpsuite_community.jar
```

---

## 三、代理配置

### 配置Burp代理

**默认配置：**
- 监听地址：127.0.0.1
- 监听端口：8080

**修改配置：**
1. Proxy → Options
2. 点击"Add"或编辑现有监听
3. 配置绑定地址和端口

### 浏览器代理配置

**Firefox配置：**
1. 设置 → 网络设置
2. 手动代理配置
3. HTTP代理：127.0.0.1
4. 端口：8080

**Chrome配置：**
1. 设置 → 系统 → 打开代理设置
2. 配置代理服务器
3. 地址：127.0.0.1
4. 端口：8080

### 安装CA证书

**导出证书：**
1. Proxy → Options → Import / Export CA Certificate
2. Export CA Certificate
3. 保存证书文件

**安装证书（Firefox）：**
1. 设置 → 隐私与安全 → 证书
2. 查看证书 → 证书颁发机构
3. 导入 → 选择证书文件
4. 勾选信任

---

## 四、基本使用

### 拦截请求

**开启拦截：**
1. Proxy → Intercept
2. 点击"Intercept is on"

**拦截操作：**
| 按钮 | 说明 |
|------|------|
| Forward | 转发请求 |
| Drop | 丢弃请求 |
| Intercept is on/off | 开关拦截 |

### 修改请求

**修改HTTP请求：**
1. 拦截请求
2. 在请求区域修改内容
3. 点击Forward发送

**修改请求头：**
```
GET /api/users HTTP/1.1
Host: example.com
User-Agent: Modified-Agent
Cookie: session=modified_session
```

### 历史记录

**查看历史：**
1. Proxy → HTTP history
2. 查看所有请求记录
3. 点击查看详情

**过滤历史：**
1. 点击Filter
2. 设置过滤条件
3. 应用过滤

---

## 五、常用功能

### Repeater

**重放请求：**
1. 右键请求 → Send to Repeater
2. 切换到Repeater标签
3. 修改请求内容
4. 点击Send发送

**使用场景：**
- 测试参数修改
- 测试认证绕过
- 测试业务逻辑

### Intruder

**配置攻击：**
1. 右键请求 → Send to Intruder
2. 切换到Intruder标签
3. 设置攻击位置（用§标记）
4. 配置Payloads
5. 点击Start attack

**攻击类型：**
| 类型 | 说明 |
|------|------|
| Sniper | 单个位置，逐个测试 |
| Battering ram | 所有位置使用相同payload |
| Pitchfork | 多个位置并行测试 |
| Cluster bomb | 多个位置组合测试 |

**常用Payload：**
- 简单列表
- 数字范围
- 用户名字典
- 密码字典

### Decoder

**编码/解码：**
1. Decoder标签
2. 输入内容
3. 选择编码/解码方式

**支持的编码：**
- Base64
- URL编码
- HTML编码
- 十六进制
- 哈希（MD5、SHA）

### Comparer

**比较请求：**
1. 右键请求 → Send to Comparer
2. 选择两个请求
3. 点击Compare
4. 查看差异

---

## 六、漏洞扫描（专业版）

### 主动扫描

**启动扫描：**
1. 右键请求 → Do an active scan
2. 配置扫描选项
3. 开始扫描

**查看结果：**
1. Scanner标签
2. 查看扫描进度
3. 查看发现的问题

### 被动扫描

**自动进行：**
- 分析流量
- 发现潜在问题
- 不发送额外请求

### 扫描结果

**漏洞级别：**
| 级别 | 说明 |
|------|------|
| High | 高危漏洞 |
| Medium | 中危漏洞 |
| Low | 低危漏洞 |
| Information | 信息泄露 |

---

## 七、常用快捷键

| 功能 | 快捷键 |
|------|--------|
| Forward | Ctrl+F / Cmd+F |
| Drop | Ctrl+D / Cmd+D |
| 拦截开关 | Ctrl+I / Cmd+I |
| 发送到Repeater | Ctrl+R / Cmd+R |
| 发送到Intruder | Ctrl+I / Cmd+I |

---

## 八、实用技巧

### 测试SQL注入

**手动测试：**
1. 拦截请求
2. 在参数中添加单引号 `'`
3. 观察响应是否报错

**使用Intruder：**
```
' OR '1'='1
' OR '1'='1'--
' UNION SELECT NULL--
```

### 测试XSS

**手动测试：**
```html
<script>alert('XSS')</script>
<img src=x onerror=alert('XSS')>
"><script>alert('XSS')</script>
```

### 测试目录遍历

**Payload示例：**
```
../../../etc/passwd
....//....//....//etc/passwd
%2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passwd
```

---

## 九、常见问题

### Q: 证书错误怎么办？

1. 确保CA证书已安装
2. 检查证书是否信任
3. 重新导出并安装证书

### Q: 无法拦截HTTPS请求？

1. 确保CA证书已安装
2. 检查浏览器代理配置
3. 检查Burp代理是否运行

### Q: 如何测试移动应用？

1. 配置手机代理指向电脑IP
2. 在手机上安装CA证书
3. 拦截移动应用流量

---

## 十、学习资源

- [Burp Suite官网](https://portswigger.net/burp)
- [Burp Suite文档](https://portswigger.net/burp/documentation)
- [Web安全学院](https://portswigger.net/web-security)
- [Burp Suite教程](https://portswigger.net/burp/tutorials)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照Burp Suite官网最新发布*


---

[← 上一篇](./05-数据脱敏实战.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
