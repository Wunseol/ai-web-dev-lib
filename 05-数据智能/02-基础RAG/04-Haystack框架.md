# Haystack框架

> **Haystack框架**：企业级RAG应用框架

> **文档版本**：v1.0
> **更新时间**：2026-05-03

Haystack是开源的NLP框架，专注于企业级搜索问答和RAG应用，提供模块化的Pipeline构建方式。

---

## 一、是什么

Haystack（开源）是deepset开源的NLP框架，专注于构建企业级搜索问答系统和RAG应用，提供丰富的组件和Pipeline编排能力。

### 应用场景

| 场景 | 说明 |
|------|------|
| 企业知识库 | 构建企业内部知识库问答系统 |
| 智能客服 | 自动回答客户问题 |
| 文档搜索 | 大规模文档检索和问答 |
| RAG应用 | 构建检索增强生成应用 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 企业级 | 成熟稳定，生产可用 |
| 模块化 | 灵活组合各种组件 |
| 多后端 | 支持多种向量数据库 |
| 评估工具 | 内置效果评估工具 |
| Pipeline | 可视化流程编排 |
| 开源免费 | 完全开源，可商用 |

---

## 三、安装部署

### 3.1 安装Haystack

```bash
pip install haystack-ai
```

### 3.2 安装向量数据库支持

```bash
pip install qdrant-haystack
```

### 3.3 安装文档处理工具

```bash
pip install pypdf python-docx
```

---

## 四、快速开始

### 4.1 构建简单RAG Pipeline

```python
from haystack import Pipeline
from haystack.components.retrievers.in_memory import InMemoryBM25Retriever
from haystack.components.generators import OpenAIGenerator
from haystack.components.builders import PromptBuilder
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()

documents = [
    {"content": "人工智能是计算机科学的一个分支，旨在研究模拟人类智能的技术。"},
    {"content": "机器学习是AI的核心技术，使计算机能够从数据中学习。"},
    {"content": "深度学习使用多层神经网络进行学习和特征提取。"}
]

document_store.write_documents(documents)

retriever = InMemoryBM25Retriever(document_store=document_store)

template = """
根据以下文档回答问题：
{% for document in documents %}
    {{ document.content }}
{% endfor %}

问题: {{ question }}
回答:
"""

prompt_builder = PromptBuilder(template=template)
llm = OpenAIGenerator(model="gpt-3.5-turbo")

pipeline = Pipeline()
pipeline.add_component("retriever", retriever)
pipeline.add_component("prompt_builder", prompt_builder)
pipeline.add_component("llm", llm)

pipeline.connect("retriever.documents", "prompt_builder.documents")
pipeline.connect("prompt_builder.prompt", "llm.prompt")

result = pipeline.run({
    "retriever": {"query": "什么是机器学习？"},
    "prompt_builder": {"question": "什么是机器学习？"}
})

print(result["llm"]["replies"][0])
```

### 4.2 使用向量检索

```python
from haystack import Pipeline, Document
from haystack.components.embedders import OpenAIDocumentEmbedder, OpenAITextEmbedder
from haystack.components.retrievers import InMemoryEmbeddingRetriever
from haystack.components.generators import OpenAIGenerator
from haystack.components.builders import PromptBuilder
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()

documents = [
    Document(content="人工智能是计算机科学的一个分支，旨在研究模拟人类智能的技术。"),
    Document(content="机器学习是AI的核心技术，使计算机能够从数据中学习。"),
    Document(content="深度学习使用多层神经网络进行学习和特征提取。")
]

doc_embedder = OpenAIDocumentEmbedder()
documents_with_embeddings = doc_embedder.run(documents)
document_store.write_documents(documents_with_embeddings["documents"])

text_embedder = OpenAITextEmbedder()
embedding_retriever = InMemoryEmbeddingRetriever(document_store=document_store)

template = """
根据以下文档回答问题：
{% for document in documents %}
    {{ document.content }}
{% endfor %}

问题: {{ question }}
回答:
"""

prompt_builder = PromptBuilder(template=template)
llm = OpenAIGenerator(model="gpt-3.5-turbo")

pipeline = Pipeline()
pipeline.add_component("text_embedder", text_embedder)
pipeline.add_component("retriever", embedding_retriever)
pipeline.add_component("prompt_builder", prompt_builder)
pipeline.add_component("llm", llm)

pipeline.connect("text_embedder.embedding", "retriever.query_embedding")
pipeline.connect("retriever.documents", "prompt_builder.documents")
pipeline.connect("prompt_builder.prompt", "llm.prompt")

result = pipeline.run({
    "text_embedder": {"text": "什么是机器学习？"},
    "prompt_builder": {"question": "什么是机器学习？"}
})

print(result["llm"]["replies"][0])
```

