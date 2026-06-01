# PII检测工具 — 个人信息识别与保护

> PII（Personally Identifiable Information）检测工具用于识别和处理文本中的个人敏感信息，是数据安全和隐私保护的重要组成部分。

> **官方文档**：[Microsoft Presidio](https://microsoft.github.io/presidio/) · [Presidio GitHub](https://github.com/microsoft/presidio)
> **GitHub**：[microsoft/presidio](https://github.com/microsoft/presidio)
> **最新版本**：v2.2.361（2026-02发布）
> **GitHub Stars**：4k+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- Presidio v2.2 新增了语言模型-based PII/PHI 检测支持
- 中文PII检测需要额外配置中文识别器，默认支持有限
- API 在不同版本间可能有细微变化，请以官方文档为准
- Presidio 现已发布为 PyPI meta-package，安装更便捷

📌 **版本要求**：

- Python >= 3.8
- presidio-analyzer >= 2.2.0
- presidio-anonymizer >= 2.2.0
- 可选：presidio >= 2.2.0（meta-package）

## 前置知识

学习本文档前，建议先掌握：

- [ ] 数据隐私保护基础
- [ ] Python正则表达式
- [ ] NLP基础概念

## 1. 工具简介

PII检测工具能够自动识别文本中的个人敏感信息，如姓名、身份证号、手机号、邮箱、地址等，并支持脱敏处理，是数据安全和隐私保护的关键工具。

**核心特点**：

- 自动识别敏感信息
- 多种信息类型支持
- 脱敏处理
- 多语言支持
- API集成

**支持的PII类型**：

- 姓名
- 身份证号
- 手机号
- 邮箱地址
- 银行卡号
- 地址信息
- IP地址
- 车牌号

## 2. 主流工具

### 2.1 Microsoft Presidio

| 属性     | 内容                                    |
| ------ | ------------------------------------- |
| GitHub | https://github.com/microsoft/presidio |
| Stars  | 3k+                                   |
| 语言     | Python                                |
| 许可证    | MIT                                   |

**核心特性**：

- 微软开源
- 多种PII类型
- 可扩展识别器
- 脱敏功能
- 多语言支持

### 2.2 AWS Comprehend

| 属性  | 内容  |
| --- | --- |
| 类型  | 云服务 |
| 提供商 | AWS |

**核心特性**：

- 托管服务
- 高准确率
- 与AWS生态集成

### 2.3 Google DLP

| 属性  | 内容           |
| --- | ------------ |
| 类型  | 云服务          |
| 提供商 | Google Cloud |

**核心特性**：

- 托管服务
- 多种检测模板
- 与GCP集成

## 3. Microsoft Presidio使用

### 3.1 安装

```bash
pip install presidio-analyzer
pip install presidio-anonymizer
```

### 3.2 基础使用

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

# 初始化分析器
analyzer = AnalyzerEngine()

# 分析文本
text = "我的名字叫张三，手机号是13812345678，身份证号是110101199001011234"
results = analyzer.analyze(text=text, language="zh")

# 打印结果
for result in results:
    print(f"类型: {result.entity_type}, 位置: {result.start}-{result.end}, 内容: {text[result.start:result.end]}")

# 脱敏处理
anonymizer = AnonymizerEngine()
anonymized_text = anonymizer.anonymize(text=text, analyzer_results=results)
print(f"脱敏后: {anonymized_text.text}")
```

### 3.3 自定义识别器

```python
from presidio_analyzer import Pattern, PatternRecognizer

# 创建自定义模式
custom_pattern = Pattern(
    name="chinese_id",
    regex=r"\d{17}[\dXx]",
    score=0.9
)

# 创建识别器
custom_recognizer = PatternRecognizer(
    supported_entity="CHINESE_ID",
    patterns=[custom_pattern]
)

# 注册识别器
analyzer = AnalyzerEngine()
analyzer.registry.add_recognizer(custom_recognizer)
```

### 3.4 脱敏策略

```python
from presidio_anonymizer.entities import OperatorConfig

# 配置脱敏操作
operators = {
    "PERSON": OperatorConfig("replace", {"new_value": "<姓名>"}),
    "PHONE_NUMBER": OperatorConfig("mask", {"type": "mask", "masking_char": "*", "chars_to_mask": 4, "from_end": True}),
    "EMAIL_ADDRESS": OperatorConfig("redact")
}

anonymized = anonymizer.anonymize(
    text=text,
    analyzer_results=results,
    operators=operators
)
```

## 4. 中文PII检测

### 4.1 中文手机号

```python
phone_pattern = Pattern(
    name="chinese_mobile",
    regex=r"1[3-9]\d{9}",
    score=0.9
)
```

### 4.2 中国身份证号

```python
id_pattern = Pattern(
    name="chinese_id_card",
    regex=r"[1-9]\d{5}(19|20)\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])\d{3}[\dXx]",
    score=0.9
)
```

### 4.3 中文姓名

```python
# 使用NLP模型识别中文姓名
# 需要结合分词和NER
```

## 5. 最佳实践

### 5.1 检测流程

```
原始文本 → PII检测 → 结果确认 → 脱敏处理 → 安全输出
```

### 5.2 脱敏策略选择

| 策略  | 说明     | 适用场景  |
| --- | ------ | ----- |
| 替换  | 替换为占位符 | 日志处理  |
| 掩码  | 部分隐藏   | 数据展示  |
| 哈希  | 不可逆转换  | 数据分析  |
| 删除  | 完全移除   | 高敏感场景 |

### 5.3 性能优化

- 使用批处理
- 缓存分析结果
- 并行处理

## 6. 与LLM集成

### 6.1 输入过滤

```python
def sanitize_input(text: str) -> str:
    analyzer = AnalyzerEngine()
    anonymizer = AnonymizerEngine()

    results = analyzer.analyze(text=text, language="zh")
    if results:
        return anonymizer.anonymize(text=text, analyzer_results=results).text
    return text

# 发送给LLM前先脱敏
safe_input = sanitize_input(user_input)
response = llm.invoke(safe_input)
```

### 6.2 输出过滤

```python
def sanitize_output(text: str) -> str:
    analyzer = AnalyzerEngine()
    anonymizer = AnonymizerEngine()

    results = analyzer.analyze(text=text, language="zh")
    if results:
        return anonymizer.anonymize(text=text, analyzer_results=results).text
    return text
```

## 7. 学习资源

### 官方资源

- **Presidio GitHub**：https://github.com/microsoft/presidio
- **Presidio文档**：https://microsoft.github.io/presidio

### 相关教程

- 入门教程：https://microsoft.github.io/presidio/tutorial/
- 自定义识别器：https://microsoft.github.io/presidio/analyzer/adding_recognizers
- 脱敏策略：https://microsoft.github.io/presidio/anonymizer

### 学习路径

1. 理解PII类型
2. 学习Presidio基础
3. 掌握自定义识别器
4. 学习脱敏策略
5. 集成到应用中


---

[← 上一篇](./01-数据隐私保护.md) | [返回目录](../README.md) | [下一篇 →](./03-数据生命周期安全.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
