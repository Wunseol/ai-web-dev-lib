# API性能优化

> **API性能优化**：优化AI API性能，提高响应速度和吞吐量。

## 1. 环境准备

### 1.1 性能指标

- 响应时间：请求到响应的时间
- 吞吐量：单位时间处理的请求数
- 并发数：同时处理的请求数
- 错误率：失败请求的比例

### 1.2 优化方向

- 代码优化
- 缓存策略
- 并发处理
- 资源配置

## 2. 基础使用

### 2.1 响应时间优化

```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

# 异步处理
@app.post("/chat")
async def chat(message: str):
    response = await async_llm_call(message)
    return {"response": response}

async def async_llm_call(message):
    # 异步调用LLM
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(None, sync_llm_call, message)
```

### 2.2 缓存策略

```python
from functools import lru_cache
import hashlib

# 内存缓存
@lru_cache(maxsize=1000)
def cached_llm_call(message_hash):
    return llm_call(message_hash)

def chat_with_cache(message):
    message_hash = hashlib.md5(message.encode()).hexdigest()
    return cached_llm_call(message_hash)
```

### 2.3 批量处理

```python
async def batch_process(messages):
    tasks = [async_llm_call(msg) for msg in messages]
    results = await asyncio.gather(*tasks)
    return results
```

## 3. 进阶使用

### 3.1 连接池

```python
from httpx import AsyncClient, Limits

# 配置连接池
limits = Limits(max_connections=100, max_keepalive_connections=20)
client = AsyncClient(limits=limits, timeout=30.0)

async def call_with_pool(url, data):
    response = await client.post(url, json=data)
    return response.json()
```

### 3.2 限流控制

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/chat")
@limiter.limit("100/minute")
async def chat(request: Request, message: str):
    return {"response": await async_llm_call(message)}
```

### 3.3 性能监控

```python
import time
from prometheus_client import Histogram

REQUEST_LATENCY = Histogram(
    'request_latency_seconds',
    'Request latency',
    buckets=[0.1, 0.5, 1, 2, 5, 10]
)

@REQUEST_LATENCY.time()
def timed_request(message):
    return llm_call(message)
```

### 3.4 资源优化

```python
# 配置worker数量
# uvicorn main:app --workers 4

# 配置连接池大小
# DATABASE_POOL_SIZE = 20

# 配置内存限制
# MEMORY_LIMIT = "2G"
```

## 4. 常见问题

**Q: 如何处理高并发？**
A: 使用异步处理、连接池、负载均衡。

**Q: 如何降低延迟？**
A: 使用缓存、优化网络、就近部署。

**Q: 如何监控性能？**
A: 使用Prometheus、Grafana监控关键指标。

## 5. 参考资源

- FastAPI：https://fastapi.tiangolo.com
- Prometheus：https://prometheus.io/docs


---

[← 上一篇](./03-GPU资源管理.md) | [返回目录](../README.md) | [下一篇 →](./05-性能调优实战.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
