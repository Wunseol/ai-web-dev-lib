# Pydantic AI框架

> **Pydantic AI框架**：类型安全的AI Agent框架，Pydantic生态延伸，结构化输出+类型安全

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Pydantic AI](https://ai.pydantic.dev/)

---

## 一、Pydantic AI是什么

### 1.1 定义
Pydantic AI是Pydantic团队推出的AI Agent开发框架，将Pydantic的类型安全和数据验证能力延伸到AI应用领域。它以类型注解为核心驱动Agent开发，支持结构化输出、依赖注入和多模型切换，让AI应用开发像编写普通Python代码一样安全可靠。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 类型安全 | 全链路类型注解，IDE自动补全和静态检查 |
| 结构化输出 | 基于Pydantic Model定义输出格式，LLM输出自动验证 |
| 依赖注入 | 类型驱动的依赖注入，方便测试和替换 |
| 多模型支持 | 统一接口支持OpenAI、Anthropic、Gemini等 |
| Pydantic生态 | 与Pydantic V2深度集成，复用验证和序列化能力 |
| 简洁API | 最小化抽象，学习成本低 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 结构化数据提取 | 从非结构化文本中提取结构化信息 |
| 类型安全Agent | 需要强类型保障的AI Agent开发 |
| FastAPI集成 | 与FastAPI结合构建AI API服务 |
| 数据验证场景 | 对LLM输出有严格格式要求的场景 |
| 企业级AI应用 | 需要类型安全和可测试性的生产环境 |

---

## 二、核心概念

### 2.1 Agent
Agent是Pydantic AI的核心抽象，封装了模型、系统提示词和工具：

```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-4o-mini",
    system_prompt="你是一个有帮助的AI助手，用中文回答问题。",
    result_type=str,
)
```

### 2.2 依赖注入
Pydantic AI通过类型注解实现依赖注入，无需手动传递：

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    db_connection: str
    api_key: str

agent = Agent("openai:gpt-4o-mini", deps_type=Deps)

@agent.system_prompt
async def add_context(ctx: RunContext[Deps]) -> str:
    return f"用户数据库: {ctx.deps.db_connection}"
```

### 2.3 结构化输出
通过Pydantic Model定义输出格式，LLM输出自动解析和验证：

```python
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    sentiment: str
    confidence: float
    keywords: list[str]

agent = Agent("openai:gpt-4o-mini", result_type=AnalysisResult)

result = await agent.run("分析这段文本的情感倾向")
print(result.data.sentiment)
print(result.data.confidence)
```

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Pydantic AI | 类型安全/结构化输出/依赖注入 | 企业级Agent/结构化提取 |
| LangChain | 生态丰富/链式调用/工具多 | 通用AI应用/快速原型 |
| CrewAI | 多Agent协作/角色扮演 | 多Agent协作场景 |
| AutoGen | 多Agent对话/微软出品 | 多Agent研究/对话式协作 |
| Semantic Kernel | 微软企业级/C#支持 | .NET生态/企业集成 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install pydantic-ai
```

### 4.2 Agent创建
```python
from pydantic_ai import Agent

agent = Agent(
    "openai:gpt-4o-mini",
    system_prompt="你是一个Python编程专家，用中文回答问题。",
)

result = await agent.run("如何在Python中读取CSV文件？")
print(result.data)
```

### 4.3 工具调用
```python
from pydantic_ai import Agent, RunContext

agent = Agent("openai:gpt-4o-mini")

@agent.tool
async def get_weather(ctx: RunContext[None], city: str) -> str:
    return f"{city}今天晴，气温25°C"

result = await agent.run("北京今天天气怎么样？")
print(result.data)
```

### 4.4 与FastAPI集成
```python
from fastapi import FastAPI
from pydantic import BaseModel
from pydantic_ai import Agent

app = FastAPI()

class Query(BaseModel):
    question: str

class Answer(BaseModel):
    answer: str
    confidence: float

agent = Agent("openai:gpt-4o-mini", result_type=Answer)

@app.post("/ask")
async def ask(query: Query):
    result = await agent.run(query.question)
    return result.data
```

---

## 五、最佳实践

1. **始终定义result_type**：为Agent指定结构化输出类型，确保LLM输出可预测、可验证
2. **使用依赖注入**：将外部依赖（数据库、API等）通过deps注入，便于测试时替换为Mock
3. **类型注解驱动**：充分利用Python类型注解，IDE可提供自动补全和类型检查
4. **模型可替换**：通过配置切换模型，开发时用便宜模型，生产用强模型
5. **错误处理**：利用Pydantic的验证错误处理机制，对LLM输出格式异常进行优雅降级

---

## 六、学习资源

- [Pydantic AI官方文档](https://ai.pydantic.dev/)
- [Pydantic AI GitHub仓库](https://github.com/pydantic/pydantic-ai)
- [Pydantic V2文档](https://docs.pydantic.dev/)
- [Pydantic AI示例集](https://ai.pydantic.dev/examples/)
- [FastAPI集成指南](https://ai.pydantic.dev/fastapi/)

---

[← 上一篇](08-Semantic Kernel详解.md) | [下一篇](10-DSPy编程框架.md) | [返回目录](../README.md)
