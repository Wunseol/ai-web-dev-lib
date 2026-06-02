# Flowise低代码平台

> **Flowise低代码平台**：拖拽式LLM流程构建，开源低代码AI平台，快速原型验证

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Flowise](https://flowiseai.com/)

---

## 一、Flowise是什么

### 1.1 定义
Flowise是一个开源的低代码AI应用构建平台，提供拖拽式可视化界面来构建LLM工作流。它基于LangChain构建，将聊天流（Chatflow）和Agent流（Agentflow）封装为可视化组件，用户无需编写代码即可快速搭建AI聊天机器人、RAG应用和Agent系统。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 拖拽构建 | 可视化拖拽节点构建AI流程，零代码门槛 |
| LangChain集成 | 底层基于LangChain，支持其全部组件 |
| 多种集成 | 支持多种LLM、向量数据库、工具集成 |
| 开源免费 | 完全开源，可自行部署 |
| API导出 | 构建的流程可直接发布为REST API |
| 嵌入式组件 | 提供可嵌入网站的聊天组件 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| AI聊天机器人 | 快速搭建客服、助手类聊天应用 |
| RAG应用 | 构建基于文档的问答系统 |
| Agent原型 | 快速验证Agent工作流设计 |
| API服务 | 将AI流程发布为可调用的API |
| 演示Demo | 快速制作AI应用演示 |

---

## 二、核心概念

### 2.1 Chatflow与Agentflow
Flowise提供两种流程类型：

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| Chatflow | 对话式流程，支持多轮对话 | 聊天机器人/RAG问答 |
| Agentflow | Agent流程，支持工具调用 | 需要外部工具的智能助手 |

### 2.2 与LangFlow/Dify对比
| 特性 | Flowise | LangFlow | Dify |
|------|---------|----------|------|
| 定位 | 轻量低代码 | LangChain可视化层 | 全功能AI平台 |
| 底层框架 | LangChain | LangChain | 自研框架 |
| 上手难度 | 最低 | 中等 | 较低 |
| 功能丰富度 | 中等 | 高 | 最高 |
| 自定义能力 | 中等 | 高 | 中等 |
| 适用用户 | 初学者/快速原型 | 开发者 | 企业/团队 |

### 2.3 核心组件
| 组件类别 | 说明 | 示例 |
|----------|------|------|
| LLM | 大语言模型 | OpenAI、Ollama、Anthropic |
| Chat Models | 对话模型 | ChatOpenAI、ChatOllama |
| Embeddings | 嵌入模型 | OpenAIEmbeddings |
| Vector Stores | 向量数据库 | Pinecone、Chroma、FAISS |
| Text Splitters | 文本分割 | RecursiveCharacterTextSplitter |
| Tools | 工具 | SerpAPI、Calculator |
| Output Parsers | 输出解析 | StructuredOutputParser |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Flowise | 轻量/低代码/开源 | 快速原型/简单AI应用 |
| LangFlow | LangChain可视化/高自由度 | LangChain深度用户/复杂流程 |
| Dify | 全功能/企业级/多租户 | 企业AI平台/团队协作 |
| n8n | 通用自动化/非AI专用 | 通用工作流/业务自动化 |
| Gradio | ML演示/Python原生 | ML模型演示/快速Demo |

---

## 四、快速上手

### 4.1 安装部署
```bash
npm install -g flowise
npx flowise start
```

```bash
# Docker部署
docker run -d \
    --name flowise \
    -p 3000:3000 \
    -v flowise_data:/root/.flowise \
    flowiseai/flowise
```

启动后访问 `http://localhost:3000` 进入可视化界面。

### 4.2 聊天流构建
1. 创建新的Chatflow
2. 拖拽`Conversational Retrieval QA Chain`组件
3. 配置LLM（选择ChatOpenAI，填入API Key）
4. 配置向量数据库（选择Chroma/FAISS）
5. 上传文档并创建嵌入
6. 保存并测试对话

### 4.3 Agent流构建
```python
# Flowise Agentflow对应的核心逻辑
from langchain_openai import ChatOpenAI
from langchain.agents import AgentExecutor, create_openai_tools_agent
from langchain_community.tools import DuckDuckGoSearchRun

llm = ChatOpenAI(model="gpt-4o-mini")
tools = [DuckDuckGoSearchRun()]
agent = create_openai_tools_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)
```

在Flowise中，上述逻辑通过拖拽`Agent`节点、`Search Tool`节点并连线完成。

### 4.4 API集成
Flowise构建的流程自动生成API端点：

```bash
# 调用Chatflow API
curl -X POST http://localhost:3000/api/v1/prediction/{flow_id} \
    -H "Content-Type: application/json" \
    -d '{"question": "你好，请介绍一下你自己"}'
```

```javascript
// 嵌入式聊天组件
<script type="module">
    import Chatbot from "https://cdn.jsdelivr.net/npm/flowise-embed/dist/web.js";
    Chatbot.init({
        chatflowid: "your-flow-id",
        apiHost: "http://localhost:3000",
    });
</script>
```

---

## 五、最佳实践

1. **从模板起步**：使用内置的Conversational Retrieval QA等模板快速搭建，再逐步定制
2. **合理选择向量库**：开发阶段用FAISS（内存），生产环境切换到Pinecone/Chroma
3. **文档预处理**：上传前对文档进行清洗和分块，提升检索质量
4. **API安全**：生产环境启用API Key认证，防止未授权访问
5. **监控与日志**：开启Flowise日志记录，监控API调用和响应质量

---

## 六、学习资源

- [Flowise官方文档](https://docs.flowiseai.com/)
- [Flowise GitHub仓库](https://github.com/FlowiseAI/Flowise)
- [Flowise入门教程](https://docs.flowiseai.com/getting-started)
- [Flowise API文档](https://docs.flowiseai.com/api)
- [Flowise社区Discord](https://discord.gg/flowise)

---

[← 上一篇](09-LangFlow可视化编排.md) | [返回目录](../README.md)
