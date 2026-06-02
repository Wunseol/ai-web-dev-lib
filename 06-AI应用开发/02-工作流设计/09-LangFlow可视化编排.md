# LangFlow可视化编排

> **LangFlow可视化编排**：LangChain生态的可视化层，低代码AI应用开发，拖拽式工作流编排

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[LangFlow](https://www.langflow.org/)

---

## 一、LangFlow是什么

### 1.1 定义
LangFlow是LangChain生态的可视化工作流编排工具，提供拖拽式界面来构建AI应用。它将LangChain的组件（模型、提示词、链、Agent、工具等）封装为可视化节点，用户通过连接节点即可构建完整的AI工作流，无需编写代码即可快速原型验证。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 可视化拖拽 | 通过拖拽节点和连线构建工作流，直观易懂 |
| LangChain兼容 | 底层基于LangChain，完整支持其组件生态 |
| 组件市场 | 内置丰富组件，支持自定义组件扩展 |
| 一键部署 | 构建完成后可一键发布为API服务 |
| 实时调试 | 工作流运行时可实时查看中间结果 |
| 代码导出 | 可视化流程可导出为Python代码 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| AI原型验证 | 快速搭建和验证AI应用想法 |
| RAG应用构建 | 可视化构建检索增强生成流程 |
| Agent工作流 | 可视化编排多步骤Agent流程 |
| 团队协作 | 非技术人员参与AI应用设计 |
| 教学演示 | 直观展示AI工作流运行过程 |

---

## 二、核心概念

### 2.1 节点（Component）
LangFlow将LangChain组件封装为可视化节点：

| 节点类型 | 说明 | 示例 |
|----------|------|------|
| 模型节点 | LLM调用 | ChatOpenAI、Ollama |
| 提示词节点 | Prompt模板 | ChatPromptTemplate |
| 检索节点 | 向量检索 | FAISS、Chroma |
| 工具节点 | 外部工具调用 | Search、Calculator |
| 输出节点 | 结果输出 | TextOutput、ChatOutput |
| 逻辑节点 | 流程控制 | 条件分支、循环 |

### 2.2 工作流（Flow）
工作流是节点的有向图，数据从输入节点流向输出节点：

```
[用户输入] → [Prompt模板] → [LLM] → [输出解析] → [结果输出]
                                ↑
                          [向量检索] ← [知识库]
```

### 2.3 与Dify对比
| 特性 | LangFlow | Dify |
|------|----------|------|
| 底层框架 | LangChain | 自研框架 |
| 可视化能力 | 节点连线式 | 节点连线式 |
| 自由度 | 高（完全访问LangChain） | 中（受限于Dify抽象） |
| 上手难度 | 需了解LangChain概念 | 更低代码门槛 |
| 部署方式 | 开源自部署 | 云端+自部署 |
| 适用用户 | 开发者为主 | 开发者+业务人员 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| LangFlow | LangChain可视化/高自由度/开发者友好 | LangChain用户/原型验证 |
| Dify | 全功能平台/低代码/企业级 | 企业AI应用/团队协作 |
| Flowise | 轻量/开源/LangChain集成 | 快速原型/简单流程 |
| n8n | 通用自动化/非AI专用 | 通用工作流自动化 |
| ComfyUI | 图像生成专用/节点式 | Stable Diffusion工作流 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install langflow
```

### 4.2 启动
```bash
langflow run
```

启动后访问 `http://localhost:7860` 进入可视化界面。

### 4.3 工作流创建
1. 从左侧组件面板拖拽节点到画布
2. 配置节点参数（模型选择、Prompt模板等）
3. 连接节点输出端口到下一个节点输入端口
4. 点击运行按钮测试工作流
5. 查看每个节点的中间输出结果

### 4.4 组件使用
```python
from langflow.load import run_flow_from_json

result = run_flow_from_json(
    "my_flow.json",
    input_value="你好，请介绍一下人工智能",
    session_id="user_001",
)
```

### 4.5 与LangChain集成
LangFlow底层完全基于LangChain，可直接使用LangChain组件：

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI(model="gpt-4o-mini")
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有帮助的AI助手"),
    ("human", "{input}"),
])

chain = prompt | llm
```

上述代码在LangFlow中对应为：PromptTemplate节点 → ChatOpenAI节点，连线即可。

### 4.6 部署发布
```bash
langflow export --flow my_flow.json --output api_server.py
```

或通过LangFlow界面一键发布为API，获取REST端点供外部调用。

---

## 五、最佳实践

1. **从模板开始**：使用内置模板（RAG、Chatbot等）快速起步，再根据需求修改
2. **模块化设计**：将复杂流程拆分为子流程，每个子流程职责单一，便于调试和复用
3. **逐步调试**：先单独测试每个节点，确认输出正确后再连接完整流程
4. **善用代码导出**：将可视化流程导出为Python代码，方便版本控制和CI/CD集成
5. **自定义组件**：对内置组件无法满足的需求，编写自定义Python组件扩展

---

## 六、学习资源

- [LangFlow官方文档](https://docs.langflow.org/)
- [LangFlow GitHub仓库](https://github.com/langflow-ai/langflow)
- [LangFlow示例库](https://docs.langflow.org/examples)
- [LangChain官方文档](https://python.langchain.com/)
- [LangFlow社区](https://discord.gg/langflow)

---

[← 上一篇](08-AnythingLLM平台.md) | [下一篇](10-Flowise低代码平台.md) | [返回目录](../README.md)
