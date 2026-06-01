# Computer Use与Operator

> **Computer Use与Operator**：AI Agent的计算机操作能力

> **官方文档**：[Anthropic Computer Use](https://docs.anthropic.com/en/docs/build-with-claude/computer-use) · [OpenAI Operator](https://openai.com/index/introducing-operator/)
> **GitHub**：[anthropics/anthropic-quickstarts](https://github.com/anthropics/anthropic-quickstarts) · [openai/openai-node](https://github.com/openai/openai-node)
> **最新版本**：Claude 3.5 Sonnet（Computer Use）· Operator（Research Preview）
> **文档版本**：v1.0
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- Computer Use和Operator均为新功能，API可能随版本变化
- Computer Use目前仅支持Claude 3.5 Sonnet和Claude 3.5 Haiku
- Operator目前为Research Preview，功能可能调整
- 安全限制和使用策略可能随时更新

📌 **版本要求**：
- Python >= 3.10
- anthropic >= 0.39.0（Computer Use）
- openai >= 1.0.0（Operator API）
- Docker >= 24.0（推荐用于沙箱环境）

## 前置知识

学习本文档前，建议先掌握：
- [ ] AI基础技术-LLM API调用
- [ ] AI Agent开发基础
- [ ] Python异步编程

---

## 1. 工具简介

### 1.1 什么是Computer Use

Computer Use是Anthropic推出的功能，允许Claude直接操作计算机界面。Claude可以：
- 查看屏幕截图
- 移动鼠标、点击、输入文字
- 执行多步骤任务
- 与桌面应用程序交互

### 1.2 什么是Operator

Operator是OpenAI推出的自主操作Agent，可以：
- 浏览网页
- 填写表单
- 执行在线任务
- 与Web应用交互

### 1.3 对比

| 特性 | Computer Use | Operator |
|------|--------------|----------|
| 提供商 | Anthropic | OpenAI |
| 操作对象 | 桌面应用 | Web应用 |
| 模型 | Claude 3.5 | GPT-4o |
| 访问方式 | API | ChatGPT Pro |
| 安全模式 | 沙箱推荐 | 内置安全 |

---

## 2. 环境准备

### 2.1 安装依赖

```bash
# Computer Use (Anthropic)
pip install anthropic

# Operator (OpenAI)
pip install openai
```

### 2.2 API密钥配置

```python
import os

# Anthropic API密钥
os.environ["ANTHROPIC_API_KEY"] = "your-api-key"

# OpenAI API密钥
os.environ["OPENAI_API_KEY"] = "your-api-key"
```

---

## 3. Computer Use基本使用

### 3.1 基本示例

```python
import anthropic

client = anthropic.Anthropic()

# 定义工具
computer_use_tools = [
    {
        "type": "computer_20241022",
        "display_width_px": 1920,
        "display_height_px": 1080,
        "display_number": 1,
    }
]

# 发送请求
message = client.beta.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    tools=computer_use_tools,
    messages=[
        {
            "role": "user",
            "content": "请打开记事本并输入'Hello World'"
        }
    ],
    betas=["computer-use-2024-10-22"],
)

print(message.content)
```

### 3.2 处理工具调用

```python
def handle_computer_action(action):
    action_type = action.type
    
    if action_type == "mouse_move":
        pyautogui.moveTo(action.coordinate[0], action.coordinate[1])
    elif action_type == "left_click":
        pyautogui.click()
    elif action_type == "type":
        pyautogui.write(action.text)
    elif action_type == "key":
        pyautogui.press(action.key)
    elif action_type == "screenshot":
        return pyautogui.screenshot()
```

---

## 4. Operator基本使用

### 4.1 通过ChatGPT使用

Operator目前通过ChatGPT Pro订阅访问：
1. 登录ChatGPT
2. 选择Operator模式
3. 描述要执行的任务
4. 监督Agent执行

### 4.2 API使用（预览）

```python
from openai import OpenAI

client = OpenAI()

# Operator API调用（预览版）
response = client.responses.create(
    model="computer-use-preview",
    input="请在Amazon上搜索Python书籍并添加到购物车",
)
```

---

## 5. 安全注意事项

### 5.1 沙箱环境

**强烈建议**在沙箱环境中运行Computer Use：

```bash
# 使用Docker创建沙箱
docker run -d \
  --name computer-use-sandbox \
  -e ANTHROPIC_API_KEY=your-key \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -e DISPLAY=$DISPLAY \
  anthropics/anthropic-quickstarts:computer-use
```

### 5.2 权限控制

- 限制网络访问
- 限制文件系统访问
- 监控操作日志
- 设置操作确认机制

### 5.3 敏感操作

对于敏感操作（支付、删除等），建议：
- 要求用户确认
- 记录操作日志
- 设置操作限额

---

## 6. 常见问题

| 问题 | 解决方案 |
|------|----------|
| 屏幕截图失败 | 检查显示权限，确保X11转发正确 |
| 鼠标移动不准确 | 校准屏幕分辨率参数 |
| API调用超时 | 增加max_tokens，检查网络连接 |
| 权限被拒绝 | 检查API密钥权限和账户配额 |

---

## 7. 相关资源

- [Anthropic Computer Use文档](https://docs.anthropic.com/en/docs/build-with-claude/computer-use)
- [OpenAI Operator介绍](https://openai.com/index/introducing-operator/)
- [Computer Use示例代码](https://github.com/anthropics/anthropic-quickstarts/tree/main/computer-use-demo)

[返回目录](../README.md) | [下一篇 →](02-Vercel AI SDK详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
