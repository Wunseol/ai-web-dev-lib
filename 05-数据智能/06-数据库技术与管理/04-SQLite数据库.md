# SQLite数据库

> **轻量级嵌入式关系型数据库**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[SQLite官网](https://www.sqlite.org/) | [SQLite文档](https://www.sqlite.org/docs.html)

SQLite是世界上部署最广泛的数据库引擎，无需服务器、零配置、自包含。

---

## 一、是什么

SQLite是一个进程内的轻量级数据库引擎，实现了自给自足的、无服务器的、零配置的、事务性的SQL数据库引擎。

### 核心特点

| 特点 | 说明 |
|------|------|
| 零配置 | 无需安装、无需设置 |
| 无服务器 | 直接读写磁盘文件 |
| 自包含 | 单一文件存储整个数据库 |
| 跨平台 | 支持所有主流操作系统 |
| 单文件 | 整个数据库存储在一个文件中 |
| 可靠性 | 支持ACID事务 |

### 版本信息

> ⚠️ **时效性说明**（2026-04）

| 版本 | 发布日期 | 状态 |
|------|----------|------|
| 3.49.1 | 2026-02 | 当前稳定版 |
| 3.49.x | 2026 | 最新版本 |
| 3.45.x | 2024 | 长期支持 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 移动应用 | iOS、Android内置支持 |
| 桌面应用 | 本地数据存储 |
| 嵌入式设备 | IoT设备、智能硬件 |
| 原型开发 | 快速原型验证 |
| 测试环境 | 单元测试、集成测试 |
| 小型网站 | 低流量网站后端 |

---

## 二、安装与配置

### 2.1 Windows安装

**方式一：下载预编译二进制文件**

1. 访问 [SQLite下载页面](https://www.sqlite.org/download.html)
2. 下载 `sqlite-tools-win32-*.zip`
3. 解压到目标目录（如 `C:\sqlite`）
4. 添加到系统环境变量PATH

```powershell
# 验证安装
sqlite3 --version
# 输出: 3.49.1 2026-02-XX ...

# 进入SQLite命令行
sqlite3
```

**方式二：使用包管理器**

```powershell
# 使用Scoop
scoop install sqlite

# 使用Chocolatey
choco install sqlite

# 验证安装
sqlite3 --version
```

### 2.2 macOS安装

```bash
# 使用Homebrew
brew install sqlite

# 验证安装
sqlite3 --version

# macOS通常已内置SQLite
# 查看内置版本
/usr/bin/sqlite3 --version
```

### 2.3 Linux安装

**Ubuntu/Debian：**

```bash
# 安装SQLite
sudo apt update
sudo apt install sqlite3 -y

# 安装开发库（如需编程接口）
sudo apt install libsqlite3-dev -y

# 验证安装
sqlite3 --version
```

**CentOS/RHEL：**

```bash
# 安装SQLite
sudo dnf install sqlite -y

# 安装开发库
sudo dnf install sqlite-devel -y

# 验证安装
sqlite3 --version
```

### 2.4 验证安装

```bash
# 查看版本
sqlite3 --version

# 查看帮助
sqlite3 --help

# 创建测试数据库
sqlite3 test.db "SELECT sqlite_version();"
```

---

## 三、命令行工具

### 3.1 基本使用

```bash
# 创建/打开数据库文件
sqlite3 mydb.db

# 打开数据库并执行SQL
sqlite3 mydb.db "SELECT * FROM users;"

# 从文件执行SQL脚本
sqlite3 mydb.db < script.sql

# 导出数据库为SQL
sqlite3 mydb.db .dump > backup.sql

# 导入SQL文件
sqlite3 new.db < backup.sql
```

### 3.2 交互式命令

```bash
$ sqlite3 mydb.db
SQLite version 3.49.1
Enter ".help" for usage hints.
sqlite> 
```

**常用元命令：**

| 命令 | 说明 |
|------|------|
| `.help` | 显示帮助信息 |
| `.tables` | 列出所有表 |
| `.schema [表名]` | 显示表结构 |
| `.databases` | 列出所有数据库 |
| `.indices [表名]` | 显示索引 |
| `.mode csv/json/column` | 设置输出格式 |
| `.headers on/off` | 显示/隐藏列名 |
| `.output 文件名` | 输出到文件 |
| `.read 文件名` | 执行SQL文件 |
| `.dump` | 导出数据库 |
| `.quit` | 退出 |
| `.exit` | 退出 |

### 3.3 输出格式设置

```bash
# 列模式（推荐）
sqlite> .mode column
sqlite> .headers on
sqlite> SELECT * FROM users;

# CSV格式
sqlite> .mode csv
sqlite> .output users.csv
sqlite> SELECT * FROM users;

# JSON格式
sqlite> .mode json
sqlite> SELECT * FROM users;

# 列表模式（默认）
sqlite> .mode list
sqlite> SELECT * FROM users;
```

---

## 四、数据库和表操作

### 4.1 数据库操作

```sql
-- SQLite自动创建数据库文件
-- 连接时如果文件不存在会自动创建
sqlite3 myapp.db

-- 附加其他数据库
ATTACH DATABASE 'other.db' AS other;

-- 分离数据库
DETACH DATABASE other;

-- 查看当前数据库
.database

-- 数据库文件位置
-- 默认存储在当前目录，可指定路径
sqlite3 /path/to/database.db
```

### 4.2 创建表

```sql
-- 创建用户表
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    phone TEXT,
    status INTEGER DEFAULT 1,
    avatar TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 创建订单表
CREATE TABLE orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    order_no TEXT NOT NULL UNIQUE,
    user_id INTEGER NOT NULL,
    total_amount REAL NOT NULL DEFAULT 0,
    status INTEGER DEFAULT 0,
    payment_time DATETIME,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 创建带全文搜索的表
CREATE TABLE articles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT,
    author TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
```

### 4.3 表结构操作

```sql
-- 查看表结构
.schema users

-- 查看所有表
.tables

-- 添加列
ALTER TABLE users ADD COLUMN nickname TEXT;

-- 重命名表
ALTER TABLE users RENAME TO members;

-- 删除列（SQLite 3.35.0+）
ALTER TABLE users DROP COLUMN avatar;

-- 重命名列（SQLite 3.25.0+）
ALTER TABLE users RENAME COLUMN phone TO phone_number;

-- 删除表
DROP TABLE IF EXISTS users;

-- 清空表（SQLite不支持TRUNCATE）
DELETE FROM users;
-- 重置自增ID
DELETE FROM sqlite_sequence WHERE name='users';
```

---

## 五、SQL语法详解

### 5.1 SELECT查询

```sql
-- 基本查询
SELECT * FROM users;

SELECT id, username, email FROM users;

-- 条件查询
SELECT * FROM users WHERE status = 1;

SELECT * FROM users WHERE created_at > '2026-01-01';

-- 模糊查询
SELECT * FROM users WHERE username LIKE '张%';

SELECT * FROM users WHERE email LIKE '%@gmail.com';

-- 排序和分页
SELECT * FROM users ORDER BY created_at DESC;

SELECT * FROM users LIMIT 10;

SELECT * FROM users LIMIT 10 OFFSET 20;

-- 聚合函数
SELECT COUNT(*) AS total FROM users;

SELECT status, COUNT(*) AS count FROM users GROUP BY status;

SELECT 
    status,
    COUNT(*) AS count,
    MAX(created_at) AS last_created
FROM users
GROUP BY status
HAVING count > 5;
```

### 5.2 INSERT插入

```sql
-- 单行插入
INSERT INTO users (username, email, password_hash)
VALUES ('zhangsan', 'zhangsan@example.com', 'hashed_password');

-- 批量插入
INSERT INTO users (username, email, password_hash) VALUES
    ('user1', 'user1@example.com', 'hash1'),
    ('user2', 'user2@example.com', 'hash2'),
    ('user3', 'user3@example.com', 'hash3');

-- 插入或忽略（遇到唯一约束冲突则跳过）
INSERT OR IGNORE INTO users (username, email, password_hash)
VALUES ('zhangsan', 'new@example.com', 'hash');

-- 插入或替换（遇到唯一约束冲突则替换）
INSERT OR REPLACE INTO users (id, username, email, password_hash)
VALUES (1, 'zhangsan', 'new@example.com', 'new_hash');

-- 从查询结果插入
INSERT INTO users_archive
SELECT * FROM users WHERE status = 0;
```

### 5.3 UPDATE更新

```sql
-- 基本更新
UPDATE users SET status = 0 WHERE id = 1;

-- 多字段更新
UPDATE users 
SET phone = '13800138000', status = 1
WHERE id = 1;

-- 使用表达式
UPDATE products SET price = price * 1.1 WHERE category = 'electronics';

-- 条件更新
UPDATE orders
SET status = 4
WHERE status = 0 AND created_at < datetime('now', '-1 day');
```

### 5.4 DELETE删除

```sql
-- 删除指定行
DELETE FROM users WHERE id = 1;

-- 条件删除
DELETE FROM users WHERE status = 0;

-- 删除所有数据
DELETE FROM users;

-- 重置自增ID
DELETE FROM sqlite_sequence WHERE name='users';
```

### 5.5 JOIN连接

```sql
-- INNER JOIN
SELECT u.username, o.order_no, o.total_amount
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN
SELECT u.username, o.order_no
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- 多表连接
SELECT u.username, o.order_no, oi.product_name
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN order_items oi ON o.id = oi.order_id;
```

---

## 六、事务处理

### 6.1 基本事务

```sql
-- 开始事务
BEGIN TRANSACTION;

-- 或简写
BEGIN;

-- 提交事务
COMMIT;

-- 回滚事务
ROLLBACK;
```

### 6.2 事务示例

```sql
-- 银行转账示例
BEGIN TRANSACTION;

-- 检查余额
SELECT balance FROM accounts WHERE id = 1;

-- 扣款
UPDATE accounts SET balance = balance - 100 WHERE id = 1;

-- 存款
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- 确认无误后提交
COMMIT;

-- 如果出错则回滚
-- ROLLBACK;
```

### 6.3 保存点

```sql
BEGIN TRANSACTION;

INSERT INTO orders (user_id, total_amount) VALUES (1, 100);

-- 创建保存点
SAVEPOINT sp1;

INSERT INTO order_items (order_id, product_name, quantity) VALUES (1, 'Product A', 2);

-- 回滚到保存点
ROLLBACK TO SAVEPOINT sp1;

-- 释放保存点
RELEASE SAVEPOINT sp1;

COMMIT;
```

---

## 七、全文搜索（FTS5）

### 7.1 创建全文搜索表

```sql
-- 创建FTS5虚拟表
CREATE VIRTUAL TABLE articles_fts USING fts5(
    title,
    content,
    author,
    tokenize='unicode61'
);

-- 插入数据
INSERT INTO articles_fts (title, content, author) VALUES
    ('SQLite入门教程', 'SQLite是一个轻量级的嵌入式数据库...', '张三'),
    ('数据库优化指南', '数据库性能优化是开发中的重要环节...', '李四'),
    ('SQLite高级特性', 'SQLite支持全文搜索、JSON等高级特性...', '王五');

-- 基本搜索
SELECT * FROM articles_fts WHERE articles_fts MATCH 'SQLite';

-- 多词搜索（AND）
SELECT * FROM articles_fts WHERE articles_fts MATCH 'SQLite AND 数据库';

-- 多词搜索（OR）
SELECT * FROM articles_fts WHERE articles_fts MATCH 'SQLite OR MySQL';

-- 排除词搜索
SELECT * FROM articles_fts WHERE articles_fts MATCH '数据库 NOT MySQL';

-- 前缀搜索
SELECT * FROM articles_fts WHERE articles_fts MATCH '数据*';

-- 指定列搜索
SELECT * FROM articles_fts WHERE articles_fts MATCH 'title:SQLite';

-- 高亮显示
SELECT 
    title,
    highlight(articles_fts, 1, '<mark>', '</mark>') AS highlighted_content
FROM articles_fts
WHERE articles_fts MATCH 'SQLite';

-- 排序（按相关性）
SELECT * FROM articles_fts 
WHERE articles_fts MATCH 'SQLite'
ORDER BY rank;

-- 删除数据
DELETE FROM articles_fts WHERE title = 'SQLite入门教程';

-- 更新数据
UPDATE articles_fts SET content = '新内容...' WHERE title = 'SQLite入门教程';
```

### 7.2 中文全文搜索

```sql
-- 使用simple分词器（适合中文）
CREATE VIRTUAL TABLE chinese_docs USING fts5(
    content,
    tokenize='simple'
);

-- 使用jieba分词（需要扩展）
-- 先安装sqlite-jieba扩展
.load ./sqlite_jieba

CREATE VIRTUAL TABLE chinese_docs USING fts5(
    content,
    tokenize='jieba'
);
```

---

## 八、语言集成

### 8.1 Node.js集成

**使用better-sqlite3（推荐）：**

```bash
# 安装
npm install better-sqlite3
```

```javascript
const Database = require('better-sqlite3');

// 打开数据库
const db = new Database('myapp.db');

// 创建表
db.exec(`
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT NOT NULL UNIQUE,
        email TEXT NOT NULL
    )
`);

// 插入数据
const insert = db.prepare('INSERT INTO users (username, email) VALUES (?, ?)');
insert.run('zhangsan', 'zhangsan@example.com');

// 批量插入
const insertMany = db.transaction((users) => {
    for (const user of users) {
        insert.run(user.username, user.email);
    }
});

insertMany([
    { username: 'user1', email: 'user1@example.com' },
    { username: 'user2', email: 'user2@example.com' }
]);

// 查询单条
const row = db.prepare('SELECT * FROM users WHERE id = ?').get(1);
console.log(row);

// 查询多条
const rows = db.prepare('SELECT * FROM users').all();
console.log(rows);

// 事务
const transfer = db.transaction((from, to, amount) => {
    db.prepare('UPDATE accounts SET balance = balance - ? WHERE id = ?').run(amount, from);
    db.prepare('UPDATE accounts SET balance = balance + ? WHERE id = ?').run(amount, to);
});

transfer(1, 2, 100);

// 关闭数据库
db.close();
```

**使用sqlite3：**

```bash
npm install sqlite3
```

```javascript
const sqlite3 = require('sqlite3').verbose();
const db = new sqlite3.Database('myapp.db');

// 创建表
db.serialize(() => {
    db.run(`CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT,
        email TEXT
    )`);

    // 插入数据
    const stmt = db.prepare('INSERT INTO users (username, email) VALUES (?, ?)');
    stmt.run('zhangsan', 'zhangsan@example.com');
    stmt.finalize();

    // 查询数据
    db.each('SELECT * FROM users', (err, row) => {
        console.log(row);
    });
});

db.close();
```

