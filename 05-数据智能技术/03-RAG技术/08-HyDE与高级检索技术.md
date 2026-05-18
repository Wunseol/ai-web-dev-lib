# HyDE与高级检索技术

> **HyDE与高级检索技术**：假设文档嵌入、查询重写、混合检索等高级RAG技术

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[LangChain](https://python.langchain.com/docs/) · [LlamaIndex](https://docs.llamaindex.ai/)

⚠️ **版本变更警告**：检索技术发展迅速，具体实现可能随框架版本变化。请以官方文档为准。

---

## 一、高级检索技术概述

### 1.1 为什么需要高级检索

基础RAG使用简单的向量相似度检索，存在以下问题：

| 问题 | 说明 |
|------|------|
| 语义鸿沟 | 用户查询与文档表述差异大 |
| 关键词缺失 | 向量检索可能遗漏关键词匹配 |
| 上下文丢失 | 分块后语义不完整 |
| 检索噪声 | 返回大量不相关结果 |

### 1.2 高级检索技术矩阵

| 技术 | 解决的问题 | 复杂度 |
|------|-----------|--------|
| HyDE | 语义鸿沟 | 低 |
| 查询重写 | 查询模糊 | 低 |
| 混合检索 | 单一检索不足 | 中 |
| 重排序 | 检索噪声 | 中 |
| 自适应检索 | 检索策略选择 | 高 |

---

## 二、HyDE（假设文档嵌入）

### 2.1 原理

HyDE（Hypothetical Document Embeddings）先用LLM生成一个"假设性答案"，再用这个答案去检索相似文档。

```
用户查询 → LLM生成假设答案 → 假设答案嵌入 → 向量检索 → 返回真实文档
```

### 2.2 实现

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

def hyde_search(query: str, vectorstore: Chroma, top_k: int = 3):
    llm = ChatOpenAI(model="gpt-4.1")
    
    hypothetical_answer = llm.invoke(
        f"请对以下问题给出详细回答：\n{query}"
    ).content
    
    results = vectorstore.similarity_search(
        hypothetical_answer, k=top_k
    )
    return results
```

### 2.3 效果

| 检索方式 | 准确率 | 适用场景 |
|----------|--------|----------|
| 直接检索 | 65% | 查询与文档表述一致 |
| HyDE检索 | 78% | 查询简短、表述差异大 |

---

## 三、查询重写

### 3.1 原理

将用户的模糊查询改写为更精确的检索查询。

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

rewrite_prompt = ChatPromptTemplate.from_template(
    """将以下用户问题改写为更适合检索的查询。
原始问题：{question}
改写后的查询："""
)

def rewrite_query(question: str) -> str:
    llm = ChatOpenAI(model="gpt-4.1")
    chain = rewrite_prompt | llm
    result = chain.invoke({"question": question})
    return result.content
```

### 3.2 多查询生成

```python
def multi_query(question: str, num_queries: int = 3) -> list:
    llm = ChatOpenAI(model="gpt-4.1")
    response = llm.invoke(
        f"为以下问题生成{num_queries}个不同角度的检索查询：\n{question}"
    )
    queries = [q.strip() for q in response.content.split("\n") if q.strip()]
    return [question] + queries
```

---

## 四、混合检索

### 4.1 向量 + 关键词

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from rank_bm25 import BM25Okapi
import jieba

class HybridRetriever:
    def __init__(self, documents: list):
        self.embeddings = OpenAIEmbeddings()
        self.vectorstore = Chroma.from_texts(documents, self.embeddings)
        
        tokenized_docs = [list(jieba.cut(doc)) for doc in documents]
        self.bm25 = BM25Okapi(tokenized_docs)
        self.documents = documents
    
    def search(self, query: str, top_k: int = 5, alpha: float = 0.5):
        vec_results = self.vectorstore.similarity_search_with_score(query, k=top_k * 2)
        vec_scores = {doc.page_content: 1 / (1 + score) for doc, score in vec_results}
        
        tokenized_query = list(jieba.cut(query))
        bm25_scores = self.bm25.get_scores(tokenized_query)
        
        combined = {}
        for doc, score in vec_scores.items():
            combined[doc] = alpha * score
        
        for idx, score in enumerate(bm25_scores):
            doc = self.documents[idx]
            if doc in combined:
                combined[doc] += (1 - alpha) * score
            else:
                combined[doc] = (1 - alpha) * score
        
        sorted_results = sorted(combined.items(), key=lambda x: x[1], reverse=True)
        return sorted_results[:top_k]
```

---

## 五、重排序（Reranking）

### 5.1 原理

先粗检索获取候选集，再用Cross-Encoder精排。

```python
from langchain_community.cross_encoders import HuggingFaceCrossEncoder

def rerank(query: str, documents: list, top_k: int = 3):
    cross_encoder = HuggingFaceCrossEncoder(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2")
    
    pairs = [[query, doc] for doc in documents]
    scores = cross_encoder.score(pairs)
    
    ranked = sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
    return [doc for doc, score in ranked[:top_k]]
```

---

## 六、最佳实践

1. **组合使用**：HyDE + 混合检索 + 重排序效果最佳
2. **按场景选择**：简单场景用基础检索，复杂场景用高级技术
3. **成本权衡**：HyDE和重排序增加LLM调用，注意成本
4. **评估驱动**：用Ragas等工具评估检索效果，数据驱动优化
5. **缓存优化**：查询重写结果可缓存

---

## 七、学习资源

- [LangChain检索](https://python.langchain.com/docs/concepts/retrieval/)
- [LlamaIndex高级检索](https://docs.llamaindex.ai/en/stable/optimizing/)
- [HyDE论文](https://arxiv.org/abs/2212.10496)

---

[上一章：Contextual Retrieval详解](./18-Contextual Retrieval详解.md) | [下一章：Agentic RAG详解](./20-Agentic RAG详解.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队