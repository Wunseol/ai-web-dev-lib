# Qdrant向量数据库

> **Qdrant向量数据库**：高性能Rust向量数据库

> **文档版本**：v1.0
> **更新时间**：2026-05-03

Qdrant是高性能开源向量数据库，使用Rust编写，支持复杂的过滤查询，是构建RAG应用的理想选择。

---

## 一、是什么

Qdrant（开源）是开源的高性能向量数据库，专为高维向量检索设计，支持复杂的元数据过滤、向量量化等功能。

### 应用场景

| 场景 | 说明 |
|------|------|
| RAG知识库 | 存储文档向量，支持语义检索 |
| 相似度搜索 | 图像、文本、音频相似度检索 |
| 推荐系统 | 基于向量的推荐引擎 |
| 语义搜索 | 自然语言语义搜索 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 高性能 | Rust编写，性能优异 |
| 过滤能力强 | 支持复杂的元数据过滤 |
| 量化支持 | 支持向量量化，节省存储 |
| 分布式 | 支持分布式部署 |
| 开源免费 | 完全开源，可商用 |
| RESTful API | 提供HTTP和gRPC接口 |

---

## 三、安装部署

### 3.1 Docker部署

```bash
docker run -p 6333:6333 -p 6334:6334 \
    -v $(pwd)/qdrant_storage:/qdrant/storage \
    qdrant/qdrant
```

### 3.2 Docker Compose部署

```yaml
version: '3.8'
services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - ./qdrant_storage:/qdrant/storage
    restart: always
```

### 3.3 Python客户端安装

```bash
pip install qdrant-client
```

---

## 四、快速开始

### 4.1 连接Qdrant

```python
from qdrant_client import QdrantClient

client = QdrantClient(host="localhost", port=6333)

print(client.get_collections())
```

### 4.2 创建集合

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams

client = QdrantClient(host="localhost", port=6333)

client.create_collection(
    collection_name="documents",
    vectors_config=VectorParams(
        size=768,
        distance=Distance.COSINE
    )
)

print("集合创建成功")
```

### 4.3 插入向量

```python
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct
import numpy as np

client = QdrantClient(host="localhost", port=6333)

vectors = np.random.rand(100, 768).tolist()

points = [
    PointStruct(
        id=i,
        vector=vector,
        payload={"text": f"文档内容{i}", "category": "技术"}
    )
    for i, vector in enumerate(vectors)
]

client.upsert(
    collection_name="documents",
    points=points
)

print(f"已插入 {len(points)} 条数据")
```

### 4.4 向量搜索

```python
from qdrant_client import QdrantClient
import numpy as np

client = QdrantClient(host="localhost", port=6333)

query_vector = np.random.rand(768).tolist()

results = client.search(
    collection_name="documents",
    query_vector=query_vector,
    limit=5
)

for result in results:
    print(f"ID: {result.id}, 分数: {result.score:.4f}")
    print(f"内容: {result.payload['text']}")
    print("---")
```

---

## 五、核心功能详解

### 5.1 带过滤条件的搜索

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Filter, FieldCondition, MatchValue
import numpy as np

client = QdrantClient(host="localhost", port=6333)

query_vector = np.random.rand(768).tolist()

results = client.search(
    collection_name="documents",
    query_vector=query_vector,
    query_filter=Filter(
        must=[
            FieldCondition(
                key="category",
                match=MatchValue(value="技术")
            )
        ]
    ),
    limit=5
)

for result in results:
    print(f"ID: {result.id}, 分数: {result.score:.4f}")
    print(f"分类: {result.payload['category']}")
```

### 5.2 批量搜索

```python
from qdrant_client import QdrantClient
import numpy as np

client = QdrantClient(host="localhost", port=6333)

query_vectors = np.random.rand(3, 768).tolist()

results = client.search_batch(
    collection_name="documents",
    requests=[
        {
            "vector": vector,
            "limit": 3
        }
        for vector in query_vectors
    ]
)

for i, batch_results in enumerate(results):
    print(f"\n--- 查询 {i+1} ---")
    for result in batch_results:
        print(f"ID: {result.id}, 分数: {result.score:.4f}")
```

### 5.3 分页查询

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Filter
import numpy as np

client = QdrantClient(host="localhost", port=6333)

query_vector = np.random.rand(768).tolist()

page_1 = client.search(
    collection_name="documents",
    query_vector=query_vector,
    limit=10,
    offset=0
)

page_2 = client.search(
    collection_name="documents",
    query_vector=query_vector,
    limit=10,
    offset=10
)

print(f"第1页: {len(page_1)} 条结果")
print(f"第2页: {len(page_2)} 条结果")
```

### 5.4 更新和删除

```python
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct
import numpy as np

client = QdrantClient(host="localhost", port=6333)

new_vector = np.random.rand(768).tolist()

