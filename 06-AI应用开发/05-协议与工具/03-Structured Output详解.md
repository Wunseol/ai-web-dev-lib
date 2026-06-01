# Structured Output详解

> **Structured Output（结构化输出）**：让大模型按照预定义格式输出内容的技术

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、概述

### 1.1 什么是Structured Output

Structured Output（结构化输出）是一种让大语言模型按照预定义的JSON Schema格式输出内容的技术。通过结构化输出，可以确保模型生成的数据格式一致、易于解析，适合集成到自动化流程中。

**核心定义**：通过JSON Schema约束大模型的输出格式，确保输出内容符合预期结构。

**本质**：从"自由文本输出"转向"结构化数据输出"的可靠模式。

### 1.2 与Function Call的区别

| 特性 | Structured Output | Function Call |
|------|-------------------|---------------|
| 主要用途 | 格式化输出 | 调用外部工具/API |
| 触发方式 | 响应格式设置 | 函数定义+调用 |
| 输出内容 | 结构化数据 | 函数参数 |
| 适用场景 | 数据提取、格式化 | 工具集成、API调用 |

### 1.3 应用场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 数据提取 | 从文本中提取结构化信息 | 提取文章中的日期、人物、地点 |
| 表单生成 | 自动生成符合格式的表单数据 | 生成用户注册表单 |
| API响应 | 生成符合API要求的JSON响应 | 生成标准API响应格式 |
| 内容分类 | 按预定义类别对内容分类 | 新闻分类、情感分析 |

---

## 二、核心概念

### 2.1 JSON Schema

JSON Schema是结构化输出的核心，用于定义输出数据的格式。

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "age": { "type": "integer" },
    "email": { "type": "string", "format": "email" }
  },
  "required": ["name", "age"]
}
```

### 2.2 支持的模型

| 模型提供商 | 支持情况 | API参数 |
|------------|----------|---------|
| OpenAI | ✅ 完全支持 | `response_format` |
| Anthropic | ✅ 支持 | `tools` |
| DeepSeek | ✅ 支持 | `response_format` |
| 通义千问 | ✅ 支持 | `response_format` |

---

## 三、实现方式

### 3.1 OpenAI实现

```python
from openai import OpenAI
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    email: str

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "user", "content": "提取以下文本中的人物信息：张三今年25岁，邮箱是zhangsan@example.com"}
    ],
    response_format=Person
)

person = response.choices[0].message.parsed
print(person.name)   # 张三
print(person.age)    # 25
print(person.email)  # zhangsan@example.com
```

### 3.2 DeepSeek实现

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-api-key",
    base_url="https://api.deepseek.com/v1"
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role": "user", "content": "请以JSON格式输出：北京今天的天气"}
    ],
    response_format={
        "type": "json_object",
        "schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string"},
                "weather": {"type": "string"},
                "temperature": {"type": "integer"}
            },
            "required": ["city", "weather", "temperature"]
        }
    }
)

print(response.choices[0].message.content)
```

### 3.3 使用Pydantic定义Schema

```python
from pydantic import BaseModel, Field
from typing import List, Optional

class Article(BaseModel):
    """文章信息"""
    title: str = Field(description="文章标题")
    author: str = Field(description="作者名称")
    publish_date: str = Field(description="发布日期")
    tags: List[str] = Field(description="文章标签")
    summary: str = Field(description="文章摘要")
    sentiment: Optional[str] = Field(default=None, description="情感倾向")

# 自动转换为JSON Schema
schema = Article.model_json_schema()
```

---

## 四、最佳实践

### 4.1 Schema设计原则

| 原则 | 说明 |
|------|------|
| 简洁性 | 只定义必要字段，避免过于复杂的嵌套 |
| 明确性 | 使用description描述字段含义 |
| 可选性 | 合理使用Optional处理可能缺失的字段 |
| 类型准确 | 选择合适的数据类型 |

### 4.2 错误处理

```python
from pydantic import ValidationError

try:
    person = Person.model_validate_json(response_content)
except ValidationError as e:
    print(f"输出格式错误: {e}")
    # 处理格式错误
```

### 4.3 性能优化

- 使用`enum`限制可选值范围
- 避免过深的嵌套层级
- 对于大量数据，考虑分批处理

---

## 五、与其他技术的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI应用架构                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Prompt工程 ─────────┐                                         │
│        │               │                                        │
│        ▼               ▼                                        │
│   Structured Output    Function Call                            │
│        │               │                                        │
│        │               ▼                                        │
│        │          工具调用                                       │
│        │               │                                        │
│        └───────────────┼────────────────────┐                   │
│                        ▼                    ▼                   │
│                   数据处理              API集成                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、学习资源

### 6.1 官方文档

- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Pydantic文档](https://docs.pydantic.dev/)
- [JSON Schema规范](https://json-schema.org/)

### 6.2 相关教程

- [Learn Prompting - Structured Output](https://learnprompting.org/)
- [OpenAI Cookbook - Structured Output](https://github.com/openai/openai-cookbook)

---

[← 上一篇](02-Function Call详解.md) | [返回目录](../README.md) | [下一篇 →](04-A2A协议基础.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
