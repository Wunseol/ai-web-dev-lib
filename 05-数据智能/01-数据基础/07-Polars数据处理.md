# Polars数据处理

> **Polars数据处理**：Rust实现的DataFrame库，性能远超Pandas，2025年Python数据分析新选择

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Polars](https://pola.rs/)

---

## 一、Polars是什么

### 1.1 定义
Polars是一个用Rust编写的高性能DataFrame库，提供Python和Node.js绑定。它从底层重新设计了DataFrame计算引擎，采用Apache Arrow列式内存格式，支持惰性求值和多线程并行计算，在大多数基准测试中性能远超Pandas。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Rust实现 | 底层用Rust编写，内存安全且零成本抽象 |
| 惰性求值 | Lazy API自动优化查询计划，减少中间结果 |
| 多线程并行 | 自动利用多核CPU，无需手动并行化 |
| 类型安全 | 严格的类型系统，避免运行时类型错误 |
| Arrow内存格式 | 基于Apache Arrow，零拷贝与其他工具互操作 |
| 表达式API | 链式表达式风格，代码简洁可读 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 大规模数据分析 | GB级数据集的快速处理与聚合 |
| ETL数据管道 | 高性能数据抽取、转换、加载 |
| 替代Pandas | 追求更高性能的Pandas替代方案 |
| 实时数据处理 | 低延迟的数据查询与计算 |
| 特征工程 | 机器学习特征提取与转换 |

---

## 二、核心概念

### 2.1 惰性API vs 即时API
Polars提供两种执行模式：

- **即时API（Eager API）**：操作立即执行，类似Pandas，适合交互式探索
- **惰性API（Lazy API）**：操作构建查询计划，调用`collect()`时执行，引擎自动优化

```python
import polars as pl

df_eager = pl.read_csv("data.csv")
result = df_eager.filter(pl.col("age") > 30).select(["name", "age"])

lf = pl.scan_csv("data.csv")
result = lf.filter(pl.col("age") > 30).select(["name", "age"]).collect()
```

### 2.2 表达式系统
Polars的表达式是其核心抽象，支持链式组合：

```python
df.select(
    pl.col("price").mean().alias("avg_price"),
    pl.col("price").std().alias("std_price"),
    pl.col("category").n_unique().alias("category_count"),
)
```

### 2.3 上下文
表达式必须在上下文中使用，主要上下文包括：

| 上下文 | 用途 | 示例 |
|--------|------|------|
| `select` | 选择和转换列 | `df.select(pl.col("a").sum())` |
| `with_columns` | 添加新列 | `df.with_columns(pl.col("a").sum().alias("total"))` |
| `filter` | 行过滤 | `df.filter(pl.col("age") > 18)` |
| `group_by` | 分组聚合 | `df.group_by("city").agg(pl.col("price").mean())` |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Polars | Rust引擎/惰性求值/多线程/类型安全 | 大规模数据分析/高性能ETL |
| Pandas | 成熟生态/单线程/灵活API | 小规模数据/快速原型/兼容性需求 |
| DuckDB | 嵌入式OLAP/SQL查询/列式存储 | SQL风格分析/嵌入式分析 |
| Spark | 分布式/大规模集群/SQL+API | 超大规模数据/集群计算 |
| Vaex | 零内存读取/懒加载/可视化 | 超大数据集探索/可视化分析 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install polars
```

### 4.2 基础使用
```python
import polars as pl

df = pl.DataFrame({
    "name": ["张三", "李四", "王五", "赵六"],
    "age": [25, 30, 35, 28],
    "city": ["北京", "上海", "广州", "深圳"],
    "salary": [15000, 22000, 18000, 25000],
})

result = (
    df.lazy()
    .filter(pl.col("age") >= 28)
    .with_columns((pl.col("salary") * 12).alias("annual_salary"))
    .sort("salary", descending=True)
    .collect()
)
print(result)
```

### 4.3 数据读写
```python
df = pl.read_csv("data.csv")
df = pl.read_parquet("data.parquet")
df = pl.read_json("data.json")

df.write_csv("output.csv")
df.write_parquet("output.parquet")
```

### 4.4 数据转换与聚合
```python
result = (
    df.group_by("city")
    .agg([
        pl.col("salary").mean().alias("avg_salary"),
        pl.col("name").count().alias("count"),
        pl.col("age").max().alias("max_age"),
    ])
    .sort("avg_salary", descending=True)
)
```

---

## 五、最佳实践

1. **优先使用Lazy API**：对大数据集始终使用`scan_*`和`collect()`模式，让引擎自动优化查询计划，避免不必要的中间结果
2. **利用谓词下推**：在Lazy模式下尽早使用`filter()`，引擎会将过滤下推到数据读取层，大幅减少内存占用
3. **使用Parquet格式**：读写数据优先选择Parquet格式，列式存储配合Polars的列式计算引擎性能最优
4. **避免迭代操作**：不要使用`iter_rows()`等行级迭代，应使用表达式API进行批量操作
5. **合理设置类型**：读取数据时指定列类型，避免自动推断带来的性能开销和类型错误

---

## 六、Pandas迁移指南

| Pandas操作 | Polars等价写法 |
|-----------|---------------|
| `df[df["age"] > 30]` | `df.filter(pl.col("age") > 30)` |
| `df["name"].str.upper()` | `df.select(pl.col("name").str.to_uppercase())` |
| `df.groupby("city").mean()` | `df.group_by("city").agg(pl.all().mean())` |
| `df.merge(df2, on="id")` | `df.join(df2, on="id")` |
| `df.fillna(0)` | `df.fill_null(0)` |
| `df["col"].astype(float)` | `df.cast({"col": pl.Float64})` |

---

## 七、学习资源

- [Polars官方文档](https://pola.rs/users-guide/)
- [Polars API参考](https://pola-rs.github.io/polars/py-polars/html/reference/)
- [Polars vs Pandas对比](https://pola-rs.github.io/polars/user-guide/misc/comparison_with_pandas.html)
- [Polars GitHub仓库](https://github.com/pola-rs/polars)
- [Polars入门教程 - Real Python](https://realpython.com/polars-python/)

---

[← 上一篇](06-数据可视化实战.md) | [返回目录](../README.md)
