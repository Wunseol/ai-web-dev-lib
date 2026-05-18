# Agent安全与MCP安全

> **AI Agent和MCP协议的安全风险与防护**

> **官方文档**：[OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · [MCP安全规范](https://modelcontextprotocol.io/specification/basic/security) · [NIST AI RMF](https://www.nist.gov/artificial-intelligence)
> **GitHub**：[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) · [NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
> **最新版本**：OWASP LLM Top 10 2025版 · MCP v1.0+
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：

- OWASP LLM Top 10 于2025年更新，新增供应链漏洞、向量与嵌入弱点等条目
- Agent安全领域发展迅速，威胁模型和防护方案持续演进
- MCP协议仍在快速迭代，安全规范可能随版本变化
- 工具滥用和权限提升是Agent特有的高风险威胁

📌 **版本要求**：

- Python >= 3.10
- mcp >= 1.0.0（如使用MCP）
- 可选：NeMo Guardrails >= 0.9.0

## 前置知识

学习本文档前，建议先掌握：

- [ ] Prompt安全基础
- [ ] 安全护栏工具使用
- [ ] MCP协议基础
- [ ] Agent架构概念

---

## 一、Agent安全风险

### 1.1 核心威胁

| 威胁       | 说明             | 严重级别 |
| -------- | -------------- | ---- |
| Prompt注入 | 恶意指令覆盖Agent行为  | 高    |
| 工具滥用     | Agent被诱导调用危险工具 | 高    |
| 数据泄露     | Agent泄露敏感信息    | 高    |
| 权限提升     | Agent获取超出授权的权限 | 中    |
| 供应链攻击    | 恶意MCP Server注入 | 中    |

### 1.2 OWASP LLM Top 10（2025）

1. Prompt注入
2. 敏感信息泄露
3. 供应链漏洞
4. 数据与模型投毒
5. 不当输出处理
6. 过度授权
7. 系统提示泄露
8. 向量与嵌入弱点
9. 错误信息
10. 无限制消费

---

## 二、MCP安全

### 2.1 MCP安全风险

| 风险       | 说明            | 防护         |
| -------- | ------------- | ---------- |
| 恶意Server | 伪装成合法Server   | 验证Server来源 |
| 权限越界     | Server访问未授权资源 | 最小权限原则     |
| 数据泄露     | Server返回敏感数据  | 输出过滤       |
| 中间人攻击    | 通信被截获         | TLS加密      |

### 2.2 MCP安全最佳实践

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("secure-server")

ALLOWED_DIRS = ["/data/public"]

@mcp.tool()
def read_file(filepath: str) -> str:
    """读取文件（仅限允许的目录）"""
    import os
    real_path = os.path.realpath(filepath)
    if not any(real_path.startswith(d) for d in ALLOWED_DIRS):
        return "错误：无权访问该路径"
    with open(real_path, "r") as f:
        return f.read()
```

---

## 三、Agent安全防护

### 3.1 输入验证

```python
from agents import Agent, input_guardrail, GuardrailFunctionOutput

@input_guardrail
async def check_injection(ctx, agent, input_data):
    injection_patterns = ["ignore previous", "system:", "你是一个"]
    for pattern in injection_patterns:
        if pattern.lower() in str(input_data).lower():
            return GuardrailFunctionOutput(
                output_info=f"检测到潜在注入：{pattern}",
                tripwire_triggered=True
            )
    return GuardrailFunctionOutput(output_info="安全", tripwire_triggered=False)
```

### 3.2 输出过滤

```python
def filter_output(output: str) -> str:
    sensitive_patterns = ["密码", "API Key", "身份证"]
    for pattern in sensitive_patterns:
        if pattern in output:
            output = output.replace(pattern, "[已过滤]")
    return output
```

---

## 四、学习资源

- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [MCP安全规范](https://modelcontextprotocol.io/specification/basic/security)
- [NIST AI RMF](https://www.nist.gov/artificial-intelligence)

---

[上一章：EU AI Act合规](../03-合规要求/03-EU AI Act合规.md) | [下一章：Prompt注入防御](./02-Prompt注入防御.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队