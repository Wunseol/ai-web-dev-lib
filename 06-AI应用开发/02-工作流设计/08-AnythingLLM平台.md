# AnythingLLM平台（开源）

> **AnythingLLM**：开源ChatGPT替代品

AnythingLLM（开源）是开源的ChatGPT替代品，支持私有化部署，功能全面，可定制性强。

---

## 一、是什么

AnythingLLM（开源）是一个开源的ChatGPT替代品，支持私有化部署，提供对话、知识库、多模型支持等功能，适合企业内部使用。

### 应用场景

| 场景 | 说明 |
|------|------|
| 私有化ChatGPT | 企业内部AI助手 |
| 企业知识库 | 内部文档问答系统 |
| 文档问答 | PDF、Word等文档问答 |
| 多模型管理 | 统一管理多个AI模型 |

---

## 二、核心特点

| 特点 | 说明 |
|------|------|
| 开源免费 | 完全开源，可商用 |
| 私有化部署 | 数据安全，本地部署 |
| 多模型支持 | 支持OpenAI、本地模型等 |
| 知识库 | 支持文档上传和问答 |
| 多用户 | 支持多用户、权限管理 |
| API接口 | 提供完整的API |

---

## 三、安装部署

### 3.1 Docker部署

```bash
docker run -d -p 3001:3001 \
  -v anythingllm:/app/server/storage \
  --name anythingllm \
  mintplexlabs/anythingllm
```

### 3.2 Docker Compose部署

```yaml
version: '3.8'
services:
  anythingllm:
    image: mintplexlabs/anythingllm
    ports:
      - "3001:3001"
    volumes:
      - anythingllm:/app/server/storage
    environment:
      - STORAGE_DIR=/app/server/storage
    restart: always

volumes:
  anythingllm:
```

### 3.3 本地安装

```bash
git clone https://github.com/Mintplex-Labs/anything-llm.git
cd anything-llm
npm install
npm run dev
```

---

## 四、快速开始

### 4.1 访问界面

部署后访问 http://localhost:3001

### 4.2 初始配置

1. 创建管理员账号
2. 配置AI模型（OpenAI、本地模型等）
3. 创建工作区
4. 上传文档到知识库

### 4.3 基本对话

在工作区中直接输入问题，AI会根据知识库内容回答。

---

## 五、核心功能详解

### 5.1 工作区管理

**创建工作区**：
- 点击"New Workspace"
- 输入工作区名称
- 配置模型和参数

**工作区设置**：
- 选择AI模型
- 设置温度参数
- 配置系统提示词

### 5.2 知识库管理

**上传文档**：
- 支持PDF、Word、TXT、Markdown等格式
- 自动解析和向量化
- 支持批量上传

**文档管理**：
- 查看已上传文档
- 删除文档
- 重新向量化

### 5.3 模型配置

**支持的模型**：

| 类型 | 模型 |
|------|------|
| 云端API | OpenAI、Anthropic、Azure等 |
| 本地模型 | Ollama、LocalAI等 |
| 自定义 | 自定义API端点 |

**配置示例**：

```env
OPENAI_API_KEY=sk-xxx
OPEN_MODEL_PREF=gpt-4
```

### 5.4 用户管理

**创建用户**：
- 设置用户名和密码
- 分配角色和权限
- 限制工作区访问

**权限管理**：
- 管理员：完全访问
- 普通用户：指定工作区访问

### 5.5 API使用

**获取API密钥**：
1. 进入设置页面
2. 生成API密钥

**调用API**：

```python
import requests

url = "http://localhost:3001/api/v1/workspace/{workspace_slug}/chat"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "message": "你好，请介绍一下自己",
    "mode": "chat"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

---

## 六、与RAG集成

### 6.1 文档问答流程

```
上传文档 → 解析文档 → 文本分块 → 向量化 → 存入向量库
    ↓
用户提问 → 问题向量化 → 相似度检索 → 获取相关文档 → 生成答案
```

### 6.2 向量数据库配置

**内置向量库**：
- LanceDB（默认）
- Chroma

**外部向量库**：
- Pinecone
- Weaviate
- Qdrant

### 6.3 嵌入模型配置

```env
EMBEDDING_ENGINE=openai
EMBEDDING_MODEL_PREF=text-embedding-3-small
OPENAI_API_KEY=sk-xxx
```

---

## 七、实战案例

### 7.1 企业知识库

1. 创建"企业知识库"工作区
2. 上传企业文档（制度、流程、FAQ等）
3. 配置模型和提示词
4. 员工通过对话查询信息

### 7.2 技术文档问答

1. 创建"技术文档"工作区
2. 上传API文档、技术手册
3. 开发人员通过对话查询技术信息

### 7.3 客户服务助手

1. 创建"客服助手"工作区
2. 上传产品手册、常见问题
3. 客服人员快速获取答案

---

## 八、与其他平台对比

| 对比项 | AnythingLLM | Dify | FastGPT |
|--------|-------------|------|---------|
| 开源 | 是 | 是 | 是 |
| 部署难度 | 低 | 中 | 中 |
| 功能丰富度 | 中 | 高 | 中 |
| 知识库 | 支持 | 支持 | 专注 |
| 工作流 | 无 | 支持 | 支持 |
| 多用户 | 支持 | 支持 | 支持 |

---

## 九、学习资源

- [AnythingLLM GitHub](https://github.com/Mintplex-Labs/anything-llm)
- [AnythingLLM官方文档](https://docs.anythingllm.com/)
- [AnythingLLM Docker Hub](https://hub.docker.com/r/mintplexlabs/anythingllm)

---

[← 上一篇](07-FastGPT平台.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
