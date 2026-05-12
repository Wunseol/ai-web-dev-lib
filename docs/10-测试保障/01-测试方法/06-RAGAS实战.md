# RAGAS实战

> **RAGAS**: 专门用于RAG系统评估的开源框架,提供忠实度、答案相关性、上下文精度等指标

> **文档版本**: v1.0
> **更新时间**: 2026-05-05

---

## 一、是什么

RAGAS(Retrieval Augmented Generation Assessment)是专门用于RAG系统评估的开源框架,提供忠实度、答案相关性、上下文精度、上下文召回率等核心指标。

**核心指标**:
- Faithfulness(忠实度): 回答是否基于检索到的上下文
- Answer Relevancy(答案相关性): 回答是否与问题相关
- Context Precision(上下文精度): 检索到的上下文是否相关
- Context Recall(上下文召回率): 是否检索到所有需要的上下文

---

## 二、安装与配置

### 2.1 安装

```bash
pip install ragas
```

### 2.2 配置

```python
import os
os.environ["OPENAI_API_KEY"] = "your-api-key"
```

---

## 三、评估指标详解

### 3.1 忠实度(Faithfulness)

**评估内容**: 回答是否忠实于检索到的上下文,是否存在幻觉

**评分范围**: 0-1,越高越好

**使用场景**: 检测RAG系统是否产生幻觉

### 3.2 答案相关性(Answer Relevancy)

**评估内容**: 回答是否与问题相关

**评分范围**: 0-1,越高越好

**使用场景**: 检测回答是否跑题

### 3.3 上下文精度(Context Precision)

**评估内容**: 检索到的上下文中相关内容的比例

**评分范围**: 0-1,越高越好

**使用场景**: 评估检索质量

### 3.4 上下文召回率(Context Recall)

**评估内容**: 是否检索到所有需要的上下文

**评分范围**: 0-1,越高越好

**使用场景**: 评估检索完整性

---

## 四、RAG评估流程

### 4.1 准备评估数据

```python
from datasets import Dataset

data = {
    "question": ["什么是RAG?", "如何搭建知识库?"],
    "answer": ["RAG是检索增强生成技术...", "搭建知识库需要..."],
    "contexts": [["RAG是检索增强生成..."], ["知识库搭建步骤..."]],
    "ground_truth": ["RAG通过检索外部知识增强回答质量", "知识库搭建包括文档处理、向量化、检索"]
}
dataset = Dataset.from_dict(data)
```

### 4.2 运行评估

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision, context_recall

result = evaluate(
    dataset=dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall]
)
print(result)
```

### 4.3 结果分析

```python
import pandas as pd
df = result.to_pandas()
print(df.describe())
```

---

## 五、与LangChain集成

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy

llm = ChatOpenAI(model="gpt-4o")
embeddings = OpenAIEmbeddings()
vectorstore = Chroma(embedding_function=embeddings)

questions = ["什么是RAG?"]
answers = []
contexts = []

for q in questions:
    docs = vectorstore.similarity_search(q)
    contexts.append([doc.page_content for doc in docs])
    answer = llm.invoke(f"基于以下内容回答: {docs}\n问题: {q}")
    answers.append(answer.content)

from datasets import Dataset
dataset = Dataset.from_dict({
    "question": questions,
    "answer": answers,
    "contexts": contexts
})

result = evaluate(dataset=dataset, metrics=[faithfulness, answer_relevancy])
```

---

## 六、最佳实践

1. **评估数据集**: 构建有代表性的评估数据集
2. **指标选择**: 根据场景选择合适的评估指标
3. **基线对比**: 建立基线,对比优化效果
4. **持续评估**: 每次优化后运行评估
5. **结果追踪**: 记录评估结果,追踪改进趋势

---

## 七、学习资源

| 资源 | 链接 | 说明 |
|------|------|------|
| RAGAS官方文档 | https://docs.ragas.io/ | 完整文档 |
| RAGAS GitHub | https://github.com/explodinggradients/ragas | 源码和示例 |

---

[← 上一章：DeepEval实战](./05-DeepEval实战.md) | [返回技术栈清单](../00-技术栈清单.md)

---

> 文档更新时间：2026-05-05
> 维护者：镜星人工智能科技团队
