# RAG效果评估

> **RAG效果评估**：使用RAGAS等工具评估RAG系统效果，持续优化检索和生成质量。

> **官方文档**：[RAGAS](https://docs.ragas.io) · [TruLens](https://www.trulens.org)
> **GitHub**：[explodinggradients/ragas](https://github.com/explodinggradients/ragas) · [truera/trulens](https://github.com/truera/trulens)
> **最新版本**：RAGAS v0.4.3 · TruLens v2.7.1
> **GitHub Stars**：RAGAS 10k+ · TruLens 2k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- RAGAS v0.4 API 有重大变化，评估指标和调用方式与 v0.3 不同
- RAGAS v0.4 新增了 DiscreteMetric、Aspect Critique 等新指标
- TruLens v1.0 后架构有重构，日志和评估模块有变化
- 评估指标计算方式可能随版本变化，请以官方文档为准

📌 **版本要求**：

- Python >= 3.8
- ragas >= 0.4.0（推荐 0.4.3+）
- trulens >= 2.0.0（推荐 2.7.1+）
- openai >= 1.0.0
- datasets >= 2.14.0

## 前置知识

学习本文档前，建议先掌握：

- [ ] Prompt测试基础
- [ ] RAG系统实现
- [ ] Python异步编程

## 1. 环境准备

### 1.1 安装RAGAS

```bash
pip install ragas
```

### 1.2 评估指标

| 指标                | 含义          | 目标值   |
| ----------------- | ----------- | ----- |
| faithfulness      | 回答基于检索内容的程度 | > 0.8 |
| answer_relevancy  | 回答与问题的相关性   | > 0.7 |
| context_precision | 检索内容精确度     | > 0.7 |
| context_recall    | 检索召回率       | > 0.8 |

## 2. 基础使用

### 2.1 准备测试数据

```python
test_data = {
    "question": [
        "什么是RAG？",
        "如何实现RAG？"
    ],
    "answer": [
        "RAG是检索增强生成技术...",
        "使用LangChain或LlamaIndex实现..."
    ],
    "contexts": [
        ["文档1内容...", "文档2内容..."],
        ["文档3内容...", "文档4内容..."]
    ],
    "ground_truth": [
        "RAG是检索增强生成技术",
        "使用LangChain或LlamaIndex实现"
    ]
}
```

### 2.2 运行评估

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)
from datasets import Dataset

dataset = Dataset.from_dict(test_data)

results = evaluate(
    dataset,
    metrics=[
        faithfulness,
        answer_relevancy,
        context_precision,
        context_recall
    ]
)

print(results)
```

### 2.3 结果解读

```python
def analyze_results(results):
    analysis = {}

    for metric, score in results.items():
        if score < 0.6:
            status = "需要改进"
        elif score < 0.8:
            status = "一般"
        else:
            status = "良好"

        analysis[metric] = {
            "score": score,
            "status": status
        }

    return analysis
```

## 3. 进阶使用

### 3.1 自定义评估

```python
from ragas.metrics.base import MetricWithLLM

class CustomMetric(MetricWithLLM):
    name = "custom_metric"

    def _score(self, row):
        # 自定义评分逻辑
        question = row["question"]
        answer = row["answer"]

        score = self.calculate_score(question, answer)
        return score
```

### 3.2 批量评估

```python
def batch_evaluate(rag_system, test_cases):
    results = []

    for case in test_cases:
        # 执行RAG查询
        answer, contexts = rag_system.query(case["question"])

        # 评估单个结果
        eval_result = evaluate_single(
            question=case["question"],
            answer=answer,
            contexts=contexts,
            ground_truth=case["ground_truth"]
        )

        results.append(eval_result)

    return aggregate_results(results)
```

### 3.3 问题诊断

```python
def diagnose_rag_issues(results):
    issues = []

    if results["context_recall"] < 0.7:
        issues.append({
            "issue": "检索召回率低",
            "cause": "知识库覆盖不足或检索策略问题",
            "solution": "扩充知识库或优化检索策略"
        })

    if results["faithfulness"] < 0.7:
        issues.append({
            "issue": "回答不基于检索内容",
            "cause": "Prompt设计问题",
            "solution": "优化System Prompt，强调基于检索内容回答"
        })

    return issues
```

## 4. 常见问题

**Q: 如何提高faithfulness？**
A: 优化Prompt，强调基于检索内容回答。

**Q: 如何提高context_recall？**
A: 扩充知识库，优化检索策略。

**Q: 评估结果不稳定？**
A: 增加测试样本，使用多次评估取平均。

## 5. 参考资源

- RAGAS：https://docs.ragas.io


---

[← 上一篇](./02-输出质量测试.md) | [返回目录](../README.md) | [下一篇 →](./04-Promptfoo实战.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
