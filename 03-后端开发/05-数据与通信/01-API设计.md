# API设计

> **API设计**：RESTful与GraphQL接口设计

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[RESTful API设计指南](https://restfulapi.net/) | [OpenAPI规范](https://swagger.io/specification/) | [GraphQL中文](https://graphql.cn/)

API设计是后端开发的核心技能，定义前后端交互接口规范。

---

## 一、是什么

API（Application Programming Interface）是应用程序编程接口，定义了软件组件之间的交互方式。

### 应用场景

| 场景 | 说明 |
|------|------|
| Web应用 | 前后端分离架构 |
| 移动应用 | App后端接口 |
| 第三方集成 | 开放API |
| 微服务 | 服务间通信 |

---

## 二、RESTful API设计规范

### 2.1 URL设计规范

**基本原则**：
- 使用名词而非动词
- 使用复数形式
- 使用小写字母和连字符
- 表达资源层级关系

**URL设计示例**：

```
# 推荐写法
GET    /api/v1/users           # 获取用户列表
GET    /api/v1/users/{id}      # 获取单个用户
POST   /api/v1/users           # 创建用户
PUT    /api/v1/users/{id}      # 更新用户（全量）
PATCH  /api/v1/users/{id}      # 更新用户（部分）
DELETE /api/v1/users/{id}      # 删除用户

# 资源层级关系
GET    /api/v1/users/{id}/orders        # 获取用户的订单列表
GET    /api/v1/users/{id}/orders/{oid}  # 获取用户的特定订单

# 不推荐写法
GET    /api/v1/getUsers        # 不要在URL中使用动词
GET    /api/v1/user            # 使用复数形式
GET    /api/v1/user_info       # 使用连字符而非下划线
```

**查询参数设计**：

```
# 过滤
GET /api/v1/users?status=active&role=admin

# 分页
GET /api/v1/users?page=1&page_size=20
GET /api/v1/users?offset=0&limit=20

# 排序
GET /api/v1/users?sort=created_at&order=desc

# 字段选择
GET /api/v1/users?fields=id,name,email

# 搜索
GET /api/v1/users?search=john
```

### 2.2 HTTP方法语义

| 方法 | 语义 | 幂等性 | 安全性 | 示例 |
|------|------|--------|--------|------|
| GET | 获取资源 | 是 | 是 | 获取用户列表 |
| POST | 创建资源 | 否 | 否 | 创建新用户 |
| PUT | 全量更新 | 是 | 否 | 更新用户全部信息 |
| PATCH | 部分更新 | 是 | 否 | 更新用户部分信息 |
| DELETE | 删除资源 | 是 | 否 | 删除用户 |
| HEAD | 获取头信息 | 是 | 是 | 检查资源是否存在 |
| OPTIONS | 获取支持的方法 | 是 | 是 | CORS预检请求 |

### 2.3 HTTP状态码

**成功响应（2xx）**：

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 OK | 请求成功 | GET、PUT、PATCH成功 |
| 201 Created | 创建成功 | POST创建资源成功 |
| 202 Accepted | 已接受 | 异步任务已接受 |
| 204 No Content | 无内容 | DELETE成功或PUT无返回 |

**客户端错误（4xx）**：

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 400 Bad Request | 请求格式错误 | 参数验证失败 |
| 401 Unauthorized | 未认证 | 缺少或无效的认证 |
| 403 Forbidden | 禁止访问 | 无权限访问资源 |
| 404 Not Found | 资源不存在 | 请求的资源不存在 |
| 405 Method Not Allowed | 方法不允许 | 不支持的HTTP方法 |
| 409 Conflict | 冲突 | 资源状态冲突 |
| 422 Unprocessable Entity | 无法处理 | 语义错误 |
| 429 Too Many Requests | 请求过多 | 触发限流 |

**服务端错误（5xx）**：

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 500 Internal Server Error | 服务器错误 | 未知的服务器错误 |
| 502 Bad Gateway | 网关错误 | 上游服务不可用 |
| 503 Service Unavailable | 服务不可用 | 服务维护或过载 |
| 504 Gateway Timeout | 网关超时 | 上游服务超时 |

### 2.4 请求响应格式

**请求格式**：

```http
# JSON格式（推荐）
POST /api/v1/users HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "name": "张三",
  "email": "zhangsan@example.com",
  "age": 25
}

# Form-Data格式
POST /api/v1/upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="avatar.jpg"
Content-Type: image/jpeg

[binary data]
------WebKitFormBoundary--
```

**响应格式**：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "name": "张三",
    "email": "zhangsan@example.com",
    "created_at": "2026-04-28T10:30:00Z"
  },
  "timestamp": 1714297800000
}
```

**分页响应格式**：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "items": [
      {"id": 1, "name": "用户1"},
      {"id": 2, "name": "用户2"}
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 100,
      "total_pages": 5
    }
  }
}
```

