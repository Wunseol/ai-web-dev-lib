# AI Agent开发

> **AI Agent开发**：LangChain与Agent开发

> **文档版本**：v1.1
> **更新时间**：2026-04-27
> **官方文档**：[LangChain Agent](https://python.langchain.com/docs/modules/agents/)
> **LangGraph文档**：[LangGraph](https://langchain-ai.github.io/langgraph/)

⚠️ **版本变更警告**：Agent开发框架更新频繁，API可能随版本变化。请以各框架官方文档为准。

📌 **版本要求**：

- Python >= 3.8
- langchain >= 0.3.0
- langgraph >= 1.0.0
- crewai >= 0.4.0

---

## 一、Agent是什么

AI Agent是能够自主完成任务的AI系统，具备感知、决策、执行能力。它可以根据用户需求，自主规划任务步骤，调用工具完成任务。

### 核心能力

| 能力  | 说明        |
| --- | --------- |
| 感知  | 理解环境和用户需求 |
| 决策  | 规划任务步骤    |
| 执行  | 调用工具完成任务  |
| 反思  | 评估结果并改进   |

### Agent工作流程

```
用户输入 → 意图理解 → 任务规划 → 工具选择 → 执行 → 结果评估 → 输出
                ↑                                      ↓
                └──────────── 反思循环 ←───────────────┘
```

---

## 二、LangChain Agent

### 2.1 安装依赖

```bash
pip install langchain langchain-openai langchain-community
```

### 2.2 创建工具

```python
from langchain.tools import tool

@tool
def get_weather(city: str) -> str:
    """获取城市天气"""
    return f"{city}今天天气晴，温度25°C"

@tool
def calculate(expression: str) -> str:
    """执行数学计算"""
    try:
        result = eval(expression)
        return str(result)
    except:
        return "计算错误"

tools = [get_weather, calculate]
```

### 2.3 创建Agent

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate

# 创建模型
llm = ChatOpenAI(
    model="deepseek-chat", 
    base_url="https://api.deepseek.com",
    api_key="your-api-key"
)

# 创建提示词
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有用的助手，可以使用工具帮助用户。"),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}")
])

# 创建Agent
agent = create_tool_calling_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# 执行
result = agent_executor.invoke({"input": "北京今天天气怎么样？"})
print(result["output"])
```

### 2.4 ReAct Agent

```python
from langchain.agents import create_react_agent

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有用的助手。"),
    ("human", """回答以下问题，你可以使用以下工具：

{tools}

使用以下格式：
Question: 输入的问题
Thought: 你应该思考做什么
Action: 要采取的行动，应该是 [{tool_names}] 中的一个
Action Input: 行动的输入
Observation: 行动的结果
... (这个 Thought/Action/Action Input/Observation 可以重复N次)
Thought: 我现在知道最终答案了
Final Answer: 最终答案

开始！

Question: {input}
Thought: {agent_scratchpad}""")
])

agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
```

---

## 三、LangGraph Agent

LangGraph是LangChain生态中的图编排框架，用于构建有状态、多角色的AI应用。

### 3.1 安装

```bash
pip install langgraph
```

### 3.2 基本示例

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langchain_openai import ChatOpenAI

# 定义状态
class State(TypedDict):
    messages: list
    next_action: str

# 创建模型
llm = ChatOpenAI(model="deepseek-chat", base_url="https://api.deepseek.com")

# 定义节点
def agent_node(state: State):
    response = llm.invoke(state["messages"])
    return {"messages": state["messages"] + [response]}

# 构建图
workflow = StateGraph(State)
workflow.add_node("agent", agent_node)
workflow.set_entry_point("agent")
workflow.add_edge("agent", END)

# 编译并运行
app = workflow.compile()
result = app.invoke({"messages": [("user", "你好")]})
```

### 3.3 带工具的Agent

```python
from langgraph.prebuilt import create_react_agent

# 定义工具
@tool
def search(query: str) -> str:
    """搜索信息"""
    return f"搜索结果：{query}"

# 创建Agent
agent = create_react_agent(llm, [search])

# 运行
result = agent.invoke({"messages": [("user", "搜索Python教程")]})
```

---

## 四、CrewAI详解

### 4.1 是什么

CrewAI是多Agent协作框架，支持多个AI Agent协同完成任务，适合团队协作场景。

### 4.2 安装

```bash
pip install crewai
```

### 4.3 基本使用

```python
from crewai import Agent, Task, Crew, LLM

# 配置LLM
llm = LLM(
    model="deepseek/deepseek-chat",
    api_key="your-api-key"
)

# 定义Agent
researcher = Agent(
    role="研究员",
    goal="收集和分析信息",
    backstory="你是一位专业的研究员，擅长收集和分析信息。",
    llm=llm,
    allow_delegation=False
)

writer = Agent(
    role="写作专家",
    goal="撰写高质量文章",
    backstory="你是一位专业的写作专家，擅长将复杂信息整理成易读的文章。",
    llm=llm,
    allow_delegation=True
)

# 定义任务
research_task = Task(
    description="研究AI Agent技术的发展趋势，收集关键信息。",
    expected_output="一份包含AI Agent技术发展趋势的研究报告",
    agent=researcher
)

write_task = Task(
    description="根据研究结果，撰写一篇关于AI Agent发展趋势的文章。",
    expected_output="一篇结构清晰、内容丰富的文章",
    agent=writer
)

# 创建团队并执行
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    verbose=True
)

result = crew.kickoff()
print(result)
```

### 4.4 官方文档

