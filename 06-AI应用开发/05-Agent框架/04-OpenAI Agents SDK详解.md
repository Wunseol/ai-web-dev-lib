# OpenAI Agents SDK详解

> **OpenAI Agents SDK**：OpenAI官方Agent开发框架

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
> **GitHub**：[openai/openai-agents-python](https://github.com/openai/openai-agents-python)

⚠️ **版本变更警告**：OpenAI Agents SDK为较新框架，API可能随版本变化。请以官方文档为准。

---

## 一、OpenAI Agents SDK是什么

### 1.1 定义

OpenAI Agents SDK是OpenAI官方推出的轻量级Agent开发框架，提供Agent定义、工具调用、Handoff（交接）等核心能力。相比LangChain等第三方框架，它与OpenAI模型深度集成，使用更简洁。

### 1.2 核心特点

| 特点           | 说明            |
| ------------ | ------------- |
| 官方出品         | 与OpenAI模型深度优化 |
| 轻量简洁         | 最少代码实现Agent   |
| Handoff机制    | Agent间智能交接    |
| 内置Guardrails | 输入/输出安全护栏     |
| Tracing      | 内置运行追踪        |

### 1.3 与其他框架对比

| 特性      | OpenAI Agents SDK | LangChain/LangGraph | CrewAI   |
| ------- | ----------------- | ------------------- | -------- |
| 开发者     | OpenAI            | LangChain           | CrewAI   |
| 复杂度     | 低                 | 中-高                 | 中        |
| 模型绑定    | OpenAI            | 多模型                 | 多模型      |
| Handoff | 原生支持              | 需自实现                | 需自实现     |
| 适用场景    | OpenAI生态          | 通用Agent             | 多Agent协作 |

---

## 二、核心概念

### 2.1 Agent

Agent是基本执行单元，包含指令、工具和交接能力。

```python
from agents import Agent

agent = Agent(
    name="助手",
    instructions="你是一个有帮助的AI助手",
    tools=[...],
)
```

### 2.2 Tool

Tool是Agent可调用的函数。

```python
from agents import function_tool

@function_tool
def get_weather(city: str) -> str:
    """获取指定城市的天气"""
    return f"{city}今天晴天，25°C"

agent = Agent(
    name="天气助手",
    tools=[get_weather],
)
```

### 2.3 Handoff

Handoff允许Agent将对话交接给另一个Agent。

```python
from agents import Agent, Runner

billing_agent = Agent(name="账单助手", instructions="处理账单相关问题")
tech_agent = Agent(name="技术支持", instructions="处理技术问题")

triage_agent = Agent(
    name="客服分流",
    instructions="根据用户问题类型，交接给合适的Agent",
    handoffs=[billing_agent, tech_agent],
)
```

---

## 三、快速上手

### 3.1 安装

```bash
pip install openai-agents
```

### 3.2 Hello World

```python
from agents import Agent, Runner

agent = Agent(
    name="助手",
    instructions="你是一个友好的中文助手，用简洁的语言回答问题。"
)

result = Runner.run_sync(agent, "什么是AI Agent？")
print(result.final_output)
```

### 3.3 带工具的Agent

```python
from agents import Agent, Runner, function_tool

@function_tool
def search_knowledge(query: str) -> str:
    """搜索知识库"""
    return f"关于'{query}'的搜索结果：..."

@function_tool
def calculate(expression: str) -> str:
    """计算数学表达式"""
    try:
        return str(eval(expression))
    except Exception as e:
        return f"计算错误：{e}"

agent = Agent(
    name="智能助手",
    instructions="你可以搜索知识库和进行计算，根据用户需求选择合适的工具。",
    tools=[search_knowledge, calculate],
)

result = Runner.run_sync(agent, "帮我计算 (15 + 27) * 3")
print(result.final_output)
```

---

## 四、Handoff详解

### 4.1 基本Handoff

```python
from agents import Agent, Runner

research_agent = Agent(
    name="研究员",
    instructions="你负责深入研究和分析问题，提供详细的分析报告。",
)

writer_agent = Agent(
    name="写作者",
    instructions="你负责将研究内容整理成清晰易读的文章。",
)

coordinator = Agent(
    name="协调员",
    instructions="根据用户需求，将任务交接给研究员或写作者。",
    handoffs=[research_agent, writer_agent],
)

result = Runner.run_sync(coordinator, "帮我研究AI Agent的发展趋势，并写一篇文章")
```

### 4.2 Handoff条件控制

```python
from agents import Agent, handoff

def should_handoff_to_billing(ctx):
    last_msg = ctx.to_input_list()[-1]["content"]
    return "账单" in last_msg or "退款" in last_msg

billing_agent = Agent(name="账单助手", instructions="处理账单问题")

agent = Agent(
    name="客服",
    handoffs=[handoff(billing_agent, condition=should_handoff_to_billing)],
)
```

---

## 五、Guardrails（安全护栏）

### 5.1 输入护栏

```python
from agents import Agent, GuardrailFunctionOutput, input_guardrail

@input_guardrail
async def check_input(ctx, agent, input_data):
    """检查输入是否包含敏感信息"""
    sensitive_keywords = ["密码", "身份证号", "银行卡"]
    for keyword in sensitive_keywords:
        if keyword in str(input_data):
            return GuardrailFunctionOutput(
                output_info=f"检测到敏感关键词：{keyword}",
                tripwire_triggered=True
            )
    return GuardrailFunctionOutput(output_info="输入安全", tripwire_triggered=False)

agent = Agent(
    name="安全助手",
    input_guardrails=[check_input],
)
```

---

## 六、与MCP集成

```python
from agents import Agent, Runner
from agents.mcp import MCPServerStdio

mcp_server = MCPServerStdio(
    "python",
    args=["my_mcp_server.py"],
)

agent = Agent(
    name="MCP助手",
    instructions="使用MCP工具完成任务",
    mcp_servers=[mcp_server],
)

result = await Runner.run(agent, "读取当前目录的文件列表")
```

---

## 七、最佳实践

1. **单一职责**：每个Agent只负责一类任务
2. **指令清晰**：instructions决定Agent行为，务必详细明确
3. **工具最小化**：只给Agent必要的工具，避免选择困难
4. **Handoff链路短**：避免过长的Agent交接链
5. **Guardrails必设**：生产环境必须设置输入/输出护栏

---

## 八、学习资源

- [OpenAI Agents SDK文档](https://openai.github.io/openai-agents-python/)
- [GitHub仓库](https://github.com/openai/openai-agents-python)
- [OpenAI官方示例](https://github.com/openai/openai-agents-python/tree/main/examples)

---

[上一章：MCP协议详解](./20-MCP协议详解.md) | [下一章：Google ADK与A2A协议](./22-Google ADK与A2A协议.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队