**错误响应格式**：

```json
{
  "code": 400,
  "message": "参数验证失败",
  "errors": [
    {
      "field": "email",
      "message": "邮箱格式不正确"
    },
    {
      "field": "age",
      "message": "年龄必须大于0"
    }
  ],
  "timestamp": 1714297800000
}
```

---

## 三、RESTful API设计示例

### 3.1 用户资源API完整示例

**用户资源数据模型**：

```json
{
  "id": 1,
  "username": "zhangsan",
  "email": "zhangsan@example.com",
  "nickname": "张三",
  "avatar": "https://example.com/avatars/1.jpg",
  "status": "active",
  "role": "user",
  "created_at": "2026-04-28T10:30:00Z",
  "updated_at": "2026-04-28T10:30:00Z"
}
```

**API接口设计**：

| 方法 | URL | 说明 | 请求体 | 响应 |
|------|-----|------|--------|------|
| GET | /api/v1/users | 获取用户列表 | - | 用户列表+分页 |
| GET | /api/v1/users/{id} | 获取单个用户 | - | 用户详情 |
| POST | /api/v1/users | 创建用户 | 用户信息 | 创建的用户 |
| PUT | /api/v1/users/{id} | 全量更新用户 | 完整用户信息 | 更新后的用户 |
| PATCH | /api/v1/users/{id} | 部分更新用户 | 部分用户信息 | 更新后的用户 |
| DELETE | /api/v1/users/{id} | 删除用户 | - | 204 No Content |

**Express.js 实现示例**：

```javascript
const express = require('express');
const router = express.Router();

router.get('/users', async (req, res) => {
  const { page = 1, page_size = 20, status, search } = req.query;
  
  const where = {};
  if (status) where.status = status;
  if (search) where.username = { [Op.like]: `%${search}%` };
  
  const { count, rows } = await User.findAndCountAll({
    where,
    offset: (page - 1) * page_size,
    limit: parseInt(page_size),
    order: [['created_at', 'DESC']]
  });
  
  res.json({
    code: 200,
    message: 'success',
    data: {
      items: rows,
      pagination: {
        page: parseInt(page),
        page_size: parseInt(page_size),
        total: count,
        total_pages: Math.ceil(count / page_size)
      }
    }
  });
});

router.get('/users/:id', async (req, res) => {
  const user = await User.findByPk(req.params.id);
  if (!user) {
    return res.status(404).json({
      code: 404,
      message: '用户不存在'
    });
  }
  res.json({ code: 200, message: 'success', data: user });
});

router.post('/users', async (req, res) => {
  const { username, email, password } = req.body;
  
  const existUser = await User.findOne({ where: { email } });
  if (existUser) {
    return res.status(409).json({
      code: 409,
      message: '邮箱已被注册'
    });
  }
  
  const user = await User.create({ username, email, password });
  res.status(201).json({
    code: 201,
    message: '创建成功',
    data: user
  });
});

router.put('/users/:id', async (req, res) => {
  const user = await User.findByPk(req.params.id);
  if (!user) {
    return res.status(404).json({ code: 404, message: '用户不存在' });
  }
  
  await user.update(req.body);
  res.json({ code: 200, message: '更新成功', data: user });
});

router.patch('/users/:id', async (req, res) => {
  const user = await User.findByPk(req.params.id);
  if (!user) {
    return res.status(404).json({ code: 404, message: '用户不存在' });
  }
  
  const allowedFields = ['nickname', 'avatar', 'status'];
  const updates = {};
  for (const field of allowedFields) {
    if (req.body[field] !== undefined) {
      updates[field] = req.body[field];
    }
  }
  
  await user.update(updates);
  res.json({ code: 200, message: '更新成功', data: user });
});

router.delete('/users/:id', async (req, res) => {
  const user = await User.findByPk(req.params.id);
  if (!user) {
    return res.status(404).json({ code: 404, message: '用户不存在' });
  }
  
  await user.destroy();
  res.status(204).send();
});

module.exports = router;
```

