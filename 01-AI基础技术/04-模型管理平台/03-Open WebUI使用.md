# Open WebUI使用

> **Open WebUI使用**：Ollama的Web界面管理工具

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、Open WebUI是什么

### 1.1 定义

Open WebUI（原Ollama WebUI）是一个功能丰富的自托管Web界面，专为Ollama设计，提供类似ChatGPT的使用体验。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 类ChatGPT界面 | 熟悉的对话体验 |
| 多模型支持 | 支持Ollama和OpenAI模型 |
| 多用户管理 | 支持用户权限管理 |
| 知识库功能 | 支持文档上传和RAG |
| 插件系统 | 支持功能扩展 |
| 开源免费 | 完全开源，免费使用 |

### 1.3 适用场景

- 团队共享本地大模型
- 企业内部AI助手
- 学习和研究大模型
- 私有化部署需求

---

## 二、安装部署

### 2.1 前置条件

- Docker 已安装
- Ollama 已安装并运行

### 2.2 Docker部署（推荐）

```bash
# 拉取镜像并运行
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

### 2.3 带GPU支持的部署

```bash
docker run -d -p 3000:8080 \
  --gpus all \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:cuda
```

### 2.4 访问界面

安装完成后，访问 http://localhost:3000

首次访问需要创建管理员账号。

### 2.5 Docker Compose部署

```yaml
version: '3.8'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: always

volumes:
  open-webui:
```

```bash
docker-compose up -d
```

---

## 三、界面功能介绍

### 3.1 主界面

```
┌─────────────────────────────────────────────────────────────────┐
│  Open WebUI                                    [设置] [用户]    │
├─────────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌─────────────────────────────────────────────┐ │
│  │ 对话列表   │  │                                             │ │
│  │           │  │              对话内容区域                    │ │
│  │ 新建对话   │  │                                             │ │
│  │           │  │                                             │ │
│  │ 历史对话1  │  │                                             │ │
│  │ 历史对话2  │  │                                             │ │
│  │           │  ├─────────────────────────────────────────────┤ │
│  │           │  │ [模型选择▼] [输入消息...] [发送]            │ │
│  └───────────┘  └─────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 核心功能

| 功能 | 说明 |
|------|------|
| 对话管理 | 新建、删除、重命名对话 |
| 模型切换 | 在不同模型间切换 |
| 历史记录 | 查看历史对话 |
| 导出对话 | 导出对话为文件 |
| 多模态 | 支持图片上传 |

### 3.3 模型选择

在输入框上方可以选择已安装的Ollama模型：

- llama3.2
- qwen2.5
- deepseek-coder
- 其他已下载的模型

---

## 四、模型配置

### 4.1 连接Ollama

Open WebUI默认连接本地的Ollama服务（http://host.docker.internal:11434）。

### 4.2 添加OpenAI模型

**步骤**：
1. 进入设置 → 连接
2. 添加OpenAI API密钥
3. 保存配置

**配置示例**：

```json
{
  "openai": {
    "api_key": "sk-xxx",
    "base_url": "https://api.openai.com/v1"
  }
}
```

### 4.3 模型参数设置

在对话中可以调整：

| 参数 | 说明 | 范围 |
|------|------|------|
| Temperature | 创造性 | 0-2 |
| Top P | 多样性 | 0-1 |
| Max Tokens | 最大输出 | 1-无限 |
| Context Length | 上下文长度 | 2048-128000 |

---

## 五、多用户管理

### 5.1 用户角色

| 角色 | 权限 |
|------|------|
| 管理员 | 全部权限、用户管理 |
| 用户 | 使用模型、创建对话 |
| 访客 | 受限访问 |

### 5.2 创建用户

**步骤**：
1. 管理员登录
2. 进入设置 → 用户
3. 点击"添加用户"
4. 填写用户信息

### 5.3 用户权限设置

```yaml
# 管理员配置
DEFAULT_USER_ROLE: "user"  # 默认用户角色
ENABLE_SIGNUP: true        # 允许注册
```

---

## 六、知识库功能

### 6.1 创建知识库

**步骤**：
1. 进入"知识库"页面
2. 点击"新建知识库"
3. 上传文档（PDF、TXT、DOCX等）
4. 等待文档处理完成

### 6.2 使用知识库

在对话中：
1. 点击输入框上方的"知识库"按钮
2. 选择要使用的知识库
3. 开始对话，AI会基于知识库回答

### 6.3 支持的文档格式

| 格式 | 说明 |
|------|------|
| PDF | 文档处理 |
| TXT | 纯文本 |
| DOCX | Word文档 |
| MD | Markdown文档 |
| CSV | 表格数据 |

---

## 七、插件系统

### 7.1 启用插件

**步骤**：
1. 进入设置 → 插件
2. 启用需要的插件
3. 配置插件参数

### 7.2 常用插件

| 插件 | 功能 |
|------|------|
| 网页搜索 | 联网搜索信息 |
| 图片生成 | 生成图片 |
| 代码执行 | 运行代码 |
| 天气查询 | 查询天气 |

### 7.3 自定义插件

可以编写自定义插件扩展功能：

```python
# 插件示例
def my_plugin(query: str) -> str:
    """自定义插件"""
    return f"处理结果: {query}"
```

---

## 八、高级配置

### 8.1 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| OLLAMA_BASE_URL | Ollama服务地址 | http://host.docker.internal:11434 |
| OPENAI_API_BASE_URL | OpenAI API地址 | https://api.openai.com/v1 |
| DATA_DIR | 数据存储目录 | /app/backend/data |
| WEBUI_SECRET_KEY | 密钥 | 随机生成 |

### 8.2 数据备份

```bash
# 备份数据卷
docker run --rm -v open-webui:/data -v $(pwd):/backup alpine tar czf /backup/open-webui-backup.tar.gz /data

# 恢复数据
docker run --rm -v open-webui:/data -v $(pwd):/backup alpine tar xzf /backup/open-webui-backup.tar.gz -C /
```

### 8.3 更新版本

```bash
# 拉取最新镜像
docker pull ghcr.io/open-webui/open-webui:main

# 重启容器
docker-compose down
docker-compose up -d
```

---

## 九、常见问题

### Q1: 无法连接Ollama？

**解决方案**：
```bash
# 确保Ollama正在运行
ollama serve

# 检查端口
curl http://localhost:11434/api/tags
```

### Q2: 忘记管理员密码？

**解决方案**：
```bash
# 重置密码
docker exec -it open-webui python -c "from apps.webui.models.auths import Auths; Auths.update_password_by_email('admin@example.com', 'new_password')"
```

### Q3: 如何修改端口？

**解决方案**：
```bash
# 修改端口映射
docker run -d -p 8080:8080 ...
```

---

## 十、学习资源

### 10.1 官方资源

| 资源 | 链接 |
|------|------|
| Open WebUI GitHub | https://github.com/open-webui/open-webui |
| 文档 | https://docs.openwebui.com/ |
| Docker Hub | https://hub.docker.com/r/ollama-webui/open-webui |

### 10.2 学习路径

1. **第一步**：Docker部署Open WebUI
2. **第二步**：创建管理员账号
3. **第三步**：选择模型开始对话
4. **第四步**：创建知识库
5. **第五步**：配置多用户管理

---

[← 上一篇](02-LM Studio桌面应用.md) | [返回目录](../README.md) | [下一篇 →](04-Lobe Chat部署.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
