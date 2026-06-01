# Agent权限控制

> **Agent权限控制**：AI Agent权限设计、工具调用安全与沙箱机制

> **官方文档**：[OWASP Agent安全](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · [MCP安全规范](https://modelcontextprotocol.io/specification/basic/security) · [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
> **GitHub**：[NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) · [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
> **最新版本**：NeMo Guardrails v0.21.0 · MCP v1.0+
> **文档版本**：v1.0
> **更新时间**：2026-05-06

⚠️ **版本变更警告**：
- Agent安全领域发展迅速，权限模型持续演进
- MCP协议仍在快速迭代，安全规范可能随版本变化
- 工具滥用和权限提升是Agent特有的高风险威胁

📌 **版本要求**：
- Python >= 3.10
- mcp >= 1.0.0（如使用MCP）
- 可选：NeMo Guardrails >= 0.9.0

## 前置知识

学习本文档前，建议先掌握：

- [ ] Agent安全与MCP安全
- [ ] Prompt安全基础
- [ ] Python基础编程
- [ ] MCP协议基础

---

## 一、Agent权限模型

### 1.1 权限层级

| 层级 | 权限 | 说明 |
|------|------|------|
| L0 只读 | 读取数据 | 查询知识库、搜索 |
| L1 操作 | 执行安全操作 | 发送通知、创建记录 |
| L2 管理 | 修改配置 | 更新设置、管理用户 |
| L3 特权 | 危险操作 | 删除数据、执行代码、系统管理 |

### 1.2 权限设计原则

| 原则 | 说明 |
|------|------|
| 最小权限 | 只授予完成任务所需的最小权限 |
| 权限分离 | 不同功能的权限相互独立 |
| 显式授权 | 所有权限必须显式声明 |
| 动态调整 | 根据上下文动态调整权限 |
| 审计追踪 | 所有权限使用可追溯 |

---

## 二、工具调用安全

### 2.1 工具权限声明

```python
from enum import Enum
from dataclasses import dataclass
from typing import List, Optional

class PermissionLevel(Enum):
    READ = "read"
    WRITE = "write"
    EXECUTE = "execute"
    ADMIN = "admin"

@dataclass
class ToolPermission:
    name: str
    level: PermissionLevel
    description: str
    requires_approval: bool
    allowed_in_sandbox: bool
    risk_score: int

TOOL_REGISTRY = {
    "search_knowledge_base": ToolPermission(
        name="search_knowledge_base",
        level=PermissionLevel.READ,
        description="搜索知识库",
        requires_approval=False,
        allowed_in_sandbox=True,
        risk_score=1
    ),
    "send_email": ToolPermission(
        name="send_email",
        level=PermissionLevel.WRITE,
        description="发送邮件",
        requires_approval=True,
        allowed_in_sandbox=False,
        risk_score=5
    ),
    "execute_code": ToolPermission(
        name="execute_code",
        level=PermissionLevel.EXECUTE,
        description="执行代码",
        requires_approval=True,
        allowed_in_sandbox=False,
        risk_score=9
    ),
    "delete_data": ToolPermission(
        name="delete_data",
        level=PermissionLevel.ADMIN,
        description="删除数据",
        requires_approval=True,
        allowed_in_sandbox=False,
        risk_score=10
    ),
}
```

### 2.2 权限检查中间件

```python
class ToolAccessControl:
    def __init__(self, user_permissions=None, max_risk_score=5):
        self.user_permissions = user_permissions or set()
        self.max_risk_score = max_risk_score
        self.approval_callback = None

    def set_approval_callback(self, callback):
        self.approval_callback = callback

    def check_access(self, tool_name, context=None):
        if tool_name not in TOOL_REGISTRY:
            return False, f"工具 {tool_name} 未注册"

        tool = TOOL_REGISTRY[tool_name]

        if tool.level.value not in self.user_permissions:
            return False, f"权限不足: 需要 {tool.level.value} 权限"

        if tool.risk_score > self.max_risk_score:
            return False, f"风险过高: 风险分数 {tool.risk_score} > {self.max_risk_score}"

        if tool.requires_approval:
            if self.approval_callback and not self.approval_callback(tool_name, context):
                return False, f"工具 {tool_name} 需要人工审批"

        return True, "访问允许"

    def execute_with_check(self, tool_name, tool_func, *args, **kwargs):
        allowed, reason = self.check_access(tool_name)
        if not allowed:
            return {"error": reason}

        try:
            result = tool_func(*args, **kwargs)
            self._log_access(tool_name, "success")
            return result
        except Exception as e:
            self._log_access(tool_name, "error", str(e))
            return {"error": str(e)}

    def _log_access(self, tool_name, status, detail=None):
        import time
        log_entry = {
            "timestamp": int(time.time()),
            "tool": tool_name,
            "status": status,
            "detail": detail
        }
        print(f"[审计] {log_entry}")

acl = ToolAccessControl(
    user_permissions={"read", "write"},
    max_risk_score=5
)
```

---

## 三、沙箱机制

### 3.1 沙箱类型

| 类型 | 说明 | 安全级别 | 适用场景 |
|------|------|----------|----------|
| 进程沙箱 | 子进程隔离 | 中 | 代码执行 |
| 容器沙箱 | Docker容器 | 高 | 应用隔离 |
| 网络沙箱 | 网络隔离 | 高 | 网络访问 |
| 文件沙箱 | 文件系统限制 | 中 | 文件操作 |

### 3.2 代码执行沙箱

```python
import subprocess
import tempfile
import os

class CodeSandbox:
    def __init__(self, timeout=30, max_memory="256m", allowed_modules=None):
        self.timeout = timeout
        self.max_memory = max_memory
        self.allowed_modules = allowed_modules or [
            "math", "json", "re", "datetime",
            "collections", "itertools", "functools"
        ]

    def execute(self, code, language="python"):
        if language == "python":
            return self._execute_python(code)
        return {"error": f"不支持的语言: {language}"}

    def _execute_python(self, code):
        self._validate_code(code)

        with tempfile.NamedTemporaryFile(mode='w', suffix='.py', delete=False) as f:
            f.write(code)
            script_path = f.name

        try:
            result = subprocess.run(
                ["python", script_path],
                capture_output=True,
                text=True,
                timeout=self.timeout,
                env=self._get_safe_env()
            )
            return {
                "stdout": result.stdout[:10000],
                "stderr": result.stderr[:10000],
                "returncode": result.returncode
            }
        except subprocess.TimeoutExpired:
            return {"error": f"执行超时 ({self.timeout}s)"}
        finally:
            os.unlink(script_path)

    def _validate_code(self, code):
        dangerous_patterns = [
            "import os", "import sys", "import subprocess",
            "import shutil", "__import__", "eval(", "exec(",
            "open(", "file(", "input("
        ]
        for pattern in dangerous_patterns:
            if pattern in code:
                raise ValueError(f"代码包含危险操作: {pattern}")

    def _get_safe_env(self):
        return {
            "PYTHONPATH": "",
            "HOME": "/tmp/sandbox",
            "PATH": "/usr/bin:/bin"
        }

sandbox = CodeSandbox(timeout=10)
```

### 3.3 Docker沙箱

```python
import docker

class DockerSandbox:
    def __init__(self, image="python:3.11-slim", memory_limit="256m", cpu_limit=1.0):
        self.client = docker.from_env()
        self.image = image
        self.memory_limit = memory_limit
        self.cpu_limit = cpu_limit

    def execute(self, code, timeout=30):
        container = self.client.containers.run(
            self.image,
            command=f"python -c '{code}'",
            mem_limit=self.memory_limit,
            cpu_quota=int(self.cpu_limit * 100000),
            network_disabled=True,
            read_only=True,
            tmpfs={"/tmp": "size=50m"},
            detach=True
        )

        try:
            result = container.wait(timeout=timeout)
            logs = container.logs()
            return {
                "exit_code": result["StatusCode"],
                "output": logs.decode()[:10000]
            }
        except Exception as e:
            container.kill()
            return {"error": str(e)}
        finally:
            container.remove()
```

---

## 四、MCP安全控制

### 4.1 MCP工具权限配置

```json
{
    "mcpServers": {
        "filesystem": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem", "/safe/directory"],
            "permissions": {
                "read": true,
                "write": false,
                "delete": false
            }
        },
        "database": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-sqlite", "readonly.db"],
            "permissions": {
                "read": true,
                "write": false,
                "delete": false,
                "max_rows": 100
            }
        }
    }
}
```

### 4.2 MCP请求拦截

```python
class MCPSecurityProxy:
    def __init__(self, allowed_tools=None, blocked_tools=None):
        self.allowed_tools = allowed_tools
        self.blocked_tools = blocked_tools or []
        self.rate_limiter = {}

    def validate_request(self, tool_name, arguments):
        if tool_name in self.blocked_tools:
            return False, f"工具 {tool_name} 已被禁止"

        if self.allowed_tools and tool_name not in self.allowed_tools:
            return False, f"工具 {tool_name} 未在允许列表中"

        if not self._check_rate_limit(tool_name):
            return False, f"工具 {tool_name} 请求频率过高"

        return True, "请求合法"

    def _check_rate_limit(self, tool_name, max_calls=10, window=60):
        import time
        now = time.time()
        if tool_name not in self.rate_limiter:
            self.rate_limiter[tool_name] = []

        self.rate_limiter[tool_name] = [
            t for t in self.rate_limiter[tool_name] if now - t < window
        ]

        if len(self.rate_limiter[tool_name]) >= max_calls:
            return False

        self.rate_limiter[tool_name].append(now)
        return True
```

---

## 五、权限审计

### 5.1 审计日志

```python
import json
import time
from datetime import datetime

class PermissionAuditor:
    def __init__(self, log_file="permission_audit.jsonl"):
        self.log_file = log_file

    def log(self, event_type, tool_name, user_id, result, detail=None):
        entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "event_type": event_type,
            "tool_name": tool_name,
            "user_id": user_id,
            "result": result,
            "detail": detail
        }
        with open(self.log_file, "a") as f:
            f.write(json.dumps(entry, ensure_ascii=False) + "\n")

    def get_suspicious_activities(self, time_window=3600):
        activities = []
        with open(self.log_file, "r") as f:
            for line in f:
                entry = json.loads(line)
                if entry.get("result") == "denied":
                    activities.append(entry)
        return activities
```

---

## 六、最佳实践

| 实践 | 说明 |
|------|------|
| 最小权限原则 | 只授予必要权限 |
| 工具白名单 | 只允许已注册的工具 |
| 沙箱执行 | 危险操作在沙箱中执行 |
| 人工审批 | 高风险操作需人工确认 |
| 审计日志 | 记录所有权限使用 |
| 速率限制 | 防止工具滥用 |
| 网络隔离 | 限制Agent网络访问 |

---

## 七、学习资源

- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [MCP安全规范](https://modelcontextprotocol.io/specification/basic/security)
- [NeMo Guardrails文档](https://docs.nemoguardrails.ai/)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)

---

> **详细学习请参考**: [Agent安全与MCP安全](./01-Agent安全与MCP安全.md) · [Prompt注入防御](./02-Prompt注入防御.md) · [安全护栏工具](../06-安全工具/01-安全护栏工具.md)


---

[← 上一篇](./04-Agent安全与MCP安全.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
