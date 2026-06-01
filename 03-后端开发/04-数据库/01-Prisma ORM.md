# Prisma ORM学习文档

> **Prisma ORM**：下一代TypeScript数据库ORM

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Prisma

Prisma是下一代TypeScript ORM，提供类型安全的数据库操作，自动生成类型，支持多种数据库。

### 1.2 核心优势

| 优势 | 说明 |
|------|------|
| 类型安全 | 自动生成TypeScript类型 |
| 直观API | 声明式数据查询和操作 |
| 自动迁移 | Schema驱动数据库迁移 |
| 多数据库 | PostgreSQL、MySQL、SQLite、MongoDB |
| Prisma Studio | 可视化数据库管理工具 |

### 1.3 版本信息

> ⚠️ **时效性标注**：Prisma 6.x，持续活跃更新中。

---

## 二、安装与初始化

### 2.1 安装

```bash
npm install prisma --save-dev
npm install @prisma/client
```

### 2.2 初始化项目

```bash
npx prisma init
```

生成文件结构：
```
prisma/
└── schema.prisma    # 数据库Schema定义
.env                 # 数据库连接字符串
```

### 2.3 配置数据库连接

`.env` 文件：
```bash
DATABASE_URL="postgresql://user:password@localhost:5432/mydb?schema=public"
DATABASE_URL="mysql://user:password@localhost:3306/mydb"
DATABASE_URL="file:./dev.db"
```

---

## 三、Schema定义

### 3.1 基础配置

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

### 3.2 模型定义

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  avatar    String?
  posts     Post[]
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("users")
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int      @map("author_id")
  tags      Tag[]
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("posts")
}

model Tag {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]

  @@map("tags")
}
```

### 3.3 关系类型

```prisma
model User {
  id    Int    @id @default(autoincrement())
  posts Post[]
  profile Profile?
}

model Profile {
  id     Int  @id @default(autoincrement())
  user   User @relation(fields: [userId], references: [id])
  userId Int  @unique
}

model Post {
  id       Int    @id @default(autoincrement())
  author   User   @relation(fields: [authorId], references: [id])
  authorId Int
  tags     Tag[]
}

model Tag {
  id    Int    @id @default(autoincrement())
  posts Post[]
}
```

---

## 四、数据库操作

### 4.1 创建记录

```typescript
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

const user = await prisma.user.create({
  data: {
    email: 'user@example.com',
    name: '张三',
  },
})

const post = await prisma.post.create({
  data: {
    title: '第一篇文章',
    content: '文章内容',
    author: {
      connect: { id: 1 },
    },
  },
})
```

### 4.2 查询记录

```typescript
const allUsers = await prisma.user.findMany()

const user = await prisma.user.findUnique({
  where: { email: 'user@example.com' },
})

const user = await prisma.user.findFirst({
  where: { name: { contains: '张' } },
})

const users = await prisma.user.findMany({
  where: {
    email: { endsWith: '@example.com' },
    posts: {
      some: { published: true },
    },
  },
  include: { posts: true },
  orderBy: { createdAt: 'desc' },
  take: 10,
  skip: 0,
})
```

### 4.3 更新记录

```typescript
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: '李四' },
})

const count = await prisma.user.updateMany({
  where: { email: { contains: '@old.com' } },
  data: { email: 'new@example.com' },
})
```

### 4.4 删除记录

```typescript
const user = await prisma.user.delete({
  where: { id: 1 },
})

const count = await prisma.user.deleteMany({
  where: { published: false },
})
```

---

## 五、数据库迁移

### 5.1 创建迁移

```bash
npx prisma migrate dev --name init
```

### 5.2 应用迁移

```bash
npx prisma migrate deploy
```

### 5.3 重置数据库

```bash
npx prisma migrate reset
```

### 5.4 推送Schema（开发用）

```bash
npx prisma db push
```

### 5.5 生成Prisma Client

```bash
npx prisma generate
```

---

## 六、Prisma Studio

```bash
npx prisma studio
```

打开浏览器访问 http://localhost:5555，可视化查看和编辑数据。

---

## 七、学习路径

```
1. 安装和初始化 → 2. 定义Schema → 3. 执行迁移
→ 4. CRUD操作 → 5. 关系查询 → 6. Prisma Studio
```

---

## 八、学习资源

| 资源 | 链接 |
|------|------|
| Prisma官网 | https://www.prisma.io/ |
| Prisma文档 | https://www.prisma.io/docs |
| Prisma示例 | https://github.com/prisma/prisma-examples |

---

## 相关文档

> 🔗 **跨方向参考**：数据库深入学习请参考 [05-数据智能/06-数据库技术与管理](../../05-数据智能/06-数据库技术与管理/01-数据库设计.md)

---

*文档更新时间：2026-04-29*
*维护者：技术团队*

[返回目录](../README.md)