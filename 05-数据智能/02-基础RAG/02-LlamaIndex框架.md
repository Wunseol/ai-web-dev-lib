# LlamaIndex框架

> **LlamaIndex框架**：构建RAG应用的数据框架

> **官方文档**：[LlamaIndex Docs](https://docs.llamaindex.ai/)
> **GitHub**：[run-llama/llama_index](https://github.com/run-llama/llama_index)
> **最新版本**：llama-index-core v0.14.21
> **GitHub Stars**：38k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：LlamaIndex v0.10.0后API有较大变化，请参考[迁移指南](https://docs.llamaindex.ai/en/stable/migration_guides/)。请以[官方文档](https://docs.llamaindex.ai/)为准。

📌 **版本要求**：

- Python >= 3.10
- llama-index >= 0.10.0
- llama-index-core >= 0.10.0

---

## 一、LlamaIndex是什么

### 1.1 定义

LlamaIndex是一个数据框架，用于将自定义数据连接到大语言模型。它提供了数据摄取、索引构建和查询的完整工具链，是构建RAG应用的核心框架之一。

### 1.2 核心特点

| 特点           | 说明            |
| ------------ | ------------- |
| 数据连接器        | 支持多种数据源       |
| 索引构建         | 多种索引类型        |
| 查询引擎         | 灵活的查询接口       |
| 与LangChain集成 | 无缝集成LangChain |
| 开源免费         | Apache 2.0许可证 |

### 1.3 与LangChain的区别

| 对比项  | LlamaIndex | LangChain  |
| ---- | ---------- | ---------- |
| 核心定位 | 数据框架       | 应用框架       |
| 强项   | RAG、数据索引   | Agent、链式调用 |
| 学习曲线 | 较平缓        | 较陡峭        |
| 适用场景 | 知识库问答      | 复杂AI应用     |

---

## 二、安装与配置

### 2.1 安装依赖

```bash
pip install llama-index
pip install llama-index-llms-openai
pip install llama-index-embeddings-openai
```

### 2.2 配置API密钥

```python
import os
os.environ["OPENAI_API_KEY"] = "sk-xxx"

# 或使用国内模型
from llama_index.llms.deepseek import DeepSeek
from llama_index.embeddings.dashscope import DashScopeEmbedding

llm = DeepSeek(api_key="sk-xxx", model="deepseek-chat")
embed_model = DashScopeEmbedding(api_key="sk-xxx")
```

### 2.3 全局配置

```python
from llama_index.core import Settings
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding

Settings.llm = OpenAI(model="gpt-4o-mini")
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
```

---

## 三、数据加载

### 3.1 简单文档加载

```python
from llama_index.core import SimpleDirectoryReader

# 加载目录下所有文档
documents = SimpleDirectoryReader("./data").load_data()

print(f"加载了 {len(documents)} 个文档")
```

### 3.2 加载单个文件

```python
from llama_index.core import SimpleDirectoryReader

# 加载单个文件
documents = SimpleDirectoryReader(
    input_files=["./document.pdf"]
).load_data()
```

### 3.3 加载不同格式

```python
# PDF
from llama_index.readers.file import PDFReader
reader = PDFReader()
documents = reader.load_data(file="./document.pdf")

# Word
from llama_index.readers.file import DocxReader
reader = DocxReader()
documents = reader.load_data(file="./document.docx")

# CSV
from llama_index.readers.file import PagedCSVReader
reader = PagedCSVReader()
documents = reader.load_data(file="./data.csv")
```

### 3.4 Web数据加载

```python
from llama_index.readers.web import SimpleWebPageReader

# 加载网页
reader = SimpleWebPageReader(html_to_text=True)
documents = reader.load_data(urls=["https://example.com"])
```

---

## 四、索引创建

### 4.1 向量存储索引

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# 加载文档
documents = SimpleDirectoryReader("./data").load_data()

# 创建向量索引
index = VectorStoreIndex.from_documents(documents)

# 保存索引
index.storage_context.persist(persist_dir="./storage")

# 加载索引
from llama_index.core import StorageContext, load_index_from_storage
storage_context = StorageContext.from_defaults(persist_dir="./storage")
index = load_index_from_storage(storage_context)
```

### 4.2 总结索引

```python
from llama_index.core import SummaryIndex

# 创建总结索引
index = SummaryIndex.from_documents(documents)
```

### 4.3 树状索引

```python
from llama_index.core import TreeIndex

# 创建树状索引
index = TreeIndex.from_documents(documents)
```

### 4.4 关键词索引

```python
from llama_index.core import KeywordTableIndex

# 创建关键词索引
index = KeywordTableIndex.from_documents(documents)
```

---

## 五、查询引擎

### 5.1 基本查询

```python
# 创建查询引擎
query_engine = index.as_query_engine()

# 查询
response = query_engine.query("文档的主要内容是什么？")
print(response)
```

### 5.2 流式输出

```python
# 创建流式查询引擎
query_engine = index.as_query_engine(streaming=True)

# 流式查询
streaming_response = query_engine.query("文档的主要内容是什么？")
for text in streaming_response.response_gen:
    print(text, end="", flush=True)
```

### 5.3 配置查询参数

```python
from llama_index.core import VectorStoreIndex, get_response_synthesizer
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.query_engine import RetrieverQueryEngine

# 配置检索器
retriever = VectorIndexRetriever(
    index=index,
    similarity_top_k=5
)

# 配置响应合成器
response_synthesizer = get_response_synthesizer(
    response_mode="tree_summarize"
)

# 组装查询引擎
query_engine = RetrieverQueryEngine(
    retriever=retriever,
    response_synthesizer=response_synthesizer
)

# 查询
response = query_engine.query("文档的主要内容是什么？")
```

### 5.4 多轮对话

```python
# 创建聊天引擎
chat_engine = index.as_chat_engine()

# 多轮对话
response = chat_engine.chat("文档的主要内容是什么？")
print(response)

response = chat_engine.chat("能详细解释一下吗？")
print(response)
```

---

## 六、与LangChain集成

### 6.1 使用LangChain LLM

```python
from langchain_openai import ChatOpenAI
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings

# 使用LangChain的LLM
llm = ChatOpenAI(model="gpt-4o-mini")
Settings.llm = llm

# 创建索引和查询
documents = SimpleDirectoryReader("./data").load_data()
index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()
```

### 6.2 作为LangChain工具

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from langchain.tools import Tool

# 创建LlamaIndex查询引擎
documents = SimpleDirectoryReader("./data").load_data()
index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()

# 封装为LangChain工具
def query_knowledge_base(query: str) -> str:
    response = query_engine.query(query)
    return str(response)

knowledge_tool = Tool(
    name="knowledge_base",
    description="查询知识库获取信息",
    func=query_knowledge_base
)
```

---

## 七、高级功能

### 7.1 文档分块

```python
from llama_index.core.node_parser import SentenceSplitter

# 配置分块器
splitter = SentenceSplitter(
    chunk_size=512,
    chunk_overlap=50
)

# 分块文档
nodes = splitter.get_nodes_from_documents(documents)

# 使用分块创建索引
index = VectorStoreIndex(nodes)
```

### 7.2 元数据过滤

```python
from llama_index.core.vector_stores import MetadataFilters, MetadataFilter

# 创建带元数据的文档
documents = [
    Document(text="内容1", metadata={"category": "技术"}),
    Document(text="内容2", metadata={"category": "产品"}),
]

# 过滤查询
filters = MetadataFilters(
    filters=[MetadataFilter(key="category", value="技术")]
)
query_engine = index.as_query_engine(filters=filters)
```

### 7.3 混合检索

```python
from llama_index.core.retrievers import VectorIndexRetriever, KeywordTableSimpleRetriever
from llama_index.core.retrievers import QueryFusionRetriever

# 创建多个检索器
vector_retriever = VectorIndexRetriever(index=index)
keyword_retriever = KeywordTableSimpleRetriever(index=index)

# 融合检索器
fusion_retriever = QueryFusionRetriever(
    retrievers=[vector_retriever, keyword_retriever],
    similarity_top_k=5
)
```

---

## 八、实战案例

### 8.1 构建知识库问答系统

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.llms.deepseek import DeepSeek
from llama_index.embeddings.dashscope import DashScopeEmbedding

# 配置模型
Settings.llm = DeepSeek(model="deepseek-chat", api_key="sk-xxx")
Settings.embed_model = DashScopeEmbedding(api_key="sk-xxx")

# 加载文档
documents = SimpleDirectoryReader("./knowledge").load_data()

# 创建索引
index = VectorStoreIndex.from_documents(documents)

# 创建查询引擎
query_engine = index.as_query_engine(similarity_top_k=3)

# 查询
while True:
    query = input("请输入问题: ")
    if query == "quit":
        break
    response = query_engine.query(query)
    print(f"回答: {response}\n")
```

---

## 九、学习资源

### 9.1 官方文档

| 资源           | 链接                                                               |
| ------------ | ---------------------------------------------------------------- |
| LlamaIndex官网 | https://docs.llamaindex.ai/                                      |
| GitHub       | https://github.com/run-llama/llama_index                         |
| 示例代码         | https://github.com/run-llama/llama_index/tree/main/docs/examples |

### 9.2 学习路径

1. **第一步**：安装并配置LlamaIndex
2. **第二步**：加载文档并创建索引
3. **第三步**：使用查询引擎进行问答
4. **第四步**：学习文档分块和元数据
5. **第五步**：与LangChain集成
6. **第六步**：构建完整的RAG系统

---

[← 上一篇](01-嵌入模型详解.md) | [返回目录](../README.md) | [下一篇 →](03-RAG系统实现.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
