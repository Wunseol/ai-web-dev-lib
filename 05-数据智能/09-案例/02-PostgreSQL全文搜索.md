# 案例：PostgreSQL全文搜索

> **PostgreSQL 18.x + Prisma 7.x + Express 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

基于PostgreSQL内置全文搜索引擎，构建一个支持中文和英文的文章搜索系统，包含基本搜索、分页、排序、高亮、搜索建议等功能，使用Prisma原始SQL查询与Express构建RESTful API。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| PostgreSQL | 18.x | 关系型数据库，内置全文搜索 | [文档](https://www.postgresql.org/docs/current/textsearch.html) | 活跃维护 |
| Prisma | 7.x | TypeScript ORM | [文档](https://www.prisma.io/docs) | 活跃维护 |
| Express | 5.x | Node.js Web框架 | [文档](https://expressjs.com/) | 活跃维护 |
| Node.js | 22.x LTS | 运行时 | [文档](https://nodejs.org/docs/latest/api/) | 活跃维护 |
| TypeScript | 5.x | 类型系统 | [文档](https://www.typescriptlang.org/docs/) | 活跃维护 |

> ⚠️ 以上版本号为当前最新稳定版，实际使用时请以官方发布为准。

---

## 二、环境准备

### 2.1 PostgreSQL安装验证

**Windows安装**：

从 [EDB下载页](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) 下载安装包，或使用包管理器：

```bash
winget install PostgreSQL.PostgreSQL
```

**验证安装**：

```bash
psql --version
```

预期输出：

```
psql (PostgreSQL) 18.x
```

**连接测试**：

```bash
psql -U postgres -c "SELECT version();"
```

预期输出包含：

```
PostgreSQL 18.x on x86-64-w64-mingw32 ...
```

### 2.2 Node.js环境

```bash
node --version
npm --version
```

预期输出：

```
v22.x.x
10.x.x
```

### 2.3 创建项目数据库

```bash
psql -U postgres
```

```sql
CREATE DATABASE fulltext_search_demo;
\c fulltext_search_demo
```

---

## 三、从零搭建

### 3.1 初始化项目

```bash
mkdir pg-fulltext-search
cd pg-fulltext-search
npm init -y
```

**为什么这样做**：创建独立项目目录，初始化Node.js项目，生成package.json管理依赖。

### 3.2 安装依赖

```bash
npm install express@5 prisma@7 @prisma/client@7
npm install -D typescript@5 @types/express@5 tsx
```

**为什么这样做**：Express作为Web框架，Prisma作为ORM与PostgreSQL交互，TypeScript提供类型安全，tsx用于开发时直接运行TS文件。

### 3.3 初始化TypeScript

```bash
npx tsc --init
```

修改 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

**为什么这样做**：配置TypeScript编译选项，使用ES2022特性，NodeNext模块解析确保与Prisma兼容。

### 3.4 初始化Prisma

```bash
npx prisma init
```

**为什么这样做**：生成Prisma目录结构和默认配置文件，创建schema.prisma和.env。

### 3.5 配置环境变量

编辑 `.env`：

```env
DATABASE_URL="postgresql://postgres:your_password@localhost:5432/fulltext_search_demo?schema=public"
PORT=3000
```

> ⚠️ 请将 `your_password` 替换为实际数据库密码。生产环境中切勿将密码提交到版本控制。

### 3.6 定义Prisma Schema

编辑 `prisma/schema.prisma`：

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Article {
  id          Int      @id @default(autoincrement())
  title       String
  content     String
  author      String
  tags        String[]
  status      String   @default("published")
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  @@map("articles")
}
```

**为什么这样做**：定义文章模型，包含标题、内容、作者、标签等字段。tags使用PostgreSQL数组类型存储，方便后续按标签过滤。Prisma不直接支持tsvector列类型，全文搜索功能将通过原始SQL实现。

### 3.7 执行数据库迁移

```bash
npx prisma migrate dev --name init
```

**为什么这样做**：根据Schema生成SQL迁移文件并执行，创建articles表。同时自动生成Prisma Client。

### 3.8 添加全文搜索列和索引

创建 `prisma/migrations/add_fts.sql`：

```sql
ALTER TABLE articles ADD COLUMN title_tsvector tsvector;
ALTER TABLE articles ADD COLUMN content_tsvector tsvector;
ALTER TABLE articles ADD COLUMN combined_tsvector tsvector;

CREATE INDEX idx_articles_title_tsvector ON articles USING gin(title_tsvector);
CREATE INDEX idx_articles_content_tsvector ON articles USING gin(content_tsvector);
CREATE INDEX idx_articles_combined_tsvector ON articles USING gin(combined_tsvector);

CREATE FUNCTION articles_tsvector_trigger() RETURNS trigger AS $$
BEGIN
  NEW.title_tsvector := to_tsvector('simple', COALESCE(NEW.title, ''));
  NEW.content_tsvector := to_tsvector('simple', COALESCE(NEW.content, ''));
  NEW.combined_tsvector :=
    setweight(to_tsvector('simple', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('simple', COALESCE(NEW.content, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_articles_tsvector
  BEFORE INSERT OR UPDATE OF title, content ON articles
  FOR EACH ROW EXECUTE FUNCTION articles_tsvector_trigger();
```

执行迁移：

```bash
psql -U postgres -d fulltext_search_demo -f prisma/migrations/add_fts.sql
```

**为什么这样做**：

- `tsvector`列存储预计算的文本向量，避免每次搜索时实时计算，大幅提升查询性能
- `GIN索引`（Generalized Inverted Index）是全文搜索的标准索引类型，将tsvector中的每个词素映射到包含它的行，使`@@`操作符查询走索引
- `触发器`在INSERT或UPDATE时自动维护tsvector列，保证数据一致性
- `setweight`为标题设置A权重（最高0.1）、内容设置B权重（0.05），使标题匹配在排序中优先
- 使用`simple`配置而非`english`，因为`simple`不做词干提取和停用词过滤，适合中文场景

### 3.9 创建项目源码结构

```
pg-fulltext-search/
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── app.ts
│   ├── routes/
│   │   └── search.ts
│   └── utils/
│       └── prisma.ts
├── .env
├── package.json
└── tsconfig.json
```

### 3.10 Prisma客户端工具

创建 `src/utils/prisma.ts`：

```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

export default prisma
```

**为什么这样做**：集中管理PrismaClient实例，避免在多个文件中重复创建连接，防止连接池耗尽。

### 3.11 创建种子数据

创建 `prisma/seed.ts`：

```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  const articles = [
    {
      title: 'PostgreSQL全文搜索入门指南',
      content: 'PostgreSQL提供了强大的全文搜索功能，包括tsvector、tsquery、GIN索引等核心组件。全文搜索是信息检索的基础技术，能够快速从大量文本中找到相关内容。',
      author: '张三',
      tags: ['PostgreSQL', '全文搜索', '数据库'],
      status: 'published',
    },
    {
      title: 'Prisma ORM与PostgreSQL的最佳实践',
      content: 'Prisma是一个现代化的TypeScript ORM，支持PostgreSQL的所有高级特性。通过原始SQL查询，可以充分利用PostgreSQL的全文搜索能力。',
      author: '李四',
      tags: ['Prisma', 'ORM', 'PostgreSQL'],
      status: 'published',
    },
    {
      title: '数据库索引优化策略',
      content: '索引是数据库性能优化的关键。B-tree索引适合等值和范围查询，GIN索引适合全文搜索和数组操作，GiST索引适合地理空间数据。合理选择索引类型能显著提升查询性能。',
      author: '王五',
      tags: ['索引', '性能优化', '数据库'],
      status: 'published',
    },
    {
      title: 'Express框架构建RESTful API',
      content: 'Express是Node.js最流行的Web框架，通过中间件机制实现灵活的请求处理。结合TypeScript使用可以获得类型安全和更好的开发体验。',
      author: '赵六',
      tags: ['Express', 'API', 'Node.js'],
      status: 'published',
    },
    {
      title: 'TypeScript类型系统深入理解',
      content: 'TypeScript的类型系统包括泛型、条件类型、映射类型等高级特性。掌握这些特性可以编写更安全、更具表达力的代码，减少运行时错误。',
      author: '张三',
      tags: ['TypeScript', '类型系统', '编程语言'],
      status: 'published',
    },
    {
      title: 'PostgreSQL性能调优实战',
      content: 'PostgreSQL性能调优涉及查询计划分析、索引优化、连接池配置、WAL调优等多个方面。使用EXPLAIN ANALYZE可以深入理解查询执行过程。',
      author: '李四',
      tags: ['PostgreSQL', '性能', '调优'],
      status: 'published',
    },
    {
      title: '中文全文搜索方案对比',
      content: '中文全文搜索面临分词挑战。常见方案包括PostgreSQL的zhparser插件、Elasticsearch的IK分词器、Meilisearch等。PostgreSQL内置方案适合中小规模场景，Elasticsearch适合大规模分布式搜索。',
      author: '王五',
      tags: ['中文搜索', '分词', '全文搜索'],
      status: 'published',
    },
    {
      title: 'Node.js异步编程模型',
      content: 'Node.js基于事件循环的异步I/O模型，使其在处理高并发I/O密集型任务时表现优异。Promise、async/await是现代异步编程的核心语法。',
      author: '赵六',
      tags: ['Node.js', '异步编程', '事件循环'],
      status: 'draft',
    },
  ]

  for (const article of articles) {
    await prisma.article.create({ data: article })
  }

  console.log('种子数据插入完成')
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect())
```

在 `package.json` 中添加：

```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

执行种子数据：

```bash
npx prisma db seed
```

**为什么这样做**：插入测试数据，验证触发器是否正确生成tsvector列数据。包含一篇draft状态的文章，用于测试状态过滤。

### 3.12 创建搜索路由

创建 `src/routes/search.ts`：

```typescript
import { Router } from 'express'
import prisma from '../utils/prisma'
import { Prisma } from '@prisma/client'

const router = Router()

router.get('/search', async (req, res) => {
  try {
    const { q, page = '1', limit = '10', sort = 'relevance' } = req.query
    const keyword = String(q || '').trim()
    const pageNum = Math.max(1, parseInt(String(page), 10) || 1)
    const limitNum = Math.min(50, Math.max(1, parseInt(String(limit), 10) || 10))
    const offset = (pageNum - 1) * limitNum

    if (!keyword) {
      res.json({ success: false, message: '请提供搜索关键词' })
      return
    }

    const escapedKeyword = keyword.replace(/'/g, "''")

    let orderByClause = ''
    if (sort === 'relevance') {
      orderByClause = `ORDER BY ts_rank(a.combined_tsvector, query) DESC, a.created_at DESC`
    } else if (sort === 'time') {
      orderByClause = `ORDER BY a.created_at DESC, ts_rank(a.combined_tsvector, query) DESC`
    } else {
      orderByClause = `ORDER BY ts_rank(a.combined_tsvector, query) DESC, a.created_at DESC`
    }

    const results = await prisma.$queryRaw<Array<{
      id: number
      title: string
      content: string
      author: string
      tags: string[]
      created_at: Date
      rank: number
      headline_title: string
      headline_content: string
    }>>`
      SELECT
        a.id,
        a.title,
        a.content,
        a.author,
        a.tags,
        a.created_at,
        ts_rank(a.combined_tsvector, query) AS rank,
        ts_headline('simple', a.title, query, 'MaxWords=10,MinWords=1') AS headline_title,
        ts_headline('simple', a.content, query, 'MaxWords=35,MinWords=15,ShortWord=3') AS headline_content
      FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
      WHERE a.combined_tsvector @@ query
        AND a.status = 'published'
      ${Prisma.raw(orderByClause)}
      LIMIT ${limitNum} OFFSET ${offset}
    `

    const countResult = await prisma.$queryRaw<Array<{ total: bigint }>>`
      SELECT COUNT(*) AS total
      FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
      WHERE a.combined_tsvector @@ query
        AND a.status = 'published'
    `

    const total = Number(countResult[0]?.total ?? 0)

    res.json({
      success: true,
      data: {
        items: results,
        pagination: {
          page: pageNum,
          limit: limitNum,
          total,
          totalPages: Math.ceil(total / limitNum),
        },
      },
    })
  } catch (error) {
    res.status(500).json({ success: false, message: '搜索服务异常' })
  }
})

router.get('/suggest', async (req, res) => {
  try {
    const { q } = req.query
    const keyword = String(q || '').trim()

    if (!keyword || keyword.length < 1) {
      res.json({ success: true, data: [] })
      return
    }

    const escapedKeyword = keyword.replace(/'/g, "''")

    const suggestions = await prisma.$queryRaw<Array<{
      title: string
    }>>`
      SELECT DISTINCT a.title
      FROM articles a
      WHERE a.title ILIKE ${'%' + keyword + '%'}
        AND a.status = 'published'
      ORDER BY a.title
      LIMIT 10
    `

    res.json({
      success: true,
      data: suggestions.map((s) => s.title),
    })
  } catch (error) {
    res.status(500).json({ success: false, message: '搜索建议服务异常' })
  }
})

export default router
```

**为什么这样做**：

- 使用`plainto_tsquery`将用户输入直接转为tsquery，自动处理特殊字符，避免语法错误
- `ts_rank`计算相关度分数，结合权重（标题A、内容B）使标题匹配排名更高
- `ts_headline`在结果中标记匹配片段，前端可直接展示高亮
- 分页参数做边界校验，防止负数和过大值
- 搜索建议使用`ILIKE`前缀匹配，因为全文搜索不适合短词补全场景
- 使用`Prisma.raw()`安全拼接ORDER BY子句，因为该子句不能参数化

### 3.13 创建应用入口

创建 `src/app.ts`：

```typescript
import express from 'express'
import prisma from './utils/prisma'
import searchRouter from './routes/search'

const app = express()
const PORT = process.env.PORT || 3000

app.use(express.json())

app.use('/api', searchRouter)

app.get('/health', (_req, res) => {
  res.json({ status: 'ok' })
})

app.listen(PORT, () => {
  console.log(`服务启动: http://localhost:${PORT}`)
})

process.on('SIGINT', async () => {
  await prisma.$disconnect()
  process.exit(0)
})
```

**为什么这样做**：Express应用入口，挂载搜索路由，添加健康检查接口，在进程退出时优雅断开数据库连接。

### 3.14 添加启动脚本

在 `package.json` 中添加：

```json
{
  "scripts": {
    "dev": "tsx watch src/app.ts",
    "start": "tsx src/app.ts"
  }
}
```

---

## 四、工具使用详解

### 4.1 PostgreSQL全文搜索核心组件

#### 4.1.1 tsvector（文本向量化）

`tsvector`是一种排序后的词素（lexeme）列表，每个词素对应文档中的一个词。PostgreSQL使用`to_tsvector`函数将文本转换为tsvector。

```sql
SELECT to_tsvector('english', 'The quick brown fox jumps over the lazy dog');
```

输出：

```
'brown':3 'dog':9 'fox':4 'jumps':5 'lazy':8 'quick':2
```

> `english`配置会移除停用词（the、over等）并做词干提取（jumps→jump）。

```sql
SELECT to_tsvector('simple', 'PostgreSQL全文搜索功能强大');
```

输出：

```
'postgresql':1 '全文搜索功能强大':2
```

> `simple`配置不做词干提取和停用词过滤，直接按空白和标点分词。对中文来说，`simple`配置将整段连续中文视为一个词素，效果有限，需要配合中文分词插件。

官方文档：[tsvector](https://www.postgresql.org/docs/current/datatype-textsearch.html#DATATYPE-TSVECTOR)

#### 4.1.2 tsquery（搜索查询）

`tsquery`是搜索查询的表示形式，支持布尔运算符：`&`（AND）、`|`（OR）、`!`（NOT）、`<->`（FOLLOWED BY）。

**to_tsquery**：要求输入符合tsquery语法

```sql
SELECT to_tsquery('english', 'postgres & database');
```

**plainto_tsquery**：将普通文本转为tsquery，词之间用AND连接

```sql
SELECT plainto_tsquery('english', 'postgres database');
```

**phraseto_tsquery**：词之间用FOLLOWED BY连接，适合短语搜索

```sql
SELECT phraseto_tsquery('english', 'full text search');
```

输出对比：

| 函数 | 输入 | 输出 |
|------|------|------|
| to_tsquery | 'postgres & database' | 'postgr' & 'databas' |
| plainto_tsquery | 'postgres database' | 'postgr' & 'databas' |
| phraseto_tsquery | 'full text search' | 'full' <-> 'text' <-> 'search' |

> ⚠️ `to_tsquery`不支持直接输入普通文本，特殊字符会导致错误。生产环境推荐使用`plainto_tsquery`。

官方文档：[tsquery](https://www.postgresql.org/docs/current/datatype-textsearch.html#DATATYPE-TSQUERY)

#### 4.1.3 匹配操作符

**@@ 操作符**：tsvector是否匹配tsquery

```sql
SELECT to_tsvector('simple', 'PostgreSQL数据库') @@ plainto_tsquery('simple', 'PostgreSQL');
```

结果：`true`

**@@@ 操作符**：PostgreSQL 18中`@@@`是`@@`的别名，行为一致，为未来兼容性保留

```sql
SELECT to_tsvector('simple', 'PostgreSQL数据库') @@@ plainto_tsquery('simple', 'PostgreSQL');
```

结果：`true`

官方文档：[全文搜索操作符](https://www.postgresql.org/docs/current/functions-textsearch.html)

#### 4.1.4 GIN索引

GIN（Generalized Inverted Index）是全文搜索的标准索引类型。

```sql
CREATE INDEX idx_articles_combined_tsvector ON articles USING gin(combined_tsvector);
```

**GIN vs GiST对比**：

| 特性 | GIN | GiST |
|------|-----|------|
| 构建速度 | 慢 | 快 |
| 查询速度 | 快 | 较慢 |
| 索引大小 | 较大 | 较小 |
| 更新代价 | 高 | 低 |
| 适用场景 | 读多写少 | 写多读少 |

**验证索引使用**：

```sql
EXPLAIN ANALYZE
SELECT * FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL');
```

预期输出应包含 `Index Scan using idx_articles_combined_tsvector`。

官方文档：[GIN索引](https://www.postgresql.org/docs/current/gin.html)

#### 4.1.5 ts_rank和ts_rank_cd排序

**ts_rank**：基于词素频率计算排名

```sql
SELECT title, ts_rank(combined_tsvector, plainto_tsquery('simple', 'PostgreSQL')) AS rank
FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL')
ORDER BY rank DESC;
```

**ts_rank_cd**：基于覆盖密度计算排名，考虑匹配词素的接近程度

```sql
SELECT title, ts_rank_cd(combined_tsvector, plainto_tsquery('simple', 'PostgreSQL')) AS rank
FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL')
ORDER BY rank DESC;
```

**权重设置**：

```sql
SELECT title,
  ts_rank(
    setweight(to_tsvector('simple', title), 'A') ||
    setweight(to_tsvector('simple', content), 'B'),
    plainto_tsquery('simple', 'PostgreSQL')
  ) AS rank
FROM articles
ORDER BY rank DESC;
```

权重值：A=0.1, B=0.05, C=0.025, D=0.0125。标题权重是内容的2倍。

官方文档：[ts_rank](https://www.postgresql.org/docs/current/functions-textsearch.html)

#### 4.1.6 ts_headline高亮

`ts_headline`在匹配文本中标记搜索词，默认使用`<b>`标签。

```sql
SELECT ts_headline('simple', content, plainto_tsquery('simple', 'PostgreSQL'),
  'MaxWords=35,MinWords=15,ShortWord=3,MaxFragments=3');
```

**常用选项**：

| 选项 | 说明 | 默认值 |
|------|------|--------|
| MaxWords | 高亮片段最大词数 | 35 |
| MinWords | 高亮片段最小词数 | 15 |
| ShortWord | 忽略的最短词长度 | 3 |
| MaxFragments | 最大片段数 | 0（不限） |
| StartSel | 匹配开始标记 | `<b>` |
| StopSel | 匹配结束标记 | `</b>` |

自定义标记：

```sql
SELECT ts_headline('simple', title, plainto_tsquery('simple', 'PostgreSQL'),
  'StartSel=<em>,StopSel=</em>');
```

官方文档：[ts_headline](https://www.postgresql.org/docs/current/functions-textsearch.html)

#### 4.1.7 配置字典

PostgreSQL全文搜索通过配置（configuration）控制分词和词干提取行为。

**内置配置**：

| 配置 | 说明 | 适用场景 |
|------|------|----------|
| simple | 不做词干提取和停用词过滤 | 中文、精确匹配 |
| english | 英文词干提取+停用词 | 英文文档 |

```sql
SELECT cfgname FROM pg_ts_config;
```

**自定义中文配置**（需安装zhparser扩展）：

> ⚠️ zhparser是第三方扩展，需手动编译安装，兼容性请参考 [zhparser项目](https://github.com/amutu/zhparser)。

```sql
CREATE EXTENSION zhparser;

CREATE TEXT SEARCH CONFIGURATION chinese (PARSER = zhparser);
ALTER TEXT SEARCH CONFIGURATION chinese ADD MAPPING FOR n,v,a,i,e,l WITH simple;

CREATE INDEX idx_articles_combined_chinese ON articles
  USING gin(to_tsvector('chinese', title || ' ' || content));
```

官方文档：[文本搜索配置](https://www.postgresql.org/docs/current/textsearch-configuration.html)

#### 4.1.8 多语言搜索支持

同时支持中文和英文搜索的方案：

```sql
ALTER TABLE articles ADD COLUMN combined_tsvector_en tsvector;

CREATE INDEX idx_articles_combined_en ON articles USING gin(combined_tsvector_en);

CREATE OR REPLACE FUNCTION articles_multilang_trigger() RETURNS trigger AS $$
BEGIN
  NEW.title_tsvector := to_tsvector('simple', COALESCE(NEW.title, ''));
  NEW.content_tsvector := to_tsvector('simple', COALESCE(NEW.content, ''));
  NEW.combined_tsvector :=
    setweight(to_tsvector('simple', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('simple', COALESCE(NEW.content, '')), 'B');
  NEW.combined_tsvector_en :=
    setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.content, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

搜索时根据语言选择配置：

```sql
SELECT * FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', '搜索词')
   OR combined_tsvector_en @@ plainto_tsquery('english', 'search term');
```

### 4.2 Prisma原始SQL查询

Prisma不原生支持PostgreSQL的全文搜索类型，需要通过原始SQL查询使用。

#### 4.2.1 $queryRaw

用于返回数据的SELECT查询，自动防SQL注入。

```typescript
const results = await prisma.$queryRaw<Array<{ id: number; title: string }>>`
  SELECT id, title FROM articles
  WHERE combined_tsvector @@ plainto_tsquery('simple', ${keyword})
`
```

> ⚠️ `$queryRaw`使用标签模板字面量，参数通过`${}`传入会被自动转义，防止SQL注入。

官方文档：[$queryRaw](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/queries)

#### 4.2.2 $executeRaw

用于执行DDL/DML语句（CREATE、INSERT、UPDATE、DELETE），返回受影响的行数。

```typescript
const result = await prisma.$executeRaw`
  CREATE INDEX idx_articles_combined_tsvector ON articles USING gin(combined_tsvector)
`
```

```typescript
const affected = await prisma.$executeRaw`
  UPDATE articles SET status = 'published' WHERE status = 'draft'
`
```

官方文档：[$executeRaw](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/executing)

#### 4.2.3 $queryRawUnsafe

用于动态SQL场景，参数不会被自动转义，存在SQL注入风险，仅在无法使用标签模板时使用。

```typescript
const orderBy = sort === 'time' ? 'created_at DESC' : 'rank DESC'
const results = await prisma.$queryRawUnsafe(
  `SELECT id, title, ts_rank(combined_tsvector, query) AS rank
   FROM articles, plainto_tsquery('simple', $1) query
   WHERE combined_tsvector @@ query
   ORDER BY ${orderBy}
   LIMIT $2`,
  keyword,
  limit
)
```

> ⚠️ `$queryRawUnsafe`不进行SQL注入防护，使用时必须手动验证和转义所有用户输入。仅在ORDER BY等无法参数化的子句需要动态拼接时使用。

官方文档：[$queryRawUnsafe](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries-with-sql-injection)

#### 4.2.4 Prisma.sql标签模板

`Prisma.sql`用于构建可组合的SQL片段，与`$queryRaw`配合使用。

```typescript
const conditions = [Prisma.sql`a.status = 'published'`]

if (author) {
  conditions.push(Prisma.sql`a.author = ${author}`)
}

const whereClause = Prisma.join(conditions, ' AND ')

const results = await prisma.$queryRaw<Array<{ id: number }>>`
  SELECT a.id FROM articles a
  WHERE ${whereClause}
    AND a.combined_tsvector @@ plainto_tsquery('simple', ${keyword})
`
```

`Prisma.join`用于将多个SQL片段用指定分隔符连接：

```typescript
const columns = Prisma.join(['id', 'title', 'content'], ', ')
const values = Prisma.join([1, '测试标题', '测试内容'], ', ')
```

`Prisma.raw`用于插入原始SQL字符串（不做转义）：

```typescript
const orderClause = Prisma.raw('ORDER BY rank DESC')
```

> ⚠️ `Prisma.raw`内容不会被转义，切勿将用户输入传入`Prisma.raw`。

官方文档：[Prisma.sql](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/tagged-templates)

### 4.3 搜索API实现详解

#### 4.3.1 基本搜索接口

```typescript
router.get('/search/basic', async (req, res) => {
  const { q } = req.query
  const keyword = String(q || '').trim()

  if (!keyword) {
    res.json({ success: false, message: '请提供搜索关键词' })
    return
  }

  const escapedKeyword = keyword.replace(/'/g, "''")

  const results = await prisma.$queryRaw<Array<{
    id: number
    title: string
    content: string
    rank: number
  }>>`
    SELECT
      a.id,
      a.title,
      a.content,
      ts_rank(a.combined_tsvector, query) AS rank
    FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
    WHERE a.combined_tsvector @@ query
      AND a.status = 'published'
    ORDER BY rank DESC
  `

  res.json({ success: true, data: results })
})
```

#### 4.3.2 分页搜索

```typescript
interface PaginationParams {
  page: number
  limit: number
}

function buildPagination(params: PaginationParams) {
  const limit = Math.min(50, Math.max(1, params.limit))
  const offset = (Math.max(1, params.page) - 1) * limit
  return { limit, offset }
}

router.get('/search/paginated', async (req, res) => {
  const { q, page = '1', limit = '10' } = req.query
  const keyword = String(q || '').trim()
  const { limit: limitNum, offset } = buildPagination({
    page: parseInt(String(page), 10) || 1,
    limit: parseInt(String(limit), 10) || 10,
  })

  if (!keyword) {
    res.json({ success: false, message: '请提供搜索关键词' })
    return
  }

  const escapedKeyword = keyword.replace(/'/g, "''")

  const [results, countResult] = await Promise.all([
    prisma.$queryRaw<Array<{
      id: number
      title: string
      rank: number
    }>>`
      SELECT a.id, a.title, ts_rank(a.combined_tsvector, query) AS rank
      FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
      WHERE a.combined_tsvector @@ query AND a.status = 'published'
      ORDER BY rank DESC
      LIMIT ${limitNum} OFFSET ${offset}
    `,
    prisma.$queryRaw<Array<{ total: bigint }>>`
      SELECT COUNT(*) AS total
      FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
      WHERE a.combined_tsvector @@ query AND a.status = 'published'
    `,
  ])

  const total = Number(countResult[0]?.total ?? 0)

  res.json({
    success: true,
    data: {
      items: results,
      pagination: {
        page: Math.max(1, parseInt(String(page), 10) || 1),
        limit: limitNum,
        total,
        totalPages: Math.ceil(total / limitNum),
      },
    },
  })
})
```

#### 4.3.3 搜索结果排序（相关度+时间）

```typescript
type SortMode = 'relevance' | 'time' | 'relevance_time' | 'time_relevance'

function buildOrderBy(sort: SortMode): string {
  switch (sort) {
    case 'relevance':
      return 'ts_rank(a.combined_tsvector, query) DESC'
    case 'time':
      return 'a.created_at DESC'
    case 'relevance_time':
      return 'ts_rank(a.combined_tsvector, query) DESC, a.created_at DESC'
    case 'time_relevance':
      return 'a.created_at DESC, ts_rank(a.combined_tsvector, query) DESC'
    default:
      return 'ts_rank(a.combined_tsvector, query) DESC, a.created_at DESC'
  }
}

router.get('/search/sorted', async (req, res) => {
  const { q, sort = 'relevance_time' } = req.query
  const keyword = String(q || '').trim()

  if (!keyword) {
    res.json({ success: false, message: '请提供搜索关键词' })
    return
  }

  const escapedKeyword = keyword.replace(/'/g, "''")
  const orderByClause = buildOrderBy(sort as SortMode)

  const results = await prisma.$queryRawUnsafe(
    `SELECT a.id, a.title, a.content, a.author, a.created_at,
            ts_rank(a.combined_tsvector, query) AS rank
     FROM articles a, plainto_tsquery('simple', $1) query
     WHERE a.combined_tsvector @@ query AND a.status = 'published'
     ORDER BY ${orderByClause}
     LIMIT 20`,
    escapedKeyword
  )

  res.json({ success: true, data: results })
})
```

#### 4.3.4 搜索建议/自动补全

```typescript
router.get('/suggest', async (req, res) => {
  const { q } = req.query
  const keyword = String(q || '').trim()

  if (!keyword || keyword.length < 1) {
    res.json({ success: true, data: [] })
    return
  }

  const escapedKeyword = keyword.replace(/'/g, "''")

  const suggestions = await prisma.$queryRaw<Array<{
    title: string
  }>>`
    SELECT DISTINCT a.title
    FROM articles a
    WHERE a.title ILIKE ${'%' + keyword + '%'}
      AND a.status = 'published'
    ORDER BY a.title
    LIMIT 10
  `

  res.json({
    success: true,
    data: suggestions.map((s) => s.title),
  })
})
```

> 搜索建议使用`ILIKE`而非全文搜索，因为用户输入通常很短（1-2个字符），全文搜索对短词效果不佳。

#### 4.3.5 搜索性能优化

**方案一：预计算tsvector列 + GIN索引（本案例采用）**

已在3.8节实现，通过触发器自动维护tsvector列，查询时直接使用索引。

**方案二：表达式索引**

无需额外列，直接在表达式上建索引：

```sql
CREATE INDEX idx_articles_fts_expr ON articles
  USING gin(
    setweight(to_tsvector('simple', title), 'A') ||
    setweight(to_tsvector('simple', content), 'B')
  );
```

> ⚠️ 表达式索引在每次查询时需保持表达式完全一致才能命中索引。

**方案三：查询缓存**

```typescript
const searchCache = new Map<string, { data: unknown; expireAt: number }>()

function getCachedResult(key: string) {
  const cached = searchCache.get(key)
  if (cached && cached.expireAt > Date.now()) {
    return cached.data
  }
  searchCache.delete(key)
  return null
}

function setCachedResult(key: string, data: unknown, ttlMs: number) {
  searchCache.set(key, { data, expireAt: Date.now() + ttlMs })
}

router.get('/search/cached', async (req, res) => {
  const { q } = req.query
  const keyword = String(q || '').trim()
  const cacheKey = `search:${keyword}`

  const cached = getCachedResult(cacheKey)
  if (cached) {
    res.json({ success: true, data: cached, cached: true })
    return
  }

  const escapedKeyword = keyword.replace(/'/g, "''")

  const results = await prisma.$queryRaw<Array<{
    id: number
    title: string
    rank: number
  }>>`
    SELECT a.id, a.title, ts_rank(a.combined_tsvector, query) AS rank
    FROM articles a, plainto_tsquery('simple', ${escapedKeyword}) query
    WHERE a.combined_tsvector @@ query AND a.status = 'published'
    ORDER BY rank DESC
    LIMIT 20
  `

  setCachedResult(cacheKey, results, 60000)

  res.json({ success: true, data: results, cached: false })
})
```

**方案四：查询计划分析**

```sql
EXPLAIN (ANYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL')
ORDER BY ts_rank(combined_tsvector, plainto_tsquery('simple', 'PostgreSQL')) DESC;
```

关注指标：
- `Index Scan using gin`：命中GIN索引
- `Seq Scan`：全表扫描，需优化
- `execution time`：实际执行时间
- `buffers`：缓存命中情况

官方文档：[EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

---

## 五、运行与验证

### 5.1 启动开发服务器

```bash
npm run dev
```

预期输出：

```
服务启动: http://localhost:3000
```

### 5.2 验证健康检查

```bash
curl http://localhost:3000/health
```

预期输出：

```json
{"status":"ok"}
```

### 5.3 验证基本搜索

```bash
curl "http://localhost:3000/api/search?q=PostgreSQL"
```

预期输出：

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "title": "PostgreSQL全文搜索入门指南",
        "content": "PostgreSQL提供了强大的全文搜索功能...",
        "author": "张三",
        "tags": ["PostgreSQL", "全文搜索", "数据库"],
        "created_at": "2026-04-30T...",
        "rank": 0.1,
        "headline_title": "<b>PostgreSQL</b>全文搜索入门指南",
        "headline_content": "...<b>PostgreSQL</b>提供了强大的全文搜索功能..."
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 4,
      "totalPages": 1
    }
  }
}
```

### 5.4 验证分页搜索

```bash
curl "http://localhost:3000/api/search?q=数据库&page=1&limit=2"
```

### 5.5 验证排序

```bash
curl "http://localhost:3000/api/search?q=PostgreSQL&sort=relevance"
curl "http://localhost:3000/api/search?q=PostgreSQL&sort=time"
```

### 5.6 验证搜索建议

```bash
curl "http://localhost:3000/api/suggest?q=Post"
```

预期输出：

```json
{
  "success": true,
  "data": ["PostgreSQL全文搜索入门指南", "PostgreSQL性能调优实战"]
}
```

### 5.7 验证数据库全文搜索功能

```bash
psql -U postgres -d fulltext_search_demo
```

```sql
SELECT title, ts_rank(combined_tsvector, plainto_tsquery('simple', 'PostgreSQL')) AS rank
FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL')
ORDER BY rank DESC;
```

```sql
SELECT ts_headline('simple', title, plainto_tsquery('simple', 'PostgreSQL')) AS highlighted
FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL');
```

```sql
EXPLAIN ANALYZE
SELECT * FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'PostgreSQL');
```

---

## 六、常见问题

### 6.1 中文搜索无结果

**原因**：`simple`配置将连续中文字符视为一个词素，无法按单字或词组匹配。

**解决方案**：

- 方案一：安装zhparser中文分词扩展
- 方案二：在应用层使用jieba等分词库预处理，将分词结果用空格拼接后存入
- 方案三：使用PostgreSQL的`pg_jieba`扩展

```sql
CREATE EXTENSION pg_jieba;
```

> ⚠️ pg_jieba和zhparser均为第三方扩展，安装方式和兼容性请参考各自项目文档。

### 6.2 Prisma查询报错"Unknown arg"

**原因**：Prisma Schema中未定义tsvector列，无法使用Prisma Client的常规方法查询。

**解决方案**：全文搜索必须使用`$queryRaw`或`$queryRawUnsafe`执行原始SQL。

### 6.3 ts_rank返回值异常

**原因**：未设置权重或权重配置不合理。

**解决方案**：使用`setweight`为不同字段设置权重：

```sql
setweight(to_tsvector('simple', title), 'A') ||
setweight(to_tsvector('simple', content), 'B')
```

### 6.4 GIN索引未命中

**原因**：查询中的tsvector表达式与索引定义不一致。

**解决方案**：

- 使用预计算tsvector列时，查询必须直接引用该列
- 使用表达式索引时，查询中的表达式必须与索引定义完全一致

```sql
SELECT * FROM articles
WHERE combined_tsvector @@ plainto_tsquery('simple', 'keyword');
```

### 6.5 搜索性能慢

**排查步骤**：

1. 使用`EXPLAIN ANALYZE`检查是否命中索引
2. 检查`work_mem`配置是否足够

```sql
SHOW work_mem;
SET work_mem = '64MB';
```

3. 检查表统计信息是否更新

```sql
ANALYZE articles;
```

4. 考虑使用`ts_rank_cd`替代`ts_rank`，前者计算更快

### 6.6 $queryRaw参数类型不匹配

**原因**：Prisma标签模板的参数类型有限制，不支持所有PostgreSQL类型。

**解决方案**：将参数转为字符串，在SQL中做类型转换：

```typescript
await prisma.$queryRaw`
  SELECT * FROM articles
  WHERE combined_tsvector @@ plainto_tsquery('simple', ${keyword}::text)
`
```

### 6.7 触发器未更新tsvector列

**原因**：UPDATE语句未修改title或content字段时，触发器不会执行。

**解决方案**：触发器定义中已指定`UPDATE OF title, content`，确保只修改这两个字段时才触发。如果需要强制更新：

```sql
UPDATE articles SET title = title;
```

---

## 七、学习要点总结

| 技术点 | 本案例中的使用 | 官方文档 |
|--------|---------------|----------|
| tsvector | 文本向量化，预计算存储搜索向量 | [文档](https://www.postgresql.org/docs/current/datatype-textsearch.html#DATATYPE-TSVECTOR) |
| tsquery | 构建搜索查询，plainto_tsquery处理用户输入 | [文档](https://www.postgresql.org/docs/current/datatype-textsearch.html#DATATYPE-TSQUERY) |
| @@操作符 | tsvector与tsquery匹配判断 | [文档](https://www.postgresql.org/docs/current/functions-textsearch.html) |
| GIN索引 | 全文搜索加速，倒排索引结构 | [文档](https://www.postgresql.org/docs/current/gin.html) |
| ts_rank | 搜索结果相关度排序 | [文档](https://www.postgresql.org/docs/current/functions-textsearch.html) |
| ts_headline | 搜索结果关键词高亮 | [文档](https://www.postgresql.org/docs/current/functions-textsearch.html) |
| setweight | 标题/内容权重设置，影响排序 | [文档](https://www.postgresql.org/docs/current/functions-textsearch.html) |
| 触发器 | 自动维护tsvector列 | [文档](https://www.postgresql.org/docs/current/triggers.html) |
| Prisma $queryRaw | 执行全文搜索SQL查询 | [文档](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/queries) |
| Prisma $executeRaw | 执行DDL创建索引 | [文档](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/executing) |
| Prisma.sql | 构建可组合SQL片段 | [文档](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/tagged-templates) |
| Express路由 | 搜索API端点定义 | [文档](https://expressjs.com/en/guide/routing.html) |

---

[← 上一篇](01-电商数据库设计.md) | [返回目录](../README.md) | [下一篇 →](03-数据智能实战案例.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
