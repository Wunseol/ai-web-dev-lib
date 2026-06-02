# DSPy编程框架

> **DSPy编程框架**：LLM编程框架，声明式Prompt优化，从手动Prompt工程到程序化优化

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[DSPy](https://dspy.ai/)

---

## 一、DSPy是什么

### 1.1 定义
DSPy（Declarative Self-improving Python）是斯坦福大学开发的LLM编程框架，核心理念是将Prompt工程从手工调优转变为程序化自动优化。开发者只需声明式定义任务签名（输入→输出），DSPy自动编译和优化Prompt，通过评估驱动的迭代优化找到最佳Prompt策略。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 声明式编程 | 只定义输入输出签名，不手写Prompt |
| 自动优化 | 根据评估指标自动优化Prompt和Few-shot示例 |
| 模块化 | 提供可组合的模块（Predict、ChainOfThought等） |
| 评估驱动 | 以评估指标为导向，量化优化效果 |
| 编译器 | 类比编程语言编译器，将声明式程序编译为优化Prompt |
| 多模型支持 | 统一接口支持OpenAI、Anthropic、本地模型等 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| Prompt自动优化 | 自动搜索最优Prompt，替代手动调优 |
| 复杂推理任务 | 多步骤推理链的自动构建与优化 |
| 信息提取 | 从文本中提取结构化信息 |
| 问答系统 | 构建和优化RAG问答流程 |
| 分类与标注 | 文本分类、情感分析等NLP任务 |

---

## 二、核心概念

### 2.1 Signature（签名）
签名定义了任务的输入输出规范，是DSPy的核心抽象：

```python
import dspy

class QA(dspy.Signature):
    """根据上下文回答问题"""
    context: str = dspy.InputField(desc="相关上下文文本")
    question: str = dspy.InputField(desc="用户问题")
    answer: str = dspy.OutputField(desc="简洁准确的答案")
```

### 2.2 Module（模块）
模块是可组合的计算单元，类似PyTorch的Module：

| 模块 | 说明 | 类比 |
|------|------|------|
| dspy.Predict | 基础预测，直接调用LLM | 线性层 |
| dspy.ChainOfThought | 链式思维推理 | 带残差连接的层 |
| dspy.ReAct | 推理+行动循环 | 带交互的层 |
| dspy.ProgramOfThought | 生成代码并执行 | 代码生成层 |

```python
class RAGProgram(dspy.Module):
    def __init__(self):
        self.retrieve = dspy.Retrieve(k=3)
        self.generate = dspy.ChainOfThought(QA)

    def forward(self, question):
        context = self.retrieve(question).passages
        return self.generate(context=context, question=question)
```

### 2.3 Optimizer（优化器）
优化器根据评估指标自动调整Prompt策略：

| 优化器 | 说明 |
|--------|------|
| BootstrapFewShot | 自动选择最优Few-shot示例 |
| MIPROv2 | 同时优化指令和Few-shot示例 |
| BootstrapFewShotWithRandomSearch | 带随机搜索的Few-shot优化 |
| COPRO | 协同优化Prompt指令 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| DSPy | 声明式/自动优化/评估驱动 | Prompt优化/复杂推理链 |
| LangChain | 链式调用/生态丰富/工具多 | 通用AI应用/快速开发 |
| Pydantic AI | 类型安全/结构化输出 | 企业级Agent/数据验证 |
| LlamaIndex | RAG专用/索引丰富 | RAG应用/文档问答 |
| Haystack | 管道式/生产就绪 | 生产级搜索/问答系统 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install dspy-ai
```

### 4.2 基础使用
```python
import dspy

lm = dspy.LM("openai/gpt-4o-mini")
dspy.configure(lm=lm)

class Summarize(dspy.Signature):
    """将长文本总结为简短摘要"""
    text: str = dspy.InputField()
    summary: str = dspy.OutputField(desc="50字以内的摘要")

summarizer = dspy.Predict(Summarize)
result = summarizer(text="人工智能是计算机科学的一个分支...")
print(result.summary)
```

### 4.3 管道构建
```python
class RAGPipeline(dspy.Module):
    def __init__(self, num_passages=3):
        self.retrieve = dspy.Retrieve(k=num_passages)
        self.generate_answer = dspy.ChainOfThought(
            "context, question -> answer"
        )

    def forward(self, question):
        context = self.retrieve(question).passages
        prediction = self.generate_answer(context=context, question=question)
        return dspy.Prediction(context=context, answer=prediction.answer)

rag = RAGPipeline()
result = rag(question="什么是向量数据库？")
print(result.answer)
```

### 4.4 自动优化
```python
from dspy.evaluate import Evaluate

def answer_exact_match(example, pred):
    return example.answer.lower() == pred.answer.lower()

evaluator = Evaluate(devset=devset, metric=answer_exact_match, num_threads=4)

optimizer = dspy.BootstrapFewShot(metric=answer_exact_match, max_bootstrapped_demos=4)
optimized_rag = optimizer.compile(RAGPipeline(), trainset=trainset)

score = evaluator(optimized_rag)
print(f"优化后得分: {score}")
```

### 4.5 评估框架
```python
from dspy.evaluate import Evaluate

evaluator = Evaluate(
    devset=test_data,
    metric=answer_exact_match,
    num_threads=4,
    display_progress=True,
    display_table=5,
)

score = evaluator(optimized_program)
```

---

## 五、最佳实践

1. **从签名开始**：先明确定义任务的输入输出签名，再选择合适的模块组合
2. **评估先行**：在优化前先建立评估指标和数据集，量化基线效果
3. **渐进优化**：先用BootstrapFewShot优化示例，效果不足再用MIPROv2优化指令
4. **监控编译过程**：查看优化器选择的示例和生成的指令，理解优化方向
5. **保持数据质量**：训练集和验证集的质量直接影响优化效果，确保标注准确

---

## 六、学习资源

- [DSPy官方文档](https://dspy.ai/)
- [DSPy GitHub仓库](https://github.com/stanfordnlp/dspy)
- [DSPy入门教程](https://dspy.ai/tutorials/)
- [DSPy论文](https://arxiv.org/abs/2310.03714)
- [DSPy社区Discord](https://discord.gg/dspy)

---

[← 上一篇](09-Pydantic AI框架.md) | [下一篇](11-Agno框架.md) | [返回目录](../README.md)
