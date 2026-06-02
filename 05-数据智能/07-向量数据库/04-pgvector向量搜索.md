# pgvector向量搜索

> **pgvector向量搜索**：PostgreSQL向量搜索扩展，RAG应用标配，PG生态内向量检索首选

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[pgvector](https://github.com/pgvector/pgvector)

---

## 一、pgvector是什么

### 1.1 定义
pgvector是PostgreSQL的开源向量搜索扩展，为PG数据库添加了向量存储和相似度检索能力。它支持IVFFlat和HNSW两种近似最近邻（ANN）索引算法，以及L2距离、内积和余弦相似度三种距离度量方式，是构建RAG应用时在PostgreSQL生态内实现向量检索的首选方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| PG扩展 | 以PostgreSQL扩展形式运行，复用PG生态 |
| IVFFlat索引 | 基于倒排文件的近似搜索，适合中等规模数据 |
| HNSW索引 | 基于层级可导航小世界图，查询速度更快 |
| 多种距离度量 | 支持L2距离、内积、余弦相似度 |
| 事务支持 | 继承PG的ACID事务特性 |
| 混合查询 | 可与PG普通SQL查询组合，实现标量+向量混合过滤 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| RAG应用 | 检索增强生成中的文档向量检索 |
| 语义搜索 | 基于语义的文本相似度搜索 |
| 推荐系统 | 基于向量相似度的内容推荐 |
| 图像检索 | 以图搜图等视觉相似度搜索 |
| 已有PG项目 | 在现有PostgreSQL上添加向量能力，无需引入新数据库 |

---

## 二、核心概念

### 2.1 向量类型
pgvector定义了`vector`数据类型，支持不同维度：

```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)
);
```

### 2.2 距离度量
| 度量方式 | 操作符 | 说明 | 适用场景 |
|----------|--------|------|----------|
| L2距离 | `<->` | 欧几里得距离 | 空间距离计算 |
| 内积 | `<#>` | 负内积 | 已归一化向量的余弦相似度 |
| 余弦距离 | `<=>` | 1减余弦相似度 | 文本语义相似度 |

### 2.3 索引类型
| 索引 | 算法 | 特点 | 适用场景 |
|------|------|------|----------|
| IVFFlat | 倒排文件 | 构建快/内存占用低/需训练 | 中等规模/数据较稳定 |
| HNSW | 层级小世界图 | 查询快/召回率高/内存占用高 | 大规模/实时查询需求 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| pgvector | PG扩展/混合查询/事务支持 | 已有PG项目/RAG应用 |
| Milvus | 专用向量库/分布式/高性能 | 大规模向量检索/生产级部署 |
| Qdrant | Rust实现/过滤能力强 | 需要复杂过滤的向量搜索 |
| Weaviate | 混合检索/多模态 | 语义搜索/多模态检索 |
| Pinecone | 全托管/SaaS | 无运维需求/快速上线 |

---

## 四、快速上手

### 4.1 安装
```bash
# Docker方式
docker run -d \
    --name pgvector \
    -e POSTGRES_PASSWORD=postgres \
    -p 5432:5432 \
    pgvector/pgvector:pg16
```

```sql
-- 在PG中启用扩展
CREATE EXTENSION vector;
```

### 4.2 向量存储与检索
```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    metadata JSONB,
    embedding vector(1536)
);

INSERT INTO documents (content, metadata, embedding)
VALUES ('人工智能改变世界', '{"category": "tech"}', '[0.1, 0.2, ...]');

SELECT content, metadata,
       1 - (embedding <=> '[0.15, 0.22, ...]') AS similarity
FROM documents
ORDER BY embedding <=> '[0.15, 0.22, ...]'
LIMIT 10;
```

### 4.3 索引创建
```sql
CREATE INDEX ON documents
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

CREATE INDEX ON documents
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

### 4.4 混合查询
```sql
SELECT content,
       1 - (embedding <=> '[0.15, 0.22, ...]') AS similarity
FROM documents
WHERE metadata @> '{"category": "tech"}'
ORDER BY embedding <=> '[0.15, 0.22, ...]'
LIMIT 10;
```

---

## 五、与RAG应用集成

### 5.1 Python集成
```python
import psycopg2
from pgvector.psycopg2 import register_vector
from openai import OpenAI

client = OpenAI()
conn = psycopg2.connect("postgresql://postgres:postgres@localhost:5432/vectordb")
register_vector(conn)

def insert_document(content):
    response = client.embeddings.create(input=content, model="text-embedding-3-small")
    embedding = response.data[0].embedding
    cur = conn.cursor()
    cur.execute("INSERT INTO documents (content, embedding) VALUES (%s, %s)", (content, embedding))
    conn.commit()

def search_similar(query, top_k=5):
    response = client.embeddings.create(input=query, model="text-embedding-3-small")
    query_embedding = response.data[0].embedding
    cur = conn.cursor()
    cur.execute(
        "SELECT content, 1 - (embedding <=> %s) AS similarity FROM documents ORDER BY embedding <=> %s LIMIT %s",
        (query_embedding, query_embedding, top_k)
    )
    return cur.fetchall()
```

### 5.2 与LangChain集成
```python
from langchain_community.vectorstores import PGVector
from langchain_openai import OpenAIEmbeddings

vectorstore = PGVector.from_documents(
    documents=docs,
    embedding=OpenAIEmbeddings(),
    connection_string="postgresql+psycopg2://postgres:postgres@localhost:5432/vectordb",
    collection_name="my_docs",
)

results = vectorstore.similarity_search("人工智能", k=5)
```

---

## 六、最佳实践

1. **选择合适索引**：数据量小于10万条可不建索引（暴力搜索），中等规模用IVFFlat，大规模用HNSW
2. **合理设置维度**：嵌入维度越高存储和计算成本越大，根据模型选择合适维度
3. **利用混合查询**：pgvector最大优势是与PG标量查询组合，先过滤再排序实现精准检索
4. **预warm索引**：对大表向量索引使用`pg_prewarm`预热，避免冷查询性能下降
5. **监控索引质量**：定期检查召回率，IVFFlat索引在数据分布变化后需重建

---

## 七、学习资源

- [pgvector GitHub仓库](https://github.com/pgvector/pgvector)
- [pgvector文档](https://github.com/pgvector/pgvector#documentation)
- [PostgreSQL向量搜索教程](https://supabase.com/blog/pgvector-now-in-postgres)
- [LangChain PGVector集成](https://python.langchain.com/docs/integrations/vectorstores/pgvector)
- [RAG with pgvector教程](https://js.langchain.com/docs/tutorials/rag/)

---

[← 上一篇](03-Qdrant向量数据库.md) | [下一篇](05-Weaviate向量数据库.md) | [返回目录](../README.md)
