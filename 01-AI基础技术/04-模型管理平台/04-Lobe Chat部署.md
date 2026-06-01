# Lobe Chat部署

> **Lobe Chat部署**：开源AI聊天应用框架

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、Lobe Chat是什么

### 1.1 定义

Lobe Chat是一个开源的、可扩展的AI聊天应用框架，支持多种大模型，提供现代化的聊天界面和丰富的功能。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 多模型支持 | OpenAI、Claude、Gemini、Ollama等 |
| 插件系统 | 丰富的插件生态 |
| 知识库 | 支持文档上传和RAG |
| 语音服务 | 支持TTS和STT |
| 移动端适配 | 响应式设计 |
| 开源免费 | MIT许可证 |

### 1.3 适用场景

- 个人AI助手
- 团队协作工具
- 企业内部部署
- 学习和研究

---

## 二、安装部署

### 2.1 前置条件

- Node.js 18+
- 或 Docker

### 2.2 Docker部署（推荐）

```bash
# 拉取镜像并运行
docker run -d -p 3210:3210 \
  -e OPENAI_API_KEY=sk-xxx \
  -v lobe-chat:/app/data \
  --name lobe-chat \
  --restart always \
  lobehub/lobe-chat:latest
```

### 2.3 Docker Compose部署

```yaml
version: '3.8'
services:
  lobe-chat:
    image: lobehub/lobe-chat:latest
    ports:
      - "3210:3210"
    environment:
      - OPENAI_API_KEY=sk-xxx
    volumes:
      - lobe-chat:/app/data
    restart: always

volumes:
  lobe-chat:
```

```bash
docker-compose up -d
```

### 2.4 源码部署

```bash
# 克隆仓库
git clone https://github.com/lobehub/lobe-chat.git
cd lobe-chat

# 安装依赖
pnpm install

# 配置环境变量
cp .env.example .env
# 编辑 .env 文件

# 启动开发服务器
pnpm dev

# 构建生产版本
pnpm build
pnpm start
```

### 2.5 访问界面

安装完成后，访问 http://localhost:3210

---

## 三、功能介绍

### 3.1 主界面

```
┌─────────────────────────────────────────────────────────────────┐
│  Lobe Chat                               [设置] [插件] [用户]   │
├─────────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌─────────────────────────────────────────────┐ │
│  │ 会话列表   │  │                                             │ │
│  │           │  │              对话内容区域                    │ │
│  │ 新建会话   │  │                                             │ │
│  │           │  │                                             │ │
│  │ 历史会话1  │  │                                             │ │
│  │ 历史会话2  │  │                                             │ │
│  │           │  ├─────────────────────────────────────────────┤ │
│  │ 助手市场   │  │ [模型▼] [插件▼] [输入消息...] [发送]       │ │
│  └───────────┘  └─────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 核心功能

| 功能 | 说明 |
|------|------|
| 多模型切换 | 在不同AI模型间切换 |
| 助手市场 | 使用预配置的助手 |
| 插件系统 | 扩展AI能力 |
| 语音对话 | 支持语音输入输出 |
| 文件上传 | 上传文档进行分析 |
| 会话管理 | 管理历史对话 |

### 3.3 助手市场

Lobe Chat提供丰富的预配置助手：

| 助手类型 | 说明 |
|----------|------|
| 翻译助手 | 多语言翻译 |
| 代码助手 | 编程辅助 |
| 写作助手 | 文案创作 |
| 学习助手 | 知识问答 |
| 角色扮演 | 角色对话 |

---

## 四、模型配置

### 4.1 OpenAI配置

```bash
# 环境变量
OPENAI_API_KEY=sk-xxx
OPENAI_PROXY_URL=https://api.openai.com/v1  # 可选代理
```

### 4.2 Claude配置

```bash
# 环境变量
ANTHROPIC_API_KEY=sk-xxx
```

### 4.3 Ollama配置

```bash
# 环境变量
OLLAMA_PROXY_URL=http://localhost:11434
```

**在界面中启用Ollama**：
1. 进入设置 → 语言模型
2. 添加Ollama服务
3. 填写服务地址
4. 保存配置

### 4.4 国内模型配置

**通义千问**：
```bash
DASHSCOPE_API_KEY=sk-xxx
```

**DeepSeek**：
```bash
DEEPSEEK_API_KEY=sk-xxx
```

---

## 五、插件系统

### 5.1 启用插件

**步骤**：
1. 点击界面右上角"插件"按钮
2. 浏览插件市场
3. 安装需要的插件
4. 在对话中使用

### 5.2 常用插件

| 插件 | 功能 |
|------|------|
| 网页搜索 | 联网搜索信息 |
| 图片生成 | 生成图片 |
| 天气查询 | 查询天气 |
| 计算器 | 数学计算 |
| 代码解释器 | 运行代码 |

### 5.3 自定义插件

Lobe Chat支持自定义插件开发：

```typescript
// 插件配置示例
const plugin = {
  identifier: 'my-plugin',
  name: 'My Plugin',
  description: '自定义插件',
  api: [
    {
      name: 'search',
      description: '搜索信息',
      parameters: {
        query: { type: 'string', description: '搜索关键词' }
      }
    }
  ]
};
```

---

## 六、知识库功能

### 6.1 创建知识库

**步骤**：
1. 进入设置 → 知识库
2. 点击"新建知识库"
3. 上传文档
4. 等待处理完成

### 6.2 使用知识库

在对话中：
1. 点击输入框上方的知识库图标
2. 选择要使用的知识库
3. 开始对话

### 6.3 支持的文档格式

| 格式 | 说明 |
|------|------|
| PDF | 文档处理 |
| TXT | 纯文本 |
| DOCX | Word文档 |
| MD | Markdown |
| JSON | 数据文件 |

---

## 七、语音服务

### 7.1 TTS（文字转语音）

**配置**：
```bash
# OpenAI TTS
TTS_SERVICE=openai

