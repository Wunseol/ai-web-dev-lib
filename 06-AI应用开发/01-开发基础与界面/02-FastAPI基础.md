# FastAPI基础

> **FastAPI**：现代高性能Python Web框架

> **官方文档**：[FastAPI](https://fastapi.tiangolo.com/zh/)
> **GitHub**：[fastapi/fastapi](https://github.com/fastapi/fastapi)
> **最新版本**：v0.115.12
> **文档版本**：v1.1
> **更新时间**：2026-05-03
> **预计学时**：4小时

⚠️ **版本变更警告**：FastAPI版本更新频繁，API可能随版本变化。请以[官方文档](https://fastapi.tiangolo.com/zh/)为准。

📌 **版本要求**：

- Python >= 3.8
- fastapi >= 0.100.0
- uvicorn >= 0.23.0
- pydantic >= 2.0

---

## 一、概述

### 1.1 是什么

FastAPI是一个现代、高性能的Python Web框架，用于构建API。基于Starlette和Pydantic，具有自动文档生成、类型检查等特性。

### 1.2 能做什么

- 构建RESTful API
- 开发Web后端服务
- 部署AI模型服务
- 构建微服务

### 1.3 学习前置条件

- Python基础
- 了解HTTP协议基础
- 了解JSON格式

---

## 二、环境准备

### 2.1 安装步骤

```bash
# 安装FastAPI和Uvicorn
pip install fastapi uvicorn

# 安装其他常用依赖
pip install python-multipart  # 表单支持
pip install PyJWT            # JWT支持（推荐，替代python-jose）
pip install passlib           # 密码加密
```

### 2.2 项目结构

```
project/
├── main.py          # 主程序
├── routers/         # 路由模块
│   └── users.py
├── models/          # 数据模型
│   └── user.py
├── requirements.txt # 依赖
└── .env             # 环境变量
```

---

## 三、核心概念

### 3.1 基础架构

```
Client Request
      ↓
FastAPI Application
      ↓
Path Operation (路由)
      ↓
Dependency Injection (依赖注入)
      ↓
Path Operation Function (处理函数)
      ↓
Response (响应)
```

### 3.2 核心组件

| 组件             | 说明   |
| -------------- | ---- |
| FastAPI        | 应用实例 |
| Path Operation | 路由操作 |
| Pydantic Model | 数据模型 |
| Dependency     | 依赖注入 |
| Middleware     | 中间件  |

---

## 四、快速开始

### 4.1 第一个API

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}

@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}
```

**运行服务**：

```bash
uvicorn main:app --reload
```

**访问**：

- API: http://127.0.0.1:8000
- 文档: http://127.0.0.1:8000/docs
- 备用文档: http://127.0.0.1:8000/redoc

### 4.2 代码解析

```python
from fastapi import FastAPI

# 创建应用实例
app = FastAPI(
    title="My API",
    description="API描述",
    version="1.0.0"
)

# 定义路由
@app.get("/")  # HTTP方法 + 路径
def read_root():  # 处理函数
    return {"message": "Hello World"}  # 返回JSON

# 路径参数
@app.get("/items/{item_id}")
def read_item(item_id: int):  # 类型注解自动转换
    return {"item_id": item_id}
```

---

## 五、核心功能

### 5.1 路由操作

**HTTP方法**：

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")       # 查询
async def get_users():
    return [{"id": 1, "name": "张三"}]

@app.post("/users")      # 创建
async def create_user():
    return {"id": 2, "name": "李四"}

@app.put("/users/{user_id}")   # 更新
async def update_user(user_id: int):
    return {"id": user_id, "name": "更新后"}

@app.delete("/users/{user_id}") # 删除
async def delete_user(user_id: int):
    return {"message": "删除成功"}
```

### 5.2 请求参数

**路径参数**：

```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

**查询参数**：

```python
@app.get("/items/")
async def read_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

# 访问: /items/?skip=0&limit=20
```

**请求体**：

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool = False

@app.post("/items/")
async def create_item(item: Item):
    return item
```

### 5.3 数据模型

```python
from pydantic import BaseModel, Field
from typing import Optional

class User(BaseModel):
    id: int
    name: str = Field(..., min_length=2, max_length=50)
    email: str = Field(..., pattern=r"^[\w.-]+@[\w.-]+\.\w+$")
    age: Optional[int] = None

class UserCreate(BaseModel):
    name: str
    email: str
    password: str

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
```

### 5.4 响应处理

```python
from fastapi import FastAPI, Response
from fastapi.responses import JSONResponse

app = FastAPI()

@app.get("/json")
async def get_json():
    return {"message": "JSON响应"}

@app.get("/custom")
async def get_custom():
    return JSONResponse(
        content={"message": "自定义响应"},
        status_code=200,
        headers={"X-Custom-Header": "value"}
    )
```

---

## 六、AI服务示例

### 6.1 DeepSeek API代理

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import requests

app = FastAPI(title="AI API")

class ChatRequest(BaseModel):
    message: str
    model: str = "deepseek-chat"

class ChatResponse(BaseModel):
    reply: str

@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    try:
        response = requests.post(
            "https://api.deepseek.com/chat/completions",
            headers={
                "Authorization": "Bearer your-api-key",
                "Content-Type": "application/json"
            },
            json={
                "model": request.model,
                "messages": [{"role": "user", "content": request.message}]
            }
        )
        result = response.json()
        reply = result["choices"][0]["message"]["content"]
        return ChatResponse(reply=reply)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### 6.2 完整AI服务

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel
from typing import List, Optional
import os

app = FastAPI(title="AI Service API")

# 配置
API_KEY = os.getenv("DEEPSEEK_API_KEY")

# 模型
class Message(BaseModel):
    role: str
    content: str

class ChatRequest(BaseModel):
    messages: List[Message]
    model: str = "deepseek-chat"
    temperature: float = 0.7

class ChatResponse(BaseModel):
    reply: str
    model: str

# 服务
@app.post("/v1/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    # 调用AI API
    import requests

    response = requests.post(
        "https://api.deepseek.com/chat/completions",
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Content-Type": "application/json"
        },
        json={
            "model": request.model,
            "messages": [m.model_dump() for m in request.messages],
            "temperature": request.temperature
        }
    )

    if response.status_code != 200:
        raise HTTPException(status_code=response.status_code)

    result = response.json()
    reply = result["choices"][0]["message"]["content"]

    return ChatResponse(reply=reply, model=request.model)
```

---

## 七、实践练习

### 7.1 练习任务

**任务1：基础API**

1. 创建一个返回"Hello World"的GET接口
2. 创建一个接收name参数的GET接口
3. 创建一个接收JSON的POST接口

**任务2：CRUD API**

1. 创建用户模型（id, name, email）
2. 实现用户增删改查接口
3. 使用内存列表存储数据

**任务3：AI代理**

1. 实现一个AI对话代理接口
2. 支持多轮对话
3. 返回结构化响应

### 7.2 验收标准

| 标准   | 要求                   |
| ---- | -------------------- |
| 基础使用 | 能创建基本的CRUD接口         |
| 数据模型 | 能使用Pydantic定义请求/响应模型 |
| 文档访问 | 能访问自动生成的API文档        |

---

## 八、问题排查

### 8.1 常见问题

**Q1：端口被占用？**

```bash
# 使用其他端口
uvicorn main:app --port 8001
```

**Q2：跨域问题？**

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 8.2 资源链接

- [FastAPI官方文档](https://fastapi.tiangolo.com/zh/)
- [FastAPI GitHub](https://github.com/tiangolo/fastapi)
- [Pydantic文档](https://docs.pydantic.dev/)

---

## 九、下一步学习

完成本学习文档后，建议继续学习：

- [03_FastAPI进阶.md](./03-FastAPI进阶.md) - 学习FastAPI高级功能
- [05_Docker基础.md](./05-Docker基础.md) - 学习Docker部署

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[← 上一篇](01-Python API开发基础.md) | [返回目录](../README.md) | [下一篇 →](03-Go AI API开发基础.md)