---

## 四、OpenAPI/Swagger文档

> ⚠️ **时效性说明**：当前OpenAPI最新版本为 **3.1.0**，以下示例基于此版本编写。版本更新请参考 [OpenAPI官方规范](https://swagger.io/specification/)。

### 4.1 OpenAPI规范基础

**OpenAPI规范（OAS）** 是描述RESTful API的标准格式，支持JSON和YAML两种格式。

**文档结构**：

| 字段 | 必需 | 说明 |
|------|------|------|
| openapi | 是 | OpenAPI版本号 |
| info | 是 | API基本信息 |
| servers | 否 | 服务器地址列表 |
| paths | 是 | API路径定义 |
| components | 否 | 可复用组件 |
| security | 否 | 全局安全配置 |
| tags | 否 | 标签分组 |

### 4.2 OpenAPI规范示例（YAML格式）

```yaml
openapi: 3.1.0
info:
  title: 用户管理API
  description: 用户资源的增删改查接口文档
  version: 1.0.0
  contact:
    name: API支持
    email: support@example.com
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

servers:
  - url: https://api.example.com/v1
    description: 生产环境
  - url: https://dev-api.example.com/v1
    description: 开发环境

tags:
  - name: users
    description: 用户管理相关接口
  - name: auth
    description: 认证相关接口

paths:
  /users:
    get:
      tags:
        - users
      summary: 获取用户列表
      description: 支持分页、过滤、排序
      operationId: getUsers
      parameters:
        - name: page
          in: query
          description: 页码
          schema:
            type: integer
            default: 1
            minimum: 1
        - name: page_size
          in: query
          description: 每页数量
          schema:
            type: integer
            default: 20
            minimum: 1
            maximum: 100
        - name: status
          in: query
          description: 用户状态
          schema:
            type: string
            enum: [active, inactive, banned]
        - name: search
          in: query
          description: 搜索关键词
          schema:
            type: string
      responses:
        '200':
          description: 成功返回用户列表
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserListResponse'
        '400':
          description: 请求参数错误
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: 未授权
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
      security:
        - bearerAuth: []

    post:
      tags:
        - users
      summary: 创建用户
      description: 创建新用户账号
      operationId: createUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: 用户创建成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
        '400':
          description: 请求参数错误
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '409':
          description: 邮箱或用户名已存在
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

  /users/{id}:
    get:
      tags:
        - users
      summary: 获取单个用户
      operationId: getUserById
      parameters:
        - name: id
          in: path
          required: true
          description: 用户ID
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: 成功返回用户信息
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
        '404':
          description: 用户不存在
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

    put:
      tags:
        - users
      summary: 全量更新用户
      operationId: updateUser
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateUserRequest'
      responses:
        '200':
          description: 更新成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'

    delete:
      tags:
        - users
      summary: 删除用户
      operationId: deleteUser
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: 删除成功
        '404':
          description: 用户不存在

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          format: int64
          description: 用户ID
        username:
          type: string
          description: 用户名
          minLength: 3
          maxLength: 50
        email:
          type: string
          format: email
          description: 邮箱地址
        nickname:
          type: string
          description: 昵称
        avatar:
          type: string
          format: uri
          description: 头像URL
        status:
          type: string
          enum: [active, inactive, banned]
          default: active
        role:
          type: string
          enum: [user, admin]
          default: user
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
      required:
        - id
        - username
        - email

    CreateUserRequest:
      type: object
      required:
        - username
        - email
        - password
      properties:
        username:
          type: string
          minLength: 3
          maxLength: 50
        email:
          type: string
          format: email
        password:
          type: string
          format: password
          minLength: 8
        nickname:
          type: string

    UpdateUserRequest:
      type: object
      properties:
        username:
          type: string
        nickname:
          type: string
        avatar:
          type: string
        status:
          type: string
          enum: [active, inactive, banned]

    UserResponse:
      type: object
      properties:
        code:
          type: integer
          example: 200
        message:
          type: string
          example: success
        data:
          $ref: '#/components/schemas/User'

    UserListResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          type: object
          properties:
            items:
              type: array
              items:
                $ref: '#/components/schemas/User'
            pagination:
              type: object
              properties:
                page:
                  type: integer
                page_size:
                  type: integer
                total:
                  type: integer
                total_pages:
                  type: integer

    ErrorResponse:
      type: object
      properties:
        code:
          type: integer
          example: 400
        message:
          type: string
          example: 参数验证失败
        errors:
          type: array
          items:
            type: object
            properties:
              field:
                type: string
              message:
                type: string

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT认证令牌
```

### 4.3 Swagger UI使用方法

**安装Swagger UI**：

```bash
npm install swagger-ui-express yamljs
```

**Express.js集成示例**：

```javascript
const express = require('express');
const swaggerUi = require('swagger-ui-express');
const YAML = require('yamljs');
const app = express();

const swaggerDocument = YAML.load('./openapi.yaml');

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument, {
  customCss: '.swagger-ui .topbar { display: none }',
  customSiteTitle: 'API文档'
}));

app.listen(3000, () => {
  console.log('API文档地址: http://localhost:3000/api-docs');
});
```

**访问Swagger UI**：
- 打开浏览器访问 `http://localhost:3000/api-docs`
- 可以直接在页面上测试API接口
- 支持在线调试和参数填写

---

## 五、GraphQL基础

> ⚠️ **时效性说明**：GraphQL规范持续更新，最新稳定版本信息请参考 [GraphQL官方文档](https://graphql.cn/)。

### 5.1 GraphQL核心概念

| 概念 | 说明 |
|------|------|
| Schema | 类型定义，描述API的数据模型 |
| Query | 查询操作，获取数据（类似GET） |
| Mutation | 修改操作，变更数据（类似POST/PUT/DELETE） |
| Subscription | 订阅操作，实时数据推送 |
| Resolver | 解析器，处理字段请求的函数 |
| Type | 类型系统，包括标量类型和对象类型 |

### 5.2 Schema定义

**基础类型**：

```graphql
type User {
  id: ID!
  username: String!
  email: String!
  nickname: String
  avatar: String
  status: UserStatus!
  role: UserRole!
  posts: [Post!]!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
  createdAt: DateTime!
}

type Comment {
  id: ID!
  content: String!
  author: User!
  post: Post!
  createdAt: DateTime!
}

enum UserStatus {
  ACTIVE
  INACTIVE
  BANNED
}

enum UserRole {
  USER
  ADMIN
}

scalar DateTime

type Query {
  user(id: ID!): User
  users(page: Int, pageSize: Int, status: UserStatus): UserConnection!
  post(id: ID!): Post
  posts(page: Int, pageSize: Int): PostConnection!
  me: User
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
  createPost(input: CreatePostInput!): Post!
  updatePost(id: ID!, input: UpdatePostInput!): Post!
  deletePost(id: ID!): Boolean!
  login(email: String!, password: String!): AuthPayload!
}

type Subscription {
  onPostCreated: Post!
  onCommentAdded(postId: ID!): Comment!
}

input CreateUserInput {
  username: String!
  email: String!
  password: String!
  nickname: String
}

input UpdateUserInput {
  username: String
  nickname: String
  avatar: String
  status: UserStatus
}

input CreatePostInput {
  title: String!
  content: String!
}

input UpdatePostInput {
  title: String
  content: String
}

type UserConnection {
  items: [User!]!
  total: Int!
  page: Int!
  pageSize: Int!
  totalPages: Int!
}

type PostConnection {
  items: [Post!]!
  total: Int!
  page: Int!
  pageSize: Int!
  totalPages: Int!
}

type AuthPayload {
  token: String!
  user: User!
}
```

### 5.3 Query查询示例

**基础查询**：

```graphql
query GetUser {
  user(id: "1") {
    id
    username
    email
    nickname
    status
  }
}
```

**嵌套查询**：

```graphql
query GetUserWithPosts {
  user(id: "1") {
    id
    username
    email
    posts {
      id
      title
      content
      createdAt
    }
  }
}
```

**带参数查询**：

```graphql
query GetUsers($page: Int, $pageSize: Int, $status: UserStatus) {
  users(page: $page, pageSize: $pageSize, status: $status) {
    items {
      id
      username
      email
      status
    }
    total
    page
    pageSize
    totalPages
  }
}
```

**查询变量**：

```json
{
  "page": 1,
  "pageSize": 10,
  "status": "ACTIVE"
}
```

**多查询组合**：

```graphql
query GetDashboard {
  me {
    id
    username
    email
  }
  users(page: 1, pageSize: 5) {
    items {
      id
      username
    }
    total
  }
  posts(page: 1, pageSize: 5) {
    items {
      id
      title
    }
    total
  }
}
```

### 5.4 Mutation变更示例

**创建用户**：

```graphql
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    id
    username
    email
    nickname
    status
    createdAt
  }
}
```

```json
{
  "input": {
    "username": "lisi",
    "email": "lisi@example.com",
    "password": "password123",
    "nickname": "李四"
  }
}
```

**更新用户**：

```graphql
mutation UpdateUser($id: ID!, $input: UpdateUserInput!) {
  updateUser(id: $id, input: $input) {
    id
    username
    nickname
    status
    updatedAt
  }
}
```

**登录认证**：

```graphql
mutation Login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    token
    user {
      id
      username
      email
      role
    }
  }
}
```

### 5.5 Resolver实现示例

```javascript
const { ApolloServer, gql } = require('apollo-server-express');

const typeDefs = gql`
  type User {
    id: ID!
    username: String!
    email: String!
    posts: [Post!]!
  }
  
  type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
  }
  
  type Query {
    user(id: ID!): User
    users: [User!]!
  }
  
  type Mutation {
    createUser(username: String!, email: String!): User!
  }
`;

const resolvers = {
  Query: {
    user: async (_, { id }, { dataSources }) => {
      return dataSources.userAPI.getUserById(id);
    },
    users: async (_, __, { dataSources }) => {
      return dataSources.userAPI.getAllUsers();
    }
  },
  Mutation: {
    createUser: async (_, { username, email }, { dataSources }) => {
      return dataSources.userAPI.createUser({ username, email });
    }
  },
  User: {
    posts: async (user, _, { dataSources }) => {
      return dataSources.postAPI.getPostsByUserId(user.id);
    }
  },
  Post: {
    author: async (post, _, { dataSources }) => {
      return dataSources.userAPI.getUserById(post.authorId);
    }
  }
};

const server = new ApolloServer({
  typeDefs,
  resolvers,
  context: ({ req }) => {
    const token = req.headers.authorization || '';
    return { token };
  }
});
```

---

## 六、JWT认证

### 6.1 JWT结构

JWT（JSON Web Token）由三部分组成，用点号分隔：

```
Header.Payload.Signature

示例：
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

| 部分 | 说明 |
|------|------|
| Header | 算法和令牌类型 |
| Payload | 用户信息和元数据 |
| Signature | 签名，用于验证 |

### 6.2 JWT认证实现示例

**Node.js实现**：

```javascript
const jwt = require('jsonwebtoken');

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';
const JWT_EXPIRES_IN = '7d';

const generateToken = (user) => {
  return jwt.sign(
    { 
      userId: user.id, 
      username: user.username,
      role: user.role 
    },
    JWT_SECRET,
    { expiresIn: JWT_EXPIRES_IN }
  );
};

const verifyToken = (token) => {
  try {
    return jwt.verify(token, JWT_SECRET);
  } catch (error) {
    return null;
  }
};

const authMiddleware = (req, res, next) => {
  const authHeader = req.headers.authorization;
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({
      code: 401,
      message: '未提供认证令牌'
    });
  }
  
  const token = authHeader.split(' ')[1];
  const decoded = verifyToken(token);
  
  if (!decoded) {
    return res.status(401).json({
      code: 401,
      message: '令牌无效或已过期'
    });
  }
  
  req.user = decoded;
  next();
};