# 或使用Edge TTS（免费）
TTS_SERVICE=edge
```

**使用**：
- 点击消息的朗读按钮
- 或在设置中开启自动朗读

### 7.2 STT（语音转文字）

**配置**：
```bash
# OpenAI Whisper
STT_SERVICE=openai

# 或使用浏览器内置
STT_SERVICE=browser
```

**使用**：
- 点击输入框的麦克风按钮
- 开始语音输入

---

## 八、高级配置

### 8.1 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| OPENAI_API_KEY | OpenAI密钥 | - |
| ANTHROPIC_API_KEY | Claude密钥 | - |
| OLLAMA_PROXY_URL | Ollama地址 | http://localhost:11434 |
| DATABASE_URL | 数据库地址 | SQLite |
| NEXTAUTH_SECRET | 认证密钥 | 随机生成 |

### 8.2 数据库配置

**PostgreSQL**：
```bash
DATABASE_URL=postgresql://user:password@localhost:5432/lobechat
```

### 8.3 认证配置

**启用登录认证**：
```bash
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3210
```

---

## 九、常见问题

### Q1: 无法连接模型服务？

**解决方案**：
```bash
# 检查API密钥是否正确
echo $OPENAI_API_KEY

# 检查网络连接
curl https://api.openai.com/v1/models
```

### Q2: 如何备份数据？

**解决方案**：
```bash
# 备份Docker数据卷
docker run --rm -v lobe-chat:/data -v $(pwd):/backup alpine tar czf /backup/lobe-chat-backup.tar.gz /data
```

### Q3: 如何更新版本？

**解决方案**：
```bash
# 拉取最新镜像
docker pull lobehub/lobe-chat:latest

# 重启容器
docker-compose down
docker-compose up -d
```

---

## 十、学习资源

### 10.1 官方资源

| 资源 | 链接 |
|------|------|
| Lobe Chat GitHub | https://github.com/lobehub/lobe-chat |
| 官方文档 | https://lobehub.com/docs |
| 插件市场 | https://lobehub.com/plugins |

### 10.2 学习路径

1. **第一步**：Docker部署Lobe Chat
2. **第二步**：配置AI模型
3. **第三步**：体验基本对话功能
4. **第四步**：安装和使用插件
5. **第五步**：创建知识库
6. **第六步**：配置语音服务

---

[← 上一篇](03-Open WebUI使用.md) | [返回目录](../README.md) | [下一篇 →](05-Text-Generation-WebUI.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
