# LangSmith — LLM应用可观测性

> LangSmith是LangChain官方提供的LLM应用开发、测试、评估和监控平台。

> **官方文档**：[LangSmith](https://docs.smith.langchain.com)
> **官网**：https://smith.langchain.com
> **最新版本**：LangSmith v2（云服务）
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- LangSmith 与 LangChain 版本需匹配，建议使用最新版本
- 追踪 API 在 LangChain v0.2+ 中有变化
- 评估器 API 可能有更新，请以官方文档为准
- 定价模型可能随时调整，请参考官网定价页面

📌 **版本要求**：

- Python >= 3.8
- langsmith >= 0.1.0
- langchain >= 0.2.0（如使用LangChain集成）
- langchain-core >= 0.2.0

## 前置知识

学习本文档前，建议先掌握：

- [ ] LangChain基础
- [ ] 应用监控基础
- [ ] Python异步编程

## 1. 工具简介

LangSmith是一个专为LLM应用设计的可观测性平台，提供追踪、调试、测试、评估和监控功能。它与LangChain深度集成，也支持独立使用。

**核心特点**：

- 完整的追踪链路
- 调试和测试工具
- 自动化评估
- 监控和告警
- 团队协作
- 与LangChain深度集成

**与其他工具对比**：

| 工具               | 特点               | 适用场景        |
| ---------------- | ---------------- | ----------- |
| LangSmith        | LangChain官方，功能全面 | LangChain应用 |
| Phoenix          | 开源，自托管           | 开源方案        |
| Langfuse         | 开源，功能丰富          | 通用LLM应用     |
| Weights & Biases | ML实验追踪           | ML实验        |

## 2. 核心功能

### 2.1 追踪（Tracing）

- 完整的调用链路
- 输入输出记录
- 延迟统计
- Token消耗统计
- 错误追踪

### 2.2 测试（Testing）

- 数据集管理
- 测试用例创建
- 回归测试
- A/B测试

### 2.3 评估（Evaluation）

- 自动化评估
- 多维度指标
- LLM-as-judge
- 自定义评估器

### 2.4 监控（Monitoring）

- 实时监控
- 性能指标
- 告警配置
- 使用统计

## 3. 安装与配置

### 3.1 注册账号

1. 访问 https://smith.langchain.com
2. 注册账号并创建项目
3. 获取API Key

### 3.2 Python配置

```bash
pip install langsmith
```

```python
import os

os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-api-key"
os.environ["LANGCHAIN_PROJECT"] = "your-project-name"
```

### 3.3 LangChain集成

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# 自动追踪
llm = ChatOpenAI(model="gpt-4")
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有帮助的助手"),
    ("user", "{input}")
])

chain = prompt | llm

# 调用会自动追踪到LangSmith
response = chain.invoke({"input": "你好"})
```

## 4. 使用指南

### 4.1 手动追踪

```python
from langsmith import traceable

@traceable
def process_text(text: str) -> str:
    return text.upper()

@traceable
def analyze_text(text: str) -> dict:
    processed = process_text(text)
    return {
        "original": text,
        "processed": processed,
        "length": len(text)
    }

# 调用会创建追踪
result = analyze_text("hello world")
```

### 4.2 创建数据集

```python
from langsmith import Client

client = Client()

# 创建数据集
dataset = client.create_dataset(
    "qa_dataset",
    description="问答测试数据集"
)

# 添加示例
client.create_examples(
    dataset_id=dataset.id,
    examples=[
        {
            "inputs": {"question": "什么是Python?"},
            "outputs": {"answer": "Python是一种编程语言"}
        },
        {
            "inputs": {"question": "什么是LLM?"},
            "outputs": {"answer": "LLM是大语言模型的缩写"}
        }
    ]
)
```

### 4.3 运行评估

```python
from langsmith import Client
from langchain_openai import ChatOpenAI
from langchain.evaluation import load_evaluator

client = Client()

# 定义评估函数
def evaluate_qa(inputs: dict) -> dict:
    llm = ChatOpenAI(model="gpt-4")
    response = llm.invoke(inputs["question"])
    return {"answer": response.content}

# 运行评估
results = client.run_on_dataset(
    dataset_name="qa_dataset",
    llm_or_chain_factory=evaluate_qa,
    evaluation=load_evaluator("criteria", criteria="correctness")
)
```

### 4.4 自定义评估器

```python
from langchain.evaluation import StringEvaluator

class LengthEvaluator(StringEvaluator):
    @property
    def evaluation_name(self) -> str:
        return "length_check"

    def _evaluate_strings(self, prediction, reference=None, input=None):
        return {
            "score": len(prediction) > 10,
            "reasoning": f"长度为{len(prediction)}"
        }

# 使用自定义评估器
evaluator = LengthEvaluator()
result = evaluator.evaluate_strings(
    prediction="这是一个较长的回答",
    reference="参考答案"
)
```

## 5. 监控与告警

### 5.1 配置告警

在LangSmith控制台：

1. 进入项目设置
2. 配置告警规则
3. 设置通知渠道

### 5.2 监控指标

- 请求量
- 延迟分布
- 错误率
- Token消耗
- 成本统计

## 6. 最佳实践

### 6.1 项目组织

- 按应用创建项目
- 使用标签分类
- 定期清理旧数据

### 6.2 测试策略

- 创建代表性数据集
- 定期运行回归测试
- 使用多种评估器

### 6.3 调试技巧

- 使用追踪定位问题
- 对比成功/失败的运行
- 分析性能瓶颈

## 7. 定价

| 计划         | 价格    | 功能        |
| ---------- | ----- | --------- |
| Free       | 免费    | 个人使用，基础功能 |
| Plus       | $39/月 | 团队协作，高级功能 |
| Enterprise | 定制    | 企业级功能，支持  |

## 8. 学习资源

### 官方资源

- **官网**：https://smith.langchain.com
- **文档**：https://docs.smith.langchain.com
- **API参考**：https://api.js.langchain.com

### 相关教程

- 入门教程：https://docs.smith.langchain.com/quickstart
- 评估指南：https://docs.smith.langchain.com/evaluation
- 监控配置：https://docs.smith.langchain.com/monitoring

### 学习路径

1. 配置LangSmith环境
2. 理解追踪功能
3. 学习数据集创建
4. 掌握评估方法
5. 配置监控告警
6. 团队协作使用


---

[← 上一篇](./02-日志管理.md) | [返回目录](../README.md) | [下一篇 →](./04-Phoenix.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
