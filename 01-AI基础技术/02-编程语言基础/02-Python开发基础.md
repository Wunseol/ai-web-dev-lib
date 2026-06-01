# Python开发基础

> **Python开发基础**：AI开发必备编程语言

> **文档版本**：v1.1
> **更新时间**：2026-05-03
> **官方文档**：[Python官方文档](https://docs.python.org/zh-cn/3/)

Python是AI开发的主流编程语言，语法简洁，生态丰富，是学习AI技术的基础。

---

## 一、是什么

Python是一种高级编程语言，以其简洁的语法和丰富的库生态著称，是AI、数据分析、Web开发等领域的首选语言。

### 应用场景

| 场景    | 说明         |
| ----- | ---------- |
| AI开发  | 机器学习、深度学习  |
| 数据分析  | 数据处理、可视化   |
| Web开发 | API服务、网站后端 |
| 自动化   | 脚本、RPA     |
| 爬虫    | 数据采集       |

---

## 二、环境搭建

### 2.1 安装Python

**下载地址**：https://www.python.org/downloads/

**版本建议**：Python 3.10+ （推荐3.11或3.12）

**Windows**：

1. 下载安装程序
2. 运行安装程序
3. **重要**：勾选"Add Python to PATH"

**验证安装**：

```bash
python --version
pip --version
```

### 2.2 虚拟环境管理

#### venv（Python内置）

```bash
# 创建虚拟环境
python -m venv .venv

# 激活虚拟环境
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# 退出虚拟环境
deactivate
```

#### conda（推荐用于AI开发）

**下载地址**：https://docs.conda.io/en/latest/miniconda.html

```bash
# 创建环境
conda create -n ai-env python=3.11

# 激活环境
conda activate ai-env

# 退出环境
conda deactivate

# 查看所有环境
conda env list
```

### 2.3 包管理

```bash
# 安装包
pip install requests

# 安装指定版本
pip install requests==2.31.0

# 从requirements.txt安装
pip install -r requirements.txt

# 导出依赖
pip freeze > requirements.txt

# 查看已安装包
pip list

# 升级pip
pip install --upgrade pip
```

**requirements.txt示例**：

```
requests>=2.31.0
python-dotenv>=1.0.0
openai>=1.0.0
langchain>=0.1.0
```

### 2.4 常用IDE

| IDE     | 特点      |
| ------- | ------- |
| VS Code | 免费、插件丰富 |
| PyCharm | 专业、功能强大 |
| Cursor  | AI辅助编程  |
| Jupyter | 数据分析    |

---

## 三、基础语法

### 3.1 变量和数据类型

```python
# 基本数据类型
name = "张三"          # 字符串
age = 25              # 整数
height = 1.75         # 浮点数
is_student = True     # 布尔值

# 复合数据类型
skills = ["Python", "AI", "数据分析"]  # 列表
info = {"name": "张三", "age": 25}    # 字典
unique_ids = {1, 2, 3}                # 集合
point = (10, 20)                      # 元组（不可变）

# 类型检查
print(type(name))
print(type(age))
print(type(skills))
```

### 3.2 条件语句

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")

# 三元表达式
result = "及格" if score >= 60 else "不及格"
```

### 3.3 循环语句

```python
# for循环
for i in range(5):
    print(i)

# 遍历列表
skills = ["Python", "AI", "数据分析"]
for index, skill in enumerate(skills):
    print(f"{index}: {skill}")

# 遍历字典
info = {"name": "张三", "age": 25}
for key, value in info.items():
    print(f"{key}: {value}")

# while循环
count = 0
while count < 5:
    print(count)
    count += 1

# 列表推导式
squares = [x ** 2 for x in range(10)]
evens = [x for x in range(10) if x % 2 == 0]
```

### 3.4 函数定义

```python
# 基本函数
def greet(name):
    return f"你好，{name}！"

result = greet("张三")
print(result)

# 默认参数
def greet(name, greeting="你好"):
    return f"{greeting}，{name}！"

print(greet("张三"))
print(greet("李四", "欢迎"))

# 类型提示（推荐）
def add(a: int, b: int) -> int:
    return a + b

# 可变参数
def sum_all(*args):
    return sum(args)

print(sum_all(1, 2, 3, 4))

# 关键字参数
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="张三", age=25)

