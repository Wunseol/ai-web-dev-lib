# FastAPI框架学习文档

> **FastAPI框架**：Python现代高性能Web框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是FastAPI

FastAPI是Python现代Web框架，基于类型提示提供自动API文档、数据验证和异步支持。

### 1.2 核心优势

| 优势 | 说明 |
|------|------|
| 高性能 | 基于Starlette和Pydantic，性能接近Go |
| 自动文档 | 自动生成Swagger UI和ReDoc |
| 类型安全 | 基于Python类型提示 |
| 异步支持 | 原生async/await |

### 1.3 版本信息

> ⚠️ **时效性标注**：FastAPI 0.136.0，持续活跃更新。

---

## 二、安装与创建项目

### 2.1 安装

```bash
pip install fastapi uvicorn
```

### 2.2 最简服务器

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello FastAPI!"}
```

```bash
uvicorn main:app --reload
```

访问 http://localhost:8000/docs 查看自动生成的API文档。

---

## 三、路由与请求处理

### 3.1 路径参数

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

### 3.2 查询参数

```python
@app.get("/items")
def list_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

### 3.3 请求体

```python
from pydantic import BaseModel

class UserCreate(BaseModel):
    name: str
    email: str
    age: int | None = None

@app.post("/users")
def create_user(user: UserCreate):
    return {"name": user.name, "email": user.email}
```

---

## 四、依赖注入

```python
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users")
def get_users(db: Session = Depends(get_db)):
    return db.query(User).all()
```

---

## 五、CORS配置

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 六、学习路径

```
1. 创建基本API → 2. 路由和参数 → 3. Pydantic验证
→ 4. 依赖注入 → 5. 数据库集成 → 6. 部署
```

---

## 七、学习资源

| 资源 | 链接 |
|------|------|
| FastAPI中文文档 | https://fastapi.tiangolo.com/zh/ |
| FastAPI GitHub | https://github.com/fastapi/fastapi |

---

---

[返回目录](../README.md) | [下一篇 →](07-Django框架.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
