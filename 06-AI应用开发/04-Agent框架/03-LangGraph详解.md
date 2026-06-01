# LangGraph详解（开源）

> **LangGraph**：LangChain生态的图结构工作流框架

> **官方文档**：[LangGraph Docs](https://langchain-ai.github.io/langgraph/)
> **GitHub**：[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
> **最新版本**：v1.1.9 (2026-04)
> **GitHub Stars**：50k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：LangGraph API可能随版本变化，本文档基于v1.1.9编写。请以[官方文档](https://langchain-ai.github.io/langgraph/)为准。

📌 **版本要求**：

- Python >= 3.10
- langgraph >= 1.0.0
- langchain-core >= 0.3.0

---

## 一、是什么

LangGraph是LangChain生态的图结构工作流框架，专门用于构建复杂的Agent应用。它采用图结构设计工作流，支持循环、分支和状态管理，是开发复杂Agent系统的首选工具。

**核心定位**：图结构Agent工作流框架，支持复杂状态管理。

**官方文档**：https://langchain-ai.github.io/langgraph/

**GitHub**：https://github.com/langchain-ai/langgraph

---

## 二、核心特点

### 2.1 图结构设计

| 特点       | 说明        |
| -------- | --------- |
| 节点(Node) | 工作流中的处理单元 |
| 边(Edge)  | 节点之间的连接关系 |
| 条件边      | 支持条件分支    |
| 循环支持     | 支持工作流循环   |

### 2.2 状态管理

| 功能    | 说明        |
| ----- | --------- |
| 状态定义  | 定义工作流状态结构 |
| 状态更新  | 节点可更新状态   |
| 状态持久化 | 支持状态检查点   |
| 状态恢复  | 支持从检查点恢复  |

### 2.3 核心功能

| 功能      | 说明          |
| ------- | ----------- |
| 工作流设计   | 可视化设计工作流    |
| Agent构建 | 构建复杂Agent系统 |
| 工具调用    | 集成外部工具      |
| 人机协作    | 支持人工介入      |
| 流式输出    | 支持流式响应      |

---

## 三、安装使用

### 3.1 安装

**pip安装**：

```bash
pip install langgraph
```

**完整安装**：

```bash
pip install langgraph langchain-openai
```

### 3.2 基本示例

**简单工作流**：

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

# 定义状态
class State(TypedDict):
    messages: list
    count: int

# 定义节点
def node_a(state: State):
    return {"count": state["count"] + 1}

def node_b(state: State):
    return {"count": state["count"] * 2}

# 构建图
graph = StateGraph(State)
graph.add_node("a", node_a)
graph.add_node("b", node_b)
graph.add_edge("a", "b")
graph.add_edge("b", END)
graph.set_entry_point("a")

# 编译并运行
app = graph.compile()
result = app.invoke({"messages": [], "count": 1})
print(result)
```

### 3.3 条件分支

```python
from langgraph.graph import StateGraph, END

def route_decision(state: State):
    if state["count"] > 10:
        return "path_a"
    return "path_b"

graph = StateGraph(State)
graph.add_node("start", start_node)
graph.add_node("path_a", node_a)
graph.add_node("path_b", node_b)
graph.add_conditional_edges("start", route_decision)
graph.add_edge("path_a", END)
graph.add_edge("path_b", END)
```

### 3.4 Agent示例

```python
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI

# 定义工具
def search_tool(query: str) -> str:
    return f"搜索结果: {query}"

def calculator_tool(expression: str) -> str:
    return str(eval(expression))

# 创建Agent
model = ChatOpenAI(model="gpt-4")
tools = [search_tool, calculator_tool]

agent = create_react_agent(model, tools)

# 运行Agent
result = agent.invoke({
    "messages": [("user", "计算 123 * 456")]
})
print(result)
```

### 3.5 状态检查点

```python
from langgraph.checkpoint.memory import MemorySaver

# 创建检查点存储
checkpointer = MemorySaver()

# 编译时添加检查点
app = graph.compile(checkpointer=checkpointer)

# 运行并保存状态
config = {"configurable": {"thread_id": "conversation-1"}}
result = app.invoke({"messages": []}, config)

# 恢复状态
result = app.invoke({"messages": [("user", "继续")]}, config)
```

---

## 四、应用场景

### 4.1 复杂Agent

| 场景    | 使用方式       |
| ----- | ---------- |
| 多步骤任务 | 设计多节点工作流   |
| 条件分支  | 根据条件选择不同路径 |
| 循环处理  | 循环执行直到满足条件 |
| 错误处理  | 设计错误处理节点   |

### 4.2 人机协作

| 场景   | 使用方式          |
| ---- | ------------- |
| 人工审核 | 在关键节点暂停等待人工确认 |
| 人工输入 | 需要人工输入时暂停     |
| 人工决策 | 人工选择工作流路径     |

### 4.3 多Agent协作

| 场景      | 使用方式          |
| ------- | ------------- |
| Agent分工 | 不同Agent处理不同任务 |
| Agent协作 | Agent之间传递信息   |
| Agent监督 | 监督Agent协调工作   |

---

## 五、高级功能

### 5.1 流式输出

```python
async for event in app.astream_events({"messages": []}):
    print(event)
```

### 5.2 子图

```python
from langgraph.graph import StateGraph

# 创建子图
sub_graph = StateGraph(SubState)
sub_graph.add_node("sub_a", sub_node_a)
sub_graph.add_node("sub_b", sub_node_b)

# 在主图中使用子图
main_graph = StateGraph(MainState)
main_graph.add_node("subgraph", sub_graph.compile())
```

### 5.3 持久化

```python
from langgraph.checkpoint.sqlite import SqliteSaver

# 使用SQLite持久化
with SqliteSaver("checkpoints.db") as checkpointer:
    app = graph.compile(checkpointer=checkpointer)
```

---

## 六、与其他框架对比

| 对比项   | LangGraph | LangChain Agent | CrewAI |
| ----- | --------- | --------------- | ------ |
| 工作流设计 | 图结构       | 链式              | 团队式    |
| 状态管理  | 强         | 弱               | 中      |
| 循环支持  | 原生        | 有限              | 中      |
| 学习曲线  | 中         | 低               | 低      |
| 适用场景  | 复杂Agent   | 简单Agent         | 多Agent |

---

## 七、最佳实践

### 7.1 设计原则

1. **单一职责**：每个节点只做一件事
2. **状态最小化**：只存储必要的状态
3. **错误处理**：设计错误处理节点
4. **可观测性**：添加日志和追踪

### 7.2 性能优化

1. **并行执行**：使用并行节点
2. **状态检查点**：定期保存状态
3. **流式处理**：使用流式输出
4. **缓存**：缓存重复计算结果

---

## 八、学习内容与深度

| 深度  | 学习内容               | 学习要点             | 验收标准             |
| --- | ------------------ | ---------------- | ---------------- |
| 了解  | LangGraph是什么       | 图结构工作流、核心概念、应用场景 | 能说出LangGraph核心功能 |
| 掌握  | 使用LangGraph构建Agent | 节点定义、边连接、状态管理    | 能独立构建Agent应用     |
| 精通  | 设计复杂Agent系统        | 子图、持久化、性能优化      | 能设计复杂Agent系统     |

---

## 九、学习资源

- [LangGraph官方文档](https://langchain-ai.github.io/langgraph/)
- [LangGraph GitHub](https://github.com/langchain-ai/langgraph)
- [LangChain文档](https://python.langchain.com/)
- [LangGraph教程](https://langchain-ai.github.io/langgraph/tutorials/)

---

[← 上一篇](02-LangChain基础.md) | [返回目录](../README.md) | [下一篇 →](04-OpenAI Agents SDK详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
