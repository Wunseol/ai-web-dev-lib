# MySQL数据库

> **关系型数据库**

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[MySQL官网](https://www.mysql.com/) | [MySQL官方文档](https://dev.mysql.com/doc/)

MySQL是最流行的开源关系型数据库管理系统，广泛应用于Web应用开发。

---

## 一、是什么

MySQL是一种关系型数据库管理系统，使用SQL语言进行数据操作，是最流行的开源数据库之一。

### 版本信息

> ⚠️ **时效性说明**（2026-04）

| 版本 | 状态 | 说明 |
|------|------|------|
| MySQL 9.7.0 LTS | **当前推荐** | 2026-04发布，长期支持版本 |
| MySQL 9.x | 创新版 | Innovation发布模式，快速迭代 |
| MySQL 8.0 | ⚠️ **已EOL** | 2026年4月结束生命周期，不再维护 |
| MySQL 8.4 LTS | LTS版本 | 长期支持至2029年 |

> ⚠️ MySQL 9.x 引入了 **Innovation**（创新版）和 **LTS**（长期支持版）两种发布模式：
> - **Innovation版本**：每季度发布，包含新特性，适合追求最新功能的用户
> - **LTS版本**：每2年发布，提供5年标准支持+3年扩展支持，适合生产环境

### 应用场景

| 场景 | 说明 |
|------|------|
| Web应用 | 网站后端数据库 |
| 企业系统 | ERP、CRM系统 |
| 电商系统 | 商品、订单数据 |
| 内容管理 | CMS系统 |
| 数据分析 | 数据仓库 |

---

## 二、安装与配置

### 2.1 Windows安装

**方式一：MySQL Installer（推荐）**

1. 下载 [MySQL Installer](https://dev.mysql.com/downloads/installer/)
2. 选择安装类型：`Developer Default` 或 `Server only`
3. 配置MySQL Server：
   - 设置root密码
   - 选择认证方式（推荐强密码加密）
   - 配置Windows服务
4. 完成安装后验证：

```powershell
mysql -u root -p
Enter password: ********
mysql> SELECT VERSION();
+-----------+
| VERSION() |
+-----------+
| 9.7.0     |
+-----------+
```

**方式二：ZIP压缩包安装**

```powershell
# 1. 解压到目标目录
Expand-Archive mysql-9.7.0-winx64.zip -DestinationPath C:\mysql

# 2. 创建配置文件 C:\mysql\my.ini
# 3. 初始化数据库
cd C:\mysql\bin
.\mysqld --initialize-insecure --console

# 4. 安装为Windows服务
.\mysqld --install MySQL
net start MySQL

# 5. 首次登录（无密码）
.\mysql -u root
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';
```

### 2.2 macOS安装

**方式一：Homebrew安装（推荐）**

```bash
# 安装MySQL
brew install mysql

# 启动服务
brew services start mysql

# 安全配置
mysql_secure_installation

# 连接测试
mysql -u root -p
```

**方式二：DMG安装包**

1. 下载 [MySQL Community Server DMG](https://dev.mysql.com/downloads/mysql/)
2. 双击安装，按向导完成
3. 在系统偏好设置中启动MySQL服务
4. 配置环境变量：

```bash
echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 2.3 Linux安装

**Ubuntu/Debian：**

```bash
# 更新包索引
sudo apt update

# 安装MySQL Server
sudo apt install mysql-server -y

# 启动服务
sudo systemctl start mysql
sudo systemctl enable mysql

# 安全配置
sudo mysql_secure_installation

# 登录测试
sudo mysql -u root -p
```

**CentOS/RHEL：**

```bash
# 添加MySQL官方仓库
sudo rpm -Uvh https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm

# 安装MySQL Server
sudo dnf install mysql-server -y

# 启动服务
sudo systemctl start mysqld
sudo systemctl enable mysqld

# 获取临时密码
sudo grep 'temporary password' /var/log/mysqld.log

# 登录并修改密码
mysql -u root -p
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';
```

### 2.4 Docker安装（推荐用于开发环境）

```bash
# 拉取MySQL镜像
docker pull mysql:9.7

# 运行MySQL容器
docker run -d \
  --name mysql-dev \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=testdb \
  -v mysql_data:/var/lib/mysql \
  mysql:9.7

# 查看容器状态
docker ps

# 进入MySQL命令行
docker exec -it mysql-dev mysql -u root -proot123

# 查看日志
docker logs mysql-dev

# 停止/启动/删除容器
docker stop mysql-dev
docker start mysql-dev
docker rm -f mysql-dev
```

**Docker Compose方式：**

```yaml
version: '3.8'
services:
  mysql:
    image: mysql:9.7
    container_name: mysql-dev
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: testdb
      MYSQL_USER: appuser
      MYSQL_PASSWORD: user123
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    command: --default-authentication-plugin=mysql_native_password

volumes:
  mysql_data:
```

```bash
# 启动服务
docker-compose up -d

# 停止服务
docker-compose down
```

### 2.5 配置文件详解

**Windows配置文件：`my.ini`（通常在 `C:\ProgramData\MySQL\MySQL Server 9.7\`）**

**Linux/macOS配置文件：`/etc/my.cnf` 或 `/etc/mysql/my.cnf`**

```ini
[mysqld]
# 基础配置
port = 3306
bind-address = 0.0.0.0
datadir = /var/lib/mysql
socket = /var/run/mysqld/mysqld.sock

# 字符集配置（推荐UTF8MB4）
character-set-server = utf8mb4
collation-server = utf8mb4-unicode_ci

# 连接配置
max_connections = 200
max_connect_errors = 100
wait_timeout = 28800
interactive_timeout = 28800

# 缓冲区配置（根据服务器内存调整）
innodb_buffer_pool_size = 1G
innodb_buffer_pool_instances = 4
innodb_log_buffer_size = 16M

# 日志配置
log_error = /var/log/mysql/error.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2

# InnoDB配置
innodb_flush_log_at_trx_commit = 1
innodb_lock_wait_timeout = 50
innodb_file_per_table = 1

# 二进制日志（主从复制需要）
log_bin = mysql-bin
binlog_format = ROW
expire_logs_days = 7
server-id = 1

[mysql]
default-character-set = utf8mb4

[client]
port = 3306
default-character-set = utf8mb4
```

**配置修改后重启服务：**

```bash
# Linux
sudo systemctl restart mysql

# macOS
brew services restart mysql

# Windows
net stop MySQL && net start MySQL
```

---

## 三、数据库和表操作

### 3.1 数据库操作

```sql
-- 创建数据库
CREATE DATABASE mydb 
  CHARACTER SET utf8mb4 
  COLLATE utf8mb4-unicode_ci;

-- 查看所有数据库
SHOW DATABASES;

-- 查看数据库创建语句
SHOW CREATE DATABASE mydb;

-- 切换数据库
USE mydb;

-- 查看当前数据库
SELECT DATABASE();

-- 删除数据库
DROP DATABASE IF EXISTS mydb;
```

### 3.2 创建表示例

**完整的用户表示例：**

```sql
-- 创建用户表
CREATE TABLE users (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '用户ID',
  username VARCHAR(50) NOT NULL COMMENT '用户名',
  email VARCHAR(100) NOT NULL COMMENT '邮箱',
  password_hash VARCHAR(255) NOT NULL COMMENT '密码哈希',
  phone VARCHAR(20) DEFAULT NULL COMMENT '手机号',
  status TINYINT NOT NULL DEFAULT 1 COMMENT '状态：0禁用 1正常',
  avatar VARCHAR(255) DEFAULT NULL COMMENT '头像URL',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username),
  UNIQUE KEY uk_email (email),
  KEY idx_phone (phone),
  KEY idx_status (status),
  KEY idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4-unicode_ci COMMENT='用户表';

-- 创建订单表
CREATE TABLE orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '订单ID',
  order_no VARCHAR(32) NOT NULL COMMENT '订单编号',
  user_id BIGINT UNSIGNED NOT NULL COMMENT '用户ID',
  total_amount DECIMAL(10,2) NOT NULL DEFAULT 0.00 COMMENT '订单总金额',
  status TINYINT NOT NULL DEFAULT 0 COMMENT '状态：0待支付 1已支付 2已发货 3已完成 4已取消',
  payment_time TIMESTAMP NULL COMMENT '支付时间',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (id),
  UNIQUE KEY uk_order_no (order_no),
  KEY idx_user_id (user_id),
  KEY idx_status (status),
  KEY idx_created_at (created_at),
  CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4-unicode_ci COMMENT='订单表';

-- 创建订单明细表
CREATE TABLE order_items (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '明细ID',
  order_id BIGINT UNSIGNED NOT NULL COMMENT '订单ID',
  product_name VARCHAR(200) NOT NULL COMMENT '商品名称',
  quantity INT UNSIGNED NOT NULL DEFAULT 1 COMMENT '数量',
  unit_price DECIMAL(10,2) NOT NULL COMMENT '单价',
  subtotal DECIMAL(10,2) NOT NULL COMMENT '小计',
  PRIMARY KEY (id),
  KEY idx_order_id (order_id),
  CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4-unicode_ci COMMENT='订单明细表';
```

### 3.3 表结构操作

```sql
-- 查看表结构
DESC users;
SHOW CREATE TABLE users;

-- 添加列
ALTER TABLE users ADD COLUMN nickname VARCHAR(50) DEFAULT NULL COMMENT '昵称' AFTER username;

-- 修改列
ALTER TABLE users MODIFY COLUMN phone VARCHAR(30) DEFAULT NULL COMMENT '手机号';

-- 删除列
ALTER TABLE users DROP COLUMN avatar;

-- 添加索引
ALTER TABLE users ADD INDEX idx_nickname (nickname);

-- 删除索引
ALTER TABLE users DROP INDEX idx_nickname;

-- 重命名表
RENAME TABLE users TO members;
ALTER TABLE members RENAME TO users;

-- 清空表（保留结构，重置自增）
TRUNCATE TABLE users;

-- 删除表
DROP TABLE IF EXISTS users;
```

---

## 四、SQL语句详解

### 4.1 SELECT查询

**基础查询：**

```sql
-- 查询所有列
SELECT * FROM users;

-- 查询指定列
SELECT id, username, email FROM users;

-- 使用别名
SELECT 
  id AS user_id,
  username AS name,
  email AS user_email
FROM users;

-- 去重查询
SELECT DISTINCT status FROM users;

-- 限制结果数量
SELECT * FROM users LIMIT 10;          -- 前10条
SELECT * FROM users LIMIT 5, 10;       -- 跳过5条，取10条
SELECT * FROM users LIMIT 10 OFFSET 5; -- 同上（MySQL 9.x推荐写法）
```

**WHERE条件查询：**

```sql
-- 基本条件
SELECT * FROM users WHERE status = 1;
SELECT * FROM users WHERE status != 0;
SELECT * FROM users WHERE created_at > '2026-01-01';

-- 多条件组合
SELECT * FROM users WHERE status = 1 AND created_at > '2026-01-01';
SELECT * FROM users WHERE status = 0 OR status = 2;

-- BETWEEN范围查询
SELECT * FROM orders WHERE total_amount BETWEEN 100 AND 500;

-- IN列表查询
SELECT * FROM orders WHERE status IN (1, 2, 3);

-- LIKE模糊查询
SELECT * FROM users WHERE username LIKE '张%';    -- 以张开头
SELECT * FROM users WHERE username LIKE '%张%';   -- 包含张
SELECT * FROM users WHERE username LIKE '_张%';   -- 第二个字是张

-- NULL判断
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;
```

**排序和分组：**

```sql
-- 排序
SELECT * FROM users ORDER BY created_at DESC;           -- 降序
SELECT * FROM users ORDER BY status ASC, created_at DESC; -- 多字段排序

-- 分组统计
SELECT status, COUNT(*) AS count FROM users GROUP BY status;

-- 分组条件过滤（HAVING）
SELECT 
  status,
  COUNT(*) AS user_count,
  MAX(created_at) AS last_created
FROM users
GROUP BY status
HAVING user_count > 10;

-- GROUP BY + ORDER BY
SELECT 
  DATE(created_at) AS date,
  COUNT(*) AS new_users
FROM users
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

**聚合函数：**

```sql
SELECT 
  COUNT(*) AS total_users,
  COUNT(phone) AS users_with_phone,
  COUNT(DISTINCT status) AS status_types,
  MIN(created_at) AS first_user,
  MAX(created_at) AS last_user,
  AVG(id) AS avg_id,
  SUM(CASE WHEN status = 1 THEN 1 ELSE 0 END) AS active_users
FROM users;
```

### 4.2 INSERT插入

**单行插入：**

```sql
-- 指定列插入
INSERT INTO users (username, email, password_hash, phone)
VALUES ('zhangsan', 'zhangsan@example.com', 'hashed_password', '13800138000');

-- 全列插入（不推荐，列顺序依赖表定义）
INSERT INTO users
VALUES (NULL, 'lisi', 'lisi@example.com', 'hashed_password', '13900139000', 1, NULL, NOW(), NOW());

-- 插入并返回自增ID
INSERT INTO users (username, email, password_hash)
VALUES ('wangwu', 'wangwu@example.com', 'hashed_password');

SELECT LAST_INSERT_ID();
```

**批量插入：**

```sql
-- 批量插入（推荐，性能更好）
INSERT INTO users (username, email, password_hash) VALUES
  ('user1', 'user1@example.com', 'hash1'),
  ('user2', 'user2@example.com', 'hash2'),
  ('user3', 'user3@example.com', 'hash3');

-- 插入...忽略重复（遇到唯一键冲突则跳过）
INSERT IGNORE INTO users (username, email, password_hash)
VALUES ('zhangsan', 'new@example.com', 'hash');

-- 插入...更新（遇到唯一键冲突则更新）
INSERT INTO users (username, email, password_hash, phone)
VALUES ('zhangsan', 'new@example.com', 'hash', '13800138000')
ON DUPLICATE KEY UPDATE 
  email = VALUES(email),
  phone = VALUES(phone);
```

**从查询结果插入：**

```sql
-- 创建归档表
CREATE TABLE users_archive LIKE users;

-- 从原表复制数据
INSERT INTO users_archive
SELECT * FROM users WHERE status = 0;
```

### 4.3 UPDATE更新

```sql
-- 更新单个字段
UPDATE users SET status = 0 WHERE id = 1;

-- 更新多个字段
UPDATE users 
SET 
  phone = '13800138001',
  status = 1
WHERE id = 1;

-- 使用表达式更新
UPDATE products SET price = price * 1.1 WHERE category = 'electronics';

-- 使用CASE更新
UPDATE orders
SET status = CASE
  WHEN status = 0 AND created_at < DATE_SUB(NOW(), INTERVAL 1 DAY) THEN 4
  ELSE status
END
WHERE status = 0;

-- 多表关联更新
UPDATE orders o
JOIN users u ON o.user_id = u.id
SET o.status = 4
WHERE u.status = 0;

-- 安全更新（建议先查询确认）
SELECT * FROM users WHERE status = 0 LIMIT 10;
UPDATE users SET status = 1 WHERE status = 0;
```

### 4.4 DELETE删除

```sql
-- 删除指定行
DELETE FROM users WHERE id = 1;

-- 条件删除
DELETE FROM users WHERE status = 0 AND created_at < '2025-01-01';

-- 限制删除数量
DELETE FROM logs WHERE created_at < '2025-01-01' LIMIT 1000;

-- 多表关联删除
DELETE o, oi
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
WHERE o.status = 4;

-- 安全删除（建议先查询确认）
SELECT * FROM users WHERE status = 0;
DELETE FROM users WHERE status = 0;
```

### 4.5 JOIN连接查询

**数据准备：**

```sql
-- 插入测试数据
INSERT INTO users (id, username, email, password_hash) VALUES
  (1, '张三', 'zhangsan@example.com', 'hash1'),
  (2, '李四', 'lisi@example.com', 'hash2'),
  (3, '王五', 'wangwu@example.com', 'hash3');

INSERT INTO orders (id, order_no, user_id, total_amount, status) VALUES
  (1, 'ORD001', 1, 100.00, 1),
  (2, 'ORD002', 1, 200.00, 2),
  (3, 'ORD003', 2, 150.00, 1),
  (4, 'ORD004', 4, 300.00, 0);  -- user_id=4不存在
```

**INNER JOIN（内连接）：**

```sql
-- 只返回两表都有匹配的行
SELECT 
  u.username,
  o.order_no,
  o.total_amount
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- 结果：张三和李四的订单，王五没有订单不会显示
```

**LEFT JOIN（左连接）：**

```sql
-- 返回左表所有行，右表无匹配则为NULL
SELECT 
  u.username,
  o.order_no,
  o.total_amount
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- 结果：所有用户都会显示，王五的订单字段为NULL
```

**RIGHT JOIN（右连接）：**

```sql
-- 返回右表所有行，左表无匹配则为NULL
SELECT 
  u.username,
  o.order_no,
  o.total_amount
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- 结果：所有订单都会显示，user_id=4的用户名字段为NULL
```

**多表连接：**

```sql
-- 三表连接查询
SELECT 
  u.username,
  o.order_no,
  oi.product_name,
  oi.quantity,
  oi.unit_price
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN order_items oi ON o.id = oi.order_id
WHERE o.status = 1;
```

**自连接：**

```sql
-- 员工表自连接查询上级
SELECT 
  e.name AS employee,
  m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

**子查询：**

```sql
-- WHERE子句中的子查询
SELECT * FROM users
WHERE id IN (SELECT DISTINCT user_id FROM orders WHERE status = 1);

-- FROM子句中的子查询（派生表）
SELECT 
  user_id,
  order_count,
  total_spent
FROM (
  SELECT 
    user_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent
  FROM orders
  GROUP BY user_id
) AS user_stats
WHERE order_count > 1;

-- EXISTS子查询
SELECT * FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o 
  WHERE o.user_id = u.id AND o.status = 1
);
```

---

## 五、索引设计与优化

### 5.1 索引类型

```sql
-- 普通索引
CREATE INDEX idx_username ON users(username);
ALTER TABLE users ADD INDEX idx_phone (phone);

-- 唯一索引
CREATE UNIQUE INDEX uk_email ON users(email);
ALTER TABLE users ADD UNIQUE INDEX uk_phone (phone);

-- 组合索引（最左前缀原则）
CREATE INDEX idx_status_created ON users(status, created_at);

-- 前缀索引（适用于长字符串）
CREATE INDEX idx_email_prefix ON users(email(20));

-- 全文索引（适用于文本搜索）
CREATE FULLTEXT INDEX ft_content ON articles(title, content);
SELECT * FROM articles WHERE MATCH(title, content) AGAINST('MySQL优化');

-- 函数索引（MySQL 8.0+）
CREATE INDEX idx_created_date ON users((DATE(created_at)));
```

### 5.2 索引设计原则

```sql
-- ✅ 好的索引设计示例

-- 1. 选择区分度高的列
SELECT COUNT(DISTINCT status) / COUNT(*) FROM users;  -- 区分度低，不适合单独索引
SELECT COUNT(DISTINCT email) / COUNT(*) FROM users;   -- 区分度高，适合索引

-- 2. 组合索引遵循最左前缀原则
-- 索引: idx_status_created (status, created_at)
SELECT * FROM users WHERE status = 1;                    -- ✅ 使用索引
SELECT * FROM users WHERE status = 1 AND created_at > '2026-01-01';  -- ✅ 使用索引
SELECT * FROM users WHERE created_at > '2026-01-01';     -- ❌ 不使用索引

-- 3. 覆盖索引（避免回表）
CREATE INDEX idx_user_order ON orders(user_id, status, total_amount);
SELECT user_id, status, total_amount FROM orders WHERE user_id = 1;  -- ✅ 覆盖索引

-- 4. 避免在索引列上使用函数
-- ❌ 不会使用索引
SELECT * FROM users WHERE DATE(created_at) = '2026-01-01';
-- ✅ 使用索引
SELECT * FROM users WHERE created_at >= '2026-01-01' AND created_at < '2026-01-02';

-- 5. 避免隐式类型转换
-- ❌ 字符串列使用数字查询，不会使用索引
SELECT * FROM users WHERE phone = 13800138000;
-- ✅ 使用字符串查询
SELECT * FROM users WHERE phone = '13800138000';
```

### 5.3 索引维护

```sql
-- 查看表索引
SHOW INDEX FROM users;

-- 分析索引使用情况
SELECT 
  TABLE_NAME,
  INDEX_NAME,
  CARDINALITY,
  SEQ_IN_INDEX
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'mydb' AND TABLE_NAME = 'users';

-- 强制使用/忽略索引
SELECT * FROM users FORCE INDEX(idx_status) WHERE status = 1;
SELECT * FROM users IGNORE INDEX(idx_status) WHERE status = 1;

-- 分析表（更新统计信息）
ANALYZE TABLE users;

-- 优化表（重建表，整理碎片）
OPTIMIZE TABLE users;

-- 检查表
CHECK TABLE users;
```

---

## 六、事务与锁

### 6.1 事务基础

```sql
-- 开启事务
START TRANSACTION;
-- 或
BEGIN;

-- 提交事务
COMMIT;

-- 回滚事务
ROLLBACK;

-- 设置保存点
SAVEPOINT sp1;
ROLLBACK TO SAVEPOINT sp1;
RELEASE SAVEPOINT sp1;
```

### 6.2 事务示例：银行转账

```sql
-- 创建账户表
CREATE TABLE accounts (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  balance DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  INDEX idx_name (name)
) ENGINE=InnoDB;

INSERT INTO accounts (name, balance) VALUES
  ('张三', 1000.00),
  ('李四', 500.00);

-- 转账事务
START TRANSACTION;

-- 检查余额是否充足
SELECT balance FROM accounts WHERE name = '张三' FOR UPDATE;

-- 扣减张三账户
UPDATE accounts SET balance = balance - 200 WHERE name = '张三';

-- 增加李四账户
UPDATE accounts SET balance = balance + 200 WHERE name = '李四';

-- 确认无误后提交
COMMIT;

-- 如果出错则回滚
-- ROLLBACK;
```

### 6.3 隔离级别

```sql
-- 查看当前隔离级别
SELECT @@transaction_isolation;

-- 查看全局隔离级别
SELECT @@global.transaction_isolation;

-- 设置会话隔离级别
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 设置全局隔离级别
SET GLOBAL TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

**隔离级别对比：**

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 性能 |
|---------|------|-----------|------|------|
| READ UNCOMMITTED | ❌ 可能 | ❌ 可能 | ❌ 可能 | 最高 |
| READ COMMITTED | ✅ 避免 | ❌ 可能 | ❌ 可能 | 较高 |
| REPEATABLE READ（默认） | ✅ 避免 | ✅ 避免 | ⚠️ 可能 | 中等 |
| SERIALIZABLE | ✅ 避免 | ✅ 避免 | ✅ 避免 | 最低 |

### 6.4 锁机制

**行级锁：**

```sql
-- 共享锁（S锁）- 允许其他事务读，不允许写
SELECT * FROM users WHERE id = 1 LOCK IN SHARE MODE;
-- MySQL 9.x 推荐写法
SELECT * FROM users WHERE id = 1 FOR SHARE;

-- 排他锁（X锁）- 不允许其他事务读写
SELECT * FROM users WHERE id = 1 FOR UPDATE;

-- NOWAIT - 如果被锁定则立即返回错误
SELECT * FROM users WHERE id = 1 FOR UPDATE NOWAIT;

-- SKIP LOCKED - 跳过被锁定的行
SELECT * FROM orders WHERE status = 0 FOR UPDATE SKIP LOCKED;
```

**表级锁：**

```sql
-- 读锁（允许读，不允许写）
LOCK TABLES users READ;

-- 写锁（不允许其他事务读写）
LOCK TABLES users WRITE;

-- 解锁
UNLOCK TABLES;
```

**乐观锁实现：**

```sql
-- 使用版本号实现乐观锁
ALTER TABLE products ADD COLUMN version INT DEFAULT 1;

-- 更新时检查版本
UPDATE products 
SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = 5;

-- 检查影响行数
SELECT ROW_COUNT();
```

### 6.5 死锁处理

```sql
-- 查看死锁信息
SHOW ENGINE INNODB STATUS;

-- 查看当前锁等待
SELECT * FROM information_schema.INNODB_LOCK_WAITS;

-- 查看当前锁
SELECT * FROM performance_schema.data_locks;

-- 设置锁等待超时（秒）
SET innodb_lock_wait_timeout = 50;

-- 死锁自动检测（默认开启）
SET GLOBAL innodb_deadlock_detect = ON;
```

**避免死锁的建议：**

1. 按固定顺序访问表和行
2. 大事务拆分为小事务
3. 尽量使用索引访问数据，避免全表扫描
4. 合理设计索引，减少锁竞争
5. 降低隔离级别（如使用READ COMMITTED）

---

## 七、性能优化

### 7.1 EXPLAIN执行计划分析

```sql
-- 查看执行计划
EXPLAIN SELECT * FROM users WHERE status = 1;

-- 查看完整执行计划（JSON格式）
EXPLAIN FORMAT=JSON SELECT * FROM users WHERE status = 1;

-- 实际执行分析（MySQL 8.0.18+）
EXPLAIN ANALYZE SELECT * FROM users WHERE status = 1;
```

**EXPLAIN关键字段解读：**

```sql
EXPLAIN SELECT u.*, o.order_no 
FROM users u 
LEFT JOIN orders o ON u.id = o.user_id 
WHERE u.status = 1;

/*
+----+-------------+-------+------------+------+---------------+------+---------+------+------+----------+-------------+
| id | select_type | table | partitions | type | possible_keys | key  | key_len | ref  | rows | filtered | Extra       |
+----+-------------+-------+------------+------+---------------+------+---------+------+------+----------+-------------+
|  1 | SIMPLE      | u     | NULL       | ref  | idx_status    | idx_status | 1   | const|   10  |   100.00 | Using index |
|  1 | SIMPLE      | o     | NULL       | ref  | idx_user_id   | idx_user_id| 9   | mydb.u.id | 2 | 100.00 | NULL        |
+----+-------------+-------+------------+------+---------------+------+---------+------+------+----------+-------------+
*/
```

| 字段 | 说明 | 重点关注值 |
|------|------|-----------|
| **type** | 访问类型 | system > const > eq_ref > ref > range > index > ALL（避免ALL） |
| **key** | 实际使用的索引 | 是否使用了预期索引 |
| **rows** | 预估扫描行数 | 越小越好 |
| **filtered** | 过滤百分比 | 越高越好 |
| **Extra** | 额外信息 | Using index（好）、Using filesort（需优化）、Using temporary（需优化） |

**type类型详解：**

```sql
-- system/const：主键或唯一索引查询
EXPLAIN SELECT * FROM users WHERE id = 1;

-- eq_ref：JOIN时使用主键或唯一索引
EXPLAIN SELECT * FROM orders o JOIN users u ON o.user_id = u.id;

-- ref：非唯一索引查询
EXPLAIN SELECT * FROM users WHERE status = 1;

-- range：范围查询
EXPLAIN SELECT * FROM users WHERE id BETWEEN 1 AND 100;

-- index：全索引扫描
EXPLAIN SELECT id FROM users;

-- ALL：全表扫描（需要优化）
EXPLAIN SELECT * FROM users WHERE YEAR(created_at) = 2026;
```

### 7.2 慢查询分析

**开启慢查询日志：**

```sql
-- 查看慢查询配置
SHOW VARIABLES LIKE '%slow_query%';
SHOW VARIABLES LIKE 'long_query_time';

-- 动态开启慢查询日志
SET GLOBAL slow_query_log = ON;
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';
SET GLOBAL long_query_time = 1;  -- 超过1秒记录

-- 记录全表扫描的SQL
SET GLOBAL log_queries_not_using_indexes = ON;
```

**分析慢查询日志：**

```bash
# 使用mysqldumpslow分析
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log

# 参数说明
# -s t: 按查询时间排序
# -t 10: 显示前10条
# -s c: 按查询次数排序
# -s l: 按锁定时间排序
# -s r: 按返回记录数排序
```

**使用Performance Schema分析：**

```sql
-- 查看SQL执行统计
SELECT 
  DIGEST_TEXT,
  COUNT_STAR,
  AVG_TIMER_WAIT/1000000000 AS avg_time_ms,
  SUM_ROWS_EXAMINED,
  SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY AVG_TIMER_WAIT DESC
LIMIT 10;
```

### 7.3 查询优化示例

**优化案例1：避免SELECT ***

```sql
-- ❌ 不推荐：查询所有列
SELECT * FROM users WHERE id = 1;

-- ✅ 推荐：只查询需要的列
SELECT id, username, email FROM users WHERE id = 1;
```

**优化案例2：优化分页查询**

```sql
-- ❌ 大偏移量分页性能差
SELECT * FROM orders ORDER BY id LIMIT 1000000, 20;

-- ✅ 使用子查询优化
SELECT * FROM orders o
JOIN (SELECT id FROM orders ORDER BY id LIMIT 1000000, 20) t
ON o.id = t.id;

-- ✅ 使用WHERE条件优化（适合连续ID）
SELECT * FROM orders WHERE id > 1000000 ORDER BY id LIMIT 20;
```

**优化案例3：优化OR条件**

```sql
-- ❌ OR可能导致索引失效
SELECT * FROM users WHERE username = '张三' OR email = 'test@example.com';

-- ✅ 使用UNION ALL
SELECT * FROM users WHERE username = '张三'
UNION ALL
SELECT * FROM users WHERE email = 'test@example.com';
```

**优化案例4：优化COUNT查询**

```sql
-- ❌ COUNT(*) 需要全表扫描
SELECT COUNT(*) FROM users;

-- ✅ 使用覆盖索引
SELECT COUNT(*) FROM users USE INDEX(PRIMARY);

-- ✅ 估算值（大表）
EXPLAIN SELECT * FROM users;
-- 查看 rows 字段
```

**优化案例5：批量操作优化**

```sql
-- ❌ 循环单条插入
INSERT INTO logs (message) VALUES ('log1');
INSERT INTO logs (message) VALUES ('log2');
-- ...

-- ✅ 批量插入
INSERT INTO logs (message) VALUES ('log1'), ('log2'), ('log3');

-- ✅ 使用LOAD DATA批量导入
LOAD DATA INFILE '/tmp/data.csv' 
INTO TABLE users 
FIELDS TERMINATED BY ',' 
LINES TERMINATED BY '\n'
(username, email, password_hash);
```

### 7.4 表结构优化

```sql
-- 选择合适的数据类型
-- ❌ 过大的类型浪费空间
CREATE TABLE bad_example (
  id BIGINT,                    -- 如果数据量小，INT足够
  status INT,                   -- 状态值，TINYINT足够
  content TEXT,                 -- 短文本，VARCHAR足够
  created_at DATETIME(6)        -- 不需要微秒精度
);

-- ✅ 合适的类型
CREATE TABLE good_example (
  id INT UNSIGNED AUTO_INCREMENT,
  status TINYINT UNSIGNED,
  content VARCHAR(500),
  created_at TIMESTAMP
);

-- 垂直拆分（大表拆分）
-- 原表包含基本信息和详细信息
CREATE TABLE users_basic (
  id INT PRIMARY KEY,
  username VARCHAR(50),
  email VARCHAR(100)
);

CREATE TABLE users_detail (
  user_id INT PRIMARY KEY,
  avatar VARCHAR(255),
  bio TEXT,
  settings JSON
);

-- 水平拆分（分表）
-- 按时间分表
CREATE TABLE orders_202601 LIKE orders;
CREATE TABLE orders_202602 LIKE orders;
```

---

## 八、核心内容速查

### 8.1 SQL基础

| 内容 | 说明 |
|------|------|
| SELECT | 查询数据 |
| INSERT | 插入数据 |
| UPDATE | 更新数据 |
| DELETE | 删除数据 |
| WHERE | 条件过滤 |
| ORDER BY | 排序 |
| GROUP BY | 分组 |
| JOIN | 表连接 |

### 8.2 数据类型

| 类型 | 说明 |
|------|------|
| INT | 整数类型 |
| VARCHAR | 可变长字符串 |
| TEXT | 长文本 |
| DECIMAL | 精确小数 |
| DATE | 日期 |
| DATETIME | 日期时间 |
| TIMESTAMP | 时间戳 |
| JSON | JSON数据 |

### 8.3 约束

| 约束 | 说明 |
|------|------|
| PRIMARY KEY | 主键 |
| FOREIGN KEY | 外键 |
| UNIQUE | 唯一约束 |
| NOT NULL | 非空约束 |
| DEFAULT | 默认值 |
| CHECK | 检查约束 |

### 8.4 索引

| 类型 | 说明 |
|------|------|
| 普通索引 | INDEX |
| 唯一索引 | UNIQUE INDEX |
| 主键索引 | PRIMARY KEY |
| 全文索引 | FULLTEXT |
| 组合索引 | 多列索引 |

### 8.5 事务

| 内容 | 说明 |
|------|------|
| ACID | 原子性、一致性、隔离性、持久性 |
| 隔离级别 | 读未提交、读已提交、可重复读、串行化 |
| 锁机制 | 行锁、表锁、乐观锁、悲观锁 |
| 死锁 | 死锁检测、避免 |

### 8.6 性能优化

| 内容 | 说明 |
|------|------|
| 查询优化 | EXPLAIN分析 |
| 索引优化 | 索引设计原则 |
| 表结构优化 | 字段类型选择 |
| 缓存优化 | 查询缓存 |
| 分区表 | 大表分区 |

---

## 九、学习路径

```
SQL基础 → 数据类型和约束 → 索引 → 事务 → 性能优化 → 实战项目
```

### 9.1 SQL基础

**学习内容**：
- 基本查询语句
- 数据操作语句
- 表连接查询
- 子查询

**实践项目**：实现数据CRUD操作

### 9.2 数据类型和约束

**学习内容**：
- 数据类型选择
- 约束定义
- 表设计

**实践项目**：设计用户表和订单表

### 9.3 索引

**学习内容**：
- 索引类型
- 索引设计原则
- 索引优化

**实践项目**：优化查询性能

### 9.4 事务

**学习内容**：
- 事务特性
- 隔离级别
- 锁机制

**实践项目**：实现转账事务

### 9.5 性能优化

**学习内容**：
- 查询分析
- 索引优化
- 表结构优化

**实践项目**：优化慢查询

---

## 十、学习资源

- [MySQL官网](https://www.mysql.com/)
- [MySQL官方文档](https://dev.mysql.com/doc/)
- [MySQL教程 - 菜鸟教程](https://www.runoob.com/mysql/)
- [高性能MySQL](https://book.douban.com/subject/23008813/)
- [MySQL技术内幕：InnoDB存储引擎](https://book.douban.com/subject/24708143/)

---

## 十一、常用命令速查

```sql
-- 连接数据库
mysql -h localhost -u root -p -P 3306

-- 查看状态
STATUS;
SHOW PROCESSLIST;
SHOW GLOBAL STATUS;
SHOW GLOBAL VARIABLES;

-- 数据库操作
SHOW DATABASES;
USE database_name;
SHOW TABLES;
DESC table_name;

-- 用户管理
CREATE USER 'user'@'host' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON db.* TO 'user'@'host';
FLUSH PRIVILEGES;
DROP USER 'user'@'host';

-- 备份恢复
mysqldump -u root -p database > backup.sql
mysql -u root -p database < backup.sql

-- 导入导出
SELECT * INTO OUTFILE '/tmp/data.csv'
FIELDS TERMINATED BY ','
FROM users;

LOAD DATA INFILE '/tmp/data.csv'
INTO TABLE users
FIELDS TERMINATED BY ',';
```

---

> **文档信息**
> - **更新时间**：2026-04-29
> - **文档版本**：v2.0
> - **维护者**：互联网开发科技树项目组
> - **参考文档**：[MySQL 9.7 Reference Manual](https://dev.mysql.com/doc/refman/9.7/en/)

---

[← 上一篇](01-数据库设计.md) | [返回目录](../README.md) | [下一篇 →](03-PostgreSQL数据库.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
