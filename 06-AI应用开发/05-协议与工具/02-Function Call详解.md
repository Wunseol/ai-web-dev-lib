# Function Call详解

> **Function Call详解**：AI模型调用外部工具的核心能力

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)

Function Call（函数调用）是大语言模型调用外部工具的核心能力，让AI能够执行实际操作，如查询数据库、调用API、操作文件等。

---

## 一、是什么

Function Call是让大语言模型能够调用外部函数/工具的能力。模型根据用户输入，决定是否需要调用函数，并生成符合函数签名的参数。

### 核心价值

| 价值 | 说明 |
|------|------|
| 扩展能力 | 让AI能够执行实际操作 |
| 数据获取 | 获取实时数据 |
| 系统集成 | 与外部系统集成 |
| 自动化 | 自动执行复杂任务 |

### 工作流程

```
用户输入 → 模型分析 → 决定调用函数 → 生成参数 → 执行函数 → 返回结果 → 模型回答
```

---

## 二、核心概念

### 2.1 函数定义

函数定义包含以下要素：

| 要素 | 说明 |
|------|------|
| name | 函数名称 |
| description | 函数描述 |
| parameters | 参数定义（JSON Schema） |

### 2.2 函数调用流程

```
1. 用户提问
2. 模型分析是否需要调用函数
3. 模型生成函数调用请求
4. 应用执行函数
5. 将结果返回给模型
6. 模型生成最终回答
```

### 2.3 支持的模型

| 模型 | 支持情况 |
|------|----------|
| GPT-4/GPT-4o | 完全支持 |
| Claude | 支持（Tool Use） |
| DeepSeek | 支持 |
| 通义千问 | 支持 |
| 文心一言 | 支持 |

---

## 三、使用示例

### 3.1 OpenAI Function Call

**定义函数**：

```python
from openai import OpenAI

client = OpenAI()

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称"
                    }
                },
                "required": ["city"]
            }
        }
    }
]
```

**调用模型**：

```python
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "user", "content": "北京今天天气怎么样？"}
    ],
    tools=tools
)

message = response.choices[0].message

if message.tool_calls:
    for tool_call in message.tool_calls:
        function_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        
        if function_name == "get_weather":
            result = get_weather(arguments["city"])
            
            messages.append(message)
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": str(result)
            })
            
            final_response = client.chat.completions.create(
                model="gpt-4o",
                messages=messages
            )
            print(final_response.choices[0].message.content)
```

### 3.2 Claude Tool Use

**定义工具**：

```python
from anthropic import Anthropic

client = Anthropic()

tools = [
    {
        "name": "get_weather",
        "description": "获取指定城市的天气信息",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "城市名称"
                }
            },
            "required": ["city"]
        }
    }
]
```

**调用模型**：

```python
response = client.messages.create(
    model="claude-3-opus-20240229",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "北京今天天气怎么样？"}
    ],
    tools=tools
)

for block in response.content:
    if block.type == "tool_use":
        if block.name == "get_weather":
            result = get_weather(block.input["city"])
            print(result)
```

### 3.3 DeepSeek Function Call

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-api-key",
    base_url="https://api.deepseek.com/v1"
)

tools = [
    {
        "type": "function",
        "function": {
            "name": "search_web",
            "description": "搜索网络获取信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "搜索关键词"
                    }
                },
                "required": ["query"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role": "user", "content": "帮我搜索最新的AI新闻"}
    ],
    tools=tools
)
```

---

## 四、高级用法

### 4.1 多函数调用

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取天气信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string"}
                },
                "required": ["city"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "get_stock_price",
            "description": "获取股票价格",
            "parameters": {
                "type": "object",
                "properties": {
                    "symbol": {"type": "string"}
                },
                "required": ["symbol"]
            }
        }
    }
]
```

### 4.2 并行调用

