# AutoGen详解（开源）

> **AutoGen**：微软多Agent对话框架

> **官方文档**：[AutoGen Docs](https://microsoft.github.io/autogen/)
> **GitHub**：[microsoft/autogen](https://github.com/microsoft/autogen)
> **最新版本**：autogen-core v0.7.5 (2026-04)
> **GitHub Stars**：50.4k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：AutoGen已从v0.2迁移到新的架构，API有较大变化。请以[官方文档](https://microsoft.github.io/autogen/)为准。

📌 **版本要求**：
- Python >= 3.10
- autogen-core >= 0.4.0
- autogen-agentchat >= 0.4.0

---

## 一、是什么

AutoGen是微软开源的多Agent对话框架，专注于构建对话型多Agent系统。它支持多个AI Agent通过自然语言对话进行协作，适合复杂任务的分解和协作处理。

**核心定位**：对话型多Agent框架，支持自然语言协作。

**GitHub**：https://github.com/microsoft/autogen

**特点**：
- 对话型Agent架构
- 自然语言交互
- 动态角色扮演
- 灵活的工作流

---

## 二、核心特点

### 2.1 对话型架构

| 特点 | 说明 |
|------|------|
| 自然语言交互 | Agent通过自然语言对话 |
| 动态角色扮演 | Agent可动态切换角色 |
| 对话历史管理 | 自动管理对话上下文 |
| 人工介入 | 支持人工参与对话 |

### 2.2 Agent类型

| 类型 | 说明 |
|------|------|
| AssistantAgent | AI助手Agent，执行任务 |
| UserProxyAgent | 用户代理Agent，代表用户 |
| ConversableAgent | 可对话Agent，通用类型 |
| GroupChatManager | 群聊管理Agent |

### 2.3 核心功能

| 功能 | 说明 |
|------|------|
| 多Agent对话 | 多个Agent之间对话协作 |
| 代码执行 | Agent可执行代码 |
| 工具调用 | Agent可调用外部工具 |
| 人工反馈 | 支持人工提供反馈 |
| 对话记录 | 自动记录对话历史 |

---

## 三、安装使用

### 3.1 安装

**pip安装**：
```bash
pip install pyautogen
```

### 3.2 基本示例

**双Agent对话**：
```python
import autogen

# 配置LLM
config_list = [
    {
        "model": "gpt-4",
        "api_key": "your_api_key"
    }
]

# 创建助手Agent
assistant = autogen.AssistantAgent(
    name="assistant",
    llm_config={"config_list": config_list}
)

# 创建用户代理Agent
user_proxy = autogen.UserProxyAgent(
    name="user_proxy",
    human_input_mode="NEVER",
    max_consecutive_auto_reply=10,
    code_execution_config={"work_dir": "coding"}
)

# 开始对话
user_proxy.initiate_chat(
    assistant,
    message="帮我写一个Python脚本，计算斐波那契数列"
)
```

### 3.3 多Agent群聊

```python
import autogen

# 创建多个Agent
researcher = autogen.AssistantAgent(
    name="researcher",
    system_message="你是一个研究员，负责收集和分析信息",
    llm_config={"config_list": config_list}
)

writer = autogen.AssistantAgent(
    name="writer",
    system_message="你是一个写作专家，负责撰写文章",
    llm_config={"config_list": config_list}
)

critic = autogen.AssistantAgent(
    name="critic",
    system_message="你是一个评论家，负责审查和改进文章",
    llm_config={"config_list": config_list}
)

# 创建群聊
groupchat = autogen.GroupChat(
    agents=[researcher, writer, critic],
    messages=[],
    max_round=10
)

manager = autogen.GroupChatManager(
    groupchat=groupchat,
    llm_config={"config_list": config_list}
)

# 开始群聊
user_proxy.initiate_chat(
    manager,
    message="请帮我写一篇关于AI发展趋势的文章"
)
```

### 3.4 代码执行

```python
# 配置代码执行
user_proxy = autogen.UserProxyAgent(
    name="user_proxy",
    human_input_mode="NEVER",
    code_execution_config={
        "work_dir": "coding",
        "use_docker": False  # 或使用Docker
    }
)
```

---

## 四、应用场景

### 4.1 代码开发

| 场景 | 使用方式 |
|------|----------|
| 代码生成 | Agent生成代码并执行 |
| 代码审查 | 多Agent审查代码 |
| Bug修复 | Agent定位和修复Bug |
| 测试生成 | Agent生成测试用例 |

### 4.2 内容创作

| 场景 | 使用方式 |
|------|----------|
| 文章撰写 | 多Agent协作撰写 |
| 内容审核 | Agent审核内容 |
| 翻译润色 | Agent翻译和润色 |

### 4.3 研究分析

| 场景 | 使用方式 |
|------|----------|
| 信息收集 | Agent收集信息 |
| 数据分析 | Agent分析数据 |
| 报告生成 | Agent生成报告 |

---

## 五、高级功能

### 5.1 自定义Agent

```python
class CustomAgent(autogen.ConversableAgent):
    def __init__(self, name, **kwargs):
        super().__init__(name, **kwargs)
        
    def generate_reply(self, messages, sender):
        # 自定义回复逻辑
        return "自定义回复"
```

### 5.2 工具集成

```python
from autogen import register_function

def search_web(query: str) -> str:
    return f"搜索结果: {query}"

# 注册工具
register_function(
    search_web,
    caller=assistant,
    executor=user_proxy,
    description="搜索网络获取信息"
)
```

### 5.3 对话模式

```python
# 顺序对话
user_proxy.initiate_chat(assistant, message="任务1")
user_proxy.initiate_chat(assistant, message="任务2")

# 嵌套对话
inner_chat = autogen.GroupChat(agents=[agent1, agent2])
```

---

## 六、与其他框架对比

| 对比项 | AutoGen | LangGraph | CrewAI |
|--------|---------|-----------|--------|
| 架构 | 对话型 | 图结构 | 团队型 |
| 协作方式 | 自然语言对话 | 工作流 | 角色分工 |
| 代码执行 | 内置 | 需配置 | 需配置 |
| 学习曲线 | 中 | 中 | 低 |
| 适用场景 | 对话协作 | 复杂工作流 | 团队协作 |

---

## 七、最佳实践

### 7.1 Agent设计

1. **角色明确**：每个Agent有明确的角色和职责
2. **系统提示词**：编写清晰的系统提示词
3. **终止条件**：设置合理的对话终止条件
4. **错误处理**：处理Agent回复错误

### 7.2 性能优化

1. **并行执行**：多个独立任务并行执行
2. **缓存结果**：缓存重复计算结果
3. **限制轮次**：限制对话轮次避免无限循环
4. **资源管理**：管理代码执行资源

---

## 八、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | AutoGen是什么 | 多Agent框架、核心概念、应用场景 | 能说出AutoGen核心功能 |
| 掌握 | 使用AutoGen构建应用 | Agent创建、对话配置、工具集成 | 能独立构建多Agent应用 |
| 精通 | 设计复杂Agent系统 | 自定义Agent、高级对话模式、性能优化 | 能设计复杂多Agent系统 |

---

## 九、学习资源

- [AutoGen GitHub](https://github.com/microsoft/autogen)
- [AutoGen文档](https://microsoft.github.io/autogen/)
- [AutoGen示例](https://github.com/microsoft/autogen/tree/main/notebook)
- [微软研究博客](https://www.microsoft.com/en-us/research/)

---

[← 上一篇](05-AutoGPT详解.md) | [返回目录](../README.md) | [下一篇 →](07-CrewAI详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
