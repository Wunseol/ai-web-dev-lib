# Agno框架

> **Agno框架**：多Agent协作框架（原Phidata），工具调用+多模态，2025年更名Agno

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Agno](https://docs.agno.ai/)

---

## 一、Agno是什么

### 1.1 定义
Agno（原Phidata）是一个多Agent协作开发框架，专注于构建具有工具调用和多模态能力的AI Agent。2025年正式更名为Agno，提供Agent、工具、知识库三大核心抽象，支持多Agent协作、多模态处理和丰富的工具集成，是构建生产级AI Agent的高效选择。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 多Agent协作 | 支持多个Agent协同工作，各司其职 |
| 工具调用 | 内置丰富工具，支持自定义工具扩展 |
| 多模态 | 支持文本、图像、音频等多模态输入输出 |
| 知识库 | 内置向量知识库，支持RAG检索 |
| Agent UI | 提供开箱即用的Agent交互界面 |
| 多模型支持 | 统一接口支持OpenAI、Anthropic、Gemini、Ollama等 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 多Agent系统 | 多个专业Agent协作完成复杂任务 |
| 工具型Agent | 需要调用外部API和工具的智能助手 |
| 多模态应用 | 处理图像、文档等多模态数据的Agent |
| RAG问答 | 基于知识库的智能问答系统 |
| 自动化工作流 | Agent驱动的业务流程自动化 |

---

## 二、核心概念

### 2.1 Agent
Agent是Agno的核心抽象，封装了模型、工具和指令：

```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat

agent = Agent(
    model=OpenAIChat(id="gpt-4o-mini"),
    instructions=["你是一个Python编程专家", "用中文回答问题"],
    markdown=True,
)

agent.print_response("如何实现快速排序？")
```

### 2.2 工具（Tools）
Agno提供丰富的内置工具，也支持自定义工具：

| 工具类别 | 示例 | 说明 |
|----------|------|------|
| 搜索工具 | DuckDuckGoTools | 网络搜索 |
| 计算工具 | CalculatorTools | 数学计算 |
| 文件工具 | FileTools | 文件读写 |
| 数据库工具 | PostgreSQLTools | 数据库查询 |
| Web工具 | ScrapeTools | 网页抓取 |
| 金融工具 | YFinanceTools | 股票数据 |

```python
from agno.tools.duckduckgo import DuckDuckGoTools

agent = Agent(
    model=OpenAIChat(id="gpt-4o-mini"),
    tools=[DuckDuckGoTools()],
    instructions=["使用搜索工具获取最新信息"],
)
```

### 2.3 知识库（Knowledge）
Agno内置向量知识库，支持多种向量数据库后端：

```python
from agno.knowledge.pdf import PDFUrlKnowledgeBase
from agno.vectordb.lancedb import LanceDb

knowledge = PDFUrlKnowledgeBase(
    urls=["https://example.com/doc.pdf"],
    vector_db=LanceDb(table_name="docs"),
)

agent = Agent(
    model=OpenAIChat(id="gpt-4o-mini"),
    knowledge=knowledge,
    instructions=["根据知识库内容回答问题"],
)
```

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Agno | 多Agent/工具调用/多模态/知识库 | 多Agent协作/工具型Agent |
| CrewAI | 角色扮演/流程驱动/多Agent | 多角色协作/流程化任务 |
| AutoGen | 多Agent对话/微软出品 | 多Agent研究/对话式协作 |
| LangChain | 生态丰富/链式调用 | 通用AI应用/快速开发 |
| Pydantic AI | 类型安全/结构化输出 | 企业级Agent/数据验证 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install agno
```

### 4.2 Agent创建
```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat

agent = Agent(
    model=OpenAIChat(id="gpt-4o-mini"),
    instructions=[
        "你是一个数据分析专家",
        "帮助用户分析数据并提供建议",
        "用中文回答",
    ],
    markdown=True,
    show_tool_calls=True,
)

agent.print_response("分析一下电商用户行为数据的常见指标")
```

### 4.3 工具集成
```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat
from agno.tools.duckduckgo import DuckDuckGoTools
from agno.tools.yfinance import YFinanceTools

agent = Agent(
    model=OpenAIChat(id="gpt-4o-mini"),
    tools=[
        DuckDuckGoTools(),
        YFinanceTools(stock_price=True, company_info=True),
    ],
    instructions=["你是一个金融分析助手，可以搜索新闻和查询股票数据"],
)

agent.print_response("分析一下苹果公司最新的股价和新闻")
```

### 4.4 多Agent协作
```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat
from agno.tools.duckduckgo import DuckDuckGoTools
from agno.tools.yfinance import YFinanceTools

research_agent = Agent(
    name="研究员",
    model=OpenAIChat(id="gpt-4o-mini"),
    tools=[DuckDuckGoTools()],
    instructions=["负责搜索和整理相关信息"],
)

finance_agent = Agent(
    name="金融分析师",
    model=OpenAIChat(id="gpt-4o-mini"),
    tools=[YFinanceTools(stock_price=True)],
    instructions=["负责分析股票和财务数据"],
)

agent = Agent(
    name="协调员",
    model=OpenAIChat(id="gpt-4o-mini"),
    team=[research_agent, finance_agent],
    instructions=["协调团队成员完成用户请求，综合各成员的分析结果"],
)

agent.print_response("分析特斯拉的投资价值")
```

### 4.5 多模态处理
```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat

agent = Agent(
    model=OpenAIChat(id="gpt-4o"),
    instructions=["你是一个图像分析专家，用中文描述和分析图片"],
)

agent.print_response(
    message="请分析这张图片",
    images=["https://example.com/image.jpg"],
)
```

---

## 五、最佳实践

1. **单一职责Agent**：每个Agent只负责一个领域，通过多Agent协作处理复杂任务
2. **工具最小化**：只给Agent提供必要的工具，过多工具会降低选择准确率
3. **知识库预热**：使用前先加载知识库数据，避免首次查询时的延迟
4. **指令明确**：给Agent的instructions要具体明确，包含角色定义和行为约束
5. **流式输出**：生产环境使用流式响应，提升用户交互体验

---

## 六、学习资源

- [Agno官方文档](https://docs.agno.ai/)
- [Agno GitHub仓库](https://github.com/agno-agi/agno)
- [Agno示例集](https://docs.agno.ai/examples)
- [Agno Cookbook](https://github.com/agno-agi/agno-cookbook)
- [Agno社区Discord](https://discord.gg/agno)

---

[← 上一篇](10-DSPy编程框架.md) | [返回目录](../README.md)
