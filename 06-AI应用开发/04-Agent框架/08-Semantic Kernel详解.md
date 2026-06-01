# Semantic Kernel详解（开源）

> **Semantic Kernel**：微软AI编排框架

---

## 一、是什么

Semantic Kernel是微软开源的AI编排框架，专门用于构建企业级AI应用。它提供了技能组合、插件系统和多语言支持，与Azure云服务深度集成。

**核心定位**：企业级AI编排框架，支持多语言和Azure集成。

**GitHub**：https://github.com/microsoft/semantic-kernel

**特点**：
- 企业级稳定性
- 多语言支持
- 技能组合
- Azure深度集成

---

## 二、核心特点

### 2.1 企业级设计

| 特点 | 说明 |
|------|------|
| 多语言支持 | 支持C#、Python、Java |
| 企业级稳定 | 微软官方维护 |
| Azure集成 | 与Azure AI服务深度集成 |
| 安全合规 | 符合企业安全要求 |

### 2.2 核心概念

| 概念 | 说明 |
|------|------|
| Kernel | 核心引擎，管理AI服务和插件 |
| Skill | 技能，可复用的AI能力 |
| Plugin | 插件，扩展功能的模块 |
| Function | 函数，具体的AI操作 |
| Memory | 记忆，存储对话上下文 |

### 2.3 核心功能

| 功能 | 说明 |
|------|------|
| 技能组合 | 组合多个技能完成复杂任务 |
| 插件系统 | 扩展AI能力 |
| 记忆管理 | 管理对话历史和上下文 |
| 规划器 | 自动规划任务执行步骤 |
| 连接器 | 连接各种AI服务和数据源 |

---

## 三、安装使用

### 3.1 安装

**Python安装**：
```bash
pip install semantic-kernel
```

**C#安装**：
```bash
dotnet add package Microsoft.SemanticKernel
```

### 3.2 基本示例（Python）

```python
import semantic_kernel as sk
from semantic_kernel.connectors.ai.open_ai import OpenAIChatCompletion

# 创建Kernel
kernel = sk.Kernel()

# 添加AI服务
kernel.add_chat_service(
    "chat-gpt",
    OpenAIChatCompletion("gpt-4", api_key="your_api_key")
)

# 创建技能
sk_prompt = """
你是一个有帮助的助手。
用户问题: {{$input}}
请回答:
"""

chat_function = kernel.create_semantic_function(
    sk_prompt,
    function_name="chat",
    skill_name="assistant"
)

# 执行
result = await kernel.run_async(
    chat_function,
    input_str="什么是AI？"
)
print(result)
```

### 3.3 插件系统

```python
from semantic_kernel.skill_definition import sk_function

class MathPlugin:
    @sk_function(
        description="计算两个数的和",
        name="add"
    )
    def add(self, a: float, b: float) -> float:
        return a + b

    @sk_function(
        description="计算两个数的乘积",
        name="multiply"
    )
    def multiply(self, a: float, b: float) -> float:
        return a * b

# 注册插件
kernel.import_skill(MathPlugin(), skill_name="math")

# 使用插件
result = await kernel.run_async(
    kernel.skills.get_function("math", "add"),
    input_vars={"a": 1, "b": 2}
)
```

### 3.4 规划器

```python
from semantic_kernel.planning import SequentialPlanner

# 创建规划器
planner = SequentialPlanner(kernel)

# 根据目标创建计划
plan = await planner.create_plan("计算1+2，然后将结果乘以3")

# 执行计划
result = await plan.invoke_async()
print(result)
```

### 3.5 记忆管理

```python
from semantic_kernel.memory import VolatileMemoryStore

# 添加记忆存储
kernel.register_memory_store(VolatileMemoryStore())

# 保存信息
await kernel.memory.save_information_async(
    "knowledge",
    id="doc1",
    text="AI是人工智能的缩写"
)

# 检索信息
result = await kernel.memory.search_async(
    "knowledge",
    query="什么是AI"
)
```

---

## 四、应用场景

### 4.1 企业应用

| 场景 | 使用方式 |
|------|----------|
| 智能客服 | 构建企业智能客服系统 |
| 知识管理 | 构建企业知识库 |
| 流程自动化 | 自动化业务流程 |
| 数据分析 | AI辅助数据分析 |

### 4.2 Azure集成

| 场景 | 使用方式 |
|------|----------|
| Azure OpenAI | 使用Azure OpenAI服务 |
| Azure Cognitive | 集成认知服务 |
| Azure Storage | 使用Azure存储 |
| Azure Functions | 集成Azure Functions |

### 4.3 多语言开发

| 场景 | 使用方式 |
|------|----------|
| .NET应用 | 使用C# SDK |
| Python应用 | 使用Python SDK |
| Java应用 | 使用Java SDK |
| 跨语言协作 | 不同语言服务协作 |

---

## 五、高级功能

### 5.1 流式输出

```python
async for chunk in kernel.run_stream_async(
    chat_function,
    input_str="讲一个故事"
):
    print(chunk, end="", flush=True)
```

### 5.2 函数调用

```python
from semantic_kernel.connectors.ai.open_ai import OpenAIChatCompletion

# 配置函数调用
chat_service = OpenAIChatCompletion(
    "gpt-4",
    api_key="your_api_key",
    functions=kernel.skills.get_functions_metadata()
)

# 执行并自动调用函数
result = await kernel.run_async(
    chat_function,
    input_str="计算123+456"
)
```

### 5.3 向量存储

```python
from semantic_kernel.connectors.memory.azure_cognitive_search import AzureCognitiveSearchMemoryStore

# 使用Azure认知搜索
kernel.register_memory_store(
    AzureCognitiveSearchMemoryStore(
        search_service_name="your_service",
        api_key="your_key"
    )
)
```

---

## 六、与其他框架对比

| 对比项 | Semantic Kernel | LangChain | AutoGen |
|--------|-----------------|-----------|---------|
| 提供商 | 微软 | 开源社区 | 微软 |
| 多语言 | C#/Python/Java | Python/JS | Python |
| 企业级 | 最强 | 中 | 中 |
| Azure集成 | 深度 | 需配置 | 需配置 |
| 学习曲线 | 中 | 中 | 中 |

---

## 七、最佳实践

### 7.1 技能设计

1. **单一职责**：每个技能只做一件事
2. **清晰描述**：提供清晰的技能描述
3. **参数验证**：验证输入参数
4. **错误处理**：处理执行错误

### 7.2 企业部署

1. **安全配置**：配置安全认证
2. **监控日志**：启用监控和日志
3. **资源管理**：管理计算资源
4. **版本控制**：管理技能版本

---

## 八、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | Semantic Kernel是什么 | AI编排框架、核心概念、应用场景 | 能说出Semantic Kernel核心功能 |
| 掌握 | 使用Semantic Kernel开发应用 | Kernel配置、技能开发、插件集成 | 能独立构建AI应用 |
| 精通 | 企业级应用开发 | Azure集成、多语言开发、性能优化 | 能开发企业级AI应用 |

---

## 九、学习资源

- [Semantic Kernel GitHub](https://github.com/microsoft/semantic-kernel)
- [Semantic Kernel文档](https://learn.microsoft.com/semantic-kernel/)
- [Azure AI文档](https://learn.microsoft.com/azure/ai-services/)
- [微软开发者博客](https://devblogs.microsoft.com/)

---

[← 上一篇](07-CrewAI详解.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
