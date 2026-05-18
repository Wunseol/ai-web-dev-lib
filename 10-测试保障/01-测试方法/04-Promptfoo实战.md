# Promptfoo实战

> **Promptfoo**: 开源Prompt测试框架,支持多模型对比、自动化测试、CI/CD集成

> **文档版本**: v1.0
> **更新时间**: 2026-05-05

---

## 一、是什么

Promptfoo是一个开源的Prompt测试框架,可以自动化测试大模型的输出质量,支持多模型对比、自定义评估、CI/CD集成。

**核心能力**:
- 多模型对比测试
- 自定义测试用例
- 自动化评估
- CI/CD集成
- 回归测试

---

## 二、安装与配置

### 2.1 安装

```bash
npm install -g promptfoo
```

### 2.2 初始化项目

```bash
promptfoo init
```

### 2.3 基本配置

```yaml
# promptfooconfig.yaml
providers:
  - openai:gpt-4o
  - openai:gpt-4o-mini
  - deepseek:deepseek-chat

prompts:
  - prompt.txt

tests:
  - vars:
      question: "什么是机器学习?"
    assert:
      - type: contains
        value: "算法"
      - type: latency
        threshold: 5000
```

---

## 三、测试用例编写

### 3.1 基本测试用例

```yaml
tests:
  - vars:
      input: "你好"
    assert:
      - type: contains
        value: "你好"
      - type: not-contains
        value: "错误"
```

### 3.2 多模型对比

```yaml
providers:
  - openai:gpt-4o
  - deepseek:deepseek-chat
  - qwen:qwen-plus

tests:
  - vars:
      question: "解释什么是RAG"
    assert:
      - type: contains-any
        values: ["检索增强", "知识库", "向量"]
      - type: latency
        threshold: 10000
```

### 3.3 自定义评估

```javascript
// custom_assert.js
module.exports = async ({ output, context }) => {
  const response = output.toLowerCase();
  const hasKeyInfo = response.includes('rag') || response.includes('检索增强');
  const isConcise = response.length < 500;
  
  return {
    pass: hasKeyInfo && isConcise,
    score: hasKeyInfo ? (isConcise ? 1 : 0.7) : 0,
    reason: hasKeyInfo ? (isConcise ? '包含关键信息且简洁' : '包含关键信息但不简洁') : '缺少关键信息'
  };
};
```

---

## 四、CI/CD集成

### 4.1 GitHub Actions集成

```yaml
# .github/workflows/prompt-test.yml
name: Prompt Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install -g promptfoo
      - run: promptfoo eval -c promptfooconfig.yaml
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

### 4.2 回归测试

```bash
promptfoo eval -c promptfooconfig.yaml --baseline previous_results.json
```

---

## 五、最佳实践

1. **测试用例覆盖**: 覆盖正常、边界、异常场景
2. **多模型对比**: 至少对比2-3个模型
3. **定期回归**: 每次Prompt变更后运行回归测试
4. **CI/CD集成**: 将测试集成到开发流程中
5. **结果追踪**: 记录测试结果,追踪质量趋势

---

## 六、学习资源

| 资源 | 链接 | 说明 |
|------|------|------|
| Promptfoo官方文档 | https://promptfoo.dev/ | 完整文档 |
| Promptfoo GitHub | https://github.com/promptfoo/promptfoo | 源码和示例 |
| 示例配置 | https://github.com/promptfoo/promptfoo/tree/main/examples | 各种示例 |

---

[← 上一章：RAG效果评估](./03-RAG效果评估.md) | [下一章：DeepEval实战 →](./05-DeepEval实战.md)

---

> 文档更新时间：2026-05-05
> 维护者：镜星人工智能科技团队
