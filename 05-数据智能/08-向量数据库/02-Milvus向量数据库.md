# Milvus向量数据库

> **Milvus向量数据库**：高性能开源向量数据库

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、Milvus是什么

### 1.1 定义

Milvus是一个开源的高性能向量数据库，专为AI应用设计，支持海量向量数据的存储、索引和检索。

### 1.2 核心特点

| 特点     | 说明              |
| ------ | --------------- |
| 高性能    | 支持十亿级向量检索       |
| 多索引支持  | FLAT、IVF、HNSW等  |
| 云原生    | 支持Kubernetes部署  |
| 开源免费   | Apache 2.0许可证   |
| 多语言SDK | Python、Java、Go等 |

### 1.3 适用场景

- RAG知识库
- 图片检索
- 推荐系统
- 相似度搜索
- 异常检测

---

## 二、安装部署

### 2.1 Docker部署（推荐）

```bash
# 拉取镜像
docker pull milvusdb/milvus:latest

# 启动单机版
docker run -d --name milvus-standalone \
  -p 19530:19530 \
  -p 9091:9091 \
  -v milvus-data:/var/lib/milvus \
  milvusdb/milvus:latest \
  milvus run standalone
```

### 2.2 Docker Compose部署

```yaml
version: '3.8'
services:
  etcd:
    image: quay.io/coreos/etcd:v3.5.5
    environment:
      - ETCD_AUTO_COMPACTION_MODE=revision
      - ETCD_AUTO_COMPACTION_RETENTION=1000
    volumes:
      - etcd-data:/etcd
    command: etcd -advertise-client-urls=http://127.0.0.1:2379 -listen-client-urls http://0.0.0.0:2379 --data-dir /etcd

  minio:
    image: minio/minio:RELEASE.2023-03-20T20-16-18Z
    environment:
      MINIO_ACCESS_KEY: minioadmin
      MINIO_SECRET_KEY: minioadmin
    volumes:
      - minio-data:/minio_data
    command: minio server /minio_data

  milvus:
    image: milvusdb/milvus:latest
    command: ["milvus", "run", "standalone"]
    environment:
      ETCD_ENDPOINTS: etcd:2379
      MINIO_ADDRESS: minio:9000
    volumes:
      - milvus-data:/var/lib/milvus
    ports:
      - "19530:19530"
    depends_on:
      - etcd
      - minio

volumes:
  etcd-data:
  minio-data:
  milvus-data:
```

```bash
docker-compose up -d
```

### 2.3 安装Python SDK

```bash
pip install pymilvus
```

---

## 三、集合与索引

### 3.1 连接Milvus

```python
from pymilvus import connections, Collection, FieldSchema, CollectionSchema, DataType

# 连接Milvus
connections.connect(
    alias="default",
    host="localhost",
    port="19530"
)
```

### 3.2 创建集合

```python
# 定义字段
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=768),
    FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=2048)
]

# 创建Schema
schema = CollectionSchema(fields=fields, description="文档向量集合")

# 创建集合
collection = Collection(name="documents", schema=schema)
```

### 3.3 创建索引

```python
# 创建IVF_FLAT索引
index_params = {
    "metric_type": "COSINE",
    "index_type": "IVF_FLAT",
    "params": {"nlist": 1024}
}

collection.create_index(
    field_name="embedding",
    index_params=index_params
)
```

### 3.4 索引类型对比

| 索引类型     | 搜索速度 | 内存占用 | 适用场景     |
| -------- | ---- | ---- | -------- |
| FLAT     | 慢    | 高    | 小数据量、高精度 |
| IVF_FLAT | 中    | 中    | 通用场景     |
| IVF_PQ   | 快    | 低    | 大数据量     |
| HNSW     | 快    | 高    | 实时搜索     |
| ANNOY    | 快    | 中    | 读多写少     |

---

## 四、数据操作

### 4.1 插入数据

```python
# 准备数据
import numpy as np

embeddings = np.random.rand(1000, 768).tolist()  # 1000个768维向量
texts = [f"文档内容{i}" for i in range(1000)]

# 插入数据
data = [
    embeddings,
    texts
]

collection.insert(data)
collection.flush()

print(f"插入了 {collection.num_entities} 条数据")
```

### 4.2 查询数据

```python
# 加载集合到内存
collection.load()

# 准备查询向量
query_vector = np.random.rand(768).tolist()

# 执行搜索
search_params = {"metric_type": "COSINE", "params": {"nprobe": 10}}

results = collection.search(
    data=[query_vector],
    anns_field="embedding",
    param=search_params,
    limit=5,
    output_fields=["text"]
)

# 输出结果
for hits in results:
    for hit in hits:
        print(f"ID: {hit.id}, 相似度: {hit.distance:.4f}, 文本: {hit.entity.get('text')}")
```