const loginHandler = async (req, res) => {
  const { email, password } = req.body;
  
  const user = await User.findOne({ where: { email } });
  if (!user) {
    return res.status(401).json({
      code: 401,
      message: '邮箱或密码错误'
    });
  }
  
  const isValidPassword = await user.validatePassword(password);
  if (!isValidPassword) {
    return res.status(401).json({
      code: 401,
      message: '邮箱或密码错误'
    });
  }
  
  const token = generateToken(user);
  
  res.json({
    code: 200,
    message: '登录成功',
    data: {
      token,
      user: {
        id: user.id,
        username: user.username,
        email: user.email,
        role: user.role
      }
    }
  });
};

module.exports = {
  generateToken,
  verifyToken,
  authMiddleware,
  loginHandler
};
```

**刷新Token机制**：

```javascript
const generateRefreshToken = (user) => {
  return jwt.sign(
    { userId: user.id, type: 'refresh' },
    JWT_SECRET,
    { expiresIn: '30d' }
  );
};

const refreshTokenHandler = async (req, res) => {
  const { refreshToken } = req.body;
  
  const decoded = verifyToken(refreshToken);
  if (!decoded || decoded.type !== 'refresh') {
    return res.status(401).json({
      code: 401,
      message: '刷新令牌无效'
    });
  }
  
  const user = await User.findByPk(decoded.userId);
  if (!user) {
    return res.status(401).json({
      code: 401,
      message: '用户不存在'
    });
  }
  
  const newAccessToken = generateToken(user);
  const newRefreshToken = generateRefreshToken(user);
  
  res.json({
    code: 200,
    message: '刷新成功',
    data: {
      token: newAccessToken,
      refreshToken: newRefreshToken
    }
  });
};
```

---

## 七、API测试方法

### 7.1 Postman使用

**基本操作**：

| 功能 | 说明 |
|------|------|
| Collections | 组织和管理API请求 |
| Environments | 环境变量管理 |
| Tests | 自动化测试脚本 |
| Mock Server | 模拟服务器 |
| Documentation | 自动生成文档 |

**请求配置示例**：

```
Method: POST
URL: {{base_url}}/api/v1/users
Headers:
  Content-Type: application/json
  Authorization: Bearer {{token}}