- [CrewAI官方文档](https://docs.crewai.com/)
- [CrewAI GitHub](https://github.com/crewAIInc/crewAI)

---

## 五、AutoGPT详解

### 5.1 是什么

AutoGPT是最早的自主AI Agent项目，让AI能够自主设定目标、规划任务、执行操作，实现完全自主的任务完成。

### 5.2 特点

| 特点   | 说明                 |
| ---- | ------------------ |
| 自主性强 | AI自主设定和完成任务        |
| 工具调用 | 支持文件操作、网络搜索等       |
| 记忆系统 | 支持短期和长期记忆          |
| 开源社区 | GitHub 182k+ Stars |

### 5.3 安装使用

```bash
# 克隆项目
git clone https://github.com/Significant-Gravitas/AutoGPT.git
cd AutoGPT

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.template .env
# 编辑.env文件，添加API密钥

# 运行
python -m autogpt
```

### 5.4 官方文档

- [AutoGPT GitHub](https://github.com/Significant-Gravitas/AutoGPT)
- [AutoGPT文档](https://docs.agpt.co/)

---

## 六、OpenAI Agents SDK

### 6.1 是什么

OpenAI Agents SDK是OpenAI官方推出的轻量级Agent开发框架，提供Agent定义、工具调用、Handoff等核心能力。

### 6.2 安装

```bash
pip install openai-agents
```

### 6.3 基本使用

```python
from agents import Agent, Runner, function_tool

@function_tool
def get_weather(city: str) -> str:
    """获取指定城市的天气"""
    return f"{city}今天晴天，25°C"

agent = Agent(
    name="助手",
    instructions="你是一个友好的中文助手。",
    tools=[get_weather],
)

result = Runner.run_sync(agent, "北京天气怎么样？")
print(result.final_output)
```

### 6.4 Handoff机制

```python
from agents import Agent, Runner

billing_agent = Agent(name="账单助手", instructions="处理账单相关问题")
tech_agent = Agent(name="技术支持", instructions="处理技术问题")

triage_agent = Agent(
    name="客服分流",
    instructions="根据用户问题类型，交接给合适的Agent",
    handoffs=[billing_agent, tech_agent],
)

result = Runner.run_sync(triage_agent, "我想退款")
```

### 6.5 官方文档

- [OpenAI Agents SDK文档](https://openai.github.io/openai-agents-python/)
- [GitHub仓库](https://github.com/openai/openai-agents-python)

---

## 七、Computer Use与Operator

### 7.1 什么是Computer Use

Computer Use是AI Agent操作计算机的能力，让AI能够像人类一样使用鼠标、键盘操作电脑，完成浏览网页、操作软件等任务。

**核心价值**：

- AI自主操作计算机
- 完成复杂GUI任务
- 无需API即可集成
- 真正的通用Agent

### 7.2 主要产品

| 产品           | 提供商       | 特点            |
| ------------ | --------- | ------------- |
| Operator     | OpenAI    | 浏览器操作Agent    |
| Computer Use | Anthropic | Claude操作计算机能力 |
| Manus        | Manus AI  | AI Agent操作系统  |

### 7.3 Anthropic Computer Use

```python
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-3.7-sonnet-20250219",
    max_tokens=1024,
    tools=[
        {
            "type": "computer_20250124",
            "name": "computer",
            "display_width_px": 1920,
            "display_height_px": 1080,
            "display_number": 1,
        }
    ],
    messages=[
        {"role": "user", "content": "打开浏览器并搜索AI Agent"}
    ]
)
```

### 7.4 安全与限制

| 风险   | 说明         | 防护措施   |
| ---- | ---------- | ------ |
| 误操作  | AI可能执行错误操作 | 人类确认机制 |
| 数据泄露 | AI可能访问敏感数据 | 权限控制   |
| 恶意使用 | 被用于自动化攻击   | 使用限制   |

> ⚠️ **注意**：Computer Use能力强大但存在风险，生产环境需设置严格的权限控制和人类监督。

Agent安全防护详见 [Agent安全与MCP安全](../../09-网络安全/01-AI与Agent安全/04-Agent安全与MCP安全.md)

Prompt注入防御详见 [Prompt注入防御](../../09-网络安全/01-AI与Agent安全/03-Prompt注入防御.md)

---

## 八、框架对比

| 框架                | 特点        | 适用场景      | 推荐指数  |
| ----------------- | --------- | --------- | ----- |
| LangChain Agent   | 灵活强大，生态丰富 | 通用Agent开发 | ★★★★★ |
| LangGraph         | 图结构，状态管理  | 复杂工作流     | ★★★★★ |
| CrewAI            | 多Agent协作  | 团队协作场景    | ★★★★★ |
| OpenAI Agents SDK | 官方出品，轻量简洁 | OpenAI生态  | ★★★★★ |
| AutoGPT           | 自主性强      | 自主任务执行    | ★★★★☆ |

---

## 九、学习资源

### 9.1 官方文档

| 框架                | 官方文档                                           |
| ----------------- | ---------------------------------------------- |
| LangChain         | https://python.langchain.com/                  |
| LangGraph         | https://langchain-ai.github.io/langgraph/      |
| CrewAI            | https://docs.crewai.com/                       |
| AutoGPT           | https://docs.agpt.co/                          |
| OpenAI Agents SDK | https://openai.github.io/openai-agents-python/ |

### 9.2 GitHub仓库

| 框架                | GitHub                                          |
| ----------------- | ----------------------------------------------- |
| LangChain         | https://github.com/langchain-ai/langchain       |
| LangGraph         | https://github.com/langchain-ai/langgraph       |
| CrewAI            | https://github.com/crewAIInc/crewAI             |
| AutoGPT           | https://github.com/Significant-Gravitas/AutoGPT |
| OpenAI Agents SDK | https://github.com/openai/openai-agents-python  |

---

[返回目录](../README.md) | [下一篇 →](02-LangChain基础.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
