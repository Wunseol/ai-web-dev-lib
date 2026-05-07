# MySQL数据库

> **MySQL数据库**：全球最流行的开源关系型数据库，AI应用数据存储的首选。

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[MySQL官方文档](https://dev.mysql.com/doc/)

---

## 一、是什么

MySQL是一个开源的关系型数据库管理系统（RDBMS），由Oracle公司开发和维护。它是全球最流行的数据库之一，广泛应用于Web应用、企业系统和AI应用的数据存储。

### 核心特点

| 特点 | 说明 |
|------|------|
| 开源免费 | 社区版完全免费，企业版提供更多功能 |
| 高性能 | 优化的存储引擎，支持高并发访问 |
| 跨平台 | 支持Windows、Linux、macOS |
| 易于使用 | SQL语法标准，学习成本低 |
| 生态丰富 | 大量工具和框架支持 |

### 适用场景

- Web应用数据存储
- AI应用特征数据存储
- 用户数据和配置管理
- 日志和审计数据存储
- 中小型数据仓库

---

## 二、安装部署

### Windows安装

1. **下载安装包**

访问 [MySQL官网](https://dev.mysql.com/downloads/mysql/) 下载Windows安装包。

2. **安装步骤**

```powershell
# 使用Chocolatey安装（推荐）
choco install mysql -y

# 或下载MSI安装包手动安装
```

3. **配置环境变量**

将MySQL的bin目录添加到系统PATH：
```
C:\Program Files\MySQL\MySQL Server 8.0\bin
```

### Linux安装

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install mysql-server -y

# CentOS/RHEL
sudo yum install mysql-server -y

# 启动服务
sudo systemctl start mysql
sudo systemctl enable mysql

# 安全配置
sudo mysql_secure_installation
```

### Docker部署

```bash
# 拉取镜像
docker pull mysql:8.0

# 运行容器
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -v mysql_data:/var/lib/mysql \
  mysql:8.0
```

---

## 三、基础操作

### 连接数据库

```bash
# 命令行连接
mysql -u root -p

# 指定主机和端口
mysql -h 127.0.0.1 -P 3306 -u root -p

# 使用配置文件连接
mysql --defaults-file=/etc/mysql/my.cnf
```

### 数据库操作

```sql
-- 创建数据库
CREATE DATABASE ai_app DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 查看数据库
SHOW DATABASES;

-- 使用数据库
USE ai_app;

-- 删除数据库
DROP DATABASE IF EXISTS ai_app;
```

### 表操作

```sql
-- 创建表
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 查看表结构
DESCRIBE users;

-- 修改表
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- 删除表
DROP TABLE IF EXISTS users;
```

### 数据操作

```sql
-- 插入数据
INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com');

-- 批量插入
INSERT INTO users (username, email) VALUES 
    ('bob', 'bob@example.com'),
    ('charlie', 'charlie@example.com');

-- 查询数据
SELECT * FROM users WHERE username = 'alice';

-- 更新数据
UPDATE users SET email = 'new_email@example.com' WHERE id = 1;

-- 删除数据
DELETE FROM users WHERE id = 1;
```

---

## 四、Python连接MySQL

### 使用mysql-connector-python

```bash
pip install mysql-connector-python
```

```python
import mysql.connector

config = {
    'host': 'localhost',
    'user': 'root',
    'password': 'your_password',
    'database': 'ai_app'
}

conn = mysql.connector.connect(**config)
cursor = conn.cursor(dictionary=True)

cursor.execute("SELECT * FROM users")
users = cursor.fetchall()

for user in users:
    print(user['username'], user['email'])

cursor.close()
conn.close()
```

### 使用SQLAlchemy

```bash
pip install sqlalchemy pymysql
```

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "mysql+pymysql://root:password@localhost/ai_app"

engine = create_engine(DATABASE_URL, echo=True)
SessionLocal = sessionmaker(bind=engine)
Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    
    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True)
    email = Column(String(100))

Base.metadata.create_all(engine)

session = SessionLocal()
user = User(username='alice', email='alice@example.com')
session.add(user)
session.commit()
```

### 使用FastAPI集成

```python
from fastapi import FastAPI, Depends
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session

DATABASE_URL = "mysql+pymysql://root:password@localhost/ai_app"

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)

app = FastAPI()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users/")
def read_users(db: Session = Depends(get_db)):
    return db.execute("SELECT * FROM users").fetchall()
```

---

## 五、性能优化

### 索引优化

```sql
-- 创建索引
CREATE INDEX idx_username ON users(username);

-- 复合索引
CREATE INDEX idx_user_email ON users(username, email);

-- 查看索引
SHOW INDEX FROM users;

-- 分析查询
EXPLAIN SELECT * FROM users WHERE username = 'alice';
```

### 查询优化

```sql
-- 避免SELECT *
SELECT id, username FROM users LIMIT 10;

-- 使用LIMIT分页
SELECT * FROM users ORDER BY id LIMIT 0, 10;

-- 使用JOIN代替子查询
SELECT u.username, o.order_id 
FROM users u 
JOIN orders o ON u.id = o.user_id;
```

### 配置优化

```ini
# my.cnf 配置文件

[mysqld]
# 缓冲池大小（建议为物理内存的70-80%）
innodb_buffer_pool_size = 1G

# 日志文件大小
innodb_log_file_size = 256M

# 连接数
max_connections = 200

# 查询缓存
query_cache_size = 64M
```

---

## 六、备份与恢复

### mysqldump备份

```bash
# 备份单个数据库
mysqldump -u root -p ai_app > ai_app_backup.sql

# 备份所有数据库
mysqldump -u root -p --all-databases > all_backup.sql

# 备份表结构
mysqldump -u root -p --no-data ai_app > schema.sql
```

### 恢复数据

```bash
# 恢复数据库
mysql -u root -p ai_app < ai_app_backup.sql

# 恢复到新数据库
mysql -u root -p -e "CREATE DATABASE ai_app_new"
mysql -u root -p ai_app_new < ai_app_backup.sql
```

---

## 七、与AI应用集成

### 存储AI特征数据

```sql
CREATE TABLE user_features (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    feature_vector JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 插入特征向量
INSERT INTO user_features (user_id, feature_vector) 
VALUES (1, '[0.1, 0.2, 0.3, 0.4, 0.5]');
```

### 存储对话历史

```sql
CREATE TABLE chat_history (
    id INT AUTO_INCREMENT PRIMARY KEY,
    session_id VARCHAR(50) NOT NULL,
    role ENUM('user', 'assistant') NOT NULL,
    content TEXT NOT NULL,
    tokens INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_session (session_id)
);
```

### 存储向量嵌入（配合向量数据库）

```sql
-- MySQL 8.0+ 支持JSON类型存储向量
CREATE TABLE document_embeddings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    doc_id VARCHAR(50) NOT NULL,
    embedding JSON NOT NULL,
    metadata JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 八、常用工具

| 工具 | 说明 |
|------|------|
| MySQL Workbench | 官方GUI工具 |
| phpMyAdmin | Web管理界面 |
| DBeaver | 通用数据库工具 |
| Navicat | 商业数据库工具 |
| DataGrip | JetBrains数据库IDE |

---

## 九、常见问题

| 问题 | 解决方案 |
|------|----------|
| 连接超时 | 检查防火墙、增加wait_timeout |
| 中文乱码 | 设置charset=utf8mb4 |
| 内存不足 | 调整innodb_buffer_pool_size |
| 慢查询 | 添加索引、优化SQL |

---

## 十、学习资源

- [MySQL官方文档](https://dev.mysql.com/doc/)
- [MySQL教程 - 菜鸟教程](https://www.runoob.com/mysql/mysql-tutorial.html)
- [SQLAlchemy文档](https://docs.sqlalchemy.org/)