Body (raw JSON):
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

**环境变量配置**：

```json
{
  "name": "Development",
  "values": [
    { "key": "base_url", "value": "http://localhost:3000" },
    { "key": "token", "value": "" }
  ]
}
```

**测试脚本示例**：

```javascript
pm.test('状态码为201', () => {
  pm.response.to.have.status(201);
});

pm.test('响应包含用户ID', () => {
  const json = pm.response.json();
  pm.expect(json.data).to.have.property('id');
});

pm.test('自动保存Token', () => {
  const json = pm.response.json();
  if (json.data && json.data.token) {
    pm.environment.set('token', json.data.token);
  }
});
```

### 7.2 curl命令使用

**GET请求**：

```bash
curl -X GET "http://localhost:3000/api/v1/users?page=1&page_size=10" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

**POST请求（JSON）**：

```bash
curl -X POST "http://localhost:3000/api/v1/users" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "username": "zhangsan",
    "email": "zhangsan@example.com",
    "password": "password123"
  }'
```

**PUT请求**：

```bash
curl -X PUT "http://localhost:3000/api/v1/users/1" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "username": "zhangsan_updated",
    "nickname": "张三"
  }'
```

**DELETE请求**：

```bash
curl -X DELETE "http://localhost:3000/api/v1/users/1" \
  -H "Authorization: Bearer your-token"