### 8.2 Python集成

Python内置sqlite3模块，无需安装：

```python
import sqlite3

# 连接数据库
conn = sqlite3.connect('myapp.db')
cursor = conn.cursor()

# 创建表
cursor.execute('''
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT NOT NULL,
        email TEXT NOT NULL
    )
''')

# 插入数据
cursor.execute(
    'INSERT INTO users (username, email) VALUES (?, ?)',
    ('zhangsan', 'zhangsan@example.com')
)

# 批量插入
users = [
    ('user1', 'user1@example.com'),
    ('user2', 'user2@example.com'),
    ('user3', 'user3@example.com')
]
cursor.executemany('INSERT INTO users (username, email) VALUES (?, ?)', users)

# 查询单条
cursor.execute('SELECT * FROM users WHERE id = ?', (1,))
row = cursor.fetchone()
print(row)

# 查询多条
cursor.execute('SELECT * FROM users')
rows = cursor.fetchall()
for row in rows:
    print(row)

# 事务
try:
    cursor.execute('UPDATE accounts SET balance = balance - ? WHERE id = ?', (100, 1))
    cursor.execute('UPDATE accounts SET balance = balance + ? WHERE id = ?', (100, 2))
    conn.commit()
except Exception as e:
    conn.rollback()
    print(f'Error: {e}')

# 使用Row对象
conn.row_factory = sqlite3.Row
cursor = conn.cursor()
cursor.execute('SELECT * FROM users')
for row in cursor:
    print(row['username'], row['email'])

# 关闭连接
conn.close()
```