client.upsert(
    collection_name="documents",
    points=[
        PointStruct(
            id=0,
            vector=new_vector,
            payload={"text": "更新后的文档内容", "category": "更新"}
        )
    ]
)

print("数据更新成功")

client.delete(
    collection_name="documents",
    points_selector=[1, 2, 3]
)

print("数据删除成功")
```

### 5.5 集合管理

```python
from qdrant_client import QdrantClient
from qdrant_client.models import OptimizersConfigDiff

client = QdrantClient(host="localhost", port=6333)

info = client.get_collection(collection_name="documents")
print(f"向量数量: {info.points_count}")
print(f"向量维度: {info.config.params.vectors.size}")

client.update_collection(
    collection_name="documents",
    optimizer_config=OptimizersConfigDiff(
        indexing_threshold=10000
    )
)

client.delete_collection(collection_name="documents")
print("集合删除成功")
```

---

## 六、与LangChain集成

### 6.1 使用LangChain集成Qdrant

```python
from langchain_community.vectorstores import Qdrant
from langchain_openai import OpenAIEmbeddings
from qdrant_client import QdrantClient

client = QdrantClient(host="localhost", port=6333)
embeddings = OpenAIEmbeddings()

texts = [
    "人工智能正在改变世界",
    "机器学习是AI的核心技术",
    "深度学习使用神经网络"
]

vectorstore = Qdrant.from_texts(
    texts,
    embeddings,
    url="http://localhost:6333",
    collection_name="langchain_docs"
)

results = vectorstore.similarity_search("AI技术", k=2)
for doc in results:
    print(doc.page_content)
```

### 6.2 构建RAG应用

```python
from langchain_community.vectorstores import Qdrant
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain.text_splitter import RecursiveCharacterTextSplitter
from qdrant_client import QdrantClient

client = QdrantClient(host="localhost", port=6333)
embeddings = OpenAIEmbeddings()

documents = [
    "人工智能（AI）是计算机科学的一个分支，旨在研究、开发用于模拟人类智能的理论和技术。",
    "机器学习是AI的核心技术，它使计算机能够从数据中学习，而无需明确编程。",
    "深度学习是机器学习的子集，使用多层神经网络进行学习。"
]

text_splitter = RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=50)
texts = text_splitter.split_text("\n".join(documents))

vectorstore = Qdrant.from_texts(
    texts,
    embeddings,
    url="http://localhost:6333",
    collection_name="rag_docs"
)

llm = ChatOpenAI(model="gpt-4.1-mini")
retriever = vectorstore.as_retriever()
prompt = ChatPromptTemplate.from_template(
    "根据以下上下文回答问题：\n\n{context}\n\n问题：{question}"
)
chain = (
    {"context": retriever | (lambda docs: "\n\n".join(d.page_content for d in docs)), "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)

response = chain.invoke("什么是机器学习？")
print(response)
```

> ⚠️ **注意**：`RetrievalQA` 在 LangChain 0.2+ 中已废弃，上述代码使用 LCEL 方式替代。

---

## 七、性能优化

### 7.1 向量量化

```python
from qdrant_client import QdrantClient
from qdrant_client.models import VectorParams, Distance, QuantizationConfig, ScalarQuantization

client = QdrantClient(host="localhost", port=6333)

client.create_collection(
    collection_name="quantized_docs",
    vectors_config=VectorParams(
        size=768,
        distance=Distance.COSINE,
        quantization_config=QuantizationConfig(
            scalar=ScalarQuantization(
                type="int8",
                quantile=0.99,
                always_ram=True
            )
        )
    )
)

print("量化集合创建成功")
```

### 7.2 索引优化

```python
from qdrant_client import QdrantClient
from qdrant_client.models import HnswConfigDiff

client = QdrantClient(host="localhost", port=6333)

client.update_collection(
    collection_name="documents",
    hnsw_config=HnswConfigDiff(
        m=32,
        ef_construct=200
    )
)

print("索引配置更新成功")
```

---

## 八、与其他向量数据库对比

| 数据库 | 特点 | 适用场景 |
|--------|------|----------|
| Qdrant（开源） | Rust编写，过滤能力强 | 复杂过滤查询 |
| Milvus（开源） | 高性能，可扩展 | 大规模向量检索 |
| Chroma（开源） | 轻量级，易上手 | 小型项目 |
| Weaviate（开源） | 语义搜索强 | 语义搜索应用 |

---

## 九、学习资源

- [Qdrant官方文档](https://qdrant.tech/documentation/)
- [Qdrant GitHub](https://github.com/qdrant/qdrant)
- [Qdrant Python客户端](https://github.com/qdrant/qdrant-client)
- [Qdrant Dashboard](http://localhost:6333/dashboard)

---

[← 上一篇](02-Milvus向量数据库.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
