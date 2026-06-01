# Agent评估框架

> **AI Agent系统性评估方法论与工具**

> **官方文档**：[RAGAS](https://docs.ragas.io/) · [LangSmith](https://docs.smith.langchain.com) · [DeepEval](https://deepeval.com/docs)
> **GitHub**：[explodinggradients/ragas](https://github.com/explodinggradients/ragas) · [confident-ai/deepeval](https://github.com/confident-ai/deepeval)
> **最新版本**：RAGAS v0.4.3 · DeepEval v3.9.6
> **GitHub Stars**：RAGAS 10k+ · DeepEval 14k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- Agent评估框架仍在快速发展中，API可能随版本变化
- RAGAS v0.4 新增了 Agent 评估指标
- DeepEval v3.9 新增了 Agentic Evals 支持
- LangSmith Agent 评估功能持续更新中

📌 **版本要求**：

- Python >= 3.8
- ragas >= 0.4.0（推荐 0.4.3+）
- deepeval >= 3.5.0（推荐 3.9.x）
- langsmith >= 0.1.0（如使用LangSmith）

## 前置知识

学习本文档前，建议先掌握：

- [ ] LLM-as-Judge评估基础
- [ ] Agent架构概念
- [ ] Python异步编程

---

## 一、Agent评估是什么

### 1.1 定义

Agent评估是系统性地衡量AI Agent在任务完成度、工具使用、推理质量等方面表现的方法。比传统LLM评估更复杂，因为Agent涉及多步推理和工具调用。

### 1.2 评估维度

| 维度      | 说明              | 度量方式   |
| ------- | --------------- | ------ |
| 任务完成率   | 是否成功完成任务        | 二值/百分比 |
| 工具使用准确性 | 是否选择了正确的工具      | 准确率    |
| 推理质量    | 中间推理步骤是否合理      | LLM评分  |
| 效率      | 完成任务所需的步数       | 平均步数   |
| 成本      | Token消耗和API调用次数 | 费用统计   |

---

## 二、使用Ragas评估

### 2.1 安装

```bash
pip install ragas
```

### 2.2 RAG评估

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall,
)
from datasets import Dataset

data = {
    "question": ["什么是RAG？", "MCP是什么？"],
    "answer": ["RAG是检索增强生成...", "MCP是模型上下文协议..."],
    "contexts": [["RAG相关文档..."], ["MCP相关文档..."]],
    "ground_truth": ["RAG是检索增强生成技术", "MCP是Model Context Protocol"],
}

dataset = Dataset.from_dict(data)
results = evaluate(
    dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall],
)
print(results)
```

---

## 三、使用LangSmith评估

### 3.1 创建评估集

```python
from langsmith import Client

client = Client()

dataset = client.create_dataset("agent-eval")
client.create_examples(
    dataset_id=dataset.id,
    inputs=[
        {"question": "查询北京天气"},
        {"question": "分析销售数据"},
    ],
    outputs=[
        {"answer": "北京今天晴天25°C"},
        {"answer": "销售额同比增长30%"},
    ],
)
```

### 3.2 运行评估

```python
from langsmith.evaluation import evaluate as ls_evaluate

def target(inputs: dict) -> dict:
    result = agent.invoke(inputs["question"])
    return {"answer": result}

results = ls_evaluate(
    target,
    data="agent-eval",
    evaluators=[correctness_eval, helpfulness_eval],
)
```

---

## 四、最佳实践

1. **基准测试**：建立基准线，持续跟踪改进
2. **多维度评估**：不要只看单一指标
3. **人工抽检**：定期人工审核评估结果
4. **A/B测试**：新版本与旧版本对比评估
5. **成本纳入**：评估时考虑成本效率

---

## 五、学习资源

- [Ragas文档](https://docs.ragas.io/)
- [LangSmith文档](https://docs.smith.langchain.com)
- [Agent评估论文](https://arxiv.org/abs/2406.06669)


---

[← 上一篇](./01-LLM-as-Judge评估.md) | [返回目录](../README.md) | [下一篇 →](./03-TruLens实战.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