```

**上传文件**：

```bash
curl -X POST "http://localhost:3000/api/v1/upload" \
  -H "Authorization: Bearer your-token" \
  -F "file=@/path/to/file.jpg"
```

**GraphQL请求**：

```bash
curl -X POST "http://localhost:3000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "query": "{ user(id: \"1\") { id username email } }"
  }'
```

**显示详细信息**：

```bash
curl -v -X GET "http://localhost:3000/api/v1/users"
```

**保存响应到文件**：

```bash
curl -o response.json "http://localhost:3000/api/v1/users"
```

---

## 八、接口安全

### 8.1 认证方式

| 方式 | 说明 | 适用场景 |
|------|------|----------|
| JWT | 无状态令牌认证 | RESTful API、微服务 |
| OAuth 2.0 | 授权框架 | 第三方登录、开放API |
| API Key | 简单密钥认证 | 内部服务、简单场景 |
| Session | 服务端会话 | 传统Web应用 |

### 8.2 安全最佳实践

| 实践 | 说明 |
|------|------|
| HTTPS | 强制使用HTTPS加密传输 |
| 输入验证 | 验证所有输入参数 |
| SQL注入防护 | 使用参数化查询 |
| XSS防护 | 转义输出内容 |
| CORS配置 | 限制允许的源 |
| 限流 | 防止API滥用 |
| 日志脱敏 | 不记录敏感信息 |

---

## 九、API网关

| 内容 | 说明 |
|------|------|
| 路由 | 请求转发 |
| 负载均衡 | 流量分发 |
| 限流熔断 | 保护服务 |
| 认证授权 | 统一认证 |
| 日志监控 | 请求追踪 |

**常用API网关**：

| 网关 | 说明 |
|------|------|
| Kong | 开源API网关 |
| Nginx | 反向代理和负载均衡 |
| Spring Cloud Gateway | Spring生态网关 |
| APISIX | Apache开源网关 |

---

## 十、学习路径

```
RESTful基础 → 接口设计规范 → 接口文档 → 接口安全 → GraphQL → 实战项目
```

### 10.1 RESTful基础

**学习内容**：
- REST架构风格
- HTTP方法语义
- 资源设计
- 状态码使用

**实践项目**：设计简单的RESTful API

### 10.2 接口设计规范

**学习内容**：
- URL设计规范
- 请求响应格式
- 分页排序
- 错误处理

**实践项目**：设计完整的API规范

### 10.3 接口文档

**学习内容**：
- OpenAPI规范
- Swagger使用
- Postman使用
- 文档自动化

**实践项目**：生成API文档

### 10.4 接口安全

**学习内容**：
- JWT认证
- OAuth 2.0
- 接口加密
- 限流策略

**实践项目**：实现安全的API

---

## 十一、学习资源

- [RESTful API设计指南](https://restfulapi.net/)
- [OpenAPI规范](https://swagger.io/specification/)
- [GraphQL中文](https://graphql.cn/)
- [Postman](https://www.postman.com/)
- [JWT.io](https://jwt.io/)

---

## 文档信息

| 项目 | 内容 |
|------|------|
| 文档版本 | v2.0 |
| 更新时间 | 2026-04-28 |
| 维护者 | 互联网开发科技树项目组 |
| 参考文档 | [OpenAPI 3.1.0规范](https://swagger.io/specification/) |

 | [下一篇 →](02-消息队列.md)

> ⚠️ **版本提示**：OpenAPI当前最新版本为3.1.0，GraphQL规范持续更新，请以官方文档为准。

[返回目录](../README.md) | [下一篇 →](02-消息队列.md)
