# Hermes Agent详解

> **Hermes Agent**：Nous Research开源AI Agent

> **官方文档**：[Hermes Agent](https://hermesagent.agency/)
> **GitHub**：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
> **项目状态**：活跃维护
> **最新版本**：v0.2.0 (2026-03)
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：Hermes Agent是较新的项目，API可能随版本变化。请以[官方文档](https://hermesagent.agency/)为准。

📌 **版本要求**：
- Python >= 3.10
- hermes-agent >= 0.2.0

---

## 一、是什么

Hermes Agent是Nous Research开发的开源个人AI Agent，以强大的工具调用能力和持久化记忆著称。它既可以作为日常助手使用，也是研究Agent技术的理想平台。

### 应用场景

| 场景 | 说明 |
|------|------|
| 个人助手 | 日常任务自动化 |
| 研究平台 | Agent技术研究 |
| 云端部署 | 24/7自主运行 |
| 技能扩展 | 自定义技能开发 |

---

## 二、核心特点

### 2.1 主要优势

| 特性 | 说明 |
|------|------|
| 持久化记忆 | 多层记忆架构，长期记忆保持 |
| 云端原生 | 设计用于24/7云端运行 |
| 技能库 | 可扩展的技能系统 |
| 工具调用 | 强大的Function Calling能力 |
| MCP支持 | Model Context Protocol集成 |

### 2.2 与其他Agent对比

| 特性 | Hermes Agent | AutoGPT | CrewAI |
|------|--------------|---------|--------|
| 记忆系统 | ★★★★★ | ★★★☆☆ | ★★★☆☆ |
| 云端部署 | ★★★★★ | ★★★☆☆ | ★★★★☆ |
| 工具调用 | ★★★★★ | ★★★★☆ | ★★★★☆ |
| 学习曲线 | ★★★☆☆ | ★★★☆☆ | ★★★★☆ |

---

## 三、安装部署

### 3.1 快速安装

```bash
curl -fsSL https://hermesagent.agency/install.sh | bash
```

### 3.2 手动安装

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
pip install -r requirements.txt
```

### 3.3 配置文件

```yaml
agent:
  name: "MyHermesAgent"
  model: "hermes-4"
  api_base: "https://api.openai.com/v1"
  api_key: "${OPENAI_API_KEY}"

memory:
  type: "persistent"
  storage: "./memory"
  max_tokens: 8000

skills:
  enabled:
    - web_search
    - file_operations
    - code_execution
    - email

serverless:
  provider: "modal"
  enabled: true
```

---

## 四、核心功能

### 4.1 记忆系统

**多层记忆架构**：
| 层级 | 说明 |
|------|------|
| 工作记忆 | 当前对话上下文 |
| 情景记忆 | 历史交互记录 |
| 语义记忆 | 知识和概念 |
| 技能记忆 | 学习到的技能 |

**记忆使用示例**：
```python
from hermes import HermesAgent

agent = HermesAgent()

agent.remember(
    content="用户喜欢简洁的回答",
    memory_type="preference"
)

agent.remember(
    content="项目截止日期是2026年5月1日",
    memory_type="fact"
)
```

### 4.2 技能系统

**内置技能**：
| 技能 | 说明 |
|------|------|
| web_search | 网络搜索 |
| file_operations | 文件操作 |
| code_execution | 代码执行 |
| email | 邮件发送 |
| calendar | 日历管理 |

**自定义技能**：
```python
from hermes import skill, SkillContext

@skill(
    name="weather_check",
    description="检查指定城市的天气"
)
async def check_weather(ctx: SkillContext, city: str) -> str:
    weather_data = await fetch_weather(city)
    return f"{city}当前天气：{weather_data['condition']}，温度{weather_data['temp']}°C"

agent.register_skill(check_weather)
```

### 4.3 工具调用

```python
from hermes import HermesAgent, Tool

@Tool(
    name="search_database",
    description="搜索数据库"
)
async def search_db(query: str, limit: int = 10):
    results = await db.search(query, limit)
    return results

agent = HermesAgent(tools=[search_db])

response = await agent.run("搜索最近的项目记录")
```

---

## 五、云端部署

### 5.1 Modal部署

```python
import modal

app = modal.App("hermes-agent")

image = modal.Image.from_dockerfile("""
FROM python:3.11
RUN pip install hermes-agent
""")

@app.function(image=image, schedule=modal.Period(hours=1))
async def run_agent():
    from hermes import HermesAgent
    agent = HermesAgent()
    await agent.run_scheduled_tasks()
```

### 5.2 Daytona部署

```bash
daytona create hermes-agent
daytona deploy
```

### 5.3 Docker部署

```dockerfile
FROM python:3.11

WORKDIR /app
COPY . .
RUN pip install hermes-agent

CMD ["python", "main.py"]
```

---

## 六、使用示例

### 6.1 基本对话

```python
from hermes import HermesAgent

agent = HermesAgent()

response = await agent.chat("帮我整理一下今天的工作计划")
print(response)
```

### 6.2 任务执行

```python
from hermes import HermesAgent, Task

agent = HermesAgent()

task = Task(
    description="搜索最新的AI新闻并发送摘要邮件",
    steps=[
        "搜索AI相关新闻",
        "整理新闻摘要",
        "发送邮件到指定地址"
    ]
)

result = await agent.execute_task(task)
print(result)
```

### 6.3 自主运行

```python
from hermes import HermesAgent, Schedule

agent = HermesAgent()

schedule = Schedule(
    tasks=[
        {"time": "09:00", "action": "daily_briefing"},
        {"time": "12:00", "action": "check_emails"},
        {"time": "18:00", "action": "daily_summary"}
    ]
)

await agent.run_scheduled(schedule)
```

---

## 七、MCP集成

### 7.1 什么是MCP

MCP（Model Context Protocol）是一种标准化的模型上下文协议，允许Agent与外部工具和服务进行交互。

### 7.2 MCP配置

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "mcp-filesystem",
      "args": ["/home/user/documents"]
    },
    "postgres": {
      "command": "mcp-postgres",
      "args": ["postgresql://localhost/mydb"]
    }
  }
}
```

### 7.3 使用MCP工具

```python
from hermes import HermesAgent

agent = HermesAgent(mcp_config="mcp_config.json")

response = await agent.run("读取documents目录下的所有PDF文件")
```

---

## 八、最佳实践

### 8.1 记忆管理

```python
agent = HermesAgent()

agent.set_memory_retention(
    working_memory_hours=24,
    episodic_memory_days=30,
    semantic_memory_permanent=True
)

agent.forget(older_than_days=90, memory_type="episodic")
```

### 8.2 错误处理

```python
from hermes import HermesAgent, AgentError

agent = HermesAgent()

try:
    result = await agent.run("执行复杂任务")
except AgentError as e:
    print(f"任务执行失败: {e}")
    await agent.recover()
```

### 8.3 性能优化

```python
agent = HermesAgent(
    max_concurrent_tasks=5,
    cache_enabled=True,
    cache_ttl_seconds=3600
)
```

---

## 九、与其他Agent对比

### 9.1 功能对比

| 功能 | Hermes Agent | AutoGPT | CrewAI | GPT-Researcher |
|------|--------------|---------|--------|----------------|
| 记忆系统 | 完善 | 基础 | 基础 | 无 |
| 云端部署 | 原生支持 | 需配置 | 支持 | 支持 |
| 多Agent | 不支持 | 不支持 | 支持 | 不支持 |
| 工具生态 | 丰富 | 丰富 | 丰富 | 有限 |

### 9.2 适用场景

| 场景 | 推荐Agent |
|------|-----------|
| 个人助手 | Hermes Agent |
| 自主任务 | AutoGPT |
| 多Agent协作 | CrewAI |
| 研究任务 | GPT-Researcher |

---

## 十、学习资源

- [Hermes Agent官网](https://hermesagent.agency/)
- [GitHub仓库](https://github.com/NousResearch/hermes-agent)
- [技能库](https://agentskills.io/)
- [Nous Research](https://nousresearch.com/)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[← 上一篇](02-Vercel AI SDK详解.md) | [返回目录](../README.md) | [下一篇 →](04-系统架构设计.md)