```python
# 模型可以一次请求调用多个函数
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "user", "content": "北京和上海的天气怎么样？"}
    ],
    tools=tools
)

# 处理多个tool_calls
for tool_call in response.choices[0].message.tool_calls:
    # 并行执行每个函数
    pass
```

### 4.3 嵌套调用

```python
# 函数调用可以嵌套
# 例如：先查询用户信息，再根据用户信息查询订单
def process_nested_calls(messages):
    while True:
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=tools
        )
        
        message = response.choices[0].message
        
        if not message.tool_calls:
            return message.content
        
        messages.append(message)
        
        for tool_call in message.tool_calls:
            result = execute_function(tool_call)
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": str(result)
            })
```

---

## 五、最佳实践

### 5.1 函数设计

| 实践 | 说明 |
|------|------|
| 清晰描述 | 函数描述要清晰明确 |
| 参数验证 | 使用JSON Schema验证参数 |
| 错误处理 | 函数要有完善的错误处理 |
| 返回格式 | 返回结构化的数据 |

### 5.2 性能优化

| 实践 | 说明 |
|------|------|
| 减少调用 | 合并相关函数减少调用次数 |
| 缓存结果 | 缓存频繁调用的结果 |
| 异步执行 | 并行执行独立的函数调用 |
| 超时处理 | 设置合理的超时时间 |

### 5.3 安全考虑

| 实践 | 说明 |
|------|------|
| 权限控制 | 限制函数可访问的资源 |
| 参数验证 | 验证所有输入参数 |
| 敏感信息 | 避免在函数参数中传递敏感信息 |
| 日志记录 | 记录函数调用日志 |

---

## 六、应用场景

### 6.1 数据查询

| 场景 | 示例 |
|------|------|
| 数据库查询 | 查询用户信息、订单数据 |
| API调用 | 调用第三方API获取数据 |
| 搜索引擎 | 搜索网络信息 |

### 6.2 系统操作

| 场景 | 示例 |
|------|------|
| 文件操作 | 读写文件 |
| 发送通知 | 发送邮件、短信 |
| 系统命令 | 执行系统命令 |

### 6.3 AI Agent

| 场景 | 示例 |
|------|------|
| 自主决策 | Agent自主选择工具 |
| 多步骤任务 | 完成复杂的多步骤任务 |
| 工作流自动化 | 自动化业务流程 |

---

## 七、与其他技术的关系

### 7.1 与MCP的关系

MCP（Model Context Protocol）是Function Call的标准化协议，提供了统一的工具定义和调用方式。

### 7.2 与Agent的关系

Function Call是AI Agent的基础能力，Agent通过Function Call调用工具完成任务。

### 7.3 与RAG的关系

Function Call可以与RAG结合，通过函数调用获取知识库数据。

---

## 八、学习内容与深度

| 深度 | 学习内容 | 学习要点 | 验收标准 |
|------|----------|----------|----------|
| 了解 | Function Call是什么 | 函数调用概念、工作流程、应用场景 | 能说出Function Call核心概念 |
| 掌握 | 使用Function Call | 函数定义、调用流程、错误处理 | 能独立实现Function Call |
| 精通 | 高级应用 | 多函数调用、Agent集成、性能优化 | 能设计复杂的工具调用系统 |

---

## 九、学习资源

### 9.1 官方文档

| 资源 | 链接 |
|------|------|
| OpenAI Function Calling | https://platform.openai.com/docs/guides/function-calling |
| Claude Tool Use | https://docs.anthropic.com/claude/docs/tool-use |
| DeepSeek API | https://platform.deepseek.com/api-docs/ |

### 9.2 学习路径

1. **第一步**：理解Function Call概念和工作流程
2. **第二步**：使用OpenAI API实现简单函数调用
3. **第三步**：学习多函数调用和并行调用
4. **第四步**：集成到AI Agent应用
5. **第五步**：学习MCP协议标准化

---

[← 上一篇](01-MCP协议详解.md) | [返回目录](../README.md) | [下一篇 →](03-Structured Output详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
