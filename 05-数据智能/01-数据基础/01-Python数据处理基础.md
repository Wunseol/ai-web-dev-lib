# Python基础

> **Python基础**：大数据开发必备编程语言

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Python官方文档](https://docs.python.org/zh-cn/3/)

Python是数据处理和分析的主流编程语言，本教程侧重数据处理、数据分析相关的Python技能。

---

## 一、是什么

Python是一种高级编程语言，在数据处理、数据分析、机器学习领域有着广泛的应用。本教程专注于数据处理方向的Python技能。

### 应用场景

| 场景    | 说明           |
| ----- | ------------ |
| 数据采集  | 网页爬虫、API数据获取 |
| 数据清洗  | 缺失值处理、格式转换   |
| 数据分析  | 统计分析、数据探索    |
| 数据可视化 | 图表生成、报告输出    |

---

## 二、环境搭建

### 2.1 安装Python

**Windows**：

1. 下载：https://www.python.org/downloads/
2. 运行安装程序
3. 勾选"Add Python to PATH"

**验证安装**：

```bash
python --version
pip --version
```

### 2.2 安装数据处理库

```bash
pip install pandas numpy matplotlib openpyxl
```

### 2.3 常用IDE

| IDE              | 特点         |
| ---------------- | ---------- |
| VS Code          | 免费、插件丰富    |
| PyCharm          | 专业、功能强大    |
| Jupyter Notebook | 数据分析首选     |
| JupyterLab       | Jupyter升级版 |

---

## 三、pandas数据分析

### 3.1 DataFrame基础

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["张三", "李四", "王五"],
    "age": [25, 30, 35],
    "city": ["北京", "上海", "广州"]
})

print(df.head())
print(df.info())
print(df.describe())
```

### 3.2 数据读取

```python
import pandas as pd

df_csv = pd.read_csv("data.csv")
df_excel = pd.read_excel("data.xlsx")
df_json = pd.read_json("data.json")

df_csv = pd.read_csv("data.csv", encoding="utf-8")
df_excel = pd.read_excel("data.xlsx", sheet_name="Sheet1")
```

### 3.3 数据筛选

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["张三", "李四", "王五", "赵六"],
    "age": [25, 30, 35, 28],
    "city": ["北京", "上海", "广州", "北京"],
    "salary": [8000, 12000, 15000, 9000]
})

filtered = df[df["age"] > 28]
filtered = df[df["city"] == "北京"]
filtered = df[(df["age"] > 25) & (df["salary"] > 10000)]
filtered = df[df["name"].str.contains("张")]
filtered = df[df["city"].isin(["北京", "上海"])]
```

### 3.4 数据处理

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["张三", "李四", "王五", None],
    "age": [25, None, 35, 28],
    "salary": [8000, 12000, None, 9000]
})

df_filled = df.fillna(0)
df_filled = df.fillna({"age": df["age"].mean(), "salary": 0})
df_dropped = df.dropna()
df_dropped = df.dropna(subset=["name"])

df["age_group"] = pd.cut(df["age"], bins=[0, 25, 35, 100], labels=["青年", "中年", "老年"])
df["salary_level"] = df["salary"].apply(lambda x: "高" if x > 10000 else "低")
```

### 3.5 数据分组

```python
import pandas as pd

df = pd.DataFrame({
    "city": ["北京", "上海", "北京", "上海", "广州"],
    "age": [25, 30, 35, 28, 32],
    "salary": [8000, 12000, 15000, 9000, 11000]
})

grouped = df.groupby("city")["salary"].mean()
grouped = df.groupby("city").agg({
    "age": "mean",
    "salary": ["mean", "max", "min"]
})

pivot = df.pivot_table(
    values="salary",
    index="city",
    aggfunc="mean"
)
```

### 3.6 数据合并

```python
import pandas as pd