---

## 五、核心组件详解

### 5.1 Document Store

**内存文档存储**：

```python
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()

document_store.write_documents([
    {"content": "文档内容1", "meta": {"source": "file1.txt"}},
    {"content": "文档内容2", "meta": {"source": "file2.txt"}}
])

print(f"文档数量: {document_store.count_documents()}")
```

**Qdrant文档存储**：

```python
from qdrant_haystack import QdrantDocumentStore

document_store = QdrantDocumentStore(
    url="http://localhost:6333",
    index="haystack_docs"
)

document_store.write_documents([
    {"content": "文档内容1"},
    {"content": "文档内容2"}
])
```

### 5.2 Retriever

**BM25检索器**：

```python
from haystack.components.retrievers.in_memory import InMemoryBM25Retriever
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()
document_store.write_documents([
    {"content": "Python是一种编程语言"},
    {"content": "Java也是一种编程语言"}
])

retriever = InMemoryBM25Retriever(document_store=document_store, top_k=2)

results = retriever.run(query="编程语言")
for doc in results["documents"]:
    print(doc.content)
```

**向量检索器**：

```python
from haystack.components.retrievers import InMemoryEmbeddingRetriever
from haystack.components.embedders import OpenAIDocumentEmbedder
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()

documents = [{"content": "Python是一种编程语言"}]
doc_embedder = OpenAIDocumentEmbedder()
documents_with_embeddings = doc_embedder.run(documents)
document_store.write_documents(documents_with_embeddings["documents"])

retriever = InMemoryEmbeddingRetriever(document_store=document_store)
```

### 5.3 Embedder

**OpenAI Embedder**：

```python
from haystack.components.embedders import OpenAIDocumentEmbedder, OpenAITextEmbedder

doc_embedder = OpenAIDocumentEmbedder(model="text-embedding-3-small")
text_embedder = OpenAITextEmbedder(model="text-embedding-3-small")

documents = [{"content": "测试文档"}]
result = doc_embedder.run(documents)
print(f"向量维度: {len(result['documents'][0].embedding)}")

embedding = text_embedder.run("测试文本")
print(f"向量维度: {len(embedding['embedding'])}")
```

### 5.4 Generator

**OpenAI Generator**：

```python
from haystack.components.generators import OpenAIGenerator

generator = OpenAIGenerator(model="gpt-3.5-turbo")

result = generator.run("什么是人工智能？")
print(result["replies"][0])
```

**自定义Generator**：

```python
from haystack.components.generators import OpenAIGenerator
from haystack.components.builders import PromptBuilder

template = """
你是一个专业的AI助手。
请用简洁的语言回答以下问题：
{{ question }}
"""

prompt_builder = PromptBuilder(template=template)
generator = OpenAIGenerator(model="gpt-3.5-turbo")

pipeline = Pipeline()
pipeline.add_component("prompt_builder", prompt_builder)
pipeline.add_component("generator", generator)

pipeline.connect("prompt_builder.prompt", "generator.prompt")

result = pipeline.run({
    "prompt_builder": {"question": "什么是机器学习？"}
})

print(result["generator"]["replies"][0])
```

### 5.5 文档转换器

```python
from haystack.components.converters import PyPDFToDocument, TextFileToDocument
from haystack.components.preprocessors import DocumentSplitter

pdf_converter = PyPDFToDocument()
text_converter = TextFileToDocument()

splitter = DocumentSplitter(
    split_by="sentence",
    split_length=5,
    split_overlap=1
)

pipeline = Pipeline()
pipeline.add_component("converter", pdf_converter)
pipeline.add_component("splitter", splitter)

pipeline.connect("converter.documents", "splitter.documents")

result = pipeline.run({
    "converter": {"sources": ["document.pdf"]}
})

print(f"分块数量: {len(result['splitter']['documents'])}")
```

---

## 六、完整RAG应用示例

