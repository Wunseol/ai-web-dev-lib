# FastGPT平台

> **FastGPT**：开源知识库问答平台

---

## 一、FastGPT是什么

### 1.1 定义

FastGPT是一个开源的知识库问答平台，基于大语言模型实现知识库检索和智能问答，支持私有化部署。

### 1.2 核心特点

| 特点    | 说明                    |
| ----- | --------------------- |
| 开源免费  | Apache 2.0许可证         |
| 知识库管理 | 支持多种文档格式              |
| 可视化编排 | 工作流可视化设计              |
| 私有化部署 | 支持本地部署                |
| 多模型支持 | OpenAI、通义千问、DeepSeek等 |

### 1.3 适用场景

- 企业知识库
- 智能客服
- 文档问答
- 培训助手
- 产品帮助中心

---

## 二、安装部署

### 2.1 Docker部署（推荐）

**创建配置文件**：

```bash
mkdir fastgpt && cd fastgpt
```

**docker-compose.yml**：

```yaml
version: '3.8'
services:
  mongo:
    image: mongo:5.0.18
    environment:
      - MONGO_INITDB_ROOT_USERNAME=username
      - MONGO_INITDB_ROOT_PASSWORD=password
    volumes:
      - mongo_data:/data/db
    restart: always

  pgvector:
    image: ankane/pgvector:v0.5.0
    environment:
      - POSTGRES_USER=username
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=fastgpt
    volumes:
      - pg_data:/var/lib/postgresql/data
    restart: always

  fastgpt:
    image: ghcr.io/labring/fastgpt:latest
    ports:
      - "3000:3000"
    environment:
      - DEFAULT_ROOT_PSW=1234
      - OPENAI_BASE_URL=https://api.openai.com/v1
      - CHAT_API_KEY=sk-xxx
      - DB_MAX_LINK=20
      - MONGODB_URI=mongodb://username:password@mongo:27017/fastgpt?authSource=admin
      - PG_HOST=pgvector
      - PG_PORT=5432
      - PG_USER=username
      - PG_PASSWORD=password
      - PG_DB_NAME=fastgpt
    depends_on:
      - mongo
      - pgvector
    restart: always

volumes:
  mongo_data:
  pg_data:
```

**启动服务**：

```bash
docker-compose up -d
```

### 2.2 访问界面

安装完成后，访问 http://localhost:3000

默认账号：root
默认密码：1234

### 2.3 配置模型

**配置OpenAI**：

```
OPENAI_BASE_URL=https://api.openai.com/v1
CHAT_API_KEY=sk-xxx
```

**配置国内模型**：

```
OPENAI_BASE_URL=https://api.deepseek.com/v1
CHAT_API_KEY=sk-xxx
```

---

## 三、知识库创建

### 3.1 创建知识库

**步骤**：

1. 登录FastGPT
2. 进入"知识库"页面
3. 点击"新建知识库"
4. 填写名称和描述
5. 选择向量模型

### 3.2 上传文档

**支持的格式**：

| 格式       | 说明           |
| -------- | ------------ |
| PDF      | 自动解析文本       |
| Word     | 支持.doc/.docx |
| TXT      | 纯文本          |
| Markdown | 保留格式         |
| CSV      | 表格数据         |

**上传步骤**：

1. 进入知识库详情
2. 点击"上传文件"
3. 选择文件并上传
4. 等待处理完成

### 3.3 手动导入

支持手动添加数据：

```json
{
  "id": "1",
  "q": "什么是FastGPT？",
  "a": "FastGPT是一个开源的知识库问答平台..."
}
```

### 3.4 数据分段

**自动分段**：

- 按段落分割
- 按字数分割

**自定义分段**：

```markdown
# 分段标题

分段内容...

---
# 下一个分段

下一个分段内容...
```

---

## 四、应用配置

### 4.1 创建应用

**步骤**：

1. 进入"应用"页面
2. 点击"新建应用"
3. 选择应用类型
4. 配置应用参数

### 4.2 应用类型

| 类型   | 说明     |
| ---- | ------ |
| 对话应用 | 多轮对话问答 |
| 单次问答 | 单次问答返回 |
| 工作流  | 自定义工作流 |

### 4.3 关联知识库

在应用配置中：

1. 添加"知识库搜索"节点
2. 选择已创建的知识库
3. 配置搜索参数

### 4.4 提示词配置

```markdown
你是一个专业的客服助手，请根据以下知识库内容回答用户问题。

知识库内容：
{{knowledge}}

用户问题：{{question}}

请给出准确、专业的回答。
```

---

## 五、工作流设计

### 5.1 工作流界面

