# Weaviate向量数据库

> **Weaviate向量数据库**：AI原生向量搜索，混合检索能力突出，支持多模态

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Weaviate](https://weaviate.io/)

---

## 一、Weaviate是什么

### 1.1 定义
Weaviate是一个AI原生的向量搜索数据库，从底层设计就面向AI应用场景。它内置多种向量化模块（OpenAI、Cohere、HuggingFace等），支持稀疏-密集混合检索（BM25+向量），并提供多模态搜索能力，是构建语义搜索和RAG应用的强大工具。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 混合检索 | 稀疏检索（BM25）+密集检索（向量）融合，兼顾关键词与语义 |
| 多模态 | 支持文本、图像等多模态数据的统一向量搜索 |
| GraphQL API | 使用GraphQL查询，灵活组合过滤与搜索条件 |
| API优先 | RESTful和GraphQL双API，开发体验友好 |
| 模块化架构 | 向量化、存储、检索模块可插拔替换 |
| 内置向量化 | 集成多种嵌入模型，无需外部向量化服务 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 语义搜索 | 超越关键词匹配的语义级别搜索 |
| RAG应用 | 检索增强生成中的文档检索层 |
| 多模态搜索 | 文搜图、图搜图等跨模态检索 |
| 推荐系统 | 基于语义相似度的内容推荐 |
| 知识图谱 | 结合结构化数据与向量搜索 |

---

## 二、核心概念

### 2.1 数据模式（Schema）
Weaviate使用Schema定义数据结构，每个Class类似数据库表：

```python
class_obj = {
    "class": "Article",
    "description": "文章数据",
    "properties": [
        {"name": "title", "dataType": ["text"], "description": "标题"},
        {"name": "content", "dataType": ["text"], "description": "内容"},
        {"name": "category", "dataType": ["text"], "description": "分类"},
    ],
    "vectorizer": "text2vec-openai",
}
client.schema.create_class(class_obj)
```

### 2.2 混合检索
Weaviate的混合检索将稀疏检索（BM25关键词匹配）与密集检索（向量语义匹配）融合：

```python
result = (
    client.query
    .get("Article", ["title", "content"])
    .with_hybrid(
        query="人工智能发展趋势",
        alpha=0.5,
    )
    .with_limit(10)
    .do()
)
```

`alpha`参数控制稀疏与密集的权重：0为纯BM25，1为纯向量，0.5为均衡混合。

### 2.3 模块系统
| 模块类型 | 示例 | 说明 |
|----------|------|------|
| 向量化模块 | text2vec-openai | 自动将文本转为向量 |
| 生成模块 | generative-openai | 检索后调用LLM生成回答 |
| 重排序模块 | reranker-cohere | 对检索结果重新排序 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Weaviate | 混合检索/多模态/模块化 | 语义搜索/RAG/多模态检索 |
| Milvus | 分布式/高性能/大规模 | 亿级向量/生产级高并发 |
| Qdrant | Rust实现/过滤强/轻量 | 复杂过滤/资源受限环境 |
| pgvector | PG扩展/事务/混合查询 | 已有PG项目/轻量向量需求 |
| Pinecone | 全托管/SaaS/零运维 | 快速上线/无运维需求 |

---

## 四、快速上手

### 4.1 安装部署
```bash
docker run -d \
    --name weaviate \
    -p 8080:8080 \
    -e OPENAI_APIKEY=sk-xxx \
    cr.weaviate.io/semitechnologies/weaviate:1.26.0
```

### 4.2 数据导入
```python
import weaviate

client = weaviate.connect_to_local()

collection = client.collections.create(
    name="Article",
    properties=[
        weaviate.classes.config.Property(name="title", data_type=weaviate.classes.config.DataType.TEXT),
        weaviate.classes.config.Property(name="content", data_type=weaviate.classes.config.DataType.TEXT),
    ],
    vectorizer_config=weaviate.classes.config.Configure.Vectorizer.text2vec_openai(),
)

collection.data.insert({
    "title": "AI技术前沿",
    "content": "人工智能正在深刻改变各行各业的发展模式",
})
```

### 4.3 向量搜索
```python
results = collection.query.near_text(
    query="人工智能应用",
    limit=5,
)

for obj in results.objects:
    print(obj.properties["title"], obj.metadata.distance)
```

### 4.4 混合检索
```python
results = collection.query.hybrid(
    query="AI技术发展",
    alpha=0.7,
    limit=10,
)
```

### 4.5 多模态搜索
```python
results = collection.query.near_image(
    image="base64_encoded_image_string",
    limit=5,
)
```

---

## 五、最佳实践

1. **善用混合检索**：对中文场景建议alpha设为0.6-0.8，兼顾关键词匹配和语义理解
2. **合理设计Schema**：将需要过滤的字段单独设为property，避免在大文本上做过滤
3. **批量导入数据**：使用批量导入接口，单次批量大小建议100-500条
4. **选择合适的向量化模块**：OpenAI嵌入适合通用场景，多语言场景考虑Cohere多语言模型
5. **监控资源使用**：Weaviate内存占用与数据量正相关，建议内存为数据量的2-3倍

---

## 六、学习资源

- [Weaviate官方文档](https://weaviate.io/developers/weaviate)
- [Weaviate快速入门](https://weaviate.io/developers/weaviate/quickstart)
- [Weaviate GitHub仓库](https://github.com/weaviate/weaviate)
- [Weaviate Academy](https://weaviate.io/academy)
- [混合检索详解](https://weaviate.io/blog/hybrid-search-explained)

---

[← 上一篇](04-pgvector向量搜索.md) | [返回目录](../README.md)
