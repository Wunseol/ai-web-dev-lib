# WebSocket实时通信

> **WebSocket实时通信**：实时双向通信协议，全双工低延迟，Socket.IO 框架简化开发

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) · [Socket.IO](https://socket.io/) · [ws](https://github.com/websockets/ws)

---

## 一、WebSocket是什么

### 1.1 定义
**WebSocket** 是一种在单个 TCP 连接上进行全双工通信的网络协议，于 2011 年成为 RFC 6455 标准。与 HTTP 的请求-响应模式不同，WebSocket 建立连接后，客户端和服务端可以随时向对方发送数据，无需重复建立连接，非常适合实时通信场景。**Socket.IO** 是基于 WebSocket 的实时通信框架，在 WebSocket 基础上增加了房间、命名空间、自动重连、降级传输等高级功能。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 全双工 | 客户端和服务端可同时发送和接收数据 |
| 低延迟 | 建立连接后无需重复握手，实时传输 |
| 轻量协议 | 帧头最小 2 字节，开销极小 |
| 持久连接 | 一次握手，持续通信 |
| 二进制支持 | 支持文本帧和二进制帧 |
| 跨域支持 | 支持跨域连接 |

### 1.3 版本信息
| 组件 | 版本 | 说明 |
|------|------|------|
| WebSocket 协议 | RFC 6455 | IETF 标准，稳定 |
| Socket.IO | 4.x | 服务端 + 客户端框架 |
| ws | 8.x | Node.js 轻量 WebSocket 库 |
| WebSocket API | - | 浏览器原生 API |

---

## 二、核心概念

### 2.1 全双工通信

HTTP 是半双工协议，客户端发起请求，服务端响应；WebSocket 是全双工协议，连接建立后双方可以独立发送数据。

```
HTTP 模式：
Client → Request → Server
Client ← Response ← Server
（每次通信都需要重新发起请求）

WebSocket 模式：
Client ↔ 持久连接 ↔ Server
（连接建立后，双方随时可以发送数据）
```

### 2.2 握手协议

WebSocket 连接通过 HTTP Upgrade 机制建立：

```http
GET /ws HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

服务端响应：
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

握手成功后，协议从 HTTP 切换为 WebSocket，开始全双工通信。

### 2.3 Socket.IO

Socket.IO 是 WebSocket 的上层框架，提供更丰富的功能：

| 功能 | 说明 |
|------|------|
| 自动降级 | WebSocket 不可用时自动降级为 HTTP 长轮询 |
| 自动重连 | 断线自动重连，可配置重连策略 |
| 房间 | 将连接分组，向特定组广播消息 |
| 命名空间 | 逻辑隔离不同通信通道 |
| 事件机制 | 基于事件的 API，比原生 WebSocket 更易用 |
| 中间件 | 支持认证、日志等中间件 |

### 2.4 房间与命名空间

**房间（Room）**：将 Socket 连接分组，支持向特定房间广播消息。

**命名空间（Namespace）**：在同一个连接上创建逻辑隔离的通信通道，类似 REST API 的路径前缀。

| 概念 | 说明 | 典型场景 |
|------|------|----------|
| Room | 连接分组，广播消息 | 聊天室、游戏房间 |
| Namespace | 逻辑隔离通道 | /chat、/game、/notification |

---

## 三、安装与使用

### 3.1 原生 WebSocket（Node.js ws 库）

```bash
npm install ws
```

**服务端：**
```javascript
const { WebSocketServer } = require('ws');

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('Client connected');

  ws.on('message', (data) => {
    console.log('Received:', data.toString());
    ws.send(`Echo: ${data}`);
  });

  ws.on('close', () => {
    console.log('Client disconnected');
  });

  ws.send('Welcome to WebSocket server');
});

setInterval(() => {
  wss.clients.forEach((client) => {
    if (client.readyState === 1) {
      client.send(JSON.stringify({ type: 'heartbeat', time: Date.now() }));
    }
  });
}, 30000);
```

**浏览器客户端：**
```javascript
const ws = new WebSocket('ws://localhost:8080');

ws.onopen = () => {
  console.log('Connected');
  ws.send('Hello, Server!');
};

ws.onmessage = (event) => {
  console.log('Message:', event.data);
};

ws.onclose = () => {
  console.log('Disconnected');
};

ws.onerror = (error) => {
  console.error('Error:', error);
};
```

### 3.2 Socket.IO 服务端

```bash
npm install socket.io
```

**服务端（与 Express 集成）：**
```javascript
const express = require('express');
const { createServer } = require('http');
const { Server } = require('socket.io');

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, {
  cors: { origin: '*' },
});

io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  if (isValidToken(token)) {
    socket.data.user = decodeToken(token);
    next();
  } else {
    next(new Error('Authentication failed'));
  }
});

