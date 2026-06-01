# LangServe部署（开源）

> **LangServe**：LangChain应用部署工具

LangServe（开源）是LangChain官方提供的部署工具，可以将LangChain应用快速部署为REST API服务。

---

## 一、是什么

LangServe（开源）是LangChain官方提供的部署工具，能够将LangChain链、Agent等组件快速部署为REST API，支持流式输出、批量处理等功能。

### 应用场景

| 场景 | 说明 |
|------|------|
| API服务 | 将LangChain应用封装为API |
| 生产部署 | 部署LangChain应用到生产环境 |
| 服务集成 | 与其他系统集成 |
| 流式输出 | 支持流式响应 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 官方支持 | LangChain官方维护 |
| 快速部署 | 几行代码即可部署 |
| 流式支持 | 支持流式输出 |
| 批量处理 | 支持批量请求 |
| 自动文档 | 自动生成OpenAPI文档 |
| 开源免费 | 完全开源，可商用 |

---

## 三、安装部署

### 3.1 安装依赖

```bash
pip install langserve langchain-openai fastapi uvicorn
```

### 3.2 基本部署

```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langserve import add_routes

app = FastAPI(title="LangChain API")

model = ChatOpenAI(model="gpt-3.5-turbo")
prompt = ChatPromptTemplate.from_template("告诉我关于{topic}的内容")
chain = prompt | model | StrOutputParser()

add_routes(app, chain, path="/chat")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### 3.3 启动服务

```bash
python app.py
```

访问 http://localhost:8000/docs 查看API文档。

---

## 四、快速开始

### 4.1 调用API

```python
import requests

url = "http://localhost:8000/chat/invoke"
data = {
    "input": {
        "topic": "人工智能"
    }
}

response = requests.post(url, json=data)
print(response.json())
```

### 4.2 流式调用

```python
import requests

url = "http://localhost:8000/chat/stream"
data = {
    "input": {
        "topic": "人工智能"
    }
}

response = requests.post(url, json=data, stream=True)
for line in response.iter_lines():
    if line:
        print(line.decode())
```

### 4.3 批量调用

```python
import requests

url = "http://localhost:8000/chat/batch"
data = {
    "inputs": [
        {"topic": "人工智能"},
        {"topic": "机器学习"},
        {"topic": "深度学习"}
    ]
}

response = requests.post(url, json=data)
print(response.json())
```

---

## 五、核心功能详解

### 5.1 部署不同类型的链

**对话链**：

```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langserve import add_routes

app = FastAPI()

model = ChatOpenAI(model="gpt-3.5-turbo")
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个友好的AI助手。"),
    ("human", "{input}")
])
chain = prompt | model | StrOutputParser()

add_routes(app, chain, path="/chat", enable_playground=True)
```

**RAG链**：

```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableParallel, RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser
from langserve import add_routes

app = FastAPI()

embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_texts(
    ["AI是人工智能的缩写", "机器学习是AI的核心技术"],
    embeddings
)
retriever = vectorstore.as_retriever()

model = ChatOpenAI(model="gpt-3.5-turbo")
prompt = ChatPromptTemplate.from_template("""
根据以下上下文回答问题：
{context}

问题：{question}
""")

chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | model
    | StrOutputParser()
)

add_routes(app, chain, path="/rag")
```

**Agent链**：

```python
from fastapi import FastAPI
from langchain_openai import ChatOpenAI
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.prompts import ChatPromptTemplate
from langchain.tools import tool
from langserve import add_routes

app = FastAPI()

@tool
def get_weather(city: str) -> str:
    """获取城市天气"""
    return f"{city}今天天气晴朗"

tools = [get_weather]
model = ChatOpenAI(model="gpt-3.5-turbo")
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有用的助手。"),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}")
])

agent = create_tool_calling_agent(model, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)

add_routes(app, agent_executor, path="/agent")
```

### 5.2 自定义输入输出

```python
from langserve import add_routes
from langchain_core.runnables import RunnableLambda
from pydantic import BaseModel

class Input(BaseModel):
    question: str
    context: str = None

class Output(BaseModel):
    answer: str
    confidence: float

def process(input: Input) -> Output:
    return Output(answer=f"回答: {input.question}", confidence=0.9)

chain = RunnableLambda(process)

add_routes(
    app,
    chain,
    path="/custom",
    input_type=Input,
    output_type=Output
)
```

### 5.3 添加认证

```python
from fastapi import FastAPI, Depends, HTTPException, Header
from langserve import add_routes

app = FastAPI()

async def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key != "your-secret-key":
        raise HTTPException(status_code=401, detail="Invalid API Key")
    return x_api_key

add_routes(
    app,
    chain,
    path="/chat",
    dependencies=[Depends(verify_api_key)]
)
```

### 5.4 CORS配置

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from langserve import add_routes

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

add_routes(app, chain, path="/chat")
```

---

## 六、客户端调用

### 6.1 Python客户端

```python
from langserve import RemoteRunnable

remote_chain = RemoteRunnable("http://localhost:8000/chat/")

result = remote_chain.invoke({"topic": "人工智能"})
print(result)

for chunk in remote_chain.stream({"topic": "人工智能"}):
    print(chunk, end="", flush=True)
```

### 6.2 JavaScript客户端

```javascript
import { RemoteRunnable } from "langchain/runnables/remote";

const chain = new RemoteRunnable({
  url: "http://localhost:8000/chat/",
});

const result = await chain.invoke({ topic: "人工智能" });
console.log(result);

const stream = await chain.stream({ topic: "人工智能" });
for await (const chunk of stream) {
  console.log(chunk);
}
```

---

## 七、Docker部署

### 7.1 Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 7.2 Docker Compose

```yaml
version: '3.8'
services:
  langserve:
    build: .
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=sk-xxx
    restart: always
```

---

## 八、与其他部署方式对比

| 对比项 | LangServe | FastAPI原生 | Flask |
|--------|-----------|-------------|-------|
| LangChain集成 | 原生支持 | 需手动封装 | 需手动封装 |
| 流式输出 | 内置支持 | 需手动实现 | 需手动实现 |
| 自动文档 | 自动生成 | 自动生成 | 需手动 |
| 学习曲线 | 低 | 中 | 低 |

---

## 九、学习资源

- [LangServe GitHub](https://github.com/langchain-ai/langserve)
- [LangServe文档](https://python.langchain.com/docs/langserve)
- [LangChain文档](https://python.langchain.com/)
- [FastAPI文档](https://fastapi.tiangolo.com/)

---

[← 上一篇](04-系统架构设计.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
