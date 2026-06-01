# LangChain基础

> **LangChain**：AI应用开发核心框架

> **官方文档**：[LangChain Python](https://python.langchain.com/)
> **GitHub**：[langchain-ai/langchain](https://github.com/langchain-ai/langchain)
> **最新版本**：langchain-core v1.3.0
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：LangChain v0.3.0后API有较大变化，本文档基于最新版本编写。请以[官方文档](https://python.langchain.com/)为准。

📌 **版本要求**：

- Python >= 3.8
- langchain >= 0.3.0
- langchain-core >= 0.3.0
- langgraph >= 1.0.0

---

## 一、是什么

LangChain是一个开源框架，用于开发基于大语言模型（LLM）的应用程序。它提供了标准化的接口和工具，简化了LLM应用的开发过程。

### 能做什么

- 构建对话机器人
- 开发AI Agent
- 实现RAG知识库问答
- 构建文档分析应用
- 自动化工作流

### 学习前置条件

- Python基础（变量、函数、类）
- 了解API调用
- 了解大模型基本概念

---

## 二、环境准备

### 2.1 安装步骤

```bash
# 安装LangChain核心包
pip install langchain

# 安装LangChain社区包
pip install langchain-community

# 安装LangChain OpenAI集成
pip install langchain-openai

# 安装LangChain核心组件
pip install langchain-core
```

### 2.2 环境验证

```python
import langchain
print(langchain.__version__)
```

### 2.3 API Key配置

**方式1：环境变量**

```bash
# Windows
set DEEPSEEK_API_KEY=your-api-key

# Linux/Mac
export DEEPSEEK_API_KEY=your-api-key
```

**方式2：代码中配置**

```python
import os
os.environ["DEEPSEEK_API_KEY"] = "your-api-key"
```

---

## 三、核心概念

### 3.1 架构概览

```
┌─────────────────────────────────────────────────────────┐
│                    LangChain 架构                        │
├─────────────────────────────────────────────────────────┤
│  应用层：Chain / Agent / Application                     │
├─────────────────────────────────────────────────────────┤
│  能力层：Memory / Tools / RAG                            │
├─────────────────────────────────────────────────────────┤
│  核心层：Model I/O (Prompt / LLM / Output Parser)        │
└─────────────────────────────────────────────────────────┘
```

### 3.2 核心组件

| 组件        | 说明    | 作用     |
| --------- | ----- | ------ |
| LLM       | 大语言模型 | 生成文本   |
| Prompt    | 提示词模板 | 格式化输入  |
| Chain     | 链     | 组合多个组件 |
| Agent     | 智能代理  | 自主决策执行 |
| Memory    | 记忆    | 存储对话历史 |
| Tool      | 工具    | 扩展模型能力 |
| Retriever | 检索器   | 检索相关文档 |

---

## 四、快速开始

### 4.1 第一个示例

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 1. 创建模型
model = ChatOpenAI(
    model="deepseek-chat",
    base_url="https://api.deepseek.com",
    api_key="your-api-key"
)

# 2. 创建提示词模板
prompt = ChatPromptTemplate.from_template("给我讲一个关于{topic}的笑话")

# 3. 创建输出解析器
parser = StrOutputParser()

# 4. 创建链
chain = prompt | model | parser

# 5. 执行链
result = chain.invoke({"topic": "程序员"})
print(result)
```

### 4.2 使用DeepSeek

```python
from langchain_openai import ChatOpenAI

# DeepSeek兼容OpenAI接口
llm = ChatOpenAI(
    model="deepseek-chat",
    base_url="https://api.deepseek.com",
    api_key="your-deepseek-api-key",
    temperature=0.7
)

# 直接调用
response = llm.invoke("你好，请介绍一下自己")
print(response.content)
```

---

## 五、核心组件详解

### 5.1 Prompt Templates

**字符串模板**：

```python
from langchain_core.prompts import PromptTemplate

template = PromptTemplate.from_template("告诉我关于{topic}的{count}个事实")
prompt = template.format(topic="Python", count="3")
```

**聊天模板**：

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有帮助的助手"),
    ("user", "{input}")
])
```

### 5.2 LLM调用

**同步调用**：

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="deepseek-chat", base_url="https://api.deepseek.com")

# 单次调用
response = llm.invoke("你好")
print(response.content)

# 批量调用
responses = llm.batch(["你好", "再见"])
```

**流式输出**：

```python
for chunk in llm.stream("讲一个故事"):
    print(chunk.content, end="", flush=True)
```

### 5.3 Output Parsers

**字符串解析器**：

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
result = parser.parse(llm_response)
```

**JSON解析器**：

```python
from langchain_core.output_parsers import JsonOutputParser
from pydantic import BaseModel, Field

class Person(BaseModel):
    name: str = Field(description="姓名")
    age: int = Field(description="年龄")

parser = JsonOutputParser(pydantic_object=Person)
```

### 5.4 Chains

**简单链**：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_template("翻译以下文本为英文：{text}")
model = ChatOpenAI(model="deepseek-chat", base_url="https://api.deepseek.com")
parser = StrOutputParser()

chain = prompt | model | parser

result = chain.invoke({"text": "你好，世界"})
print(result)
```

---

## 六、LangGraph简介

### 6.1 是什么

LangGraph是LangChain生态中的图编排框架，用于构建有状态、多角色的AI应用，特别适合复杂的Agent工作流。

### 6.2 特点

| 特点   | 说明        |
| ---- | --------- |
| 图结构  | 支持复杂的流程控制 |
| 有状态  | 内置状态管理    |
| 循环支持 | 支持循环和条件分支 |
| 可视化  | 支持流程可视化   |

### 6.3 安装

```bash
pip install langgraph
```

---

## 七、学习资源

- [LangChain官方文档](https://python.langchain.com/)
- [LangChain GitHub](https://github.com/langchain-ai/langchain)
- [LangGraph官方文档](https://langchain-ai.github.io/langgraph/)
- [DeepSeek开放平台](https://platform.deepseek.com/)

---

[← 上一篇](01-AI Agent开发.md) | [返回目录](../README.md) | [下一篇 →](03-LangGraph详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
