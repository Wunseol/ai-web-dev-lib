# MCP协议详解

> **MCP协议详解**：Model Context Protocol — AI工具集成标准

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[MCP官方文档](https://modelcontextprotocol.io/)
> **GitHub**：[modelcontextprotocol](https://github.com/modelcontextprotocol)

⚠️ **版本变更警告**：MCP协议仍在快速迭代中，API和规范可能随版本变化。请以官方文档为准。

---

## 一、MCP是什么

### 1.1 定义

MCP（Model Context Protocol）是Anthropic提出的开放协议，为AI模型与外部工具、数据源之间提供标准化的通信方式。类似于USB-C为设备提供了统一的连接标准，MCP为AI应用提供了统一的工具集成标准。

### 1.2 核心特点

| 特点   | 说明                          |
| ---- | --------------------------- |
| 开放标准 | 任何开发者都可以实现MCP Server/Client |
| 统一接口 | 一次开发，所有支持MCP的AI应用都可使用       |
| 双向通信 | 支持工具调用、资源访问、提示词管理           |
| 安全可控 | Server端控制权限，Client端按需请求     |

### 1.3 适用场景

- 让AI助手访问本地文件系统
- 让AI助手查询数据库
- 让AI助手调用Web API
- 让AI助手使用开发工具（Git、Docker等）

---

## 二、核心架构

### 2.1 协议架构

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   MCP Host      │    │   MCP Client    │    │   MCP Server    │
│  (AI应用)       │───▶│  (协议客户端)    │───▶│  (工具提供方)    │
│  Claude Desktop │    │  内置于Host中    │    │  文件系统Server  │
│  Cursor         │    │                 │    │  数据库Server    │
│  VS Code        │    │                 │    │  Web API Server  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 2.2 三大原语（Primitives）

| 原语        | 方向            | 说明          |
| --------- | ------------- | ----------- |
| Tools     | Client→Server | AI可调用的函数/工具 |
| Resources | Client→Server | AI可读取的数据/文件 |
| Prompts   | Server→Client | 预定义的提示词模板   |

### 2.3 传输方式

| 传输         | 说明                 | 适用场景   |
| ---------- | ------------------ | ------ |
| stdio      | 标准输入输出             | 本地进程通信 |
| SSE (HTTP) | Server-Sent Events | 远程服务通信 |

---

## 三、快速上手

### 3.1 安装

```bash
pip install mcp
```

### 3.2 最简MCP Server

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("demo-server")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@mcp.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    """Get a personalized greeting"""
    return f"Hello, {name}!"

@mcp.prompt()
def review_code(code: str) -> str:
    """Review code for potential issues"""
    return f"Please review this code for potential issues:\n\n{code}"

if __name__ == "__main__":
    mcp.run()
```

### 3.3 运行Server

```bash
# stdio模式（本地通信）
python server.py

# SSE模式（远程通信）
python server.py --transport sse --port 8080
```

---

## 四、MCP Client开发

### 4.1 连接Server

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server_params = StdioServerParameters(
    command="python",
    args=["server.py"],
)

async with stdio_client(server_params) as (read, write):
    async with ClientSession(read, write) as session:
        await session.initialize()

        # 列出可用工具
        tools = await session.list_tools()
        print(f"可用工具: {[t.name for t in tools.tools]}")

        # 调用工具
        result = await session.call_tool("add", {"a": 3, "b": 5})
        print(f"3 + 5 = {result.content[0].text}")

        # 读取资源
        resources = await session.list_resources()
        greeting = await session.read_resource("greeting://World")
        print(greeting)
```

---

## 五、常用MCP Server

### 5.1 官方Server

| Server     | 功能           | 安装                                     |
| ---------- | ------------ | -------------------------------------- |
| filesystem | 文件系统读写       | `npx @anthropic/mcp-server-filesystem` |
| postgres   | PostgreSQL查询 | `npx @anthropic/mcp-server-postgres`   |
| github     | GitHub API   | `npx @anthropic/mcp-server-github`     |
| puppeteer  | 浏览器自动化       | `npx @anthropic/mcp-server-puppeteer`  |

### 5.2 在Claude Desktop中配置

编辑 `claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@anthropic/mcp-server-filesystem", "/path/to/allowed/dir"]
    },
    "postgres": {
      "command": "npx",
      "args": ["@anthropic/mcp-server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

### 5.3 在Cursor中配置

Settings → MCP → Add Server，填入Server配置即可。

---

## 六、与AI工具集成

### 6.1 支持MCP的AI工具

| 工具                | MCP支持方式 | 说明             |
| ----------------- | ------- | -------------- |
| Claude Desktop    | 原生支持    | 配置文件添加Server   |
| Cursor            | 原生支持    | Settings → MCP |
| VS Code (Copilot) | 插件支持    | 安装MCP扩展        |
| Windsurf          | 原生支持    | 内置MCP集成        |
| Trae              | 原生支持    | 内置MCP集成        |

### 6.2 与LangChain集成

```python
from langchain_mcp import MCPToolkit

async with MCPToolkit.from_server("python server.py") as toolkit:
    tools = toolkit.get_tools()
    agent = create_react_agent(llm, tools)
    result = agent.invoke("读取当前目录的文件列表")
```

---

## 七、最佳实践

1. **工具设计**：每个工具只做一件事，描述清晰明确
2. **权限控制**：Server端限制可访问的路径和操作
3. **错误处理**：工具调用失败时返回有意义的错误信息
4. **性能优化**：避免在工具中执行耗时操作，考虑异步处理
5. **安全审计**：定期审查MCP Server的权限和访问日志

---

## 八、学习资源

- [MCP官方文档](https://modelcontextprotocol.io/)
- [MCP规范](https://spec.modelcontextprotocol.io/)
- [MCP Server示例](https://github.com/modelcontextprotocol/servers)
- [Anthropic MCP介绍](https://www.anthropic.com/news/model-context-protocol)

---

[返回目录](../README.md) | [下一篇 →](02-Function Call详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