io.on('connection', (socket) => {
  console.log(`User connected: ${socket.id}`);

  socket.on('join-room', (roomId) => {
    socket.join(roomId);
    socket.to(roomId).emit('user-joined', { userId: socket.id });
  });

  socket.on('leave-room', (roomId) => {
    socket.leave(roomId);
    socket.to(roomId).emit('user-left', { userId: socket.id });
  });

  socket.on('chat-message', (data) => {
    io.to(data.roomId).emit('chat-message', {
      userId: socket.id,
      message: data.message,
      timestamp: Date.now(),
    });
  });

  socket.on('typing', (roomId) => {
    socket.to(roomId).emit('user-typing', { userId: socket.id });
  });

  socket.on('disconnect', (reason) => {
    console.log(`User disconnected: ${socket.id}, reason: ${reason}`);
  });
});

const chatNamespace = io.of('/chat');
chatNamespace.on('connection', (socket) => {
  console.log(`Chat namespace: ${socket.id} connected`);
  socket.on('message', (msg) => {
    chatNamespace.emit('message', msg);
  });
});

httpServer.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### 3.3 Socket.IO 客户端

```bash
npm install socket.io-client
```

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000', {
  auth: { token: 'user-auth-token' },
  reconnection: true,
  reconnectionAttempts: 10,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
});

socket.on('connect', () => {
  console.log('Connected:', socket.id);
  socket.emit('join-room', 'room-1');
});

socket.on('chat-message', (data) => {
  console.log(`${data.userId}: ${data.message}`);
});

socket.emit('chat-message', {
  roomId: 'room-1',
  message: 'Hello, everyone!',
});

socket.on('disconnect', () => {
  console.log('Disconnected');
});

const chatSocket = io('http://localhost:3000/chat', {
  auth: { token: 'user-auth-token' },
});

chatSocket.on('message', (msg) => {
  console.log('Chat message:', msg);
});
```

### 3.4 Python WebSocket（FastAPI 集成）

```bash
pip install fastapi uvicorn websockets
```

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)

    async def broadcast(self, message: str):
        for connection in self.active_connections:
            await connection.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: str):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(f"Client {client_id}: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        await manager.broadcast(f"Client {client_id} left")
```

---

## 四、与HTTP轮询对比

| 维度 | WebSocket | HTTP 长轮询 | HTTP 短轮询 |
|------|-----------|-------------|-------------|
| 通信方式 | 全双工 | 半双工 | 半双工 |
| 连接 | 持久连接 | 反复建立连接 | 反复建立连接 |
| 实时性 | 极高，毫秒级 | 较高，秒级 | 低，取决于轮询间隔 |
| 延迟 | 极低 | 中等 | 高 |
| 服务器资源 | 连接保持，内存占用 | 频繁创建销毁 | 频繁创建销毁 |
| 带宽消耗 | 低，帧头小 | 较高，HTTP 头重复 | 高，大量无效请求 |
| 浏览器支持 | 全部现代浏览器 | 全部 | 全部 |
| 代理/防火墙 | 部分环境可能被拦截 | 兼容性好 | 兼容性好 |
| 复杂度 | 中等 | 低 | 最低 |
| 适用场景 | 实时聊天、游戏、协作 | 兼容性要求高的场景 | 低频更新场景 |

---

## 五、适用场景

| 场景 | 说明 |
|------|------|
| 即时聊天 | 一对一、群组聊天，消息实时推送 |
| 在线协作 | 文档协同编辑、白板协作 |
| 实时游戏 | 多人在线游戏，状态同步 |
| 实时监控 | 服务器监控面板、IoT 设备状态 |
| 金融行情 | 股票行情、交易数据实时推送 |
| 通知推送 | 系统通知、消息提醒 |
| 直播互动 | 弹幕、点赞、礼物 |
| 位置追踪 | 物流追踪、车辆定位 |

---

## 六、学习资源

### 官方文档
- [MDN WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) - 浏览器原生 API
- [Socket.IO 官方文档](https://socket.io/docs/v4/) - Socket.IO 框架文档
- [ws 文档](https://github.com/websockets/ws) - Node.js WebSocket 库
- [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) - WebSocket 协议规范

### 推荐教程
- [Socket.IO 入门教程](https://socket.io/get-started/) - 官方入门指南
- [WebSocket 实战](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/WebSocket) - MDN 教程
- [FastAPI WebSocket](https://fastapi.tiangolo.com/advanced/websockets/) - FastAPI 集成教程
- [WebSocket 与 Socket.IO 对比](https://socket.io/docs/v4/#What-Socket-IO-is-not) - 差异说明

---

[← 上一篇](06-GraphQL与Apollo.md) | [下一篇 →](08-Nacos与Consul服务发现.md) | [返回目录](../README.md)
