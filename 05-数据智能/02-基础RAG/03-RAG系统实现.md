# RAG系统实现

> **RAG系统实现**：检索增强生成系统

> **官方文档**：[LangChain RAG](https://python.langchain.com/docs/tutorials/rag/)
> **LlamaIndex文档**：[LlamaIndex RAG](https://docs.llamaindex.ai/)
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：RAG相关库版本更新频繁，API可能随版本变化。请以[LangChain文档](https://python.langchain.com/docs/)和[LlamaIndex文档](https://docs.llamaindex.ai/)为准。

📌 **版本要求**：

- Python >= 3.10
- langchain >= 0.3.0
- llama-index >= 0.10.0

---

## 一、RAG原理

### 1.1 什么是RAG

RAG（Retrieval-Augmented Generation）是结合知识库检索和大模型生成的技术。

### 1.2 核心流程

```
【知识入库】文档上传 → 文档解析 → 文本分块 → 向量嵌入 → 存入向量库
【问答检索】用户提问 → 问题向量化 → 相似度检索 → 获取相关文档 → 组合提示词
【答案生成】相关文档 + 用户问题 → 大模型处理 → 生成答案
```

---

## 二、基础实现

### 2.1 使用LangChain实现RAG

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import TextLoader

llm = ChatOpenAI(model="deepseek-chat", base_url="https://api.deepseek.com")
embeddings = OpenAIEmbeddings()

loader = TextLoader("document.txt")
documents = loader.load()

splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(documents)

vectorstore = Chroma.from_documents(chunks, embeddings)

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

result = chain.invoke("什么是RAG？")
print(result)
```

> ⚠️ **注意**：`RetrievalQA` 在 LangChain 0.2+ 中已废弃，上述代码使用 LCEL（LangChain Expression Language）方式替代，这是官方推荐的写法。

### 2.2 使用Dify搭建RAG

1. 创建知识库
2. 上传文档
3. 创建应用并绑定知识库
4. 测试问答效果

---

## 三、效果优化

### 3.1 分块策略优化

| 策略   | 说明     | 适用场景  |
| ---- | ------ | ----- |
| 固定大小 | 按字符数分块 | 通用场景  |
| 语义分块 | 按段落分块  | 结构化文档 |
| 递归分块 | 多级分割   | 复杂文档  |

### 3.2 检索优化

| 方法     | 说明           |
| ------ | ------------ |
| 增加检索数量 | 返回更多相关文档     |
| 混合检索   | 向量检索 + 关键词检索 |
| 重排序    | 对检索结果重新排序    |

### 3.3 提示词优化

```python
prompt_template = """
请根据以下知识库内容回答问题。如果知识库中没有相关信息，请说明。

知识库内容：
{context}

问题：{question}

回答：
"""
```

---

## 四、完整示例

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.prompts import PromptTemplate

class RAGSystem:
    def __init__(self, api_key, persist_dir="./chroma_db"):
        self.llm = ChatOpenAI(
            model="deepseek-chat",
            base_url="https://api.deepseek.com",
            api_key=api_key
        )
        self.embeddings = OpenAIEmbeddings(api_key=api_key)
        self.persist_dir = persist_dir
        self.vectorstore = None

    def add_documents(self, documents):
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=500,
            chunk_overlap=50
        )
        chunks = splitter.split_documents(documents)

        if self.vectorstore is None:
            self.vectorstore = Chroma.from_documents(
                chunks,
                self.embeddings,
                persist_directory=self.persist_dir
            )
        else:
            self.vectorstore.add_documents(chunks)

    def query(self, question, k=3):
        if self.vectorstore is None:
            return "知识库为空"

        retriever = self.vectorstore.as_retriever(search_kwargs={"k": k})
        prompt = ChatPromptTemplate.from_template(
            "根据以下上下文回答问题：\n\n{context}\n\n问题：{question}"
        )
        chain = (
            {"context": retriever | (lambda docs: "\n\n".join(d.page_content for d in docs)), "question": RunnablePassthrough()}
            | prompt
            | self.llm
            | StrOutputParser()
        )

        return chain.invoke(question)

rag = RAGSystem("your-api-key")
rag.add_documents(documents)
answer = rag.query("什么是RAG？")
```

---

## 五、学习资源

- [LangChain RAG教程](https://python.langchain.com/docs/use_cases/question_answering/)
- [Dify知识库教程](https://docs.dify.ai/guides/knowledge-base)
- [RAG最佳实践](https://blog.langchain.dev/deconstructing-rag/)

---

[← 上一篇](02-LlamaIndex框架.md) | [返回目录](../README.md) | [下一篇 →](04-Haystack框架.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