### 8.3 移动端集成

**iOS（Swift）：**

```swift
import SQLite

class DatabaseManager {
    private var db: Connection?
    
    init() {
        do {
            let path = NSSearchPathForDirectoriesInDomains(
                .documentDirectory, .userDomainMask, true
            ).first!
            db = try Connection("\(path)/myapp.sqlite3")
            createTables()
        } catch {
            print("Database error: \(error)")
        }
    }
    
    func createTables() {
        let users = Table("users")
        let id = Expression<Int64>("id")
        let username = Expression<String>("username")
        let email = Expression<String>("email")
        
        do {
            try db?.run(users.create(ifNotExists: true) { t in
                t.column(id, primaryKey: .autoincrement)
                t.column(username)
                t.column(email)
            })
        } catch {
            print("Create table error: \(error)")
        }
    }
}
```

**Android（Kotlin）：**

```kotlin
import android.content.Context
import android.database.sqlite.SQLiteDatabase
import android.database.sqlite.SQLiteOpenHelper

class DatabaseHelper(context: Context) : SQLiteOpenHelper(
    context, "myapp.db", null, 1
) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("""
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT NOT NULL,
                email TEXT NOT NULL
            )
        """)
    }
    
    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS users")
        onCreate(db)
    }
    
    fun insertUser(username: String, email: String): Long {
        val values = ContentValues().apply {
            put("username", username)
            put("email", email)
        }
        return writableDatabase.insert("users", null, values)
    }
    
    fun getUsers(): List<User> {
        val users = mutableListOf<User>()
        val cursor = readableDatabase.query("users", null, null, null, null, null, null)
        with(cursor) {
            while (moveToNext()) {
                users.add(User(
                    id = getLong(getColumnIndexOrThrow("id")),
                    username = getString(getColumnIndexOrThrow("username")),
                    email = getString(getColumnIndexOrThrow("email"))
                ))
            }
        }
        cursor.close()
        return users
    }
}
```

