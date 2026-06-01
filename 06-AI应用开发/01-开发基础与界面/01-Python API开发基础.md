# Python开发基础（API开发方向）

> **Python开发基础**：AI应用开发必备编程语言

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Python官方文档](https://docs.python.org/zh-cn/3/)

Python是AI应用开发的主流语言，本教程侧重API开发、Web开发、异步编程相关的Python技能。

---

## 一、是什么

Python是一种高级编程语言，在Web开发、API服务、AI应用领域有着广泛的应用。本教程专注于API开发方向的Python技能。

### 应用场景

| 场景    | 说明            |
| ----- | ------------- |
| API服务 | 构建RESTful API |
| Web开发 | 后端服务开发        |
| AI应用  | AI模型服务封装      |
| 异步处理  | 高并发请求处理       |

---

## 二、环境搭建

### 2.1 安装Python

**Windows**：

1. 下载：https://www.python.org/downloads/
2. 运行安装程序
3. 勾选"Add Python to PATH"

**验证安装**：

```bash
python --version
pip --version
```

### 2.2 安装开发库

```bash
pip install fastapi uvicorn requests httpx aiofiles
```

### 2.3 常用IDE

| IDE     | 特点      |
| ------- | ------- |
| VS Code | 免费、插件丰富 |
| PyCharm | 专业、功能强大 |
| Cursor  | AI辅助编程  |
| Trae    | AI原生IDE |

---

## 三、HTTP请求处理

### 3.1 requests库

**基本使用**：

```python
import requests

response = requests.get("https://api.example.com/data")
data = response.json()
print(data)

response = requests.post(
    "https://api.example.com/submit",
    json={"name": "张三", "age": 25}
)
print(response.status_code)
print(response.json())
```

**带参数请求**：

```python
import requests

response = requests.get(
    "https://api.example.com/search",
    params={"q": "Python", "limit": 10}
)

response = requests.get(
    "https://api.example.com/data",
    headers={"Authorization": "Bearer your-token"}
)

response = requests.post(
    "https://api.example.com/upload",
    files={"file": open("data.txt", "rb")}
)
```

**超时和重试**：

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
retry = Retry(
    total=3,
    backoff_factor=1,
    status_forcelist=[500, 502, 503, 504]
)
adapter = HTTPAdapter(max_retries=retry)
session.mount("http://", adapter)
session.mount("https://", adapter)

try:
    response = session.get(
        "https://api.example.com/data",
        timeout=10
    )
    response.raise_for_status()
except requests.exceptions.RequestException as e:
    print(f"请求失败: {e}")
```

### 3.2 httpx库（异步支持）

**同步使用**：

```python
import httpx

response = httpx.get("https://api.example.com/data")
data = response.json()
print(data)
```

**异步使用**：

```python
import httpx
import asyncio

async def fetch_data():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        return response.json()

data = asyncio.run(fetch_data())
print(data)
```

**并发请求**：

```python
import httpx
import asyncio

async def fetch_all(urls):
    async with httpx.AsyncClient() as client:
        tasks = [client.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
        return [r.json() for r in responses]

urls = [
    "https://api.example.com/data/1",
    "https://api.example.com/data/2",
    "https://api.example.com/data/3"
]

results = asyncio.run(fetch_all(urls))
print(results)
```

---

## 四、异步编程

### 4.1 asyncio基础

**基本概念**：

```python
import asyncio

async def say_hello():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

asyncio.run(say_hello())
```

**并发执行**：

```python
import asyncio

async def task(name, delay):
    print(f"开始 {name}")
    await asyncio.sleep(delay)
    print(f"完成 {name}")
    return f"{name} 结果"

async def main():
    results = await asyncio.gather(
        task("任务1", 2),
        task("任务2", 1),
        task("任务3", 3)
    )
    print(results)

asyncio.run(main())
```

**任务管理**：

```python
import asyncio

async def long_task():
    await asyncio.sleep(10)
    return "完成"

async def main():
    task = asyncio.create_task(long_task())

    try:
        result = await asyncio.wait_for(task, timeout=5)
        print(result)
    except asyncio.TimeoutError:
        print("任务超时")
        task.cancel()

asyncio.run(main())
```

### 4.2 异步上下文管理器

```python
import asyncio

class AsyncContextManager:
    async def __aenter__(self):
        print("进入上下文")
        await asyncio.sleep(0.1)
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        print("退出上下文")
        await asyncio.sleep(0.1)

    async def do_something(self):
        print("执行操作")

async def main():
    async with AsyncContextManager() as manager:
        await manager.do_something()

asyncio.run(main())
```

### 4.3 异步迭代器

```python
import asyncio

class AsyncIterator:
    def __init__(self, data):
        self.data = data
        self.index = 0

    def __aiter__(self):
        return self

    async def __anext__(self):
        if self.index >= len(self.data):
            raise StopAsyncIteration
        await asyncio.sleep(0.1)
        value = self.data[self.index]
        self.index += 1
        return value

async def main():
    async for item in AsyncIterator([1, 2, 3, 4, 5]):
        print(item)

asyncio.run(main())
```

---

## 五、API调用封装

### 5.1 封装API客户端

```python
import httpx
from typing import Optional, Dict, Any

class APIClient:
    def __init__(self, base_url: str, api_key: Optional[str] = None):
        self.base_url = base_url.rstrip("/")
        self.api_key = api_key
        self.headers = {}
        if api_key:
            self.headers["Authorization"] = f"Bearer {api_key}"

    async def get(self, endpoint: str, params: Optional[Dict] = None) -> Dict:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{self.base_url}{endpoint}",
                params=params,
                headers=self.headers,
                timeout=30
            )
            response.raise_for_status()
            return response.json()

    async def post(self, endpoint: str, data: Optional[Dict] = None) -> Dict:
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.base_url}{endpoint}",
                json=data,
                headers=self.headers,
                timeout=30
            )
            response.raise_for_status()
            return response.json()

