# 向量数据库Chroma

> **向量数据库Chroma**：轻量级开源向量数据库

> **官方文档**：[Chroma](https://docs.trychroma.com/)
> **GitHub**：[chroma-core/chroma](https://github.com/chroma-core/chroma)
> **最新版本**：v0.6.3
> **GitHub Stars**：24k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03
> **预计学时**：3小时

⚠️ **版本变更警告**：Chroma版本更新频繁，API可能随版本变化。请以[官方文档](https://docs.trychroma.com/)为准。

📌 **版本要求**：

- Python >= 3.8
- chromadb >= 0.4.0

---

## 一、概述

### 1.1 是什么

Chroma是一个轻量级、开源的向量数据库，专为AI应用设计，支持向量存储、检索和嵌入生成。

### 1.2 能做什么

- 存储文档向量
- 语义相似度检索
- 构建知识库
- RAG应用开发

### 1.3 学习前置条件

- Python基础
- 了解向量嵌入概念

---

## 二、环境准备

### 2.1 安装步骤

```bash
# 安装ChromaDB
pip install chromadb

# 安装嵌入模型依赖
pip install sentence-transformers
```

### 2.2 验证安装

```python
import chromadb
print(chromadb.__version__)
```

---

## 三、核心概念

### 3.1 基础架构

```
Collection（集合）
    ├── Documents（文档）
    ├── Embeddings（向量）
    ├── Metadatas（元数据）
    └── IDs（唯一标识）
```

### 3.2 核心组件

| 组件                 | 说明     |
| ------------------ | ------ |
| Client             | 数据库客户端 |
| Collection         | 数据集合   |
| Embedding Function | 嵌入函数   |

### 3.3 嵌入模型

Chroma默认使用`all-MiniLM-L6-v2`模型，也支持自定义嵌入函数。

---

## 四、快速开始

### 4.1 基础使用

```python
import chromadb

# 创建客户端
chroma_client = chromadb.Client()

# 创建集合
collection = chroma_client.create_collection(name="my_collection")

# 添加文档
collection.add(
    documents=["这是第一个文档", "这是第二个文档", "这是第三个文档"],
    metadatas=[{"source": "a"}, {"source": "b"}, {"source": "c"}],
    ids=["id1", "id2", "id3"]
)

# 查询
results = collection.query(
    query_texts=["查询内容"],
    n_results=2
)

print(results)
```

### 4.2 持久化存储

```python
import chromadb

# 创建持久化客户端
chroma_client = chromadb.PersistentClient(path="./chroma_db")

# 创建或获取集合
collection = chroma_client.get_or_create_collection(name="my_collection")

# 数据会自动保存到 ./chroma_db 目录
```

### 4.3 使用自定义嵌入

```python
from chromadb.utils import embedding_functions

# 使用OpenAI嵌入
openai_ef = embedding_functions.OpenAIEmbeddingFunction(
    api_key="your-api-key",
    model_name="text-embedding-3-small"
)

# 创建集合时指定嵌入函数
collection = chroma_client.create_collection(
    name="my_collection",
    embedding_function=openai_ef
)
```

---

## 五、进阶使用

### 5.1 批量操作

```python
# 批量添加
documents = [f"文档{i}" for i in range(100)]
ids = [f"id{i}" for i in range(100)]
metadatas = [{"batch": "1"} for _ in range(100)]

collection.add(
    documents=documents,
    ids=ids,
    metadatas=metadatas
)

# 批量查询
results = collection.query(
    query_texts=["查询1", "查询2"],
    n_results=5
)
```

### 5.2 元数据过滤

```python
# 添加带元数据的文档
collection.add(
    documents=["Python教程", "Java教程", "JavaScript教程"],
    metadatas=[
        {"language": "python", "level": "beginner"},
        {"language": "java", "level": "intermediate"},
        {"language": "javascript", "level": "beginner"}
    ],
    ids=["py1", "java1", "js1"]
)

# 过滤查询
results = collection.query(
    query_texts=["编程入门"],
    where={"level": "beginner"},  # 元数据过滤
    n_results=2
)
```

### 5.3 更新和删除

```python
# 更新文档
collection.update(
    ids=["id1"],
    documents=["更新后的文档"],
    metadatas=[{"updated": "true"}]
)

# 删除文档
collection.delete(ids=["id2"])

# 删除集合
chroma_client.delete_collection(name="my_collection")
```

---

## 六、与LangChain集成

```python
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import OpenAIEmbeddings
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import CharacterTextSplitter

# 加载文档
loader = TextLoader("document.txt")
documents = loader.load()

# 分割文档
text_splitter = CharacterTextSplitter(chunk_size=1000, chunk_overlap=0)
texts = text_splitter.split_documents(documents)

# 创建向量存储
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(
    documents=texts,
    embedding=embeddings,
    persist_directory="./chroma_db"
)

# 相似度检索
results = vectorstore.similarity_search("查询内容", k=3)
for doc in results:
    print(doc.page_content)
```

---

## 七、实践练习

### 7.1 练习任务

**任务1：基础操作**

1. 创建一个持久化的Chroma数据库
2. 添加10个文档
3. 执行相似度查询

**任务2：元数据过滤**

1. 添加带分类标签的文档
2. 使用元数据过滤查询
3. 比较过滤前后的结果

**任务3：RAG应用**

1. 加载一个文本文件
2. 分块后存入Chroma
3. 实现简单的问答功能

### 7.2 验收标准

| 标准   | 要求              |
| ---- | --------------- |
| 基础使用 | 能创建集合、添加和查询文档   |
| 持久化  | 能使用持久化存储        |
| 集成应用 | 能与LangChain集成使用 |

---

## 八、问题排查

### 8.1 常见问题

**Q1：内存占用高？**

- 使用持久化存储
- 减少缓存大小

**Q2：查询慢？**

- 减少n_results数量
- 使用元数据过滤

**Q3：嵌入失败？**

- 检查网络连接
- 检查API Key

### 8.2 资源链接

- [Chroma官方文档](https://docs.trychroma.com/)
- [Chroma GitHub](https://github.com/chroma-core/chroma)
- [LangChain Chroma集成](https://python.langchain.com/docs/integrations/vectorstores/chroma)

---

## 九、下一步学习

完成本学习文档后，建议继续学习：

- [LlamaIndex框架](../03-RAG技术/02-LlamaIndex框架.md) - 学习LlamaIndex框架
- [RAG系统实现](../03-RAG技术/03-RAG系统实现.md) - 学习RAG技术

---

[← 返回技术栈清单](../00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[返回目录](../README.md) | [下一篇 →](02-Milvus向量数据库.md)