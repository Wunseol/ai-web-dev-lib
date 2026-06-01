# Postman

> **最新版本**：11.x
> **维护状态**：活跃
> **官方文档**：[Postman官网](https://www.postman.com/)

---

## 一、工具简介

Postman是API开发和测试工具，用于发送HTTP请求、测试API接口、自动化测试。它是API开发最流行的工具之一。

### 核心功能

| 功能 | 说明 |
|------|------|
| 请求发送 | 支持所有HTTP方法 |
| 环境管理 | 多环境变量管理 |
| 集合管理 | 组织和管理请求 |
| 自动化测试 | 编写测试脚本 |
| Mock服务 | 模拟API响应 |
| 文档生成 | 自动生成API文档 |

---

## 二、安装方法

### Windows安装

1. 访问 https://www.postman.com/downloads/
2. 下载安装包
3. 运行安装程序
4. 登录或注册账户

### macOS安装

```bash
# Homebrew安装
brew install --cask postman
```

### Linux安装

```bash
# Snap安装
sudo snap install postman
```

### Web版

访问 https://web.postman.com/ 无需安装

---

## 三、基本使用

### 发送GET请求

**步骤：**
1. 点击"New" → "HTTP Request"
2. 选择"GET"方法
3. 输入URL
   ```
   https://jsonplaceholder.typicode.com/users
   ```
4. 点击"Send"
5. 查看响应结果

### 发送POST请求

**步骤：**
1. 选择"POST"方法
2. 输入URL
3. 切换到"Body"标签
4. 选择"raw" → "JSON"
5. 输入JSON数据：
   ```json
   {
     "name": "张三",
     "email": "zhangsan@example.com"
   }
   ```
6. 点击"Send"

### 请求配置

**Headers标签：**
| 操作 | 说明 |
|------|------|
| Key | 请求头名称 |
| Value | 请求头值 |
| 常用 | Content-Type、Authorization |

**Params标签：**
- Query参数
- 自动拼接到URL

**Authorization标签：**
| 类型 | 说明 |
|------|------|
| API Key | API密钥 |
| Bearer Token | JWT令牌 |
| Basic Auth | 基础认证 |
| OAuth 2.0 | OAuth认证 |

---

## 四、环境变量

### 创建环境

**步骤：**
1. 点击右上角齿轮图标
2. 点击"Add"创建环境
3. 输入环境名称（如：Development）
4. 添加变量：
   | 变量 | 初始值 | 当前值 |
   |------|--------|--------|
   | baseUrl | https://api.dev.com | https://api.dev.com |
   | token | | your-token |

### 使用变量

**在URL中使用：**
```
{{baseUrl}}/users
```

**在Headers中使用：**
```
Authorization: Bearer {{token}}
```

**在Body中使用：**
```json
{
  "name": "{{userName}}"
}
```

### 切换环境

- 点击右上角环境下拉框
- 选择要使用的环境

---

## 五、集合管理

### 创建集合

**步骤：**
1. 点击"New" → "Collection"
2. 输入集合名称
3. 添加描述
4. 点击"Create"

### 添加请求

**步骤：**
1. 右键集合
2. "Add Request"
3. 输入请求名称
4. 配置请求

### 运行集合

**Collection Runner：**
1. 点击集合 → "Run"
2. 选择要运行的请求
3. 配置运行选项：
   - 迭代次数
   - 延迟时间
   - 数据文件
4. 点击"Run"

---

## 六、测试脚本

### 编写测试

**在Tests标签中编写：**
```javascript
// 状态码测试
pm.test("状态码为200", function () {
    pm.response.to.have.status(200);
});

// 响应时间测试
pm.test("响应时间小于500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// 响应体测试
pm.test("返回数据包含name字段", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('name');
});

// 数组长度测试
pm.test("返回数组长度大于0", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.length).to.be.greaterThan(0);
});
```

### 常用断言

```javascript
// 状态码断言
pm.response.to.have.status(200);
pm.response.to.have.status(404);

// 响应头断言
pm.response.to.have.header("Content-Type");

// 响应体断言
pm.response.to.have.jsonBody();
pm.response.to.have.jsonBody("name");

// JSON Schema断言
pm.test("JSON Schema验证", function() {
    var schema = {
        type: "object",
        properties: {
            name: { type: "string" },
            email: { type: "string" }
        }
    };
    pm.response.to.have.jsonSchema(schema);
});
```

### 前置脚本

**在Pre-request Script中编写：**
```javascript
// 设置时间戳变量
pm.environment.set("timestamp", Date.now());

// 生成随机字符串
pm.environment.set("randomString", Math.random().toString(36).substring(7));

// 生成签名
var crypto = require('crypto-js');
var signature = crypto.MD5("secret" + pm.environment.get("timestamp")).toString();
pm.environment.set("signature", signature);
```

---

## 七、数据提取

### 提取响应数据

```javascript
// 解析JSON响应
var jsonData = pm.response.json();

// 提取单个值
var userId = jsonData.id;
var userName = jsonData.name;

// 保存到环境变量
pm.environment.set("userId", userId);
pm.environment.set("userName", userName);

// 保存到全局变量
pm.globals.set("token", jsonData.token);
```

### 链式请求

**场景：先登录获取token，再使用token请求其他接口**

**登录请求Tests：**
```javascript
var jsonData = pm.response.json();
pm.environment.set("token", jsonData.token);
```

**其他请求Headers：**
```
Authorization: Bearer {{token}}
```

---

## 八、常用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 新建请求 | Ctrl+N | Cmd+N |
| 发送请求 | Ctrl+Enter | Cmd+Enter |
| 保存请求 | Ctrl+S | Cmd+S |
| 查找替换 | Ctrl+F | Cmd+F |
| 格式化JSON | Ctrl+B | Cmd+B |

---

## 九、Mock服务

### 创建Mock

**步骤：**
1. 点击"New" → "Mock Server"
2. 选择或创建集合
3. 配置Mock：
   - 名称
   - 环境
   - 是否私有
4. 点击"Create Mock Server"

### 配置Mock响应

**在请求中添加示例响应：**
1. 打开请求
2. 点击"Examples"
3. 添加示例响应
4. 配置状态码和响应体

### 使用Mock

**Mock URL格式：**
```
https://{{mockId}}.mock.pstmn.io/{{path}}
```

---

## 十、常见问题

### Q: 如何解决CORS问题？

1. 使用Postman Interceptor
2. 或在服务器端配置CORS

### Q: 如何导入/导出集合？

**导出：**
1. 右键集合
2. 点击"Export"
3. 选择格式（JSON推荐）
4. 保存文件

**导入：**
1. 点击"Import"
2. 选择文件
3. 点击"Import"

### Q: 如何共享环境变量？

1. 导出环境为JSON
2. 发送给团队成员
3. 团队成员导入环境

---

## 十一、学习资源

- [Postman官网](https://www.postman.com/)
- [Postman文档](https://learning.postman.com/)
- [Postman API文档](https://www.postman.com/api-documentation-tool/)
- [Postman社区](https://community.postman.com/)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照Postman官网最新发布*


---

[← 上一篇](./03-MSW模拟服务.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