async def main():
    client = APIClient("https://api.example.com", "your-api-key")

    result = await client.get("/users", params={"page": 1})
    print(result)

    result = await client.post("/users", data={"name": "张三"})
    print(result)

import asyncio
asyncio.run(main())
```

### 5.2 大模型API封装

```python
import httpx
from typing import List, Dict, AsyncGenerator

class LLMClient:
    def __init__(self, api_key: str, base_url: str = "https://api.deepseek.com"):
        self.api_key = api_key
        self.base_url = base_url

    async def chat(
        self,
        messages: List[Dict],
        model: str = "deepseek-chat",
        temperature: float = 0.7
    ) -> str:
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{self.base_url}/v1/chat/completions",
                headers={
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json"
                },
                json={
                    "model": model,
                    "messages": messages,
                    "temperature": temperature
                },
                timeout=60
            )
            response.raise_for_status()
            result = response.json()
            return result["choices"][0]["message"]["content"]

    async def chat_stream(
        self,
        messages: List[Dict],
        model: str = "deepseek-chat"
    ) -> AsyncGenerator[str, None]:
        async with httpx.AsyncClient() as client:
            async with client.stream(
                "POST",
                f"{self.base_url}/v1/chat/completions",
                headers={
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json"
                },
                json={
                    "model": model,
                    "messages": messages,
                    "stream": True
                },
                timeout=60
            ) as response:
                async for line in response.aiter_lines():
                    if line.startswith("data: ") and line != "data: [DONE]":
                        import json
                        data = json.loads(line[6:])
                        if data["choices"][0].get("delta", {}).get("content"):
                            yield data["choices"][0]["delta"]["content"]

async def main():
    client = LLMClient("your-api-key")

    result = await client.chat([
        {"role": "user", "content": "你好"}
    ])
    print(result)

    async for chunk in client.chat_stream([
        {"role": "user", "content": "写一首诗"}
    ]):
        print(chunk, end="", flush=True)

import asyncio
asyncio.run(main())
```

---

## 六、FastAPI预备知识

### 6.1 类型注解

```python
from typing import List, Dict, Optional, Union
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    email: str
    age: Optional[int] = None

def process_user(user: User) -> Dict:
    return {
        "id": user.id,
        "name": user.name,
        "email": user.email
    }

def process_users(users: List[User]) -> List[Dict]:
    return [process_user(u) for u in users]

def get_value(data: Union[str, int]) -> str:
    return str(data)
```

### 6.2 Pydantic模型

```python
from pydantic import BaseModel, Field, EmailStr, validator
from typing import Optional
from datetime import datetime

class UserCreate(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)
    email: EmailStr
    password: str = Field(..., min_length=8)
    age: Optional[int] = Field(None, ge=0, le=150)

    @validator("name")
    def name_must_not_contain_space(cls, v):
        if " " in v:
            raise ValueError("名称不能包含空格")
        return v

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime

class APIResponse(BaseModel):
    success: bool
    data: Optional[dict] = None
    message: str = ""
```

### 6.3 依赖注入概念

```python
from typing import Optional

class Database:
    def __init__(self, url: str):
        self.url = url

    def get_user(self, user_id: int) -> Optional[dict]:
        return {"id": user_id, "name": "张三"}

class UserService:
    def __init__(self, db: Database):
        self.db = db

    def get_user(self, user_id: int) -> Optional[dict]:
        return self.db.get_user(user_id)

db = Database("postgresql://localhost/mydb")
user_service = UserService(db)

user = user_service.get_user(1)
print(user)
```

---

## 七、错误处理

### 7.1 自定义异常

```python
class APIError(Exception):
    def __init__(self, message: str, status_code: int = 500):
        self.message = message
        self.status_code = status_code
        super().__init__(self.message)