### 4.3 删除数据

```python
# 按表达式删除
collection.delete("id in [1, 2, 3]")

# 删除所有数据
collection.delete("id >= 0")
```

### 4.4 更新数据

```python
# Milvus不支持直接更新，需要先删除再插入
# 删除旧数据
collection.delete(f"id == {target_id}")

# 插入新数据
new_data = [[new_embedding], [new_text]]
collection.insert(new_data)
```

---

## 五、Python客户端详解

### 5.1 连接管理

```python
from pymilvus import connections

# 连接
connections.connect(
    alias="default",
    host="localhost",
    port="19530",
    user="root",
    password="Milvus"
)

# 断开连接
connections.disconnect("default")
```

### 5.2 集合管理

```python
from pymilvus import utility, Collection

# 列出所有集合
collections = utility.list_collections()
print(collections)

# 检查集合是否存在
exists = utility.has_collection("documents")

# 删除集合
utility.drop_collection("documents")

# 获取集合
collection = Collection("documents")
```

### 5.3 批量操作

```python
# 批量插入
batch_size = 1000
for i in range(0, len(embeddings), batch_size):
    batch_embeddings = embeddings[i:i+batch_size]
    batch_texts = texts[i:i+batch_size]
    collection.insert([batch_embeddings, batch_texts])
    collection.flush()
```

---

## 六、与LangChain集成

### 6.1 安装依赖

```bash
pip install langchain-milvus
```

### 6.2 基本使用

```python
from langchain_milvus import Milvus
from langchain_openai import OpenAIEmbeddings

# 创建向量存储
vector_store = Milvus(
    embedding_function=OpenAIEmbeddings(),
    collection_name="langchain_demo",
    connection_args={
        "host": "localhost",
        "port": "19530"
    }
)

# 添加文档
from langchain_core.documents import Document
docs = [
    Document(page_content="文档内容1", metadata={"source": "file1"}),
    Document(page_content="文档内容2", metadata={"source": "file2"}),
]
vector_store.add_documents(docs)

# 相似度搜索
results = vector_store.similarity_search("查询内容", k=3)
for doc in results:
    print(doc.page_content)
```

### 6.3 作为检索器

```python
# 创建检索器
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 5}
)

# 使用检索器
docs = retriever.invoke("查询内容")
```

---

## 七、性能优化

### 7.1 索引选择

| 数据量       | 推荐索引     | 原因      |
| --------- | -------- | ------- |
| <10万      | FLAT     | 精度最高    |
| 10-100万   | IVF_FLAT | 平衡性能和精度 |
| 100-1000万 | IVF_PQ   | 内存效率高   |
| >1000万    | HNSW     | 搜索速度快   |

### 7.2 分区优化

```python
# 创建分区
collection.create_partition("partition_2024")

# 插入数据到指定分区
collection.insert(data, partition_name="partition_2024")

# 搜索指定分区
results = collection.search(
    data=[query_vector],
    anns_field="embedding",
    param=search_params,
    limit=5,
    partition_names=["partition_2024"]
)
```

### 7.3 批量搜索

```python
# 批量搜索提高效率
query_vectors = [np.random.rand(768).tolist() for _ in range(10)]

results = collection.search(
    data=query_vectors,
    anns_field="embedding",
    param=search_params,
    limit=5
)
```

---

## 八、常见问题

### Q1: 内存不足？

**解决方案**：

```python
# 使用PQ索引减少内存
index_params = {
    "metric_type": "COSINE",
    "index_type": "IVF_PQ",
    "params": {"nlist": 1024, "m": 8, "nbits": 8}
}
```

### Q2: 搜索速度慢？

**解决方案**：

```python
# 使用HNSW索引提高速度
index_params = {
    "metric_type": "COSINE",
    "index_type": "HNSW",
    "params": {"M": 16, "efConstruction": 256}
}
```

### Q3: 如何备份数据？

**解决方案**：

```bash
# 使用Milvus Backup工具
milvus-backup create -n backup_name
```

---

## 九、学习资源

### 9.1 官方文档

| 资源           | 链接                                                       |
| ------------ | -------------------------------------------------------- |
| Milvus官网     | https://milvus.io/                                       |
| GitHub       | https://github.com/milvus-io/milvus                      |
| Python SDK文档 | https://milvus.io/api-reference/pymilvus/v2.4.x/About.md |
| Milvus Cloud | https://cloud.zilliz.com/                                |

### 9.2 学习路径

1. **第一步**：Docker部署Milvus
2. **第二步**：学习集合和索引概念
3. **第三步**：使用Python SDK操作数据
4. **第四步**：与LangChain集成
5. **第五步**：性能调优

---

[← 上一篇](01-Chroma向量数据库.md) | [返回目录](../README.md) | [下一篇 →](03-Qdrant向量数据库.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