---

## 九、可视化工具

### 9.1 DB Browser for SQLite

**下载地址**：[https://sqlitebrowser.org/](https://sqlitebrowser.org/)

**功能特点**：
- 可视化创建、编辑表
- 浏览和编辑数据
- 执行SQL查询
- 导入导出数据
- 支持CSV、JSON格式

**安装方式**：

```powershell
# Windows - 使用Scoop
scoop install db-browser-sqlite

# Windows - 使用Chocolatey
choco install sqlitebrowser

# macOS
brew install --cask db-browser-for-sqlite

# Linux (Ubuntu)
sudo apt install sqlitebrowser
```

### 9.2 SQLite Studio

**下载地址**：[https://sqlitestudio.pl/](https://sqlitestudio.pl/)

```powershell
# Windows - 使用Scoop
scoop install sqlitestudio

# macOS
brew install --cask sqlitestudio
```

### 9.3 DBeaver

DBeaver也支持SQLite数据库：

```powershell
# Windows
scoop install dbeaver

# macOS
brew install --cask dbeaver-community
```

---

## 十、性能优化

### 10.1 索引优化

```sql
-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created ON orders(created_at);

-- 复合索引
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- 查看查询计划
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = 'test@example.com';

-- 分析查询
ANALYZE;

-- 查看索引列表
.indexes

-- 删除索引
DROP INDEX IF EXISTS idx_users_email;
```

### 10.2 PRAGMA优化

```sql
-- 查看当前设置
PRAGMA journal_mode;

-- 设置WAL模式（提高并发性能）
PRAGMA journal_mode = WAL;

-- 设置同步模式
PRAGMA synchronous = NORMAL;

-- 设置缓存大小（页数，每页约4KB）
PRAGMA cache_size = -64000;  -- 64MB

-- 设置临时存储位置
PRAGMA temp_store = MEMORY;

-- 设置页面大小（创建数据库前设置）
PRAGMA page_size = 4096;

-- 自动VACUUM模式
PRAGMA auto_vacuum = INCREMENTAL;

-- 外键约束（默认关闭）
PRAGMA foreign_keys = ON;

-- 查看表信息
PRAGMA table_info(users);

-- 查看索引信息
PRAGMA index_info(idx_users_email);
```

### 10.3 批量操作优化

```sql
-- 开启事务进行批量操作
BEGIN TRANSACTION;
INSERT INTO users (username, email) VALUES ('user1', 'user1@example.com');
INSERT INTO users (username, email) VALUES ('user2', 'user2@example.com');
-- ... 更多插入
COMMIT;

-- 使用预编译语句
PREPARE stmt FROM 'INSERT INTO users (username, email) VALUES (?, ?)';
EXECUTE stmt USING 'user1', 'user1@example.com';
DEALLOCATE PREPARE stmt;
```

---

## 十一、数据备份与恢复

### 11.1 命令行备份

```bash
# 导出为SQL文件
sqlite3 myapp.db .dump > backup.sql

# 导出特定表
sqlite3 myapp.db .dump users > users_backup.sql

# 导出为CSV
sqlite3 myapp.db <<EOF
.headers on
.mode csv
.output users.csv
SELECT * FROM users;
.quit
EOF

# 从SQL恢复
sqlite3 new.db < backup.sql

# 数据库文件复制（简单备份）
cp myapp.db myapp_backup.db
```

### 11.2 在线备份API

```python
import sqlite3

def backup_database(source_db, dest_db):
    source = sqlite3.connect(source_db)
    dest = sqlite3.connect(dest_db)
    
    source.backup(dest)
    
    dest.close()
    source.close()

backup_database('myapp.db', 'myapp_backup.db')
```

---

## 十二、常用命令速查

```sql
-- 数据库操作
ATTACH DATABASE 'file.db' AS alias;
DETACH DATABASE alias;

-- 表操作
CREATE TABLE name (...);
DROP TABLE name;
ALTER TABLE name ADD COLUMN col type;

-- 索引操作
CREATE INDEX idx_name ON table(col);
DROP INDEX idx_name;

-- 数据操作
INSERT INTO table (...) VALUES (...);
SELECT ... FROM table WHERE ...;
UPDATE table SET ... WHERE ...;
DELETE FROM table WHERE ...;

-- 事务
BEGIN TRANSACTION;
COMMIT;
ROLLBACK;

-- PRAGMA设置
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA synchronous = NORMAL;

-- 元命令
.tables
.schema table_name
.indices
.database
```

---

## 十三、学习路径

```
SQLite基础 → SQL语法 → 语言集成 → 高级特性 → 性能优化
```

### 13.1 SQLite基础

**学习内容**：
- 安装配置
- 命令行工具
- 数据库文件管理

**实践项目**：创建本地数据库应用

### 13.2 SQL语法

**学习内容**：
- 数据类型
- CRUD操作
- 事务处理

**实践项目**：实现数据管理功能

### 13.3 语言集成

**学习内容**：
- Node.js集成
- Python集成
- 移动端集成

**实践项目**：开发跨平台应用

### 13.4 高级特性

**学习内容**：
- 全文搜索
- JSON支持
- 触发器

**实践项目**：实现搜索功能

---

## 十四、学习资源

- [SQLite官网](https://www.sqlite.org/)
- [SQLite官方文档](https://www.sqlite.org/docs.html)
- [SQLite教程 - 菜鸟教程](https://www.runoob.com/sqlite/)
- [DB Browser for SQLite](https://sqlitebrowser.org/)
- [better-sqlite3文档](https://github.com/WiseLibs/better-sqlite3)

---

> **文档信息**
> - **更新时间**：2026-04-29
> - **文档版本**：v1.0
> - **维护者**：互联网开发科技树项目组
> - **参考文档**：[SQLite 3.49.1 Documentation](https://www.sqlite.org/docs.html)

---

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队

[← 上一篇](03-PostgreSQL数据库.md) | [返回目录](../README.md) | [下一篇 →](05-Supabase平台.md)