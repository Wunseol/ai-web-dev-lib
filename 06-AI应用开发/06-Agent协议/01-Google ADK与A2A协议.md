# Google ADK与A2A协议

> **Google ADK与A2A协议**：Google Agent Development Kit 与 Agent-to-Agent 通信协议

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Google ADK](https://github.com/google/adk-python)
> **GitHub**：[google/adk-python](https://github.com/google/adk-python) · [google/A2A](https://github.com/google/A2A)

⚠️ **版本变更警告**：Google ADK和A2A协议为较新项目，API可能随版本变化。请以官方文档为准。

---

## 一、Google ADK是什么

### 1.1 定义

Google ADK（Agent Development Kit）是Google推出的开源Agent开发框架，支持构建能够与Google生态系统深度集成的AI Agent。A2A（Agent-to-Agent）协议是Google提出的Agent间通信标准，允许不同框架开发的Agent互相协作。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| Google生态集成 | 与Gemini、Google Cloud深度集成 |
| A2A协议 | Agent间标准化通信 |
| 多模态支持 | 文本、图像、音频、视频 |
| 开源 | 完全开源，可自定义 |

### 1.3 与OpenAI Agents SDK对比

| 特性 | Google ADK | OpenAI Agents SDK |
|------|-----------|-------------------|
| 模型 | Gemini | GPT系列 |
| Agent通信 | A2A协议 | Handoff |
| 生态 | Google Cloud | OpenAI API |
| 多模态 | 原生支持 | 支持 |

---

## 二、ADK核心概念

### 2.1 Agent定义

```python
from google.adk import Agent

agent = Agent(
    name="assistant",
    model="gemini-2.5-flash",
    instruction="你是一个有帮助的AI助手",
    tools=[...],
)
```

### 2.2 工具定义

```python
from google.adk import Tool

@Tool
def search_web(query: str) -> str:
    """搜索网页内容"""
    return f"搜索结果：{query}的相关信息..."

agent = Agent(
    name="搜索助手",
    tools=[search_web],
)
```

### 2.3 运行Agent

```python
from google.adk import Runner

runner = Runner(agent=agent)
result = await runner.run("今天天气怎么样？")
print(result)
```

---

## 三、A2A协议详解

### 3.1 什么是A2A

A2A（Agent-to-Agent）是Google提出的开放协议，允许不同框架、不同供应商开发的Agent之间进行标准化通信和协作。

### 3.2 核心概念

| 概念 | 说明 |
|------|------|
| Agent Card | Agent的能力描述卡片 |
| Task | Agent间协作的任务单元 |
| Message | Agent间的消息传递 |
| Artifact | 任务产生的输出产物 |

### 3.3 Agent Card

```json
{
  "name": "数据分析Agent",
  "description": "负责数据分析和可视化",
  "capabilities": ["data_analysis", "chart_generation"],
  "endpoint": "https://my-agent.example.com/a2a"
}
```

### 3.4 发起协作

```python
from google.a2a import A2AClient

client = A2AClient()

task = await client.send_task(
    agent_url="https://research-agent.example.com/a2a",
    message="分析2025年AI市场趋势",
)

print(task.artifacts)
```

---

## 四、多Agent协作示例

```python
from google.adk import Agent, Runner

research_agent = Agent(
    name="研究员",
    model="gemini-2.5-flash",
    instruction="你负责研究分析，提供详细的数据和趋势分析。",
)

writer_agent = Agent(
    name="写作者",
    model="gemini-2.5-flash",
    instruction="你负责将研究内容整理成清晰的报告。",
)

coordinator = Agent(
    name="协调员",
    model="gemini-2.5-pro",
    instruction="协调研究员和写作者完成任务",
    sub_agents=[research_agent, writer_agent],
)

runner = Runner(agent=coordinator)
result = await runner.run("研究AI Agent市场趋势并写报告")
```

---

## 五、最佳实践

1. **Agent粒度**：按功能域划分Agent，保持单一职责
2. **A2A安全**：Agent间通信需认证和授权
3. **错误恢复**：Agent协作失败时要有回退方案
4. **版本兼容**：A2A协议版本需保持一致
5. **监控追踪**：多Agent协作时务必记录完整调用链

---

## 六、学习资源

- [Google ADK GitHub](https://github.com/google/adk-python)
- [A2A协议规范](https://github.com/google/A2A)
- [Google AI文档](https://ai.google.dev/)

---

[上一章：OpenAI Agents SDK详解](./21-OpenAI Agents SDK详解.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队