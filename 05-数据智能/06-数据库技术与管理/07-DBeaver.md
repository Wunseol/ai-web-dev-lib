# DBeaver

> **最新版本**：24.x
> **维护状态**：活跃
> **官方文档**：[DBeaver官网](https://dbeaver.io/)

---

## 一、工具简介

DBeaver是免费、开源的通用数据库管理工具，支持MySQL、PostgreSQL、MongoDB、Redis、SQLite等多种数据库。

### 支持的数据库

| 类型 | 数据库 |
|------|--------|
| 关系型 | MySQL、PostgreSQL、Oracle、SQL Server、SQLite |
| NoSQL | MongoDB、Redis、Cassandra |
| 时序 | InfluxDB、TimescaleDB |
| 其他 | Elasticsearch、ClickHouse |

---

## 二、安装方法

### Windows安装

1. 访问 https://dbeaver.io/download/
2. 下载安装包
3. 运行安装程序
4. 选择安装选项
5. 完成安装

### macOS安装

```bash
# Homebrew安装
brew install --cask dbeaver-community
```

### Linux安装

```bash
# Snap安装
sudo snap install dbeaver-ce

# Debian/Ubuntu
wget https://dbeaver.io/files/dbeaver-ce_latest_amd64.deb
sudo dpkg -i dbeaver-ce_latest_amd64.deb
```

---

## 三、连接数据库

### MySQL连接

**创建连接：**
1. 点击"新建数据库连接"按钮
2. 选择MySQL图标
3. 填写连接信息：
   - 主机地址：localhost
   - 端口：3306
   - 数据库：数据库名（可选）
   - 用户名：root
   - 密码：密码
4. 点击"测试连接"
5. 点击"完成"

**驱动下载：**
- 首次连接会提示下载驱动
- 点击"下载"自动安装

### PostgreSQL连接

**连接配置：**
| 参数 | 说明 |
|------|------|
| Host | localhost |
| Port | 5432 |
| Database | postgres |
| User | postgres |
| Password | 密码 |

### MongoDB连接

**连接字符串：**
```
mongodb://username:password@host:port/database
```

**连接配置：**
1. 选择MongoDB
2. 输入连接字符串
3. 或分别填写主机、端口、认证信息

---

## 四、基本操作

### 浏览数据

**查看表数据：**
1. 展开数据库
2. 展开表
3. 双击表名或右键 → 查看数据

**数据操作：**
| 操作 | 方法 |
|------|------|
| 添加行 | 点击"+"按钮或按Insert |
| 删除行 | 选中行，点击"-"按钮或按Delete |
| 编辑数据 | 双击单元格 |
| 提交更改 | Ctrl+S / Cmd+S |

### 执行SQL

**打开SQL编辑器：**
1. 右键数据库
2. SQL编辑器 → 新建SQL脚本
3. 或按 F3

**执行SQL：**
```sql
-- 执行选中SQL：Ctrl+Enter / Cmd+Enter
-- 执行全部SQL：Ctrl+Shift+Enter / Cmd+Shift+Enter

SELECT * FROM users WHERE id = 1;

INSERT INTO users (name, email) VALUES ('张三', 'zhangsan@example.com');

UPDATE users SET name = '李四' WHERE id = 1;

DELETE FROM users WHERE id = 1;
```

### 格式化SQL

- 快捷键：Ctrl+Shift+F / Cmd+Shift+F
- 自动缩进和格式化

---

## 五、常用快捷键

### 通用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 新建连接 | Ctrl+Shift+N | Cmd+Shift+N |
| 打开SQL编辑器 | F3 | F3 |
| 执行SQL | Ctrl+Enter | Cmd+Enter |
| 执行全部 | Ctrl+Shift+Enter | Cmd+Shift+Enter |
| 格式化SQL | Ctrl+Shift+F | Cmd+Shift+F |
| 查找替换 | Ctrl+F | Cmd+F |

### 数据编辑

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 添加行 | Insert | Insert |
| 删除行 | Delete | Delete |
| 复制行 | Ctrl+C | Cmd+C |
| 粘贴行 | Ctrl+V | Cmd+V |
| 保存更改 | Ctrl+S | Cmd+S |

---

## 六、数据导入导出

### 导出数据

**导出为SQL：**
1. 右键表
2. 导出数据
3. 选择格式：SQL
4. 选择导出选项
5. 选择保存位置
6. 开始导出

**导出为CSV：**
1. 右键表
2. 导出数据
3. 选择格式：CSV
4. 配置分隔符、编码等
5. 开始导出

### 导入数据

**从CSV导入：**
1. 右键表
2. 导入数据
3. 选择CSV文件
4. 配置字段映射
5. 开始导入

**从SQL导入：**
1. 打开SQL文件
2. 执行SQL脚本

---

## 七、表管理

### 创建表

**可视化创建：**
1. 右键数据库 → 创建新表
2. 设置表名
3. 添加列：
   - 列名
   - 数据类型
   - 是否为空
   - 默认值
4. 设置主键
5. 保存

**SQL创建：**
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 修改表

**添加列：**
```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
```

**修改列：**
```sql
ALTER TABLE users MODIFY COLUMN name VARCHAR(200);
```

**删除列：**
```sql
ALTER TABLE users DROP COLUMN phone;
```

### 索引管理

**创建索引：**
```sql
CREATE INDEX idx_email ON users(email);
```

**查看索引：**
1. 展开表
2. 展开索引
3. 查看索引列表

---

## 八、ER图

### 生成ER图

1. 右键数据库
2. 生成ER图
3. 选择表
4. 生成图表

### 导出ER图

1. 右键ER图
2. 导出为图片
3. 选择格式（PNG、SVG等）

---

## 九、实用技巧

### 数据过滤

**使用过滤器：**
1. 打开表数据
2. 点击过滤器图标
3. 添加过滤条件
4. 应用过滤

**SQL过滤：**
```sql
SELECT * FROM users WHERE name LIKE '%张%';
```

### 数据生成

**生成测试数据：**
1. 右键表
2. 生成数据
3. 配置生成规则
4. 执行生成

### 比较表

**比较两个表：**
1. 选中两个表
2. 右键 → 比较对象
3. 查看差异

---

## 十、常见问题

### Q: 连接失败怎么办？

1. 检查数据库服务是否启动
2. 检查防火墙设置
3. 检查用户名密码
4. 检查网络连接

### Q: 如何解决乱码问题？

1. 设置连接编码为UTF-8
2. 右键连接 → 编辑连接
3. 驱动属性 → characterEncoding=UTF-8

### Q: 如何备份整个数据库？

1. 右键数据库
2. 工具 → 备份
3. 选择备份选项
4. 执行备份

---

## 十一、学习资源

- [DBeaver官网](https://dbeaver.io/)
- [DBeaver文档](https://dbeaver.com/docs/dbeaver/)
- [DBeaver Wiki](https://github.com/dbeaver/dbeaver/wiki)

---

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照DBeaver官网最新发布*

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队

[← 上一篇](06-PlanetScale平台.md) | [返回目录](../README.md) | [下一篇 →](08-MongoDB数据库.md)