df1 = pd.DataFrame({"id": [1, 2, 3], "name": ["张三", "李四", "王五"]})
df2 = pd.DataFrame({"id": [1, 2, 4], "salary": [8000, 12000, 10000]})

merged = pd.merge(df1, df2, on="id", how="inner")
merged = pd.merge(df1, df2, on="id", how="left")
merged = pd.merge(df1, df2, on="id", how="outer")

concatenated = pd.concat([df1, df2], axis=0)
concatenated = pd.concat([df1, df2], axis=1)
```

---

## 四、numpy数值计算

### 4.1 数组基础

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])
arr_2d = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.shape)
print(arr_2d.shape)
print(arr.dtype)

zeros = np.zeros((3, 4))
ones = np.ones((3, 4))
arange = np.arange(0, 10, 2)
linspace = np.linspace(0, 1, 5)
```

### 4.2 数组运算

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

print(arr + 10)
print(arr * 2)
print(arr ** 2)
print(np.sqrt(arr))
print(np.exp(arr))
print(np.log(arr))

arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

print(arr1 + arr2)
print(arr1 * arr2)
print(np.dot(arr1, arr2))
```

### 4.3 统计计算

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

print(np.mean(arr))
print(np.median(arr))
print(np.std(arr))
print(np.var(arr))
print(np.min(arr))
print(np.max(arr))
print(np.sum(arr))

arr_2d = np.array([[1, 2, 3], [4, 5, 6]])
print(np.mean(arr_2d, axis=0))
print(np.mean(arr_2d, axis=1))
```

---

## 五、数据清洗实战

### 5.1 缺失值处理

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "name": ["张三", "李四", None, "王五"],
    "age": [25, np.nan, 35, 28],
    "salary": [8000, 12000, np.nan, None]
})

print(df.isnull().sum())
print(df.isnull().mean())

df["age"] = df["age"].fillna(df["age"].mean())
df["salary"] = df["salary"].fillna(df["salary"].median())
df["name"] = df["name"].fillna("未知")
```

### 5.2 重复值处理

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["张三", "李四", "张三", "王五"],
    "age": [25, 30, 25, 35]
})

print(df.duplicated().sum())

df_unique = df.drop_duplicates()
df_unique = df.drop_duplicates(subset=["name"])
df_unique = df.drop_duplicates(keep="last")
```

### 5.3 异常值处理

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "age": [25, 30, 35, 200, 28]
})

Q1 = df["age"].quantile(0.25)
Q3 = df["age"].quantile(0.75)
IQR = Q3 - Q1

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

outliers = df[(df["age"] < lower_bound) | (df["age"] > upper_bound)]
normal = df[(df["age"] >= lower_bound) & (df["age"] <= upper_bound)]

mean_val = df[df["age"] < upper_bound]["age"].mean()
df.loc[df["age"] > upper_bound, "age"] = mean_val
```

### 5.4 数据类型转换

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2024-01-01", "2024-01-02", "2024-01-03"],
    "price": ["100.5", "200.3", "150.8"],
    "count": ["10", "20", "30"]
})

df["date"] = pd.to_datetime(df["date"])
df["price"] = df["price"].astype(float)
df["count"] = df["count"].astype(int)

df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day"] = df["date"].dt.day
```

---

## 六、文件读写

### 6.1 CSV文件

```python
import pandas as pd

df = pd.read_csv("data.csv", encoding="utf-8")
df = pd.read_csv("data.csv", sep="\t")
df = pd.read_csv("data.csv", header=None, names=["col1", "col2", "col3"])

df.to_csv("output.csv", index=False, encoding="utf-8")
```

### 6.2 Excel文件

```python
import pandas as pd

df = pd.read_excel("data.xlsx")
df = pd.read_excel("data.xlsx", sheet_name="Sheet1")
df = pd.read_excel("data.xlsx", sheet_name=0)

with pd.ExcelWriter("output.xlsx") as writer:
    df1.to_excel(writer, sheet_name="Sheet1", index=False)
    df2.to_excel(writer, sheet_name="Sheet2", index=False)
```

