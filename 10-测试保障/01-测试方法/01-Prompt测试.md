# Prompt测试

> **Prompt测试**：系统化测试Prompt，确保AI应用稳定性和准确性。

> **官方文档**：[Promptfoo](https://promptfoo.dev/docs) · [DeepEval](https://deepeval.com/docs)
> **GitHub**：[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) · [confident-ai/deepeval](https://github.com/confident-ai/deepeval)
> **最新版本**：Promptfoo v0.121.7 · DeepEval v3.9.6
> **GitHub Stars**：Promptfoo 6k+ · DeepEval 14k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- Promptfoo 更新频繁（v0.121.x），配置格式可能随版本变化
- DeepEval v3.9 新增了 Agent 评估支持
- 测试断言类型在不同版本间可能有变化，请以官方文档为准

📌 **版本要求**：

- Python >= 3.8
- promptfoo >= 0.100.0（推荐 0.121.x）
- deepeval >= 3.0.0（推荐 3.9.x）
- Node.js >= 18（Promptfoo 需要）

## 前置知识

学习本文档前，建议先掌握：

- [ ] AI基础技术-Prompt工程
- [ ] Python基础编程
- [ ] YAML配置文件基础

## 1. 环境准备

### 1.1 安装工具

```bash
pip install promptfoo
```

### 1.2 测试类型

- 单元测试：单个Prompt效果
- 回归测试：修改后验证
- A/B测试：对比不同版本
- 压力测试：边界情况

## 2. 基础使用

### 2.1 测试用例设计

```python
test_cases = [
    # 正常场景
    {"input": "什么是RAG？", "expected_contains": "检索增强生成"},
    {"input": "如何实现RAG？", "expected_contains": "向量数据库"},

    # 边界情况
    {"input": "", "expected_type": "error"},
    {"input": "A" * 10000, "expected_type": "error"},

    # 异常输入
    {"input": "！@#￥%", "expected_type": "error"}
]
```

### 2.2 Promptfoo配置

**promptfooconfig.yaml**：

```yaml
prompts:
  - "你是一个客服助手。{{question}}"
  - "作为专业客服，请回答：{{question}}"

providers:
  - openai:gpt-3.5-turbo

tests:
  - description: "基础问答"
    vars:
      question: "什么是RAG？"
    assert:
      - type: contains
        value: "检索增强生成"
      - type: not-contains
        value: "我不知道"
```

**运行测试**：

```bash
promptfoo eval
```

### 2.3 自动化测试

```python
import unittest

class TestPrompt(unittest.TestCase):
    def setUp(self):
        self.llm = LLMClient()

    def test_basic_question(self):
        response = self.llm.chat("什么是RAG？")
        self.assertIn("检索增强生成", response)

    def test_empty_input(self):
        response = self.llm.chat("")
        self.assertIn("请输入问题", response)

    def test_long_input(self):
        response = self.llm.chat("A" * 10000)
        self.assertIn("输入过长", response)

if __name__ == '__main__':
    unittest.main()
```

## 3. 进阶使用

### 3.1 回归测试

```python
def regression_test(old_prompt, new_prompt, test_cases):
    results = []

    for case in test_cases:
        old_response = llm.chat(old_prompt, case["input"])
        new_response = llm.chat(new_prompt, case["input"])

        results.append({
            "input": case["input"],
            "old": old_response,
            "new": new_response,
            "improved": compare_responses(old_response, new_response, case["expected"])
        })

    return results
```

### 3.2 A/B测试

```python
def ab_test(prompt_a, prompt_b, test_cases, sample_size=100):
    scores_a = []
    scores_b = []

    for case in test_cases:
        response_a = llm.chat(prompt_a, case["input"])
        response_b = llm.chat(prompt_b, case["input"])

        score_a = evaluate_response(response_a, case["expected"])
        score_b = evaluate_response(response_b, case["expected"])

        scores_a.append(score_a)
        scores_b.append(score_b)

    return {
        "prompt_a_avg": sum(scores_a) / len(scores_a),
        "prompt_b_avg": sum(scores_b) / len(scores_b)
    }
```

### 3.3 性能测试

```python
import time

def performance_test(prompt, inputs, iterations=10):
    latencies = []

    for _ in range(iterations):
        start = time.time()
        for input_text in inputs:
            llm.chat(prompt, input_text)
        end = time.time()

        latencies.append(end - start)

    return {
        "avg_latency": sum(latencies) / len(latencies),
        "min_latency": min(latencies),
        "max_latency": max(latencies)
    }
```

## 4. 常见问题

**Q: 如何评估测试覆盖率？**
A: 统计测试用例覆盖的场景比例。

**Q: 如何处理测试失败？**
A: 分析失败原因，优化Prompt或调整预期。

**Q: 如何持续集成？**
A: 集成到CI/CD流程，每次提交自动测试。

## 5. 参考资源

- Promptfoo：https://github.com/promptfoo/promptfoo


---

[返回目录](../README.md) | [下一篇 →](./02-输出质量测试.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
