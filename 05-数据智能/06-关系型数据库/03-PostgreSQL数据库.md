# PostgreSQL数据库

> **高级关系型数据库**

> **文档版本**：v2.0  
> **更新时间**：2026-04-29  
> **官方文档**：[PostgreSQL官网](https://www.postgresql.org/)

PostgreSQL是最先进的开源关系型数据库，功能强大，扩展性强。

---

## 一、是什么

PostgreSQL是一个功能强大的开源对象关系型数据库系统，具有高可靠性和数据完整性。

### 应用场景

| 场景 | 说明 |
|------|------|
| 企业应用 | 复杂业务系统 |
| 地理信息系统 | PostGIS扩展 |
| 数据分析 | 分析型应用 |
| 全文搜索 | 内置全文搜索 |
| 时序数据 | TimescaleDB扩展 |

### 版本信息

> ⚠️ **时效性说明**：PostgreSQL每年发布一个主要版本

| 版本 | 发布日期 | 状态 |
|------|----------|------|
| 18.3 | 2026-02-26 | 当前最新稳定版 |
| 17.x | 2024-09 | 长期支持 |
| 16.x | 2023-09 | 长期支持 |
| 19.x | 预计2026-09 | ⚠️ 即将发布 |

---

## 二、安装配置

### 2.1 Windows安装

**方法一：使用安装程序**

1. 下载安装包：访问 [PostgreSQL下载页面](https://www.postgresql.org/download/windows/)
2. 运行安装程序，选择组件（PostgreSQL Server、pgAdmin 4、Command Line Tools）
3. 设置数据目录和超级用户密码
4. 选择端口（默认5432）

**方法二：使用Scoop**

```powershell
# 安装Scoop（如果未安装）
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex

# 安装PostgreSQL
scoop install postgresql

# 初始化数据库
initdb -D "C:\Users\你的用户名\scoop\apps\postgresql\current\data" -U postgres -E UTF8

# 启动服务
pg_ctl -D "C:\Users\你的用户名\scoop\apps\postgresql\current\data" start
```

### 2.2 macOS安装

**方法一：使用Homebrew**

```bash
# 安装PostgreSQL
brew install postgresql@18

# 启动服务
brew services start postgresql@18

# 创建数据库
createdb

# 连接数据库
psql -d postgres
```

**方法二：使用Postgres.app**

1. 下载 [Postgres.app](https://postgresapp.com/)
2. 拖拽到Applications文件夹
3. 启动应用，点击"Initialize"创建数据库
4. 配置PATH：`sudo mkdir -p /etc/paths.d && echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp`

### 2.3 Linux安装

**Ubuntu/Debian**

```bash
# 添加PostgreSQL官方源
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

# 导入GPG密钥
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg

# 安装PostgreSQL
sudo apt update
sudo apt install postgresql-18

# 启动服务
sudo systemctl start postgresql
sudo systemctl enable postgresql

# 切换到postgres用户
sudo -u postgres psql
```

**CentOS/RHEL**

```bash
# 安装RPM仓库
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86-64/pgdg-redhat-repo-latest.noarch.rpm

# 禁用内置PostgreSQL模块
sudo dnf -qy module disable postgresql

# 安装PostgreSQL
sudo dnf install -y postgresql18-server

# 初始化数据库
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb

# 启动服务
sudo systemctl enable postgresql-18
sudo systemctl start postgresql-18
```

### 2.4 Docker安装

> ⚠️ **注意**：Docker镜像版本会随PostgreSQL版本更新

```bash
# 拉取镜像
docker pull postgres:18

# 运行容器
docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=your_password \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:18

# 连接容器中的PostgreSQL
docker exec -it postgres psql -U postgres

# 使用docker-compose
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  postgres:
    image: postgres:18
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: your_password
      POSTGRES_DB: mydb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped

volumes:
  postgres_data:
EOF

docker-compose up -d
```

---

## 三、psql命令行工具

### 3.1 连接数据库

```bash
# 连接本地数据库
psql -U postgres -d mydb

# 连接远程数据库
psql -h 192.168.1.100 -p 5432 -U postgres -d mydb

# 使用连接字符串
psql "postgresql://postgres:password@localhost:5432/mydb"

# 使用环境变量
export PGHOST=localhost
export PGPORT=5432
export PGUSER=postgres
export PGDATABASE=mydb
psql
```

### 3.2 常用元命令

| 命令 | 说明 |
|------|------|
| `\l` | 列出所有数据库 |
| `\c dbname` | 切换数据库 |
| `\dt` | 列出所有表 |
| `\d tablename` | 查看表结构 |
| `\du` | 列出所有用户 |
| `\df` | 列出所有函数 |
| `\dv` | 列出所有视图 |
| `\di` | 列出所有索引 |
| `\dn` | 列出所有schema |
| `\x` | 切换扩展显示模式 |
| `\timing` | 显示执行时间 |
| `\q` | 退出psql |
| `\?` | 显示帮助 |
| `\h SQL命令` | 显示SQL命令帮助 |

### 3.3 实用示例

```sql
-- 在psql中执行
mydb=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    |   Access privileges
-----------+----------+----------+-------------+-------------+-----------------------
 mydb      | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres          +
           |          |          |             |             | postgres=CTc/postgres

-- 查看表结构
mydb=# \d users
                                       Table "public.users"
   Column   |            Type             | Collation | Nullable |              Default
------------+-----------------------------+-----------+----------+-----------------------------------
 id         | integer                     |           | not null | nextval('users_id_seq'::regclass)
 username   | character varying(50)       |           | not null |
 email      | character varying(100)      |           |          |
 created_at | timestamp without time zone |           |          | CURRENT_TIMESTAMP
Indexes:
    "users_pkey" PRIMARY KEY, btree (id)
    "users_email_key" UNIQUE CONSTRAINT, btree (email)
```

---

## 四、数据库和表操作

### 4.1 数据库操作

```sql
-- 创建数据库
CREATE DATABASE myapp
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE = template0;

-- 创建数据库（带表空间）
CREATE DATABASE analytics
    TABLESPACE pg_default;

-- 查看数据库信息
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
WHERE datistemplate = false;

-- 删除数据库
DROP DATABASE IF EXISTS myapp;

-- 重命名数据库
ALTER DATABASE myapp RENAME TO myapp_new;
```

### 4.2 Schema操作

```sql
-- 创建schema
CREATE SCHEMA app_data;
CREATE SCHEMA app_log;

-- 在schema中创建表
CREATE TABLE app_data.users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE
);

-- 设置默认搜索路径
ALTER DATABASE mydb SET search_path TO app_data, public;

-- 查看当前搜索路径
SHOW search_path;
```

### 4.3 表创建示例

```sql
-- 用户表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    phone VARCHAR(20),
    birth_date DATE,
    is_active BOOLEAN DEFAULT true,
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin', 'moderator')),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_metadata ON users USING GIN(metadata);

-- 订单表
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    order_number VARCHAR(50) NOT NULL UNIQUE,
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'shipped', 'delivered', 'cancelled')),
    total_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,
    shipping_address JSONB,
    items JSONB DEFAULT '[]',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);

-- 产品表
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock INTEGER DEFAULT 0,
    category_id INTEGER,
    attributes JSONB DEFAULT '{}',
    is_available BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建全文搜索索引
CREATE INDEX idx_products_name_search ON products USING GIN(to_tsvector('english', name));
CREATE INDEX idx_products_attributes ON products USING GIN(attributes);
```

### 4.4 表修改操作

```sql
-- 添加列
ALTER TABLE users ADD COLUMN avatar_url VARCHAR(255);

-- 修改列类型
ALTER TABLE users ALTER COLUMN phone TYPE VARCHAR(30);

-- 添加约束
ALTER TABLE users ADD CONSTRAINT chk_phone_format CHECK (phone ~ '^\+?[0-9]{10,15}$');

-- 删除列
ALTER TABLE users DROP COLUMN IF EXISTS avatar_url;

-- 重命名列
ALTER TABLE users RENAME COLUMN full_name TO display_name;

-- 添加外键
ALTER TABLE products ADD CONSTRAINT fk_category 
    FOREIGN KEY (category_id) REFERENCES categories(id);

-- 删除表
DROP TABLE IF EXISTS orders CASCADE;
```

---

## 五、高级特性

### 5.1 窗口函数

窗口函数允许在不减少行数的情况下进行聚合计算。

```sql
-- 创建销售数据表
CREATE TABLE sales (
    id SERIAL PRIMARY KEY,
    salesperson VARCHAR(50) NOT NULL,
    region VARCHAR(50) NOT NULL,
    sale_date DATE NOT NULL,
    amount DECIMAL(10, 2) NOT NULL
);

-- 插入测试数据
INSERT INTO sales (salesperson, region, sale_date, amount) VALUES
('Alice', 'North', '2026-01-15', 5000.00),
('Alice', 'North', '2026-01-20', 3000.00),
('Bob', 'South', '2026-01-15', 4500.00),
('Bob', 'South', '2026-01-25', 6000.00),
('Charlie', 'North', '2026-01-18', 7000.00),
('Charlie', 'North', '2026-01-22', 2500.00),
('David', 'South', '2026-01-16', 8000.00),
('David', 'South', '2026-01-28', 3500.00);

-- ROW_NUMBER: 为每行分配唯一序号
SELECT 
    salesperson,
    region,
    sale_date,
    amount,
    ROW_NUMBER() OVER (ORDER BY amount DESC) AS rank_by_amount,
    ROW_NUMBER() OVER (PARTITION BY region ORDER BY amount DESC) AS rank_in_region
FROM sales;

-- RANK和DENSE_RANK: 排名函数
SELECT 
    salesperson,
    amount,
    RANK() OVER (ORDER BY amount DESC) AS rank,
    DENSE_RANK() OVER (ORDER BY amount DESC) AS dense_rank
FROM sales;

-- SUM/AVG: 累计计算
SELECT 
    salesperson,
    sale_date,
    amount,
    SUM(amount) OVER (PARTITION BY salesperson ORDER BY sale_date) AS running_total,
    AVG(amount) OVER (PARTITION BY salesperson) AS avg_amount
FROM sales;

-- LAG/LEAD: 访问前后行数据
SELECT 
    salesperson,
    sale_date,
    amount,
    LAG(amount, 1, 0) OVER (PARTITION BY salesperson ORDER BY sale_date) AS prev_amount,
    LEAD(amount, 1, 0) OVER (PARTITION BY salesperson ORDER BY sale_date) AS next_amount,
    amount - LAG(amount, 1, amount) OVER (PARTITION BY salesperson ORDER BY sale_date) AS diff
FROM sales;

-- FIRST_VALUE/LAST_VALUE: 获取窗口边界值
SELECT 
    salesperson,
    sale_date,
    amount,
    FIRST_VALUE(amount) OVER (PARTITION BY salesperson ORDER BY sale_date) AS first_sale,
    LAST_VALUE(amount) OVER (PARTITION BY salesperson ORDER BY sale_date 
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_sale
FROM sales;

-- NTILE: 分组
SELECT 
    salesperson,
    amount,
    NTILE(4) OVER (ORDER BY amount DESC) AS quartile
FROM sales;

-- 实际应用: 计算每个销售员的业绩排名和占比
SELECT 
    salesperson,
    region,
    SUM(amount) AS total_sales,
    RANK() OVER (ORDER BY SUM(amount) DESC) AS sales_rank,
    ROUND(SUM(amount) / SUM(SUM(amount)) OVER () * 100, 2) AS sales_percentage,
    SUM(amount) - LAG(SUM(amount), 1, 0) OVER (ORDER BY SUM(amount) DESC) AS diff_from_prev
FROM sales
GROUP BY salesperson, region
ORDER BY total_sales DESC;
```

### 5.2 CTE（公用表表达式）

CTE可以简化复杂查询，提高可读性。

```sql
-- 基本CTE
WITH monthly_sales AS (
    SELECT 
        salesperson,
        DATE_TRUNC('month', sale_date) AS month,
        SUM(amount) AS total_amount
    FROM sales
    GROUP BY salesperson, DATE_TRUNC('month', sale_date)
)
SELECT 
    salesperson,
    month,
    total_amount,
    ROUND(total_amount / SUM(total_amount) OVER (PARTITION BY month) * 100, 2) AS percentage
FROM monthly_sales
ORDER BY month, total_amount DESC;

-- 多个CTE
WITH 
top_salespeople AS (
    SELECT salesperson, SUM(amount) AS total_sales
    FROM sales
    GROUP BY salesperson
    ORDER BY total_sales DESC
    LIMIT 3
),
regional_totals AS (
    SELECT region, SUM(amount) AS region_total
    FROM sales
    GROUP BY region
)
SELECT 
    t.salesperson,
    t.total_sales,
    s.region,
    r.region_total
FROM top_salespeople t
JOIN sales s ON t.salesperson = s.salesperson
JOIN regional_totals r ON s.region = r.region;

-- 递归CTE: 组织架构
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id INTEGER REFERENCES employees(id),
    department VARCHAR(50)
);

INSERT INTO employees (name, manager_id, department) VALUES
('CEO', NULL, 'Executive'),
('CTO', 1, 'Technology'),
('CFO', 1, 'Finance'),
('Dev Manager', 2, 'Technology'),
('Dev Lead', 4, 'Technology'),
('Developer 1', 5, 'Technology'),
('Developer 2', 5, 'Technology'),
('Accountant', 3, 'Finance');

-- 递归查询所有下属
WITH RECURSIVE employee_hierarchy AS (
    -- 基础查询: 顶级员工
    SELECT id, name, manager_id, department, 1 AS level, ARRAY[name] AS path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- 递归查询: 下属员工
    SELECT e.id, e.name, e.manager_id, e.department, eh.level + 1, eh.path || e.name
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.id
)
SELECT 
    id,
    REPEAT('  ', level - 1) || name AS org_chart,
    department,
    level,
    array_to_string(path, ' -> ') AS hierarchy_path
FROM employee_hierarchy
ORDER BY path;

-- 递归CTE: 生成日期序列
WITH RECURSIVE date_series AS (
    SELECT '2026-01-01'::DATE AS date
    UNION ALL
    SELECT date + INTERVAL '1 day'
    FROM date_series
    WHERE date < '2026-01-31'
)
SELECT date, TO_CHAR(date, 'Day') AS day_name
FROM date_series;

-- CTE with INSERT/UPDATE/DELETE
WITH inactive_users AS (
    SELECT id FROM users 
    WHERE last_login < CURRENT_DATE - INTERVAL '1 year'
)
DELETE FROM sessions
WHERE user_id IN (SELECT id FROM inactive_users);

-- CTE with UPSERT
WITH new_data AS (
    SELECT * FROM (VALUES
        (1, 'Alice Updated', 'alice@example.com'),
        (2, 'Bob Updated', 'bob@example.com'),
        (3, 'New User', 'new@example.com')
    ) AS t(id, name, email)
)
INSERT INTO users (id, username, email)
SELECT id, name, email FROM new_data
ON CONFLICT (id) DO UPDATE SET
    username = EXCLUDED.username,
    email = EXCLUDED.email;
```

### 5.3 物化视图

物化视图预先计算并存储查询结果，适合数据仓库场景。

```sql
-- 创建销售汇总物化视图
CREATE MATERIALIZED VIEW sales_summary AS
SELECT 
    salesperson,
    region,
    DATE_TRUNC('month', sale_date) AS month,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_sales,
    AVG(amount) AS avg_sale,
    MIN(amount) AS min_sale,
    MAX(amount) AS max_sale
FROM sales
GROUP BY salesperson, region, DATE_TRUNC('month', sale_date);

-- 创建索引
CREATE INDEX idx_sales_summary_month ON sales_summary(month);
CREATE UNIQUE INDEX idx_sales_summary_unique ON sales_summary(salesperson, region, month);

-- 查询物化视图
SELECT * FROM sales_summary WHERE month = '2026-01-01';

-- 刷新物化视图
REFRESH MATERIALIZED VIEW sales_summary;

-- 并发刷新（不阻塞查询）
REFRESH MATERIALIZED VIEW CONCURRENTLY sales_summary;

-- 查看物化视图定义
SELECT * FROM pg_matviews WHERE matviewname = 'sales_summary';

-- 创建每日统计物化视图
CREATE MATERIALIZED VIEW daily_statistics AS
SELECT 
    sale_date,
    COUNT(DISTINCT salesperson) AS active_salespeople,
    COUNT(*) AS total_transactions,
    SUM(amount) AS total_revenue,
    AVG(amount) AS avg_transaction
FROM sales
GROUP BY sale_date
ORDER BY sale_date;

-- 设置定时刷新（需要pg_cron扩展）
-- ⚠️ pg_cron配置可能因版本不同而变化
-- SELECT cron.schedule('refresh_stats', '0 * * * *', 
--     'REFRESH MATERIALIZED VIEW CONCURRENTLY daily_statistics');

-- 删除物化视图
DROP MATERIALIZED VIEW IF EXISTS sales_summary;
```

---

## 六、JSON操作

PostgreSQL提供强大的JSON支持，jsonb类型存储为二进制格式，查询效率更高。

### 6.1 JSON基础操作

```sql
-- 创建带JSON列的表
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    attributes JSONB DEFAULT '{}',
    tags JSONB DEFAULT '[]'
);

-- 插入JSON数据
INSERT INTO products (name, attributes, tags) VALUES
('Laptop', 
 '{"brand": "Dell", "specs": {"cpu": "i7", "ram": "16GB", "storage": "512GB SSD"}, "price": 1299.99, "in_stock": true}',
 '["electronics", "computer", "portable"]'),
('Phone',
 '{"brand": "Samsung", "specs": {"cpu": "Snapdragon 8", "ram": "8GB"}, "price": 899.99, "in_stock": true}',
 '["electronics", "mobile", "android"]'),
('Tablet',
 '{"brand": "Apple", "specs": {"cpu": "M2", "ram": "8GB", "storage": "256GB"}, "price": 799.99, "in_stock": false}',
 '["electronics", "mobile", "ios"]');

-- 提取JSON值
SELECT 
    name,
    attributes->>'brand' AS brand,
    attributes->'specs'->>'cpu' AS cpu,
    attributes->>'price' AS price
FROM products;

-- 使用JSON路径表达式
SELECT 
    name,
    attributes #>> '{specs,cpu}' AS cpu,
    attributes #>> '{specs,ram}' AS ram
FROM products;

-- JSON包含查询
SELECT name FROM products WHERE attributes @> '{"brand": "Dell"}';

SELECT name FROM products WHERE attributes->'specs' @> '{"ram": "8GB"}';

-- JSON数组操作
SELECT 
    name,
    tags,
    tags->0 AS first_tag,
    jsonb_array_length(tags) AS tag_count
FROM products;

-- 检查数组是否包含元素
SELECT name FROM products WHERE tags ? 'mobile';

-- 检查数组是否包含多个元素
SELECT name FROM products WHERE tags ?& ARRAY['electronics', 'mobile'];
```

### 6.2 JSON修改操作

```sql
-- 更新JSON字段
UPDATE products 
SET attributes = attributes || '{"warranty": "2 years"}'::jsonb
WHERE name = 'Laptop';

-- 更新嵌套字段
UPDATE products
SET attributes = jsonb_set(attributes, '{specs,ram}', '"32GB"'::jsonb)
WHERE name = 'Laptop';

-- 删除字段
UPDATE products
SET attributes = attributes - 'warranty'
WHERE name = 'Laptop';

-- 删除嵌套字段
UPDATE products
SET attributes = attributes #- '{specs,storage}'
WHERE name = 'Phone';

-- 数组追加元素
UPDATE products
SET tags = tags || '"premium"'
WHERE attributes->>'brand' = 'Apple';

-- 数组删除元素
UPDATE products
SET tags = tags - 'android'
WHERE name = 'Phone';
```

### 6.3 JSON高级查询

```sql
-- 创建JSON索引
CREATE INDEX idx_products_attributes ON products USING GIN(attributes);
CREATE INDEX idx_products_tags ON products USING GIN(tags);

-- JSON路径查询（PostgreSQL 12+）
SELECT 
    name,
    jsonb_path_query(attributes, '$.specs.*') AS all_specs
FROM products;

-- 条件查询
SELECT name, attributes
FROM products
WHERE jsonb_path_exists(attributes, '$.specs.cpu ? (@ == "i7")');

-- 聚合JSON数据
SELECT 
    jsonb_agg(name) AS product_names,
    jsonb_object_agg(name, attributes->>'price') AS name_price_map
FROM products;

-- 展开JSON数组
SELECT 
    p.name,
    tag.value::text AS tag
FROM products p,
     jsonb_array_elements_text(p.tags) AS tag(value);

-- 展开JSON对象
SELECT 
    p.name,
    key AS spec_name,
    value AS spec_value
FROM products p,
     jsonb_each(p.attributes->'specs') AS specs(key, value);

-- JSON转换为记录
SELECT *
FROM jsonb_to_record('{"name": "Test", "price": 100, "active": true}'::jsonb) 
AS x(name text, price numeric, active boolean);

-- JSON数组转换为记录集
SELECT *
FROM jsonb_to_recordset('[{"id":1,"name":"A"},{"id":2,"name":"B"}]'::jsonb)
AS x(id int, name text);

-- 复杂聚合示例
WITH order_items AS (
    SELECT 
        id,
        user_id,
        items,
        jsonb_array_elements(items) AS item
    FROM orders
    WHERE items IS NOT NULL
)
SELECT 
    user_id,
    item->>'product_id' AS product_id,
    item->>'quantity' AS quantity,
    SUM((item->>'price')::numeric) AS total
FROM order_items
GROUP BY user_id, item->>'product_id', item->>'quantity';
```

---

## 七、扩展使用

### 7.1 PostGIS地理信息扩展

> ⚠️ **版本说明**：PostGIS版本需与PostgreSQL版本兼容

```sql
-- 安装PostGIS扩展
CREATE EXTENSION IF NOT EXISTS postgis;

-- 验证安装
SELECT PostGIS_Version();

-- 创建地理位置表
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    address TEXT,
    coordinates GEOGRAPHY(POINT, 4326),
    area GEOGRAPHY(POLYGON, 4326),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建空间索引
CREATE INDEX idx_locations_coordinates ON locations USING GIST(coordinates);
CREATE INDEX idx_locations_area ON locations USING GIST(area);

-- 插入位置数据
INSERT INTO locations (name, address, coordinates) VALUES
('北京天安门', '北京市东城区东长安街', 
 ST_GeogFromText('POINT(116.397128 39.903738)')),
('上海东方明珠', '上海市浦东新区世纪大道1号',
 ST_GeogFromText('POINT(121.499718 31.239703)')),
('广州塔', '广州市海珠区阅江西路222号',
 ST_GeogFromText('POINT(113.324553 23.106414)')),
('深圳世界之窗', '深圳市南山区深南大道9037号',
 ST_GeogFromText('POINT(113.974551 22.531112)'));

-- 查询两点距离（米）
SELECT 
    l1.name AS from_location,
    l2.name AS to_location,
    ST_Distance(l1.coordinates, l2.coordinates) / 1000 AS distance_km
FROM locations l1, locations l2
WHERE l1.name = '北京天安门' AND l2.name = '上海东方明珠';

-- 查找附近的位置（10公里内）
SELECT 
    name,
    address,
    ST_Distance(coordinates, ST_GeogFromText('POINT(116.397128 39.903738)')) / 1000 AS distance_km
FROM locations
WHERE ST_DWithin(
    coordinates,
    ST_GeogFromText('POINT(116.397128 39.903738)'),
    10000  -- 10公里
)
ORDER BY distance_km;

-- 创建多边形区域
INSERT INTO locations (name, area) VALUES
('北京中心区', ST_GeogFromText(
    'POLYGON((116.35 39.85, 116.45 39.85, 116.45 39.95, 116.35 39.95, 116.35 39.85))'
));

-- 检查点是否在区域内
SELECT 
    l.name,
    ST_Contains(l.area::geometry, ST_Point(116.40, 39.90)::geometry) AS is_inside
FROM locations l
WHERE l.area IS NOT NULL;

-- 计算面积
SELECT 
    name,
    ST_Area(area) / 1000000 AS area_sq_km
FROM locations
WHERE area IS NOT NULL;

-- 实际应用：门店配送范围
CREATE TABLE stores (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    location GEOGRAPHY(POINT, 4326),
    delivery_radius INTEGER DEFAULT 5000  -- 配送半径（米）
);

INSERT INTO stores (name, location, delivery_radius) VALUES
('门店A', ST_GeogFromText('POINT(116.40 39.90)'), 3000),
('门店B', ST_GeogFromText('POINT(116.42 39.92)'), 5000);

-- 查找用户位置可配送的门店
WITH user_location AS (
    SELECT ST_GeogFromText('POINT(116.41 39.91)') AS point
)
SELECT 
    s.name AS store_name,
    ST_Distance(s.location, u.point) AS distance_meters,
    s.delivery_radius
FROM stores s, user_location u
WHERE ST_DWithin(s.location, u.point, s.delivery_radius)
ORDER BY ST_Distance(s.location, u.point);
```

### 7.2 pg_trgm相似度搜索

```sql
-- 安装扩展
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- 创建测试表
CREATE TABLE articles (
    id SERIAL PRIMARY KEY,
    title VARCHAR(500) NOT NULL,
    content TEXT
);

-- 插入测试数据
INSERT INTO articles (title, content) VALUES
('PostgreSQL数据库入门教程', 'PostgreSQL是一个功能强大的开源数据库...'),
('MySQL数据库优化指南', 'MySQL性能优化的最佳实践...'),
('PostgreSQL高级特性详解', '窗口函数、CTE、物化视图等高级特性...'),
('数据库索引设计原则', '如何设计高效的数据库索引...'),
('PostgreSQL与MySQL对比分析', '两种数据库的详细对比...');

-- 创建trigram索引
CREATE INDEX idx_articles_title_trgm ON articles USING GIST(title gist_trgm_ops);
CREATE INDEX idx_articles_content_trgm ON articles USING GIST(content gist_trgm_ops);

-- 相似度搜索
SELECT 
    title,
    similarity(title, 'PostgreSQL教程') AS sim_score,
    title <-> 'PostgreSQL教程' AS distance
FROM articles
WHERE title % 'PostgreSQL教程'
ORDER BY similarity(title, 'PostgreSQL教程') DESC;

-- 设置相似度阈值
SET pg_trgm.similarity_threshold = 0.3;
SELECT title, similarity(title, '数据库') AS sim
FROM articles
WHERE title % '数据库'
ORDER BY sim DESC;

-- 全文搜索结合相似度
SELECT 
    title,
    ts_headline(title, plainto_tsquery('PostgreSQL')) AS highlight,
    similarity(title, 'PostgreSQL') AS sim
FROM articles
WHERE title @@ plainto_tsquery('PostgreSQL')
   OR title % 'PostgreSQL'
ORDER BY sim DESC;

-- 实际应用：搜索建议
CREATE TABLE search_suggestions (
    id SERIAL PRIMARY KEY,
    query VARCHAR(200) NOT NULL,
    count INTEGER DEFAULT 1
);

CREATE INDEX idx_suggestions_query ON search_suggestions USING GIST(query gist_trgm_ops);

INSERT INTO search_suggestions (query) VALUES
('PostgreSQL安装'), ('PostgreSQL教程'), ('PostgreSQL优化'),
('MySQL安装'), ('MySQL教程'), ('数据库设计');

-- 获取搜索建议
SELECT query, similarity(query, 'post') AS sim
FROM search_suggestions
WHERE query % 'post'
ORDER BY sim DESC
LIMIT 5;
```

### 7.3 其他常用扩展

```sql
-- 查看已安装扩展
SELECT * FROM pg_extension;

-- 查看可用扩展
SELECT name, default_version, comment 
FROM pg_available_extensions 
ORDER BY name;

-- hstore: 键值存储
CREATE EXTENSION IF NOT EXISTS hstore;

CREATE TABLE user_preferences (
    user_id INTEGER PRIMARY KEY,
    prefs hstore
);

INSERT INTO user_preferences VALUES
(1, 'theme => "dark", language => "zh", notifications => "enabled"'),
(2, 'theme => "light", language => "en"');

SELECT user_id, prefs -> 'theme' AS theme
FROM user_preferences
WHERE prefs @> 'theme => "dark"';

-- uuid-ossp: UUID生成
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

SELECT uuid_generate_v4();
SELECT uuid_generate_v5(uuid_ns_url(), 'example.com');

-- pg_stat_statements: SQL统计
-- ⚠️ 需要在postgresql.conf中配置shared_preload_libraries
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT 
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

-- tablefunc: 交叉表
CREATE EXTENSION IF NOT EXISTS tablefunc;

SELECT * FROM crosstab(
    'SELECT region, DATE_TRUNC(''month'', sale_date), SUM(amount)
     FROM sales GROUP BY region, DATE_TRUNC(''month'', sale_date)
     ORDER BY 1, 2',
    'SELECT DISTINCT DATE_TRUNC(''month'', sale_date) FROM sales ORDER BY 1'
) AS ct(region VARCHAR, jan NUMERIC, feb NUMERIC);
```

---

## 八、性能优化

### 8.1 EXPLAIN分析

```sql
-- 基本使用
EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';

-- 详细分析
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT u.username, COUNT(o.id) AS order_count, SUM(o.total_amount) AS total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at > '2025-01-01'
GROUP BY u.id, u.username
HAVING COUNT(o.id) > 0
ORDER BY total DESC
LIMIT 10;

-- JSON格式输出
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) 
SELECT * FROM orders WHERE status = 'paid';

-- 关键指标解读
/*
Seq Scan: 顺序扫描，大表上性能差
Index Scan: 索引扫描，适合精确查询
Bitmap Index Scan: 位图索引扫描，适合多条件查询
Hash Join: 哈希连接，适合大表连接
Nested Loop: 嵌套循环，适合小表连接
Merge Join: 合并连接，适合有序数据
*/

-- 使用EXPLAIN优化查询
-- 问题查询
EXPLAIN (ANALYZE) 
SELECT * FROM orders WHERE LOWER(order_number) = 'ord-001';

-- 优化：使用函数索引
CREATE INDEX idx_orders_order_number_lower ON orders(LOWER(order_number));

-- 优化后
EXPLAIN (ANALYZE) 
SELECT * FROM orders WHERE LOWER(order_number) = 'ord-001';

-- 并行查询
SET max_parallel_workers_per_gather = 4;
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM large_table;
```

### 8.2 索引优化

```sql
-- B-tree索引（默认）
CREATE INDEX idx_users_created_at ON users(created_at);

-- 复合索引
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- 部分索引
CREATE INDEX idx_orders_active ON orders(created_at) 
WHERE status NOT IN ('cancelled', 'deleted');

-- 表达式索引
CREATE INDEX idx_users_email_lower ON users(LOWER(email));

-- GIN索引（数组、JSON、全文搜索）
CREATE INDEX idx_products_tags ON products USING GIN(tags);
CREATE INDEX idx_products_attrs ON products USING GIN(attributes);

-- GiST索引（地理空间）
CREATE INDEX idx_locations_coords ON locations USING GIST(coordinates);

-- BRIN索引（大表范围查询）
CREATE INDEX idx_logs_created_at ON logs USING BRIN(created_at);

-- 查看索引使用情况
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- 查找未使用的索引
SELECT 
    schemaname || '.' || relname AS table,
    indexrelname AS index,
    pg_size_pretty(pg_relation_size(i.indexrelid)) AS index_size,
    idx_scan AS index_scans
FROM pg_stat_user_indexes ui
JOIN pg_index i ON ui.indexrelid = i.indexrelid
WHERE NOT indisunique 
  AND idx_scan < 50 
  AND pg_relation_size(relid) > 5 * 8192
ORDER BY pg_relation_size(i.indexrelid) DESC;

-- 并发创建索引（不阻塞写入）
CREATE INDEX CONCURRENTLY idx_users_new ON users(some_column);
```

### 8.3 VACUUM维护

```sql
-- 查看表膨胀情况
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size,
    n_dead_tup,
    n_live_tup,
    ROUND(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_ratio
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;

-- 手动VACUUM
VACUUM users;

-- VACUUM FULL（回收空间，会锁表）
VACUUM FULL users;

-- 并行VACUUM（PostgreSQL 13+）
VACUUM (PARALLEL 4) users;

-- ANALYZE更新统计信息
ANALYZE users;

-- VACUUM ANALYZE
VACUUM ANALYZE users;

-- 查看自动VACUUM设置
SHOW autovacuum;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_vacuum_scale_factor;

-- 为特定表设置自动VACUUM参数
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.1,
    autovacuum_vacuum_threshold = 1000
);

-- 查看VACUUM进度
SELECT * FROM pg_stat_progress_vacuum;
```

### 8.4 查询优化实践

```sql
-- 优化LIMIT查询
-- 问题：带OFFSET的分页
SELECT * FROM orders ORDER BY id LIMIT 10 OFFSET 100000;

-- 优化：使用keyset分页
SELECT * FROM orders WHERE id > 100000 ORDER BY id LIMIT 10;

-- 优化COUNT查询
-- 问题：全表扫描
SELECT COUNT(*) FROM orders WHERE status = 'pending';

-- 优化：使用估计值
SELECT reltuples::bigint AS estimate
FROM pg_class WHERE relname = 'orders';

-- 或使用物化视图预计算
CREATE MATERIALIZED VIEW order_counts AS
SELECT status, COUNT(*) AS count FROM orders GROUP BY status;

-- 优化大表更新
-- 问题：大事务
UPDATE orders SET status = 'archived' WHERE created_at < '2020-01-01';

-- 优化：分批更新
DO $$
DECLARE
    batch_size INTEGER := 10000;
    updated INTEGER;
BEGIN
    LOOP
        UPDATE orders SET status = 'archived'
        WHERE id IN (
            SELECT id FROM orders 
            WHERE status != 'archived' AND created_at < '2020-01-01'
            LIMIT batch_size
        );
        GET DIAGNOSTICS updated = ROW_COUNT;
        EXIT WHEN updated = 0;
        COMMIT;
    END LOOP;
END $$;

-- 使用CTE优化复杂查询
WITH user_orders AS MATERIALIZED (
    SELECT user_id, COUNT(*) AS order_count, SUM(total_amount) AS total
    FROM orders
    GROUP BY user_id
)
SELECT u.username, uo.order_count, uo.total
FROM users u
JOIN user_orders uo ON u.id = uo.user_id
WHERE uo.order_count > 5;
```

---

## 九、与MySQL对比

| 特性 | PostgreSQL | MySQL |
|------|------------|-------|
| SQL标准 | 更严格 | 较宽松 |
| JSON支持 | 更强大（jsonb） | 基本支持 |
| 扩展性 | 强（PostGIS等） | 一般 |
| 复杂查询 | 更强（窗口函数、CTE） | 一般 |
| 全文搜索 | 内置强大 | 基本支持 |
| 数组类型 | 原生支持 | 不支持 |
| 事务隔离 | 完整支持 | 部分支持 |
| 适用场景 | 复杂应用、分析 | 简单应用、Web |

---

## 十、学习路径

```
PostgreSQL基础 → 数据类型 → 高级特性 → 扩展 → 性能优化
```

### 10.1 PostgreSQL基础

**学习内容**：
- 安装配置
- 基本SQL
- 与MySQL差异

**实践项目**：迁移MySQL到PostgreSQL

### 10.2 高级特性

**学习内容**：
- JSON操作
- 窗口函数
- CTE查询

**实践项目**：实现复杂查询

### 10.3 扩展使用

**学习内容**：
- PostGIS
- 全文搜索

**实践项目**：实现地理信息查询

---

## 十一、学习资源

- [PostgreSQL官网](https://www.postgresql.org/)
- [PostgreSQL文档](https://www.postgresql.org/docs/)
- [PostGIS](https://postgis.net/)
- [PostgreSQL教程](https://www.postgresqltutorial.com/)

---

## 十二、数据类型参考

| 类型 | 说明 |
|------|------|
| 数值类型 | integer、decimal、serial、bigserial |
| 字符类型 | varchar、text、char |
| 日期类型 | date、time、timestamp、timestamptz |
| JSON类型 | json、jsonb |
| 数组类型 | integer[]、text[] |
| 几何类型 | point、line、polygon |
| 网络类型 | inet、cidr、macaddr |
| UUID类型 | uuid |
| 范围类型 | int4range、daterange |

---

> **文档维护者**：互联网开发科技树项目组  
> **最后更新**：2026-04-29  
> **PostgreSQL版本**：18.3（2026-02-26发布）  
> ⚠️ **版本更新提醒**：PostgreSQL每年发布一个主要版本，预计19版本将于2026年9月发布，届时请关注新特性变化。

[← 上一篇](02-MySQL数据库.md) | [返回目录](../README.md) | [下一篇 →](04-SQLite数据库.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