### 6.3 JSON文件

```python
import pandas as pd
import json

df = pd.read_json("data.json")

with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)

df.to_json("output.json", orient="records", force_ascii=False, indent=2)
```

---

## 七、数据可视化

### 7.1 matplotlib基础

```python
import matplotlib.pyplot as plt
import pandas as pd

df = pd.DataFrame({
    "month": ["1月", "2月", "3月", "4月", "5月"],
    "sales": [100, 150, 120, 180, 200]
})

plt.figure(figsize=(10, 6))
plt.plot(df["month"], df["sales"], marker="o")
plt.title("月度销售额")
plt.xlabel("月份")
plt.ylabel("销售额")
plt.grid(True)
plt.savefig("sales.png", dpi=300)
plt.show()
```

### 7.2 常用图表

```python
import matplotlib.pyplot as plt
import pandas as pd

df = pd.DataFrame({
    "category": ["A", "B", "C", "D"],
    "value": [100, 150, 120, 180]
})

plt.bar(df["category"], df["value"])
plt.title("柱状图")
plt.show()

plt.pie(df["value"], labels=df["category"], autopct="%1.1f%%")
plt.title("饼图")
plt.show()

plt.hist(df["value"], bins=10)
plt.title("直方图")
plt.show()

plt.scatter(df["category"], df["value"])
plt.title("散点图")
plt.show()
```

### 7.3 pandas内置绘图

```python
import pandas as pd

df = pd.DataFrame({
    "month": ["1月", "2月", "3月", "4月", "5月"],
    "sales": [100, 150, 120, 180, 200],
    "profit": [20, 30, 25, 40, 50]
})

df.plot(x="month", y="sales", kind="line", title="销售额趋势")
df.plot(x="month", y=["sales", "profit"], kind="bar", title="销售与利润")
df.plot(y="sales", kind="hist", title="销售额分布")
df.plot(y="sales", kind="pie", labels=df["month"], title="销售占比")
```

---

## 八、实战案例

### 8.1 数据分析流程

```python
import pandas as pd
import numpy as np

df = pd.read_csv("sales_data.csv")

print("数据概览：")
print(df.head())
print(df.info())
print(df.describe())

print("\n缺失值统计：")
print(df.isnull().sum())

df = df.dropna(subset=["customer_id"])
df["amount"] = df["amount"].fillna(df["amount"].median())

print("\n重复值统计：")
print(df.duplicated().sum())
df = df.drop_duplicates()

df["date"] = pd.to_datetime(df["date"])
df["month"] = df["date"].dt.month
df["weekday"] = df["date"].dt.weekday

monthly_sales = df.groupby("month")["amount"].sum()
print("\n月度销售额：")
print(monthly_sales)

top_customers = df.groupby("customer_id")["amount"].sum().nlargest(10)
print("\nTop 10 客户：")
print(top_customers)
```

### 8.2 数据清洗函数

```python
import pandas as pd
import numpy as np

def clean_data(df):
    df = df.copy()

    for col in df.select_dtypes(include=[np.number]).columns:
        df[col] = df[col].fillna(df[col].median())

    for col in df.select_dtypes(include=[object]).columns:
        df[col] = df[col].fillna("未知")

    df = df.drop_duplicates()

    for col in df.select_dtypes(include=[object]).columns:
        df[col] = df[col].str.strip()

    return df

df = pd.read_csv("data.csv")
df_clean = clean_data(df)
```

---

## 九、学习资源

- [pandas官方文档](https://pandas.pydata.org/docs/)
- [numpy官方文档](https://numpy.org/doc/)
- [matplotlib官方文档](https://matplotlib.org/stable/contents.html)
- [Python数据分析教程](https://www.runoob.com/pandas/pandas-tutorial.html)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[返回目录](../README.md) | [下一篇 →](02-数据采集实战.md)