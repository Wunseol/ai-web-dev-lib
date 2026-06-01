# Phoenix — ML可观测性平台

> Phoenix是Arize AI开发的开源ML可观测性平台，专为LLM应用提供追踪、评估和监控功能。

> **官方文档**：[Phoenix](https://docs.arize.com/phoenix)
> **GitHub**：[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)
> **最新版本**：v14.9.0（2026-04发布）
> **GitHub Stars**：7k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- Phoenix v14.x 新增了 Dataset Evaluation 功能
- Phoenix v13.0 是重大版本更新，API 有变化
- OpenTelemetry 集成方式在不同版本间可能有变化
- 评估 API 可能有更新，请以官方文档为准

📌 **版本要求**：

- Python >= 3.9
- arize-phoenix >= 13.0.0（推荐 14.9.0+）
- opentelemetry-api >= 1.20.0（如使用OTLP）
- opentelemetry-sdk >= 1.20.0

## 前置知识

学习本文档前，建议先掌握：

- [ ] 应用监控基础
- [ ] LangChain基础（如使用LangChain集成）
- [ ] OpenTelemetry基础（进阶）

## 1. 工具简介

Phoenix是一个开源的机器学习可观测性平台，提供模型追踪、数据漂移检测、性能监控等功能。它特别适合LLM应用的可观测性需求。

**核心特点**：

- 开源自托管
- LLM追踪
- 嵌入分析
- 数据漂移检测
- 性能监控
- 与多种框架集成

**与其他工具对比**：

| 工具               | 特点          | 适用场景        |
| ---------------- | ----------- | ----------- |
| Phoenix          | 开源，自托管      | 开源方案        |
| LangSmith        | LangChain官方 | LangChain应用 |
| Langfuse         | 开源，功能丰富     | 通用LLM应用     |
| Weights & Biases | ML实验追踪      | ML实验        |

## 2. 核心功能

### 2.1 LLM追踪

- 完整调用链路
- Token消耗统计
- 延迟分析
- 成本追踪

### 2.2 嵌入分析

- 向量可视化
- 聚类分析
- 相似度分析

### 2.3 数据漂移检测

- 输入分布变化
- 输出分布变化
- 性能退化检测

### 2.4 性能监控

- 实时指标
- 告警配置
- 仪表板

## 3. 安装与配置

### 3.1 pip安装

```bash
pip install arize-phoenix
```

### 3.2 启动服务

```python
import phoenix as px

# 启动Phoenix服务
px.launch_app()

# 访问 http://localhost:6006
```

### 3.3 Docker部署

```bash
docker run -p 6006:6006 -p 4317:4317 arizephoenix/phoenix:latest
```

### 3.4 LangChain集成

```python
from langchain.callbacks.tracers import LangChainTracer
from phoenix.trace.langchain import OpenInferenceTracer

# 使用Phoenix追踪
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
import phoenix as px

# 启动Phoenix
px.launch_app()

# 配置追踪
from phoenix.trace.langchain import LangChainInstrumentor
LangChainInstrumentor().instrument()

# 正常使用LangChain
llm = ChatOpenAI(model="gpt-4")
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有帮助的助手"),
    ("user", "{input}")
])

chain = prompt | llm
response = chain.invoke({"input": "你好"})
```

## 4. 使用指南

### 4.1 追踪LLM调用

```python
import phoenix as px
from phoenix.trace import using_project

# 启动Phoenix
session = px.launch_app()

# 使用项目追踪
with using_project("my-project"):
    # LLM调用会自动追踪
    response = llm.invoke("你好")

# 查看追踪
print(session.url)
```

### 4.2 手动记录追踪

```python
from phoenix.trace.span import Span
from phoenix.trace.tracer import Tracer

tracer = Tracer()

with tracer.start_span("custom_operation") as span:
    span.set_attribute("input", "hello")
    span.set_attribute("output", "HELLO")
    span.set_attribute("latency_ms", 100)
```

### 4.3 嵌入分析

```python
import phoenix as px
import pandas as pd
import numpy as np

# 创建嵌入数据
embeddings = np.random.randn(100, 768)
df = pd.DataFrame({
    "embedding": list(embeddings),
    "text": [f"text_{i}" for i in range(100)]
})

# 发送到Phoenix
from phoenix import EmbeddingDataset

dataset = EmbeddingDataset(
    dataframe=df,
    embedding_column_name="embedding",
    text_column_name="text"
)

px.launch_app(dataset=dataset)
```

### 4.4 数据集分析

```python
import phoenix as px
import pandas as pd

# 创建数据集
df = pd.DataFrame({
    "prediction": [1, 0, 1, 0, 1],
    "actual": [1, 0, 0, 0, 1],
    "feature_1": [0.1, 0.2, 0.3, 0.4, 0.5]
})

# 分析数据漂移
from phoenix import Dataset
dataset = Dataset(df, name="production")
px.launch_app(dataset=dataset)
```

## 5. OpenTelemetry集成

### 5.1 配置OTLP导出

```python
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# 配置导出到Phoenix
provider = TracerProvider()
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317"))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)
```

### 5.2 自动追踪

```python
from opentelemetry.instrumentation.openai import OpenAIInstrumentor

# 自动追踪OpenAI调用
OpenAIInstrumentor().instrument()
```

## 6. 评估功能

### 6.1 LLM评估

```python
from phoenix.evals import OpenAIModel, llm_classify

# 定义评估模型
model = OpenAIModel(model="gpt-4")

# 评估数据
df = pd.DataFrame({
    "input": ["问题1", "问题2"],
    "output": ["回答1", "回答2"]
})

# 分类评估
results = llm_classify(
    dataframe=df,
    template="评估以下回答的质量: {input} -> {output}",
    model=model,
    classes=["good", "bad"]
)
```

### 6.2 自定义评估

```python
from phoenix.evals import create_eval_function

# 创建自定义评估函数
@create_eval_function
def evaluate_relevance(input: str, output: str) -> str:
    # 自定义评估逻辑
    if "相关" in output:
        return "relevant"
    return "irrelevant"
```

## 7. 最佳实践

### 7.1 项目组织

- 按应用创建项目
- 使用标签分类
- 定期清理数据

### 7.2 监控配置

- 设置关键指标告警
- 配置数据漂移检测
- 定期审查性能

### 7.3 成本优化

- 控制追踪采样率
- 定期清理历史数据
- 合理配置保留策略

## 8. 学习资源

### 官方资源

- **官网**：https://phoenix.arize.com
- **GitHub**：https://github.com/Arize-ai/phoenix
- **文档**：https://docs.arize.com/phoenix

### 相关教程

- 入门教程：https://docs.arize.com/phoenix/quickstart
- LLM追踪：https://docs.arize.com/phoenix/tracing
- 评估指南：https://docs.arize.com/phoenix/evaluation

### 学习路径

1. 安装和启动Phoenix
2. 理解追踪功能
3. 学习与LangChain集成
4. 掌握嵌入分析
5. 配置监控告警
6. 探索评估功能


---

[← 上一篇](./03-LangSmith.md) | [返回目录](../README.md) | [下一篇 →](./05-OpenTelemetry.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
