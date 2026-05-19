# Contextual Retrieval详解

> **Contextual Retrieval详解**：上下文增强检索 — 解决分块语义丢失问题

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Anthropic研究](https://www.anthropic.com/research/building-effective-agents)
> **参考论文**：[Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)

⚠️ **版本变更警告**：Contextual Retrieval的实现方式可能随模型和工具更新而变化。请以Anthropic官方文档为准。

---

## 一、Contextual Retrieval是什么

### 1.1 定义

Contextual Retrieval是Anthropic提出的一种检索增强技术，通过在文档分块时添加上下文信息，解决传统分块导致的语义丢失问题。

### 1.2 问题背景

传统RAG流程中，文档被切分为独立分块，每个分块丢失了原文的上下文：

```
原文："公司2025年Q1营收增长30%，主要得益于AI产品线的爆发式增长。"

传统分块：
  分块1："公司2025年Q1营收增长30%"  ← 丢失了"主要得益于AI产品线"
  分块2："主要得益于AI产品线的爆发式增长"  ← 丢失了"公司2025年Q1营收"
```

### 1.3 Contextual Retrieval方案

在分块前，使用LLM为每个分块添加上下文：

```
上下文增强分块：
  分块1："[文档关于公司2025年财务报告] 公司2025年Q1营收增长30%"
  分块2："[文档关于公司2025年财务报告] 主要得益于AI产品线的爆发式增长"
```

---

## 二、核心原理

### 2.1 两步法

| 步骤 | 说明 | 技术 |
|------|------|------|
| Contextual Embedding | 为分块添加上下文后嵌入 | LLM生成上下文 + Embedding |
| Contextual BM25 | 为分块添加上下文后建索引 | LLM生成上下文 + BM25 |

### 2.2 效果提升

| 方法 | 检索准确率 | 提升 |
|------|-----------|------|
| 基础分块 | 65% | - |
| + Contextual Embedding | 82% | +17% |
| + Contextual BM25 | 78% | +13% |
| + 两者混合 | 87% | +22% |

---

## 三、实现方式

### 3.1 上下文生成

```python
from anthropic import Anthropic

client = Anthropic()

def generate_context(full_document: str, chunk: str) -> str:
    response = client.messages.create(
        model="claude-3.7-sonnet",
        max_tokens=200,
        messages=[{
            "role": "user",
            "content": f"""<document>
{full_document}
</document>

Here is the chunk we want to situate within the whole document:
<chunk>
{chunk}
</chunk>

Please give a short succinct context to situate this chunk within the overall document for the purposes of improving search retrieval of the chunk. Answer only with the succinct context and nothing else."""
        }]
    )
    return response.content[0].text
```

### 3.2 完整RAG流程

```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_text_splitters import RecursiveCharacterTextSplitter

def contextual_retrieval(document: str):
    splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = splitter.split_text(document)
    
    contextual_chunks = []
    for chunk in chunks:
        context = generate_context(document, chunk)
        contextual_chunk = f"{context}\n\n{chunk}"
        contextual_chunks.append(contextual_chunk)
    
    embeddings = OpenAIEmbeddings()
    vectorstore = Chroma.from_texts(contextual_chunks, embeddings)
    return vectorstore
```

### 3.3 批量处理（缓存优化）

```python
import hashlib
import json

context_cache = {}

def generate_context_cached(full_document: str, chunk: str) -> str:
    cache_key = hashlib.md5(
        (full_document + chunk).encode()
    ).hexdigest()
    
    if cache_key in context_cache:
        return context_cache[cache_key]
    
    context = generate_context(full_document, chunk)
    context_cache[cache_key] = context
    return context
```

---

## 四、混合检索

### 4.1 Contextual Embedding + BM25

```python
from rank_bm25 import BM25Okapi

def hybrid_search(query: str, vectorstore, bm25: BM25Okapi, 
                  contextual_chunks: list, top_k: int = 5):
    # 向量检索
    vec_results = vectorstore.similarity_search_with_score(query, k=top_k * 2)
    
    # BM25检索
    tokenized_query = query.split()
    bm25_scores = bm25.get_scores(tokenized_query)
    bm25_top_indices = bm25_scores.argsort()[-top_k * 2:][::-1]
    
    # 合并去重
    combined = set()
    for doc, score in vec_results:
        combined.add(doc.page_content)
    for idx in bm25_top_indices:
        combined.add(contextual_chunks[idx])
    
    return list(combined)[:top_k]
```

---

## 五、最佳实践

1. **缓存上下文**：同一文档的分块上下文可缓存，避免重复调用LLM
2. **上下文长度**：上下文应简洁（1-2句话），过长会稀释原始内容
3. **批量处理**：文档入库时一次性处理所有分块
4. **混合检索**：结合向量检索和BM25效果最佳
5. **成本控制**：上下文生成需要LLM调用，注意成本

---

## 六、学习资源

- [Anthropic Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [Cookbook示例](https://github.com/anthropics/anthropic-cookbook/blob/main/skills/contextual-embeddings)
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

---

[上一章：GraphRAG详解](./16-GraphRAG详解.md) | [下一章：HyDE与高级检索技术](./19-HyDE与高级检索技术.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队