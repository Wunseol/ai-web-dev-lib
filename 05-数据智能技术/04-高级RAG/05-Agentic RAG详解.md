# Agentic RAG详解

> **Agentic RAG详解**：Agent驱动的RAG — 自适应、多步检索与推理

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[LangChain](https://python.langchain.com/) · [LlamaIndex](https://docs.llamaindex.ai/)

⚠️ **版本变更警告**：Agentic RAG是快速发展的领域，框架实现可能随版本变化。请以官方文档为准。

---

## 一、Agentic RAG是什么

### 1.1 定义

Agentic RAG是将Agent的自主决策能力与RAG的检索增强能力结合的技术范式。与传统RAG的固定流程不同，Agentic RAG让AI自主决定：何时检索、检索什么、是否需要多步检索、如何综合多个来源的信息。

### 1.2 与传统RAG对比

| 特性 | 传统RAG | Agentic RAG |
|------|---------|-------------|
| 检索方式 | 固定单次检索 | 自主多步检索 |
| 决策能力 | 无 | 自主判断是否需要检索 |
| 工具使用 | 仅检索 | 检索+计算+API等 |
| 错误恢复 | 无 | 检索失败可重试或换策略 |
| 适用场景 | 简单问答 | 复杂推理、多源分析 |

### 1.3 工作流程

```
用户问题 → Agent分析 → 是否需要检索？
                         ├─ 是 → 检索 → 结果是否充分？
                         │              ├─ 是 → 综合回答
                         │              └─ 否 → 换策略重试
                         └─ 否 → 直接回答
```

---

## 二、核心架构

### 2.1 路由Agent

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

class RouteQuery(BaseModel):
    datasource: str = Field(
        description="选择数据源：web_search / vectorstore / direct"
    )

llm = ChatOpenAI(model="gpt-4.1")
route_llm = llm.with_structured_output(RouteQuery)

prompt = ChatPromptTemplate.from_template(
    "根据用户问题选择最合适的数据源：\n{question}"
)
router = prompt | route_llm
```

### 2.2 检索评估Agent

```python
class RetrievalGrade(BaseModel):
    relevant: bool = Field(description="检索结果是否与问题相关")
    explanation: str = Field(description="判断理由")

grade_llm = llm.with_structured_output(RetrievalGrade)

def grade_retrieval(question: str, doc: str) -> bool:
    result = grade_llm.invoke(
        f"问题：{question}\n文档：{doc}\n该文档是否与问题相关？"
    )
    return result.relevant
```

### 2.3 幻觉检测Agent

```python
class HallucinationGrade(BaseModel):
    grounded: bool = Field(description="回答是否基于检索到的文档")
    explanation: str = Field(description="判断理由")

hallucination_llm = llm.with_structured_output(HallucinationGrade)

def check_hallucination(answer: str, docs: list) -> bool:
    doc_text = "\n".join(docs)
    result = hallucination_llm.invoke(
        f"回答：{answer}\n参考文档：{doc_text}\n回答是否基于参考文档？"
    )
    return result.grounded
```

---

## 三、完整Agentic RAG实现

### 3.1 使用LangGraph

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated, List
import operator

class AgentState(TypedDict):
    question: str
    documents: List[str]
    answer: str
    iterations: int

def retrieve(state):
    question = state["question"]
    docs = vectorstore.similarity_search(question, k=5)
    return {"documents": [doc.page_content for doc in docs]}

def grade_documents(state):
    question = state["question"]
    filtered = []
    for doc in state["documents"]:
        if grade_retrieval(question, doc):
            filtered.append(doc)
    return {"documents": filtered}

def generate(state):
    question = state["question"]
    docs = "\n".join(state["documents"])
    answer = llm.invoke(
        f"根据以下文档回答问题：\n{docs}\n\n问题：{question}"
    ).content
    return {"answer": answer}

def decide_to_generate(state):
    if len(state["documents"]) > 0:
        return "generate"
    return "rewrite"

workflow = StateGraph(AgentState)
workflow.add_node("retrieve", retrieve)
workflow.add_node("grade", grade_documents)
workflow.add_node("generate", generate)

workflow.set_entry_point("retrieve")
workflow.add_edge("retrieve", "grade")
workflow.add_conditional_edges("grade", decide_to_generate)
workflow.add_edge("generate", END)

app = workflow.compile()
result = app.invoke({"question": "AI Agent的发展趋势是什么？", "iterations": 0})
```

---

## 四、多源Agentic RAG

```python
def multi_source_retrieve(state):
    question = state["question"]
    route = router.invoke({"question": question})
    
    if route.datasource == "web_search":
        docs = web_search_tool(question)
    elif route.datasource == "vectorstore":
        docs = vectorstore.similarity_search(question, k=5)
    else:
        docs = []
    
    return {"documents": docs}
```

---

## 五、最佳实践

1. **评估闭环**：检索评估→生成→幻觉检测，形成质量闭环
2. **迭代限制**：设置最大迭代次数，防止无限循环
3. **降级策略**：Agentic RAG失败时降级为基础RAG
4. **成本控制**：Agent多步调用增加LLM成本，需权衡
5. **可观测性**：记录Agent决策链路，便于调试优化

---

## 六、学习资源

- [LangGraph文档](https://langchain-ai.github.io/langgraph/)
- [LlamaIndex Agentic RAG](https://docs.llamaindex.ai/en/stable/optimizing/agentic_rag/)
- [Anthropic Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

---

[上一章：HyDE与高级检索技术](./19-HyDE与高级检索技术.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队