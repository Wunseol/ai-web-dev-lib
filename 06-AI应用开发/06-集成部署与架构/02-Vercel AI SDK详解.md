# Vercel AI SDK详解

> **Vercel AI SDK**：React/Next.js AI应用开发工具包

> **官方文档**：[Vercel AI SDK](https://sdk.vercel.ai/)
> **GitHub**：[vercel/ai](https://github.com/vercel/ai)
> **最新版本**：v6.0
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：Vercel AI SDK v6.0是重大版本更新，引入Agent支持、MCP完整支持等新特性。API可能随版本变化，请以[官方文档](https://sdk.vercel.ai/)为准。

📌 **版本要求**：
- Node.js >= 18.0
- ai >= 6.0
- Next.js >= 14.0

---

## 一、Vercel AI SDK是什么

### 1.1 定义

Vercel AI SDK是Vercel推出的开源工具包，用于在React/Next.js应用中快速集成AI功能。它提供了流式响应、多模型支持、工具调用等能力，是构建AI原生Web应用的首选方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 流式响应 | 原生支持SSE流式输出 |
| 多模型 | OpenAI、Anthropic、Google等统一接口 |
| React集成 | useChat、useCompletion等Hooks |
| 工具调用 | 支持Function Calling和MCP |
| RAG支持 | 内置嵌入和向量检索 |

### 1.3 模块组成

| 模块 | 说明 |
|------|------|
| AI SDK Core | 统一的模型调用接口 |
| AI SDK UI | React/Vue/Svelte Hooks |
| AI SDK RSC | React Server Components集成 |
| AI SDK MCP | MCP协议集成 |

---

## 二、快速上手

### 2.1 安装

```bash
npm install ai @ai-sdk/openai
```

### 2.2 基础对话

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('gpt-4.1'),
  prompt: '什么是AI Agent？',
});

console.log(text);
```

### 2.3 流式输出

```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = streamText({
  model: openai('gpt-4.1'),
  prompt: '写一首关于AI的诗',
});

for await (const chunk of result.textStream) {
  process.stdout.write(chunk);
}
```

---

## 三、React集成

### 3.1 useChat Hook

```tsx
'use client';
import { useChat } from 'ai/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat({
    api: '/api/chat',
  });

  return (
    <div>
      {messages.map((m) => (
        <div key={m.id}>
          <strong>{m.role}:</strong> {m.content}
        </div>
      ))}
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit">发送</button>
      </form>
    </div>
  );
}
```

### 3.2 API路由

```typescript
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4.1'),
    messages,
  });

  return result.toDataStreamResponse();
}
```

---

## 四、工具调用

### 4.1 定义工具

```typescript
import { generateText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const result = await generateText({
  model: openai('gpt-4.1'),
  tools: {
    weather: tool({
      description: '获取指定城市的天气',
      parameters: z.object({
        city: z.string().describe('城市名称'),
      }),
      execute: async ({ city }) => {
        return { city, temperature: '25°C', condition: '晴天' };
      },
    }),
  },
  prompt: '北京今天天气怎么样？',
});
```

### 4.2 MCP集成

```typescript
import { experimental_createMCPClient } from 'ai';

const mcpClient = await experimental_createMCPClient({
  transport: {
    type: 'sse',
    url: 'http://localhost:8080/sse',
  },
});

const tools = await mcpClient.tools();

const result = await generateText({
  model: openai('gpt-4.1'),
  tools,
  prompt: '读取当前目录的文件列表',
});
```

---

## 五、多模型支持

```typescript
import { anthropic } from '@ai-sdk/anthropic';
import { google } from '@ai-sdk/google';

// 使用Claude
const result1 = await generateText({
  model: anthropic('claude-3.7-sonnet'),
  prompt: '你好',
});

// 使用Gemini
const result2 = await generateText({
  model: google('gemini-2.5-flash'),
  prompt: '你好',
});
```

---

## 六、最佳实践

1. **流式优先**：AI应用务必使用流式响应提升用户体验
2. **错误边界**：React组件中添加ErrorBoundary处理AI调用失败
3. **速率限制**：API路由中添加速率限制
4. **缓存策略**：对相同请求实施缓存减少API调用
5. **类型安全**：使用Zod定义工具参数，确保类型安全

---

## 七、学习资源

- [Vercel AI SDK文档](https://sdk.vercel.ai/docs)
- [GitHub仓库](https://github.com/vercel/ai)
- [示例项目](https://sdk.vercel.ai/examples)

---

[← 上一篇](01-Computer Use与Operator.md) | [返回目录](../README.md) | [下一篇 →](03-Hermes Agent详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
