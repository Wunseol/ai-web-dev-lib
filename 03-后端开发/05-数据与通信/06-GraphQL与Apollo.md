# GraphQL与Apollo

> **GraphQL与Apollo**：灵活的 API 查询语言，Facebook 开发，Apollo 生态完善，按需获取数据

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[GraphQL](https://graphql.org/) · [Apollo](https://www.apollographql.com/docs/) · [Apollo Server](https://www.apollographql.com/docs/apollo-server/)

---

## 一、GraphQL是什么

### 1.1 定义
**GraphQL** 是 Facebook（现 Meta）于 2015 年开源的 API 查询语言和运行时。客户端可以精确声明需要的数据结构，服务端按需返回，解决了 REST API 中过度获取（Over-fetching）和获取不足（Under-fetching）的问题。**Apollo** 是 GraphQL 生态中最流行的平台，提供 Apollo Server（服务端）和 Apollo Client（客户端）等完整工具链。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 按需查询 | 客户端精确指定需要的字段，不多不少 |
| 单端点 | 所有查询通过单一端点完成，减少请求次数 |
| 强类型 Schema | 类型系统定义数据契约，编译期检查 |
| 实时订阅 | Subscription 支持实时数据推送 |
| 自省 | Schema 可查询，支持自动生成文档和代码 |
| 版本演进 | 增量添加字段，无需版本号管理 |

### 1.3 版本信息
| 组件 | 版本 | 说明 |
|------|------|------|
| GraphQL 规范 | October 2021 | 最新正式规范 |
| Apollo Server | 4.x | 服务端框架 |
| Apollo Client | 3.x | 客户端库 |
| Apollo Federation | 2.x | 微服务联邦架构 |
| Apollo Router | 1.x | 高性能联邦网关 |

---

## 二、核心概念

### 2.1 Schema

Schema 是 GraphQL 的核心契约，定义了 API 的类型系统和操作入口。

```graphql
type Query {
  user(id: ID!): User
  users(page: Int, pageSize: Int): UserList!
  posts(tag: String): [Post!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}

type Subscription {
  messageAdded(roomId: ID!): Message!
}

type User {
  id: ID!
  name: String!
  email: String!
  avatar: String
  posts: [Post!]!
  createdAt: DateTime!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  tags: [String!]!
  createdAt: DateTime!
}

type UserList {
  items: [User!]!
  total: Int!
  page: Int!
  pageSize: Int!
}

input CreateUserInput {
  name: String!
  email: String!
  avatar: String
}

input UpdateUserInput {
  name: String
  email: String
  avatar: String
}

scalar DateTime
```

### 2.2 Query / Mutation / Subscription

| 操作类型 | 说明 | 典型场景 |
|----------|------|----------|
| Query | 查询数据，只读操作 | 获取用户列表、搜索文章 |
| Mutation | 修改数据，写操作 | 创建用户、更新文章、删除评论 |
| Subscription | 实时订阅，长连接 | 聊天消息、状态变更通知 |

**Query 示例：**
```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
    posts {
      id
      title
      createdAt
    }
  }
}
```

**Mutation 示例：**
```graphql
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    id
    name
    email
  }
}
```

**Subscription 示例：**
```graphql
subscription OnMessageAdded($roomId: ID!) {
  messageAdded(roomId: $roomId) {
    id
    content
    author {
      name
    }
    createdAt
  }
}
```

### 2.3 Resolver

Resolver 是 Schema 字段的实际执行函数，每个字段都可以有对应的 Resolver。

```typescript
import { Resolvers } from './generated/graphql';

export const resolvers: Resolvers = {
  Query: {
    user: async (_, { id }, context) => {
      return await context.dataSources.userRepo.findById(id);
    },
    users: async (_, { page = 1, pageSize = 20 }, context) => {
      const [items, total] = await context.dataSources.userRepo.findAndCount({
        skip: (page - 1) * pageSize,
        take: pageSize,
      });
      return { items, total, page, pageSize };
    },
    posts: async (_, { tag }, context) => {
      if (tag) {
        return await context.dataSources.postRepo.findByTag(tag);
      }
      return await context.dataSources.postRepo.findAll();
    },
  },
  Mutation: {
    createUser: async (_, { input }, context) => {
      return await context.dataSources.userRepo.create(input);
    },
    updateUser: async (_, { id, input }, context) => {
      return await context.dataSources.userRepo.update(id, input);
    },
    deleteUser: async (_, { id }, context) => {
      await context.dataSources.userRepo.delete(id);
      return true;
    },
  },
  User: {
    posts: async (parent, _, context) => {
      return await context.dataSources.postRepo.findByAuthorId(parent.id);
    },
  },
  Subscription: {
    messageAdded: {
      subscribe: (_, { roomId }, context) => {
        return context.pubsub.asyncIterableIterator(`MESSAGE_ADDED_${roomId}`);
      },
    },
  },
};
```

### 2.4 Apollo 生态

| 组件 | 说明 |
|------|------|
| Apollo Server | Node.js GraphQL 服务端框架 |
| Apollo Client | 前端 GraphQL 客户端（React/Vue/Angular） |
| Apollo Federation | 微服务联邦架构，多服务组合统一 Schema |
| Apollo Router | Rust 编写的高性能联邦网关 |
| Apollo Studio | 云端开发平台，Schema 注册、监控、追踪 |
| Apollo Codegen | 从 Schema 自动生成 TypeScript 类型 |

### 2.5 Federation（联邦架构）

Federation 允许多个独立 GraphQL 服务组合成统一 API，每个服务只负责自己的领域。

```typescript
import { buildSubgraphSchema } from '@apollo/subgraph';

const typeDefs = `#graphql
  extend schema
    @link(url: "https://specs.apollo.dev/federation/v2.8",
          import: ["@key", "@shareable"])

  type User @key(fields: "id") {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    user(id: ID!): User
    users: [User!]!
  }
`;

const schema = buildSubgraphSchema([{ typeDefs, resolvers }]);
```

---

## 三、安装与使用

### 3.1 Apollo Server 搭建

```bash
mkdir graphql-api && cd graphql-api
npm init -y
npm install @apollo/server graphql cors express
npm install -D typescript @types/node @types/cors tsx
```

**server.ts：**
```typescript
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import { ApolloServerPluginDrainHttpServer } from '@apollo/server/plugin/drainHttpServer';
import express from 'express';
import http from 'http';
import cors from 'cors';

const typeDefs = `#graphql
  type User {
    id: ID!
    name: String!
    email: String!
    createdAt: String!
  }

  type Query {
    users: [User!]!
    user(id: ID!): User
  }

  type Mutation {
    createUser(name: String!, email: String!): User!
  }
`;

const users = [
  { id: '1', name: 'Alice', email: 'alice@example.com', createdAt: '2026-01-01' },
  { id: '2', name: 'Bob', email: 'bob@example.com', createdAt: '2026-02-01' },
];

const resolvers = {
  Query: {
    users: () => users,
    user: (_, { id }) => users.find(u => u.id === id),
  },
  Mutation: {
    createUser: (_, { name, email }) => {
      const user = {
        id: String(users.length + 1),
        name,
        email,
        createdAt: new Date().toISOString(),
      };
      users.push(user);
      return user;
    },
  },
};

const app = express();
const httpServer = http.createServer(app);

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [ApolloServerPluginDrainHttpServer({ httpServer })],
});

await server.start();

app.use(
  '/graphql',
  cors(),
  express.json(),
  expressMiddleware(server),
);

await new Promise<void>(resolve => httpServer.listen({ port: 4000 }, resolve));
console.log('Server ready at http://localhost:4000/graphql');
```

### 3.2 Apollo Client 使用（React）

```bash
npm install @apollo/client graphql
```

```typescript
import { ApolloClient, InMemoryCache, gql } from '@apollo/client';

const client = new ApolloClient({
  uri: 'http://localhost:4000/graphql',
  cache: new InMemoryCache(),
});

const GET_USERS = gql`
  query GetUsers {
    users {
      id
      name
      email
    }
  }
`;

const CREATE_USER = gql`
  mutation CreateUser($name: String!, $email: String!) {
    createUser(name: $name, email: $email) {
      id
      name
      email
    }
  }
`;

const { data } = await client.query({ query: GET_USERS });
const result = await client.mutate({
  mutation: CREATE_USER,
  variables: { name: 'Charlie', email: 'charlie@example.com' },
});
```

### 3.3 运行项目

```bash
npx tsx server.ts
```

访问 `http://localhost:4000/graphql` 打开 Apollo Sandbox 进行查询测试。

---

## 四、与REST对比

| 维度 | GraphQL | REST |
|------|---------|------|
| 端点 | 单一端点 `/graphql` | 多个资源端点 `/users`, `/posts` |
| 数据获取 | 按需获取，精确控制 | 固定结构，可能过度或不足 |
| 请求次数 | 一次请求获取关联数据 | 可能需要多次请求 |
| 版本管理 | 增量演进，无需版本号 | URL 版本号 `/api/v1/`, `/api/v2/` |
| 缓存 | 需要客户端缓存策略（Apollo Cache） | HTTP 缓存天然支持 |
| 学习曲线 | 中等偏高，Schema + Resolver | 低，HTTP + JSON |
| 工具生态 | Apollo 生态完善 | 成熟，工具丰富 |
| 调试 | Apollo Sandbox / Playground | curl / Postman / Swagger |
| 文件上传 | 需要额外处理（multipart） | 原生支持 |
| 性能 | 复杂查询可能导致 N+1 问题 | 查询明确，性能可控 |
| 适用场景 | 前端驱动、多端适配、复杂关联 | 资源导向、简单 CRUD、公开 API |

---

## 五、适用场景

| 场景 | 说明 |
|------|------|
| 多端适配 | Web / 移动端 / 小程序按需获取不同字段 |
| 复杂关联数据 | 一次请求获取多层嵌套关联数据 |
| BFF 层 | 前端聚合多个后端服务的 API |
| 实时应用 | Subscription 支持实时数据推送 |
| 微服务联邦 | Federation 统一多服务 Schema |
| 低带宽环境 | 减少不必要数据传输 |

---

## 六、学习资源

### 官方文档
- [GraphQL 官方文档](https://graphql.org/learn/) - GraphQL 规范与教程
- [Apollo Server 文档](https://www.apollographql.com/docs/apollo-server/) - 服务端框架文档
- [Apollo Client 文档](https://www.apollographql.com/docs/react/) - 客户端库文档
- [Apollo Federation 文档](https://www.apollographql.com/docs/federation/) - 联邦架构文档

### 推荐教程
- [How to GraphQL](https://www.howtographql.com/) - 全栈 GraphQL 教程
- [Apollo 官方教程](https://www.apollographql.com/tutorials/) - Apollo 平台教程
- [GraphQL 最佳实践](https://graphql.org/learn/best-practices/) - 官方最佳实践
- [Schema 设计指南](https://www.apollographql.com/docs/technotes/Schemas/) - Schema 设计模式

---

[← 上一篇](05-Celery任务队列.md) | [下一篇 →](07-WebSocket实时通信.md) | [返回目录](../README.md)
