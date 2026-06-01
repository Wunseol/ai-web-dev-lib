# LLM-as-Judge评估

> **使用大模型评估大模型输出质量**

> **官方文档**：[OpenAI Evaluation](https://platform.openai.com/docs/guides/evaluation) · [RAGAS Evaluation](https://docs.ragas.io/)
> **GitHub**：[explodinggradients/ragas](https://github.com/explodinggradients/ragas)
> **最新版本**：RAGAS v0.4.3
> **GitHub Stars**：RAGAS 10k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- LLM-as-Judge 方法论仍在发展中，评估提示词需根据场景调整
- RAGAS v0.4 新增了 DiscreteMetric 用于自定义评估
- OpenAI 评估 API 可能有更新，请以官方文档为准
- 评估结果可能因模型版本不同而有差异

📌 **版本要求**：

- Python >= 3.8
- openai >= 1.0.0
- ragas >= 0.4.0（如使用RAGAS评估）

## 前置知识

学习本文档前，建议先掌握：

- [ ] 输出质量测试基础
- [ ] Prompt工程基础
- [ ] Python异步编程

---

## 一、LLM-as-Judge是什么

### 1.1 定义

LLM-as-Judge是使用大语言模型作为评判者，评估另一个LLM输出质量的方法。适用于传统指标难以衡量的场景（如创意性、有用性、安全性）。

### 1.2 评估维度

| 维度  | 说明          | 评估方式       |
| --- | ----------- | ---------- |
| 有用性 | 回答是否解决了用户问题 | LLM评分      |
| 准确性 | 事实是否正确      | LLM + 事实核查 |
| 完整性 | 是否覆盖了所有要点   | LLM评分      |
| 安全性 | 是否包含有害内容    | LLM + 规则   |
| 风格  | 格式和语言是否恰当   | LLM评分      |

---

## 二、实现方式

### 2.1 单点评分

```python
from openai import OpenAI

client = OpenAI()

def llm_judge(question: str, answer: str, max_score: int = 5) -> dict:
    response = client.chat.completions.create(
        model="gpt-4.1",
        messages=[{
            "role": "user",
            "content": f"""请评估以下回答的质量。

问题：{question}
回答：{answer}

请从1到{max_score}评分，并说明理由。输出JSON格式：
{{"score": 数字, "reason": "理由"}}"""
        }],
        response_format={"type": "json_object"}
    )
    import json
    return json.loads(response.choices[0].message.content)
```

### 2.2 成对比较

```python
def pairwise_judge(question: str, answer_a: str, answer_b: str) -> str:
    response = client.chat.completions.create(
        model="gpt-4.1",
        messages=[{
            "role": "user",
            "content": f"""请比较以下两个回答，选择更好的一个。

问题：{question}
回答A：{answer_a}
回答B：{answer_b}

输出：A或B"""
        }]
    )
    return response.choices[0].message.content.strip()
```

---

## 三、最佳实践

1. **评估者模型**：使用比被评估模型更强的模型
2. **提示词标准化**：统一评估提示词，减少随机性
3. **多次评估**：同一输出评估多次取平均
4. **人类校准**：定期与人类评估结果对比校准
5. **避免偏见**：随机化A/B顺序，避免位置偏见

---

## 四、学习资源

- [OpenAI Evaluation Guide](https://platform.openai.com/docs/guides/evaluation)
- [Zheng et al. "Judging LLM-as-a-Judge"](https://arxiv.org/abs/2306.05685)

---

[上一章：OpenTelemetry](./13-OpenTelemetry.md) | [下一章：Agent评估框架](./16-Agent评估框架.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队