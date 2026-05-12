# DeepEval实战

> **DeepEval**: 开源LLM评估框架,提供丰富的评估指标和与LangChain的集成

> **文档版本**: v1.0
> **更新时间**: 2026-05-05

---

## 一、是什么

DeepEval是一个开源的LLM评估框架,提供丰富的评估指标,支持单元测试、集成测试,可与LangChain、LlamaIndex等框架集成。

**核心能力**:
- 丰富的评估指标(准确性、相关性、一致性等)
- 与LangChain/LlamaIndex集成
- 单元测试和集成测试
- 测试报告和可视化
- CI/CD集成

---

## 二、安装与配置

### 2.1 安装

```bash
pip install deepeval
```

### 2.2 配置API Key

```bash
export OPENAI_API_KEY="your-api-key"
```

---

## 三、评估指标使用

### 3.1 答案相关性

```python
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase

metric = AnswerRelevancyMetric(threshold=0.5)
test_case = LLMTestCase(
    input="什么是RAG?",
    actual_output="RAG是检索增强生成技术,通过检索外部知识来增强大模型的回答质量。"
)
metric.measure(test_case)
print(f"相关性分数: {metric.score}")
```

### 3.2 忠实度

```python
from deepeval.metrics import FaithfulnessMetric

metric = FaithfulnessMetric(threshold=0.7)
test_case = LLMTestCase(
    input="解释RAG的工作原理",
    actual_output="RAG通过向量检索获取相关文档,然后将文档作为上下文输入大模型生成答案。",
    retrieval_context=["RAG系统首先将用户问题向量化,然后在知识库中检索相关文档片段..."]
)
metric.measure(test_case)
```

### 3.3 幻觉检测

```python
from deepeval.metrics import HallucinationMetric

metric = HallucinationMetric(threshold=0.5)
test_case = LLMTestCase(
    input="GPT-5什么时候发布?",
    actual_output="GPT-5目前尚未发布,发布时间不确定。",
    context=["截至2026年5月,OpenAI尚未公布GPT-5的发布日期。"]
)
metric.measure(test_case)
```

---

## 四、与LangChain集成

```python
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI(model="gpt-4o")
prompt = ChatPromptTemplate.from_template("回答以下问题: {question}")
chain = prompt | llm

question = "什么是RAG?"
output = chain.invoke({"question": question}).content

metric = AnswerRelevancyMetric(threshold=0.5)
test_case = LLMTestCase(input=question, actual_output=output)
metric.measure(test_case)
print(f"相关性分数: {metric.score}")
```

---

## 五、自定义评估

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

correctness_metric = GEval(
    name="Correctness",
    criteria="判断回答是否正确回答了问题",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.5
)
```

---

## 六、最佳实践

1. **指标选择**: 根据场景选择合适的评估指标
2. **阈值设定**: 根据业务需求设定合理的阈值
3. **批量评估**: 使用数据集进行批量评估
4. **持续监控**: 定期运行评估,追踪质量趋势
5. **CI/CD集成**: 将评估集成到开发流程中

---

## 七、学习资源

| 资源 | 链接 | 说明 |
|------|------|------|
| DeepEval官方文档 | https://docs.confident-ai.com/ | 完整文档 |
| DeepEval GitHub | https://github.com/confident-ai/deepeval | 源码和示例 |

---

[← 上一章：Promptfoo实战](./04-Promptfoo实战.md) | [下一章：RAGAS实战 →](./06-RAGAS实战.md)

---

> 文档更新时间：2026-05-05
> 维护者：镜星人工智能科技团队