# Lambda函数
square = lambda x: x ** 2
print(square(5))
```

### 3.5 类和对象

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        return f"我是{self.name}，今年{self.age}岁"

    @property
    def info(self) -> str:
        return f"{self.name} ({self.age})"

    def __str__(self):
        return f"Person({self.name}, {self.age})"

person = Person("张三", 25)
print(person.introduce())
print(person)

# 继承
class Student(Person):
    def __init__(self, name, age, grade):
        super().__init__(name, age)
        self.grade = grade

    def introduce(self):
        return f"我是{self.name}，今年{self.age}岁，{self.grade}年级"

student = Student("李四", 18, "大一")
print(student.introduce())
```

---

## 四、常用数据结构

### 4.1 列表

```python
fruits = ["苹果", "香蕉", "橙子"]

# 添加元素
fruits.append("葡萄")
fruits.insert(1, "西瓜")

# 删除元素
fruits.remove("香蕉")
popped = fruits.pop()

# 访问元素
print(fruits[0])
print(fruits[-1])

# 切片
print(fruits[1:3])

# 遍历
for fruit in fruits:
    print(fruit)

# 列表推导式
squares = [x ** 2 for x in range(10)]
evens = [x for x in range(10) if x % 2 == 0]
```

### 4.2 字典

```python
person = {
    "name": "张三",
    "age": 25,
    "skills": ["Python", "AI"]
}

# 访问元素
print(person["name"])
print(person.get("email", "未设置"))

# 添加/修改元素
person["email"] = "zhangsan@example.com"
person["age"] = 26

# 删除元素
del person["email"]

# 遍历
for key, value in person.items():
    print(f"{key}: {value}")

# 字典推导式
squares = {x: x ** 2 for x in range(5)}
```

### 4.3 集合

```python
fruits = {"苹果", "香蕉", "橙子"}

# 添加元素
fruits.add("葡萄")

# 删除元素
fruits.remove("香蕉")

# 集合运算
a = {1, 2, 3}
b = {2, 3, 4}
print(a | b)  # 并集
print(a & b)  # 交集
print(a - b)  # 差集
```

### 4.4 元组

```python
point = (1, 2)

# 解包
x, y = point

# 不可变
# point[0] = 3  # 会报错

# 命名元组
from collections import namedtuple
Person = namedtuple("Person", ["name", "age"])
p = Person("张三", 25)
print(p.name)
```

---

## 五、文件操作

### 5.1 读写文件

```python
# 写入文件
with open("file.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")

# 读取文件
with open("file.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)

# 逐行读取
with open("file.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())

# 追加内容
with open("file.txt", "a", encoding="utf-8") as f:
    f.write("\n新的一行")
```

### 5.2 pathlib（推荐）

```python
from pathlib import Path

# 读写文件
path = Path("data/input.txt")
content = path.read_text(encoding="utf-8")
path.write_text("Hello", encoding="utf-8")

# 检查文件存在
if path.exists():
    print("文件存在")

# 遍历目录
for file in Path("data").glob("*.txt"):
    print(file)

# 创建目录
Path("new_dir").mkdir(exist_ok=True)
```

### 5.3 JSON处理

```python
import json

# Python对象转JSON字符串
data = {"name": "张三", "age": 25}
json_str = json.dumps(data, ensure_ascii=False, indent=2)

# JSON字符串转Python对象
data = json.loads(json_str)

# 写入JSON文件
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

# 读取JSON文件
with open("data.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print(loaded)
```

### 5.4 CSV处理

```python
import csv

# 写入CSV
data = [
    ["姓名", "年龄", "城市"],
    ["张三", 25, "北京"],
    ["李四", 30, "上海"]
]

with open("data.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(data)

# 读取CSV
with open("data.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

---

## 六、异常处理

```python
# 基本异常处理
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"错误: {e}")
except Exception as e:
    print(f"未知错误: {e}")
else:
    print(f"结果: {result}")
finally:
    print("执行完毕")

# 抛出异常
def divide(a, b):
    if b == 0:
        raise ValueError("除数不能为0")
    return a / b

# 自定义异常
class CustomError(Exception):
    pass

def check_value(value):
    if value < 0:
        raise CustomError("值不能为负数")
```

---

## 七、常用库

### 7.1 requests（HTTP请求）

```python
import requests

# GET请求
response = requests.get("https://api.example.com/data")
data = response.json()
print(data)

# POST请求
response = requests.post(
    "https://api.example.com/submit",
    json={"name": "张三", "age": 25}
)
print(response.status_code)

# 带参数的请求
response = requests.get(
    "https://api.example.com/search",
    params={"q": "Python"}
)

# 带headers的请求
headers = {"Authorization": "Bearer token"}
response = requests.get("https://api.example.com/data", headers=headers)

# 带超时
response = requests.get(url, timeout=30)
```

### 7.2 python-dotenv（环境变量）

```python
from dotenv import load_dotenv
import os

