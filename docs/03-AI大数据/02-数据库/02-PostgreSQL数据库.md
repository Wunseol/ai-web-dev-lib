# PostgreSQL数据库

> **PostgreSQL数据库**：功能强大的开源关系型数据库

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[PostgreSQL官方文档](https://www.postgresql.org/docs/)

PostgreSQL是功能强大的开源关系型数据库，支持复杂查询、窗口函数、JSONB等高级特性，是AI应用数据存储的重要选择。

---

## 一、是什么

PostgreSQL是一个功能强大的开源对象关系型数据库系统，具有超过35年的活跃开发历史，以其可靠性、功能健壮性和性能而闻名。

### 核心特点

| 特点      | 说明             |
| ------- | -------------- |
| ACID合规  | 完整的事务支持        |
| 复杂查询    | 支持JOIN、子查询、CTE |
| JSONB支持 | 原生JSON数据类型     |
| 扩展性强    | 支持自定义类型、函数     |
| 全文搜索    | 内置全文检索功能       |

### 适用场景

| 场景     | 说明           |
| ------ | ------------ |
| 业务数据存储 | 事务型应用        |
| 数据分析   | 复杂查询、窗口函数    |
| AI应用   | 向量扩展pgvector |
| JSON存储 | 半结构化数据       |

---

## 二、安装配置

### 2.1 安装PostgreSQL

**Windows**：

- 下载安装程序：https://www.postgresql.org/download/windows/

**macOS**：

```bash
brew install postgresql@16
brew services start postgresql@16
```

**Linux (Ubuntu)**：

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

### 2.2 基本配置

```bash
# 连接数据库
sudo -u postgres psql

# 创建用户
CREATE USER myuser WITH PASSWORD 'mypassword';

# 创建数据库
CREATE DATABASE mydb OWNER myuser;

# 授权
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
```

---

## 三、基础SQL操作

### 3.1 表操作

```sql
-- 创建表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 插入数据
INSERT INTO users (name, email) VALUES 
    ('张三', 'zhangsan@example.com'),
    ('李四', 'lisi@example.com');

-- 查询数据
SELECT * FROM users;

-- 更新数据
UPDATE users SET name = '王五' WHERE id = 1;

-- 删除数据
DELETE FROM users WHERE id = 2;
```

### 3.2 复杂查询

```sql
-- JOIN查询
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- 聚合查询
SELECT 
    COUNT(*) as total,
    AVG(amount) as avg_amount
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 5;

-- 子查询
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders WHERE amount > 1000);
```

---

## 四、窗口函数

### 4.1 常用窗口函数

```sql
-- ROW_NUMBER：行号
SELECT 
    name,
    amount,
    ROW_NUMBER() OVER (ORDER BY amount DESC) as rank
FROM orders;

-- RANK：排名（有并列）
SELECT 
    name,
    amount,
    RANK() OVER (ORDER BY amount DESC) as rank
FROM orders;

-- LAG/LEAD：前后行
SELECT 
    date,
    amount,
    LAG(amount) OVER (ORDER BY date) as prev_amount,
    LEAD(amount) OVER (ORDER BY date) as next_amount
FROM daily_sales;
```

### 4.2 分组窗口函数

```sql
-- 按组分排名
SELECT 
    department,
    name,
    salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM employees;
```

---

## 五、JSONB操作

### 5.1 JSONB基础

```sql
-- 创建JSONB列
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    attributes JSONB
);

-- 插入JSON数据
INSERT INTO products (name, attributes) VALUES 
    ('iPhone', '{"brand": "Apple", "price": 999, "colors": ["black", "white"]}');

-- 查询JSON字段
SELECT name, attributes->>'brand' as brand
FROM products;

-- 查询嵌套字段
SELECT name, attributes->'specs'->>'cpu' as cpu
FROM products;
```

### 5.2 JSONB查询

```sql
-- 条件查询
SELECT * FROM products
WHERE attributes->>'brand' = 'Apple';

-- 包含查询
SELECT * FROM products
WHERE attributes @> '{"brand": "Apple"}';

-- 数组查询
SELECT * FROM products
WHERE attributes->'colors' ? 'black';
```

---

## 六、索引优化

### 6.1 索引类型

| 索引类型   | 适用场景          |
| ------ | ------------- |
| B-tree | 等值、范围查询       |
| Hash   | 等值查询          |
| GIN    | 数组、JSONB、全文搜索 |
| GiST   | 地理空间数据        |

### 6.2 创建索引

```sql
-- B-tree索引
CREATE INDEX idx_users_email ON users(email);

-- 复合索引
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- GIN索引（JSONB）
CREATE INDEX idx_products_attrs ON products USING GIN(attributes);

-- 部分索引
CREATE INDEX idx_active_users ON users(email) WHERE active = true;
```

---

## 七、pgvector扩展

### 7.1 安装pgvector

```sql
-- 安装扩展
CREATE EXTENSION vector;

-- 创建向量列
CREATE TABLE embeddings (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)
);

-- 创建向量索引
CREATE INDEX ON embeddings USING ivfflat (embedding vector_cosine_ops);
```

### 7.2 向量查询

```sql
-- 插入向量
INSERT INTO embeddings (content, embedding)
VALUES ('Hello world', '[0.1, 0.2, ...]');

-- 相似度查询
SELECT content, 1 - (embedding <=> '[0.1, 0.2, ...]') as similarity
FROM embeddings
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 10;
```

---

## 八、学习资源

- [PostgreSQL官方文档](https://www.postgresql.org/docs/)
- [PostgreSQL教程](https://www.postgresqltutorial.com/)
- [pgvector文档](https://github.com/pgvector/pgvector)

---

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