```python
from haystack import Pipeline, Document
from haystack.components.converters import PyPDFToDocument
from haystack.components.preprocessors import DocumentSplitter, DocumentCleaner
from haystack.components.embedders import OpenAIDocumentEmbedder, OpenAITextEmbedder
from haystack.components.retrievers import InMemoryEmbeddingRetriever
from haystack.components.generators import OpenAIGenerator
from haystack.components.builders import PromptBuilder
from haystack.components.routers import FileTypeRouter, DocumentJoiner
from haystack.document_stores.in_memory import InMemoryDocumentStore

document_store = InMemoryDocumentStore()

file_type_router = FileTypeRouter(mime_types=["application/pdf", "text/plain"])

pdf_converter = PyPDFToDocument()
text_converter = TextFileToDocument()

document_joiner = DocumentJoiner()

document_cleaner = DocumentCleaner()

document_splitter = DocumentSplitter(
    split_by="sentence",
    split_length=10,
    split_overlap=2
)

doc_embedder = OpenAIDocumentEmbedder(model="text-embedding-3-small")

text_embedder = OpenAITextEmbedder(model="text-embedding-3-small")

embedding_retriever = InMemoryEmbeddingRetriever(document_store=document_store, top_k=5)

template = """
根据以下文档内容回答问题。如果文档中没有相关信息，请说明。

文档内容：
{% for document in documents %}
    {{ document.content }}
{% endfor %}

问题：{{ question }}

回答：
"""

prompt_builder = PromptBuilder(template=template)
llm = OpenAIGenerator(model="gpt-3.5-turbo")

indexing_pipeline = Pipeline()
indexing_pipeline.add_component("file_type_router", file_type_router)
indexing_pipeline.add_component("pdf_converter", pdf_converter)
indexing_pipeline.add_component("text_converter", text_converter)
indexing_pipeline.add_component("document_joiner", document_joiner)
indexing_pipeline.add_component("document_cleaner", document_cleaner)
indexing_pipeline.add_component("document_splitter", document_splitter)
indexing_pipeline.add_component("doc_embedder", doc_embedder)

indexing_pipeline.connect("file_type_router.application/pdf", "pdf_converter.sources")
indexing_pipeline.connect("file_type_router.text/plain", "text_converter.sources")
indexing_pipeline.connect("pdf_converter.documents", "document_joiner.documents")
indexing_pipeline.connect("text_converter.documents", "document_joiner.documents")
indexing_pipeline.connect("document_joiner.documents", "document_cleaner.documents")
indexing_pipeline.connect("document_cleaner.documents", "document_splitter.documents")
indexing_pipeline.connect("document_splitter.documents", "doc_embedder.documents")

indexing_pipeline.run({
    "file_type_router": {"sources": ["document.pdf", "notes.txt"]}
})

for doc in doc_embedder.run([]).get("documents", []):
    document_store.write_documents([doc])

query_pipeline = Pipeline()
query_pipeline.add_component("text_embedder", text_embedder)
query_pipeline.add_component("retriever", embedding_retriever)
query_pipeline.add_component("prompt_builder", prompt_builder)
query_pipeline.add_component("llm", llm)

query_pipeline.connect("text_embedder.embedding", "retriever.query_embedding")
query_pipeline.connect("retriever.documents", "prompt_builder.documents")
query_pipeline.connect("prompt_builder.prompt", "llm.prompt")

result = query_pipeline.run({
    "text_embedder": {"text": "文档的主要内容是什么？"},
    "prompt_builder": {"question": "文档的主要内容是什么？"}
})

print(result["llm"]["replies"][0])
```

---

## 七、评估工具

```python
from haystack.components.evaluators import DocumentMRREvaluator

evaluator = DocumentMRREvaluator()

questions = ["什么是AI？", "机器学习是什么？"]
ground_truth_docs = [["doc1", "doc2"], ["doc3"]]
retrieved_docs = [["doc2", "doc1", "doc3"], ["doc3", "doc4"]]

results = evaluator.run(
    questions=questions,
    ground_truth_documents=ground_truth_docs,
    retrieved_documents=retrieved_docs
)

print(f"MRR分数: {results['mrr']}")
```

---

## 八、学习资源

- [Haystack官方文档](https://docs.haystack.deepset.ai/)
- [Haystack GitHub](https://github.com/deepset-ai/haystack)
- [Haystack教程](https://haystack.deepset.ai/tutorials)
- [Haystack集成](https://docs.haystack.deepset.ai/v2.0/docs/integrations)

---

[← 上一篇](03-RAG系统实现.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