class NotFoundError(APIError):
    def __init__(self, message: str = "资源不存在"):
        super().__init__(message, 404)

class ValidationError(APIError):
    def __init__(self, message: str = "验证失败"):
        super().__init__(message, 400)

class AuthenticationError(APIError):
    def __init__(self, message: str = "认证失败"):
        super().__init__(message, 401)

async def get_user(user_id: int):
    if user_id <= 0:
        raise ValidationError("用户ID必须大于0")

    user = await fetch_user(user_id)
    if not user:
        raise NotFoundError(f"用户 {user_id} 不存在")

    return user
```

### 7.2 统一错误处理

```python
from typing import Optional
import httpx

async def safe_request(
    url: str,
    method: str = "GET",
    **kwargs
) -> tuple[Optional[dict], Optional[str]]:
    try:
        async with httpx.AsyncClient() as client:
            response = await client.request(method, url, **kwargs)
            response.raise_for_status()
            return response.json(), None
    except httpx.TimeoutException:
        return None, "请求超时"
    except httpx.HTTPStatusError as e:
        return None, f"HTTP错误: {e.response.status_code}"
    except Exception as e:
        return None, f"未知错误: {str(e)}"

async def main():
    data, error = await safe_request(
        "https://api.example.com/data",
        method="GET"
    )

    if error:
        print(f"错误: {error}")
    else:
        print(f"数据: {data}")

import asyncio
asyncio.run(main())
```

---

## 八、配置管理

### 8.1 环境变量

```python
import os
from typing import Optional

class Config:
    API_KEY: str = os.getenv("API_KEY", "")
    DATABASE_URL: str = os.getenv("DATABASE_URL", "sqlite:///app.db")
    DEBUG: bool = os.getenv("DEBUG", "false").lower() == "true"

    @classmethod
    def validate(cls) -> bool:
        if not cls.API_KEY:
            raise ValueError("API_KEY 环境变量未设置")
        return True

Config.validate()
print(f"Database URL: {Config.DATABASE_URL}")
```

### 8.2 配置文件

```python
import json
from typing import Dict, Any
from pathlib import Path

class ConfigLoader:
    def __init__(self, config_path: str = "config.json"):
        self.config_path = Path(config_path)
        self._config: Dict[str, Any] = {}
        self.load()

    def load(self) -> None:
        if self.config_path.exists():
            with open(self.config_path, "r", encoding="utf-8") as f:
                self._config = json.load(f)

    def get(self, key: str, default: Any = None) -> Any:
        return self._config.get(key, default)

    def set(self, key: str, value: Any) -> None:
        self._config[key] = value

    def save(self) -> None:
        with open(self.config_path, "w", encoding="utf-8") as f:
            json.dump(self._config, f, ensure_ascii=False, indent=2)

config = ConfigLoader()
print(config.get("api_key"))
```

---

## 九、日志记录

### 9.1 日志配置

```python
import logging
from datetime import datetime

def setup_logging(name: str, level: int = logging.INFO) -> logging.Logger:
    logger = logging.getLogger(name)
    logger.setLevel(level)

    handler = logging.StreamHandler()
    handler.setLevel(level)

    formatter = logging.Formatter(
        "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
    )
    handler.setFormatter(formatter)

    logger.addHandler(handler)
    return logger

logger = setup_logging("app")

logger.info("应用启动")
logger.warning("这是一个警告")
logger.error("这是一个错误")
```

### 9.2 结构化日志

```python
import json
import logging
from datetime import datetime
from typing import Any, Dict

class StructuredLogger:
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(logging.INFO)
        handler = logging.StreamHandler()
        self.logger.addHandler(handler)

    def log(self, level: str, message: str, **kwargs) -> None:
        log_data = {
            "timestamp": datetime.now().isoformat(),
            "level": level,
            "message": message,
            **kwargs
        }
        getattr(self.logger, level)(json.dumps(log_data, ensure_ascii=False))

    def info(self, message: str, **kwargs) -> None:
        self.log("info", message, **kwargs)

    def error(self, message: str, **kwargs) -> None:
        self.log("error", message, **kwargs)

logger = StructuredLogger("api")

logger.info(
    "API请求处理完成",
    endpoint="/users",
    method="GET",
    status_code=200,
    duration_ms=150
)
```

---

## 十、学习资源

- [Python官方文档](https://docs.python.org/zh-cn/3/)
- [httpx文档](https://www.python-httpx.org/)
- [asyncio文档](https://docs.python.org/zh-cn/3/library/asyncio.html)
- [Pydantic文档](https://docs.pydantic.dev/)
- [FastAPI文档](https://fastapi.tiangolo.com/)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[返回目录](../README.md) | [下一篇 →](02-FastAPI基础.md)