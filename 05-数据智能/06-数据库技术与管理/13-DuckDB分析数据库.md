# DuckDB分析数据库

> **DuckDB分析数据库**：嵌入式分析型数据库，"数据分析界的SQLite"，2025年OLAP场景爆发式增长

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[DuckDB](https://duckdb.org/)

---

## 一、DuckDB是什么

### 1.1 定义
DuckDB是一个进程内（嵌入式）分析型数据库管理系统，专为OLAP场景设计。它采用列式存储和向量化执行引擎，无需独立服务进程，直接嵌入应用程序中运行。因其轻量零配置的特性，被称为"数据分析界的SQLite"。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 嵌入式架构 | 无需服务端，进程内运行，零配置部署 |
| 列式存储 | 数据按列存储，分析查询性能优异 |
| 向量化执行 | 批量处理数据，充分利用CPU缓存 |
| 零配置 | 无需安装服务、无需配置文件，开箱即用 |
| 丰富生态 | 原生支持Parquet/CSV/JSON读写 |
| Python友好 | 与Pandas/Polars零拷贝互操作 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 本地数据分析 | 替代Pandas进行大规模数据分析 |
| 嵌入式OLAP | 应用内嵌分析引擎，无需独立数据库服务 |
| 数据格式转换 | Parquet/CSV/JSON等格式高效互转 |
| 交互式分析 | Jupyter Notebook中的SQL分析 |
| 数据湖查询 | 直接查询S3/GCS上的Parquet文件 |

---

## 二、核心概念

### 2.1 与SQLite对比
| 特性 | SQLite | DuckDB |
|------|--------|--------|
| 定位 | OLTP（事务型） | OLAP（分析型） |
| 存储格式 | 行式存储 | 列式存储 |
| 执行引擎 | 逐行处理 | 向量化执行 |
| 典型负载 | 点查/小事务 | 聚合/大表扫描 |
| 并发 | 支持读写并发 | 单写多读 |
| 适用场景 | 应用数据库 | 数据分析 |

### 2.2 与ClickHouse对比
| 特性 | ClickHouse | DuckDB |
|------|------------|--------|
| 架构 | 独立集群服务 | 嵌入式进程内 |
| 部署复杂度 | 高（集群配置） | 低（零配置） |
| 数据规模 | PB级 | TB级 |
| 并发能力 | 高并发查询 | 单用户分析 |
| 运维需求 | 需专业运维 | 无运维 |
| 适用场景 | 企业级实时分析 | 个人/团队本地分析 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| DuckDB | 嵌入式/列式/零配置 | 本地分析/嵌入式OLAP |
| SQLite | 嵌入式/行式/事务型 | 应用数据库/OLTP |
| ClickHouse | 集群/列式/高性能 | 企业级实时OLAP |
| Pandas | 内存DataFrame/Python | 小规模数据探索 |
| Polars | Rust DataFrame/多线程 | 高性能数据处理 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install duckdb
```

### 4.2 SQL查询
```python
import duckdb

con = duckdb.connect("analysis.db")

con.execute("""
    CREATE TABLE orders AS
    SELECT * FROM read_csv('orders.csv')
""")

result = con.execute("""
    SELECT
        city,
        COUNT(*) AS order_count,
        AVG(amount) AS avg_amount,
        SUM(amount) AS total_amount
    FROM orders
    WHERE status = 'completed'
    GROUP BY city
    ORDER BY total_amount DESC
""").fetchdf()

print(result)
```

### 4.3 Python集成
```python
import duckdb
import pandas as pd

df = pd.DataFrame({
    "name": ["张三", "李四", "王五"],
    "age": [25, 30, 35],
    "salary": [15000, 22000, 18000],
})

result = duckdb.query("""
    SELECT name, salary * 12 AS annual_salary
    FROM df
    WHERE age >= 28
    ORDER BY annual_salary DESC
""").df()
```

### 4.4 Parquet/CSV读写
```python
con = duckdb.connect()

con.execute("COPY (SELECT * FROM read_csv('data.csv')) TO 'data.parquet' (FORMAT PARQUET)")

con.execute("COPY (SELECT * FROM read_parquet('data.parquet')) TO 'output.csv' (HEADER, DELIMITER ',')")

df = con.execute("SELECT * FROM read_parquet('s3://bucket/data/*.parquet') LIMIT 1000").df()
```

### 4.5 与Pandas/Polars集成
```python
import duckdb
import polars as pl

df_pandas = duckdb.query("SELECT * FROM my_table").df()

df_polars = duckdb.query("SELECT * FROM my_table").pl()

duckdb.query("SELECT * FROM df_pandas WHERE age > 25")
duckdb.query("SELECT * FROM df_polars WHERE age > 25")
```

---

## 五、最佳实践

1. **善用文件直读**：DuckDB可直接查询CSV/Parquet/JSON文件，无需先导入数据库，减少数据移动开销
2. **使用持久化存储**：对反复查询的数据，使用`CREATE TABLE AS`持久化到DuckDB文件，避免重复解析
3. **合理设置线程数**：通过`SET threads=4`控制并行度，在共享环境中避免资源争抢
4. **利用分区剪枝**：对大表使用分区Parquet文件，DuckDB自动跳过不相关分区
5. **内存管理**：对超大数据集设置`SET memory_limit='4GB'`，防止内存溢出

---

## 六、学习资源

- [DuckDB官方文档](https://duckdb.org/docs/)
- [DuckDB SQL参考](https://duckdb.org/docs/sql/introduction)
- [DuckDB Python API](https://duckdb.org/docs/api/python/overview)
- [DuckDB GitHub仓库](https://github.com/duckdb/duckdb)
- [DuckDB入门教程](https://duckdb.org/docs/guides/)

---

[← 上一篇](12-ClickHouse列式数据库.md) | [返回目录](../README.md)