# 加载.env文件
load_dotenv()

# 读取环境变量
api_key = os.getenv("OPENAI_API_KEY")
db_url = os.getenv("DATABASE_URL", "default_value")
```

**.env文件示例**：

```
OPENAI_API_KEY=sk-xxx
DATABASE_URL=postgresql://localhost/mydb
DEBUG=True
```

### 7.3 pandas（数据分析）

```python
import pandas as pd

# 创建DataFrame
df = pd.DataFrame({
    "name": ["张三", "李四", "王五"],
    "age": [25, 30, 35],
    "city": ["北京", "上海", "广州"]
})

# 基本操作
print(df.head())
print(df.describe())
print(df.info())

# 筛选数据
filtered = df[df["age"] > 25]
print(filtered)

# 排序
sorted_df = df.sort_values("age", ascending=False)

# 分组统计
grouped = df.groupby("city")["age"].mean()

# 读取文件
df = pd.read_csv("data.csv")
df = pd.read_excel("data.xlsx")
```

### 7.4 datetime（日期时间）

```python
from datetime import datetime, timedelta

# 当前时间
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))

# 日期计算
tomorrow = now + timedelta(days=1)
next_week = now + timedelta(weeks=1)

# 日期解析
date_str = "2024-01-15"
date = datetime.strptime(date_str, "%Y-%m-%d")
print(date)

# 日期格式化
formatted = now.strftime("%Y年%m月%d日 %H:%M")
print(formatted)
```

### 7.5 logging（日志）

```python
import logging

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)

logger = logging.getLogger(__name__)

# 使用日志
logger.debug("调试信息")
logger.info("普通信息")
logger.warning("警告信息")
logger.error("错误信息")
```

---

## 八、异步编程基础

### 8.1 async/await

```python
import asyncio

async def fetch_data(url):
    await asyncio.sleep(1)  # 模拟IO操作
    return f"data from {url}"

async def main():
    # 并发执行
    results = await asyncio.gather(
        fetch_data("url1"),
        fetch_data("url2"),
        fetch_data("url3")
    )
    print(results)

# 运行异步函数
asyncio.run(main())
```

### 8.2 aiohttp（异步HTTP）

```python
import aiohttp
import asyncio

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.json()

async def main():
    async with aiohttp.ClientSession() as session:
        data = await fetch(session, "https://api.example.com/data")
        print(data)

asyncio.run(main())
```

---

## 九、API调用

### 9.1 OpenAI API

```python
from openai import OpenAI

client = OpenAI(api_key="sk-xxx")

response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "user", "content": "你好"}
    ]
)

print(response.choices[0].message.content)
```

### 9.2 错误处理和重试

```python
import requests
from requests.exceptions import RequestException
import time

def call_api(url, max_retries=3):
    for i in range(max_retries):
        try:
            response = requests.get(url, timeout=10)
            response.raise_for_status()
            return response.json()
        except RequestException as e:
            print(f"请求失败 (尝试 {i+1}/{max_retries}): {e}")
            if i < max_retries - 1:
                time.sleep(2 ** i)  # 指数退避
    raise Exception("请求失败，已达最大重试次数")
```

---

## 十、学习建议

### 10.1 学习时长

| 基础情况      | 建议时长 |
| --------- | ---- |
| 有其他编程语言基础 | 1-2天 |
| 无编程基础     | 1-2周 |

### 10.2 学习重点

1. **必须掌握**：
   
   - 变量、数据类型、控制流
   - 函数定义和调用
   - 文件读写操作
   - 异常处理

2. **AI开发必备**：
   
   - 虚拟环境管理
   - pip包管理
   - requests库使用
   - 环境变量管理

3. **进阶内容**：
   
   - 类和面向对象
   - 异步编程
   - 装饰器

---

## 十一、学习资源

### 官方文档

- [Python官方文档](https://docs.python.org/zh-cn/3/)
- [Python教程](https://docs.python.org/zh-cn/3/tutorial/)

### 推荐教程

- [廖雪峰Python教程](https://www.liaoxuefeng.com/wiki/1016959663602400)
- [Real Python](https://realpython.com/)
- [Python最佳实践](https://docs.python-guide.org/)

### 代码风格

- [PEP 8风格指南](https://peps.python.org/pep-0008/)
- [Google Python风格指南](https://google.github.io/styleguide/pyguide.html)

---

[← 上一篇](01-VSCode开发环境.md) | [返回目录](../README.md) | [下一篇 →](03-Go语言基础.md)

> 文档更新时间：2026-05-03
> Python版本：3.10+
> 维护者：镜星人工智能科技团队
