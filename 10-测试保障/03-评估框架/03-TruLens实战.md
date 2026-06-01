# TruLens实战

> **TruLens**: LLM应用可观测性和评估框架,支持追踪、评估和分析

> **文档版本**: v1.0
> **更新时间**: 2026-05-05

---

## 一、是什么

TruLens是LLM应用的可观测性和评估框架,可以追踪LLM应用的执行过程,评估输出质量,分析性能瓶颈。

---

## 二、安装与配置

```bash
pip install trulens-eval
```

---

## 三、LLM应用追踪

```python
from trulens_eval import TruChain, Feedback
from trulens_eval.feedback import Groundedness
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o")

tru_recorder = TruChain(
    llm,
    app_id="my-rag-app",
    feedbacks=[]
)

with tru_recorder as recording:
    llm.invoke("什么是RAG?")
```

---

## 四、评估分析

TruLens提供仪表盘查看评估结果:

```bash
streamlit run trulens_eval/dashboard.py
```

---

## 五、学习资源

- [TruLens官方文档](https://www.trulens.org/)
- [TruLens GitHub](https://github.com/truera/trulens)


---

[← 上一篇](./02-Agent评估框架.md) | [返回目录](../README.md) | [下一篇 →](./04-评估指标体系.md)

> 文档更新时间：2026-05-05
> 维护者：镜星人工智能科技团队
