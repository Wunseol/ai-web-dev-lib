# CrewAI详解（开源）

> **CrewAI**：多Agent协作框架

> **官方文档**：[CrewAI Docs](https://docs.crewai.com/)
> **GitHub**：[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)
> **最新版本**：v1.14.3 (2026-04)
> **GitHub Stars**：44.7k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：CrewAI API可能随版本变化，本文档基于v1.14.3编写。请以[官方文档](https://docs.crewai.com/)为准。

📌 **版本要求**：
- Python >= 3.10
- crewai >= 1.10.0
- crewai-tools >= 0.10.0

CrewAI（开源）是多Agent协作框架，支持多个AI Agent协同完成任务，适合团队协作场景。

---

## 一、是什么

CrewAI（开源）是一个开源的多Agent协作框架，允许创建多个具有不同角色和能力的AI Agent，协同完成复杂任务。

### 应用场景

| 场景 | 说明 |
|------|------|
| 研究报告 | 多角色协作完成研究报告 |
| 内容创作 | 编辑、作者、审核协作 |
| 代码开发 | 架构师、开发者、测试协作 |
| 商业分析 | 分析师、研究员、顾问协作 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 多Agent协作 | 多个Agent分工合作 |
| 角色定义 | 为每个Agent定义角色和任务 |
| 工具共享 | Agent间共享工具和知识 |
| 灵活编排 | 支持顺序、并行等多种协作模式 |
| 开源免费 | 完全开源，可商用 |
| 易于扩展 | 支持自定义Agent和工具 |

---

## 三、安装部署

### 3.1 安装CrewAI

```bash
pip install crewai
pip install 'crewai[tools]'
```

### 3.2 验证安装

```python
import crewai
print(crewai.__version__)
```

---

## 四、快速开始

### 4.1 创建Agent

```python
from crewai import Agent

researcher = Agent(
    role="研究员",
    goal="收集和分析信息",
    backstory="你是一位经验丰富的研究员，擅长从各种来源收集和分析信息",
    verbose=True,
    allow_delegation=False
)

writer = Agent(
    role="写作专家",
    goal="撰写高质量文章",
    backstory="你是一位专业的写作专家，擅长将复杂信息转化为易读的文章",
    verbose=True,
    allow_delegation=True
)
```

### 4.2 创建任务

```python
from crewai import Task

research_task = Task(
    description="研究AI技术的最新发展趋势",
    expected_output="一份包含关键发现和数据的详细报告",
    agent=researcher
)

write_task = Task(
    description="根据研究结果撰写一篇技术文章",
    expected_output="一篇结构清晰、内容丰富的技术文章",
    agent=writer
)
```

### 4.3 创建团队并执行

```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff()
print(result)
```

---

## 五、核心组件详解

### 5.1 Agent配置

```python
from crewai import Agent

agent = Agent(
    role="角色名称",
    goal="目标描述",
    backstory="背景故事",
    verbose=True,
    allow_delegation=False,
    max_iter=15,
    max_rpm=100,
    llm="gpt-4",
    tools=[]
)
```

**参数说明**：

| 参数 | 说明 |
|------|------|
| role | Agent的角色 |
| goal | Agent的目标 |
| backstory | Agent的背景故事 |
| verbose | 是否输出详细日志 |
| allow_delegation | 是否允许委托任务 |
| max_iter | 最大迭代次数 |
| max_rpm | 每分钟最大请求数 |
| llm | 使用的大模型 |
| tools | 可用的工具列表 |

### 5.2 Task配置

```python
from crewai import Task

task = Task(
    description="任务描述",
    expected_output="期望输出",
    agent=agent,
    tools=[tool1, tool2],
    context=[previous_task],
    output_file="output.md"
)
```

### 5.3 Crew配置

```python
from crewai import Crew, Process

crew = Crew(
    agents=[agent1, agent2],
    tasks=[task1, task2],
    process=Process.sequential,
    verbose=True,
    memory=True,
    manager_llm="gpt-4"
)
```

**Process类型**：

| 类型 | 说明 |
|------|------|
| sequential | 顺序执行任务 |
| hierarchical | 层级管理，由Manager分配任务 |

---

## 六、工具集成

### 6.1 内置工具

```python
from crewai_tools import (
    SerperDevTool,
    ScrapeWebsiteTool,
    FileReadTool,
    DirectoryReadTool
)

search_tool = SerperDevTool()
scrape_tool = ScrapeWebsiteTool()
file_read_tool = FileReadTool()

researcher = Agent(
    role="研究员",
    goal="收集信息",
    backstory="...",
    tools=[search_tool, scrape_tool]
)
```

### 6.2 自定义工具

```python
from crewai_tools import tool

@tool("数据库查询工具")
def query_database(query: str) -> str:
    """执行数据库查询并返回结果"""
    return f"查询结果: {query}"

agent = Agent(
    role="数据分析师",
    goal="分析数据",
    backstory="...",
    tools=[query_database]
)
```

### 6.3 LangChain工具

```python
from langchain_community.tools import DuckDuckGoSearchRun
from crewai import Agent

search = DuckDuckGoSearchRun()

agent = Agent(
    role="搜索专家",
    goal="搜索信息",
    backstory="...",
    tools=[search]
)
```

---

## 七、实战案例

### 7.1 研究报告生成

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, ScrapeWebsiteTool

search_tool = SerperDevTool()
scrape_tool = ScrapeWebsiteTool()

researcher = Agent(
    role="高级研究员",
    goal="深入研究指定主题",
    backstory="你是一位经验丰富的研究员，擅长从各种来源收集和分析信息",
    tools=[search_tool, scrape_tool],
    verbose=True
)

analyst = Agent(
    role="数据分析师",
    goal="分析数据并提取洞察",
    backstory="你是一位专业的数据分析师，擅长从数据中发现规律和趋势",
    verbose=True
)

writer = Agent(
    role="技术写作专家",
    goal="撰写清晰、专业的技术报告",
    backstory="你是一位资深技术写作专家，擅长将复杂信息转化为易读的报告",
    verbose=True
)

research_task = Task(
    description="研究{topic}的最新发展趋势",
    expected_output="包含关键发现、数据和来源的详细研究报告",
    agent=researcher
)

analysis_task = Task(
    description="分析研究结果，提取关键洞察",
    expected_output="结构化的分析报告，包含主要发现和建议",
    agent=analyst,
    context=[research_task]
)

writing_task = Task(
    description="根据研究和分析结果撰写最终报告",
    expected_output="一份完整的技术报告，包含摘要、正文和结论",
    agent=writer,
    output_file="report.md"
)

crew = Crew(
    agents=[researcher, analyst, writer],
    tasks=[research_task, analysis_task, writing_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff(inputs={"topic": "AI Agent技术"})
print(result)
```

### 7.2 代码开发团队

```python
from crewai import Agent, Task, Crew, Process

architect = Agent(
    role="软件架构师",
    goal="设计系统架构",
    backstory="你是一位经验丰富的软件架构师",
    verbose=True
)

developer = Agent(
    role="Python开发者",
    goal="实现功能代码",
    backstory="你是一位专业的Python开发者",
    verbose=True
)

tester = Agent(
    role="测试工程师",
    goal="编写测试用例",
    backstory="你是一位严谨的测试工程师",
    verbose=True
)

design_task = Task(
    description="设计{feature}的系统架构",
    expected_output="架构设计文档",
    agent=architect
)

develop_task = Task(
    description="根据架构设计实现{feature}",
    expected_output="Python代码文件",
    agent=developer,
    context=[design_task]
)

test_task = Task(
    description="为{feature}编写测试用例",
    expected_output="测试代码文件",
    agent=tester,
    context=[develop_task]
)

crew = Crew(
    agents=[architect, developer, tester],
    tasks=[design_task, develop_task, test_task],
    process=Process.sequential
)

result = crew.kickoff(inputs={"feature": "用户认证系统"})
```

### 7.3 层级管理模式

```python
from crewai import Agent, Task, Crew, Process

manager = Agent(
    role="项目经理",
    goal="协调团队完成任务",
    backstory="你是一位经验丰富的项目经理",
    verbose=True
)

worker1 = Agent(
    role="研究员",
    goal="收集信息",
    backstory="...",
    verbose=True
)

worker2 = Agent(
    role="分析师",
    goal="分析数据",
    backstory="...",
    verbose=True
)

task = Task(
    description="完成市场调研报告",
    expected_output="完整的市场调研报告",
    agent=manager
)

crew = Crew(
    agents=[worker1, worker2],
    tasks=[task],
    process=Process.hierarchical,
    manager_llm="gpt-4",
    verbose=True
)

result = crew.kickoff()
```

---

## 八、与其他框架对比

| 对比项 | CrewAI | LangChain Agent | AutoGPT |
|--------|--------|-----------------|---------|
| 多Agent | 是 | 否 | 否 |
| 角色定义 | 强 | 弱 | 中 |
| 协作模式 | 多种 | 单一 | 单一 |
| 易用性 | 高 | 中 | 中 |
| 灵活性 | 高 | 高 | 中 |

---

## 九、学习资源

- [CrewAI官方文档](https://docs.crewai.com/)
- [CrewAI GitHub](https://github.com/crewAIInc/crewAI)
- [CrewAI示例](https://github.com/crewAIInc/crewAI-examples)
- [CrewAI工具](https://github.com/crewAIInc/crewAI-tools)

---

[← 上一篇](06-AutoGen详解.md) | [返回目录](../README.md) | [下一篇 →](08-Semantic Kernel详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
