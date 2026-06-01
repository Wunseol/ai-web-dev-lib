# PlanetScale平台

> **无服务器MySQL数据库平台**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[PlanetScale官网](https://planetscale.com/) | [PlanetScale文档](https://planetscale.com/docs)

PlanetScale是基于Vitess的无服务器MySQL数据库平台，提供分支工作流、非阻塞Schema变更、自动扩展等特性。

---

## 一、是什么

PlanetScale是一个无服务器MySQL数据库平台，基于Google开发的Vitess技术构建，专为现代云原生应用设计。

### 核心特点

| 特点 | 说明 |
|------|------|
| 无服务器 | 自动扩展，按使用付费 |
| 分支工作流 | 类似Git的数据库分支 |
| 非阻塞Schema变更 | 零停机时间迁移 |
| 水平扩展 | 支持分片扩展 |
| 高可用 | 多区域部署 |
| 兼容MySQL | 完全兼容MySQL协议 |

### 技术架构

| 组件 | 说明 |
|------|------|
| Vitess | MySQL分片中间件 |
| VTGate | 查询路由和连接池 |
| VTTablet | MySQL代理 |
| Topology | 拓扑服务 |
| VSchema | 虚拟Schema |

### 与传统MySQL对比

| 特性 | PlanetScale | 传统MySQL |
|------|-------------|-----------|
| 扩展方式 | 自动水平扩展 | 手动垂直扩展 |
| Schema变更 | 非阻塞 | 可能阻塞 |
| 分支 | 支持 | 不支持 |
| 连接池 | 内置 | 需要额外配置 |
| 高可用 | 内置 | 需要配置 |
| 运维 | 完全托管 | 自行管理 |

---

## 二、项目创建

### 2.1 注册账号

1. 访问 [PlanetScale官网](https://planetscale.com/)
2. 点击 "Sign up" 注册
3. 使用GitHub、Google或邮箱注册
4. 创建组织（Organization）

### 2.2 创建数据库

1. 进入组织控制台
2. 点击 "Create database"
3. 填写数据库信息：
   - **数据库名称**：如 `my-app`
   - **区域**：选择最近的区域
   - **字符集**：选择 `utf8mb4`
4. 点击 "Create database"
5. 等待数据库初始化完成

### 2.3 区域选择

| 区域代码 | 位置 |
|----------|------|
| us-east-1 | 美国东部（弗吉尼亚） |
| us-west-1 | 美国西部（俄勒冈） |
| eu-west-1 | 欧洲（爱尔兰） |
| eu-central-1 | 欧洲（法兰克福） |
| ap-southeast-1 | 亚太（新加坡） |
| ap-northeast-1 | 亚太（东京） |

---

## 三、数据库分支

PlanetScale的核心特性之一是数据库分支，类似于Git的分支工作流。

### 3.1 分支类型

| 分支类型 | 说明 |
|----------|------|
| main/production | 生产分支，受保护 |
| development | 开发分支 |
| preview | 预览分支（可自动创建） |

### 3.2 创建开发分支

**方式一：通过控制台**

1. 进入数据库详情页
2. 点击 "Branches" 标签
3. 点击 "Create branch"
4. 输入分支名称
5. 选择是否从生产分支复制数据
6. 点击 "Create branch"

**方式二：通过CLI**

```bash
# 安装PlanetScale CLI
# macOS
brew install planetscale/tap/pscale

# Windows (Scoop)
scoop bucket add pscale https://github.com/planetscale/scoop-bucket.git
scoop install pscale

# Linux
curl -fsSL https://github.com/planetscale/cli/releases/latest/download/pscale_linux_amd64.deb -o pscale.deb
sudo dpkg -i pscale.deb

# 登录
pscale auth login

# 创建分支
pscale branch create my-app dev-branch

# 列出分支
pscale branch list my-app
```

### 3.3 分支工作流

```
┌─────────────────────────────────────────────────────────┐
│                    开发工作流程                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   main (production)                                     │
│       │                                                 │
│       ├── 创建开发分支                                   │
│       ▼                                                 │
│   dev-branch                                            │
│       │                                                 │
│       ├── 修改Schema                                    │
│       ├── 测试变更                                       │
│       │                                                 │
│       ├── 创建部署请求                                   │
│       ▼                                                 │
│   Deploy Request                                        │
│       │                                                 │
│       ├── 代码审查                                       │
│       ├── 自动检查                                       │
│       │                                                 │
│       ├── 合并到main                                     │
│       ▼                                                 │
│   main (production) - 变更生效                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3.4 分支操作

```bash
# 查看分支状态
pscale branch show my-app dev-branch

# 切换分支（用于本地开发）
pscale branch switch my-app dev-branch

# 删除分支
pscale branch delete my-app dev-branch

# 刷新开发分支数据（从生产同步）
pscale branch refresh my-app dev-branch

# 安全删除分支
pscale branch delete my-app dev-branch --force
```

---

## 四、连接数据库

### 4.1 获取连接信息

1. 进入数据库详情页
2. 点击 "Connect" 按钮
3. 选择连接方式：
   - Connect with CLI
   - Connect with language
   - Connection strings

### 4.2 使用CLI连接

```bash
# 连接到生产分支
pscale shell my-app main

# 连接到开发分支
pscale shell my-app dev-branch

# 执行SQL文件
pscale shell my-app main < schema.sql

# 使用代理连接（本地开发）
pscale connect my-app dev-branch

# 指定本地端口
pscale connect my-app dev-branch --port 3306
```

### 4.3 使用连接字符串

**获取连接字符串：**

```bash
# 创建密码
pscale password create my-app main my-password

# 获取连接字符串
pscale connect my-app main --format url
```

**连接字符串格式：**

```
mysql://username:password@host:3306/database?ssl_accept=always
```

### 4.4 编程语言连接

**Node.js（使用mysql2）：**

```bash
npm install mysql2
```

```javascript
const mysql = require('mysql2/promise');

async function main() {
    const connection = await mysql.createConnection({
        host: 'xxxxxxxx.us-east-1.psdb.cloud',
        user: 'username',
        password: 'password',
        database: 'my-app',
        ssl: {
            rejectUnauthorized: true
        }
    });

    const [rows] = await connection.execute('SELECT * FROM users');
    console.log(rows);

    await connection.end();
}

main();
```

**Python（使用pymysql）：**

```bash
pip install pymysql
```

```python
import pymysql

connection = pymysql.connect(
    host='xxxxxxxx.us-east-1.psdb.cloud',
    user='username',
    password='password',
    database='my-app',
    ssl={'ssl': True}
)

try:
    with connection.cursor() as cursor:
        cursor.execute('SELECT * FROM users')
        result = cursor.fetchall()
        print(result)
finally:
    connection.close()
```

**Go（使用go-sql-driver）：**

```go
package main

import (
    "database/sql"
    "fmt"
    "log"

    _ "github.com/go-sql-driver/mysql"
)

func main() {
    dsn := "username:password@tcp(xxxxxxxx.us-east-1.psdb.cloud:3306)/my-app?tls=true"
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    var count int
    err = db.QueryRow("SELECT COUNT(*) FROM users").Scan(&count)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("User count: %d\n", count)
}
```

### 4.5 Prisma集成

**安装Prisma：**

```bash
npm install prisma --save-dev
npx prisma init
```

**配置schema.prisma：**

```prisma
datasource db {
  provider  = "mysql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

**配置环境变量：**

```env
DATABASE_URL="mysql://username:password@host:3306/my-app?sslaccept=strict"
DIRECT_DATABASE_URL="mysql://username:password@host:3306/my-app?sslaccept=strict"
```

**推送Schema到PlanetScale：**

```bash
# 创建迁移
npx prisma migrate dev --name init

# 或使用db push（推荐用于PlanetScale）
npx prisma db push
```

---

## 五、Schema迁移

### 5.1 非阻塞Schema变更

PlanetScale使用在线Schema迁移（Online Schema Migration），不会阻塞生产环境的读写操作。

**支持的DDL操作：**

```sql
-- 创建表
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 添加列
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- 添加索引
CREATE INDEX idx_users_email ON users(email);

-- 修改列（有限支持）
ALTER TABLE users MODIFY COLUMN name VARCHAR(200);

-- 删除列（需要先在应用层移除引用）
ALTER TABLE users DROP COLUMN phone;

-- 删除表
DROP TABLE IF EXISTS old_table;
```

### 5.2 创建部署请求

**方式一：通过控制台**

1. 进入开发分支
2. 执行Schema变更
3. 点击 "Create deploy request"
4. 填写变更说明
5. 提交审查

**方式二：通过CLI**

```bash
# 创建部署请求
pscale deploy-request create my-app dev-branch

# 查看部署请求
pscale deploy-request list my-app

# 查看部署请求详情
pscale deploy-request show my-app 1

# 部署到生产
pscale deploy-request deploy my-app 1
```

### 5.3 Schema变更工作流

```sql
-- 1. 在开发分支执行变更
-- 添加新列
ALTER TABLE users ADD COLUMN bio TEXT;

-- 添加索引
CREATE INDEX idx_users_created ON users(created_at);

-- 2. 测试变更
SELECT * FROM users LIMIT 10;

-- 3. 创建部署请求
-- 通过控制台或CLI

-- 4. 审查和部署
-- PlanetScale会自动检查：
-- - 是否有外键约束问题
-- - 是否需要回填数据
-- - 预计完成时间

-- 5. 部署完成后，变更自动应用到生产
```

### 5.4 Schema变更最佳实践

```sql
-- ✅ 推荐：先添加列，再更新应用
ALTER TABLE users ADD COLUMN status INT DEFAULT 1;

-- ✅ 推荐：使用默认值避免NULL
ALTER TABLE posts ADD COLUMN views INT DEFAULT 0;

-- ❌ 避免：直接删除正在使用的列
-- 应该先在应用中移除引用，再删除

-- ✅ 推荐：分步进行大型变更
-- 第一步：添加新列
ALTER TABLE users ADD COLUMN new_field VARCHAR(100);

-- 第二步：更新应用使用新列

-- 第三步：迁移数据（如需要）
UPDATE users SET new_field = old_field WHERE new_field IS NULL;

-- 第四步：删除旧列
ALTER TABLE users DROP COLUMN old_field;
```

---

## 六、数据操作

### 6.1 基本SQL操作

```sql
-- 插入数据
INSERT INTO users (email, name) VALUES 
    ('user1@example.com', 'User One'),
    ('user2@example.com', 'User Two');

-- 查询数据
SELECT * FROM users WHERE email = 'user1@example.com';

-- 更新数据
UPDATE users SET name = 'Updated Name' WHERE id = 1;

-- 删除数据
DELETE FROM users WHERE id = 1;

-- 分页查询
SELECT * FROM users ORDER BY id LIMIT 10 OFFSET 0;

-- 聚合查询
SELECT COUNT(*) as total, 
       MAX(created_at) as latest
FROM users;
```

### 6.2 使用CLI操作数据

```bash
# 执行单条SQL
pscale shell my-app main -e "SELECT * FROM users LIMIT 10"

# 执行SQL文件
pscale shell my-app main < data.sql

# 导出数据
pscale database dump my-app main --output backup.sql

# 导入数据
pscale database restore-dump my-app dev-branch --dir ./backup
```

### 6.3 数据导入导出

```bash
# 导出数据库
mysqldump --host=host --user=username --password=password \
    --single-transaction --routines --triggers \
    my-app > backup.sql

# 导入数据
mysql --host=host --user=username --password=password \
    my-app < backup.sql

# 使用PlanetScale CLI
pscale database dump my-app main
pscale database restore-dump my-app dev-branch --dir ./my-app_main
```

---

## 七、自动扩展

### 7.1 扩展概念

PlanetScale支持两种扩展方式：

| 类型 | 说明 |
|------|------|
| 垂直扩展 | 增加资源（CPU、内存） |
| 水平扩展 | 分片扩展（Sharding） |

### 7.2 垂直扩展

通过控制台或CLI调整数据库规格：

```bash
# 查看当前规格
pscale database show my-app

# 升级规格（通过控制台）
# Settings > Database size > Change
```

### 7.3 水平分片

对于大型应用，PlanetScale支持自动分片：

```sql
-- 定义分片键
-- 通过VSchema配置
```

**分片策略：**

| 策略 | 说明 |
|------|------|
| Hash | 哈希分片，数据均匀分布 |
| Range | 范围分片，适合时间序列 |
| Lookup | 查找表分片 |

---

## 八、监控与告警

### 8.1 监控指标

PlanetScale提供丰富的监控指标：

| 指标 | 说明 |
|------|------|
| QPS | 每秒查询数 |
| Latency | 查询延迟 |
| Connections | 连接数 |
| CPU | CPU使用率 |
| Memory | 内存使用率 |
| Storage | 存储使用量 |

### 8.2 查看监控

1. 进入数据库详情页
2. 点击 "Insights" 标签
3. 查看查询统计和性能指标

### 8.3 慢查询分析

```sql
-- 查看慢查询
SELECT * FROM system.query_stats 
WHERE avg_latency_ms > 100 
ORDER BY avg_latency_ms DESC 
LIMIT 10;
```

### 8.4 设置告警

1. 进入 "Settings" > "Alerts"
2. 配置告警规则：
   - CPU使用率超过阈值
   - 连接数过高
   - 存储空间不足
3. 设置通知方式（邮件、Slack等）

---

## 九、安全配置

### 9.1 访问控制

**密码管理：**

```bash
# 创建密码
pscale password create my-app main app-password

# 列出密码
pscale password list my-app main

# 删除密码
pscale password delete my-app main app-password
```

### 9.2 IP白名单

```bash
# 添加IP白名单
pscale database allowlist add my-app 192.168.1.0/24

# 查看白名单
pscale database allowlist list my-app

# 删除白名单
pscale database allowlist delete my-app 192.168.1.0/24
```

### 9.3 SSL连接

PlanetScale强制使用SSL连接：

```javascript
// Node.js示例
const connection = await mysql.createConnection({
    host: 'host',
    user: 'user',
    password: 'password',
    database: 'my-app',
    ssl: {
        rejectUnauthorized: true
    }
});
```

---

## 十、CLI命令速查

```bash
# 认证
pscale auth login
pscale auth logout

# 数据库操作
pscale database create my-app
pscale database list
pscale database show my-app
pscale database delete my-app

# 分支操作
pscale branch create my-app dev
pscale branch list my-app
pscale branch delete my-app dev

# 连接
pscale connect my-app main
pscale shell my-app main

# Schema迁移
pscale deploy-request create my-app dev
pscale deploy-request list my-app
pscale deploy-request deploy my-app 1

# 密码管理
pscale password create my-app main name
pscale password list my-app main

# 备份恢复
pscale database dump my-app main
pscale database restore-dump my-app dev --dir ./backup

# 服务令牌
pscale service-token create
pscale service-token list
```

---

## 十一、最佳实践

### 11.1 分支策略

```
main (production)
    │
    ├── develop (长期开发分支)
    │       │
    │       ├── feature/user-auth
    │       ├── feature/posts
    │       └── feature/comments
    │
    └── hotfix/critical-bug
```

### 11.2 Schema变更清单

- [ ] 在开发分支测试变更
- [ ] 检查外键约束
- [ ] 确保向后兼容
- [ ] 更新应用代码
- [ ] 创建部署请求
- [ ] 审查变更
- [ ] 部署到生产
- [ ] 监控性能

### 11.3 性能优化

```sql
-- 使用索引
CREATE INDEX idx_users_email ON users(email);

-- 避免SELECT *
SELECT id, email, name FROM users;

-- 使用覆盖索引
CREATE INDEX idx_posts_status_created ON posts(status, created_at);

-- 分页优化
SELECT * FROM users WHERE id > 1000 ORDER BY id LIMIT 10;
```

---

## 十二、学习路径

```
PlanetScale基础 → 数据库创建 → 分支工作流 → Schema迁移 → 应用集成 → 性能优化
```

### 12.1 PlanetScale基础

**学习内容**：
- 平台概述
- 账号注册
- 控制台使用

**实践项目**：创建第一个数据库

### 12.2 分支工作流

**学习内容**：
- 分支概念
- 创建和管理分支
- 部署请求

**实践项目**：实现分支工作流

### 12.3 Schema迁移

**学习内容**：
- 非阻塞迁移
- DDL操作
- 迁移最佳实践

**实践项目**：执行Schema变更

### 12.4 应用集成

**学习内容**：
- 连接字符串
- Prisma集成
- ORM使用

**实践项目**：构建全栈应用

---

## 十三、学习资源

- [PlanetScale官网](https://planetscale.com/)
- [PlanetScale文档](https://planetscale.com/docs)
- [PlanetScale CLI文档](https://github.com/planetscale/cli)
- [Vitess文档](https://vitess.io/)
- [PlanetScale博客](https://planetscale.com/blog)

---

## 十四、定价参考

> ⚠️ **时效性说明**：定价可能随时变化，请以官网为准

| 计划 | 价格 | 说明 |
|------|------|------|
| Hobby | 免费 | 适合个人项目 |
| Pro | $39/月起 | 适合生产环境 |
| Enterprise | 联系销售 | 大型企业定制 |

**免费计划包含**：
- 1个免费数据库
- 1亿行读取/月
- 1000万行写入/月
- 1个免费分支
- 5GB存储

---

## 十五、与Supabase对比

| 特性 | PlanetScale | Supabase |
|------|-------------|----------|
| 数据库 | MySQL | PostgreSQL |
| 开源 | 部分开源 | 完全开源 |
| 分支 | ✅ 支持 | ❌ 不支持 |
| 认证 | ❌ 无内置 | ✅ 内置 |
| 存储 | ❌ 无内置 | ✅ 内置 |
| 实时 | ❌ 无内置 | ✅ 内置 |
| Schema迁移 | 非阻塞 | 需手动管理 |
| 适用场景 | 大规模MySQL应用 | 全栈应用 |

---

> **文档信息**
> - **更新时间**：2026-04-29
> - **文档版本**：v1.0
> - **维护者**：互联网开发科技树项目组
> - **参考文档**：[PlanetScale Documentation](https://planetscale.com/docs)
> - **技术基础**：Vitess + MySQL

---

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队

[← 上一篇](05-Supabase平台.md) | [返回目录](../README.md) | [下一篇 →](07-DBeaver.md)