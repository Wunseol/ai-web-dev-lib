# MCP Server开发

> **MCP Server开发**：开发自定义MCP Server，为AI应用提供工具和数据

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[MCP官方文档](https://modelcontextprotocol.io/)
> **GitHub**：[modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)

⚠️ **版本变更警告**：MCP SDK仍在快速迭代中，API可能随版本变化。请以官方文档为准。

---

## 一、MCP Server开发概述

### 1.1 为什么需要自定义Server

官方提供的MCP Server覆盖了通用场景（文件系统、数据库等），但企业应用往往需要：

- 访问内部API和微服务
- 操作业务系统（CRM、ERP等）
- 集成自定义数据处理流程
- 提供领域特定的工具

### 1.2 Server开发流程

```
需求分析 → 工具设计 → Server实现 → 测试 → 部署 → 集成
```

---

## 二、Server开发基础

### 2.1 项目结构

```
my-mcp-server/
├── server.py          # Server入口
├── tools/             # 工具定义
│   ├── __init__.py
│   ├── database.py    # 数据库工具
│   └── api.py         # API调用工具
├── resources/         # 资源定义
│   └── templates.py
├── requirements.txt
└── README.md
```

### 2.2 基础Server模板

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP(
    "my-server",
    version="1.0.0",
    description="自定义MCP Server"
)

@mcp.tool()
def example_tool(param: str) -> str:
    """工具描述 - 这将显示给AI模型"""
    return f"处理结果：{param}"

if __name__ == "__main__":
    mcp.run()
```

---

## 三、工具开发详解

### 3.1 工具类型

| 类型   | 说明        | 示例         |
| ---- | --------- | ---------- |
| 查询工具 | 只读操作，获取数据 | 查询数据库、搜索文档 |
| 操作工具 | 写入操作，修改数据 | 创建记录、发送通知  |
| 计算工具 | 纯计算，无副作用  | 数据分析、格式转换  |

### 3.2 数据库工具

```python
import sqlite3
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("database-server")

def get_db():
    return sqlite3.connect("app.db")

@mcp.tool()
def query_users(department: str = None, limit: int = 10) -> list:
    """查询用户列表

    Args:
        department: 部门名称（可选）
        limit: 返回数量限制
    """
    conn = get_db()
    cursor = conn.cursor()
    if department:
        cursor.execute(
            "SELECT id, name, email FROM users WHERE department = ? LIMIT ?",
            (department, limit)
        )
    else:
        cursor.execute("SELECT id, name, email FROM users LIMIT ?", (limit,))
    results = cursor.fetchall()
    conn.close()
    return [{"id": r[0], "name": r[1], "email": r[2]} for r in results]

@mcp.tool()
def create_user(name: str, email: str, department: str) -> dict:
    """创建新用户"""
    conn = get_db()
    cursor = conn.cursor()
    cursor.execute(
        "INSERT INTO users (name, email, department) VALUES (?, ?, ?)",
        (name, email, department)
    )
    conn.commit()
    user_id = cursor.lastrowid
    conn.close()
    return {"id": user_id, "name": name, "email": email, "department": department}
```

### 3.3 REST API工具

```python
import httpx
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("api-server")

API_BASE = "https://api.example.com/v1"

@mcp.tool()
async def search_products(keyword: str, category: str = None) -> list:
    """搜索产品"""
    async with httpx.AsyncClient() as client:
        params = {"keyword": keyword}
        if category:
            params["category"] = category
        response = await client.get(f"{API_BASE}/products", params=params)
        return response.json()

@mcp.tool()
async def get_order(order_id: str) -> dict:
    """获取订单详情"""
    async with httpx.AsyncClient() as client:
        response = await client.get(f"{API_BASE}/orders/{order_id}")
        return response.json()
```

---

## 四、资源开发

### 4.1 静态资源

```python
@mcp.resource("config://app")
def get_app_config() -> str:
    """获取应用配置"""
    return json.dumps({"version": "1.0", "env": "production"})
```

### 4.2 动态资源模板

```python
@mcp.resource("user://{user_id}/profile")
def get_user_profile(user_id: str) -> str:
    """获取用户资料"""
    conn = get_db()
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
    user = cursor.fetchone()
    conn.close()
    return json.dumps({"id": user[0], "name": user[1]})
```

---

## 五、部署与配置

### 5.1 stdio模式部署

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["/path/to/server.py"],
      "env": {
        "DB_PATH": "/data/app.db"
      }
    }
  }
}
```

### 5.2 SSE模式部署

```bash
python server.py --transport sse --port 8080
```

### 5.3 Docker部署

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "server.py", "--transport", "sse", "--port", "8080"]
```

---

## 六、最佳实践

1. **工具描述**：描述是AI选择工具的依据，务必清晰准确
2. **参数校验**：在工具内部校验参数，防止注入攻击
3. **错误处理**：返回有意义的错误信息，而非抛出异常
4. **连接池**：数据库和HTTP连接使用连接池
5. **日志记录**：记录所有工具调用，便于审计和调试
6. **权限最小化**：只暴露必要的操作，敏感操作需确认

---

## 七、学习资源

- [MCP官方文档](https://modelcontextprotocol.io/)
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Server示例](https://github.com/modelcontextprotocol/servers)

---

[上一章：Kimi Dev详解](./14-Kimi Dev详解.md) | [下一章：Vercel AI SDK详解](./17-Vercel AI SDK详解.md) | [返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队