```
┌─────────────────────────────────────────────────────────────────┐
│  工作流编辑器                                                    │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐      │
│  │ 开始节点 │ →  │ 知识库  │ →  │ AI对话  │ →  │ 结束节点 │      │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘      │
│                                                                  │
│  节点列表:                                                       │
│  ○ 开始节点                                                      │
│  ○ 知识库搜索                                                    │
│  ○ AI对话                                                       │
│  ○ HTTP请求                                                     │
│  ○ 条件判断                                                     │
│  ○ 结束节点                                                      │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 节点类型

| 节点     | 功能      |
| ------ | ------- |
| 开始节点   | 定义输入变量  |
| 知识库搜索  | 检索知识库   |
| AI对话   | 调用大模型   |
| HTTP请求 | 调用外部API |
| 条件判断   | 条件分支    |
| 代码运行   | 执行代码    |
| 结束节点   | 输出结果    |

### 5.3 工作流示例

**智能客服工作流**：

```
开始节点(用户问题)
    ↓
知识库搜索(检索相关内容)
    ↓
AI对话(生成回答)
    ↓
结束节点(返回结果)
```

### 5.4 变量传递

在工作流中，节点间通过变量传递数据：

```
{{start.question}}      # 开始节点的用户问题
{{knowledgeSearch.result}}  # 知识库搜索结果
{{aiDialog.answer}}     # AI对话的回答
```

---

## 六、API调用

### 6.1 获取API密钥

**步骤**：

1. 进入应用设置
2. 开启API访问
3. 复制API密钥

### 6.2 对话接口

```python
import requests

url = "http://localhost:3000/api/v1/chat/completions"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
data = {
    "chatId": "test_chat",
    "stream": False,
    "messages": [
        {"role": "user", "content": "什么是FastGPT？"}
    ]
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### 6.3 流式输出

```python
url = "http://localhost:3000/api/v1/chat/completions"
data = {
    "chatId": "test_chat",
    "stream": True,
    "messages": [
        {"role": "user", "content": "什么是FastGPT？"}
    ]
}

response = requests.post(url, headers=headers, json=data, stream=True)
for line in response.iter_lines():
    if line:
        print(line.decode(), end="")
```

### 6.4 知识库接口

```python
# 创建知识库
url = "http://localhost:3000/api/v1/dataset/create"
data = {
    "name": "产品文档",
    "type": "dataset"
}

# 上传文档
url = "http://localhost:3000/api/v1/dataset/collection/create"
data = {
    "datasetId": "dataset_id",
    "name": "产品手册",
    "type": "file"
}
```

---

## 七、最佳实践

### 7.1 知识库优化

| 建议   | 说明                |
| ---- | ----------------- |
| 文档分类 | 按主题创建多个知识库        |
| 定期更新 | 保持知识库内容新鲜         |
| 质量控制 | 确保文档内容准确          |
| 合理分段 | 按语义分段，每段500-1000字 |

### 7.2 工作流优化

| 建议   | 说明       |
| ---- | -------- |
| 简化流程 | 减少不必要的节点 |
| 错误处理 | 添加异常处理逻辑 |
| 性能监控 | 关注响应时间   |
| 变量命名 | 使用清晰的变量名 |

### 7.3 提示词优化

```markdown
# 角色设定
你是一个专业的客服助手。

# 能力范围
- 回答产品相关问题
- 提供使用指导

# 回复规范
- 回答准确简洁
- 语气友好专业
- 不确定时说明原因

# 知识库内容
{{knowledge}}
```

---

## 八、常见问题

### Q1: 部署后无法访问？

**解决方案**：

```bash
# 检查容器状态
docker ps

# 查看日志
docker logs fastgpt
```

### Q2: 知识库检索不准确？

**解决方案**：

- 优化文档分段
- 调整向量模型
- 增加召回数量

### Q3: 如何备份数据？

**解决方案**：

```bash
# 备份MongoDB
docker exec mongo mongodump --out /backup

# 备份PostgreSQL
docker exec pgvector pg_dump fastgpt > backup.sql
```

---

## 九、学习资源

### 9.1 官方资源

| 资源        | 链接                                       |
| --------- | ---------------------------------------- |
| FastGPT官网 | https://fastgpt.in/                      |
| GitHub    | https://github.com/labring/FastGPT       |
| 文档        | https://doc.fastgpt.in/                  |
| Docker镜像  | https://hub.docker.com/r/fastgpt/fastgpt |

### 9.2 学习路径

1. **第一步**：Docker部署FastGPT
2. **第二步**：创建知识库并上传文档
3. **第三步**：创建应用并关联知识库
4. **第四步**：学习工作流设计
5. **第五步**：API集成到自有系统

---

[← 上一篇](06-Coze平台详解.md) | [返回目录](../README.md) | [下一篇 →](08-AnythingLLM平台.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
