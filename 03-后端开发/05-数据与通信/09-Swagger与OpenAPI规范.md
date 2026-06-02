# Swagger与OpenAPI规范

> **Swagger与OpenAPI规范**：API 文档与规范标准，接口描述通用语言，自动化文档生成

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[OpenAPI Specification](https://spec.openapis.org/oas/v3.1.0) · [Swagger](https://swagger.io/) · [Swagger UI](https://swagger.io/tools/swagger-ui/)

---

## 一、Swagger与OpenAPI是什么

### 1.1 定义
**OpenAPI**（原名 Swagger）是一个用于描述 RESTful API 的标准规范，由 Linux 基金会维护。它使用 YAML/JSON 格式定义 API 的路径、参数、请求体、响应、认证方式等，是 API 设计、文档、测试的通用语言。**Swagger** 是围绕 OpenAPI 规范的工具生态，包括 Swagger UI（交互式文档）、Swagger Codegen（代码生成）、Swagger Editor（在线编辑器）等。

### 1.2 名称演变

| 时间 | 事件 |
|------|------|
| 2011 | Swagger 项目启动，由 Reverb Technologies 开发 |
| 2015 | Swagger 2.0 规范捐赠给 Linux 基金会 |
| 2017 | 更名为 OpenAPI 3.0，Swagger 成为工具品牌 |
| 2020 | OpenAPI 3.1 发布，与 JSON Schema 完全兼容 |
| 至今 | OpenAPI 是 API 描述的事实标准 |

### 1.3 核心特点
| 特点 | 说明 |
|------|------|
| 标准化 | API 描述的行业标准，跨语言跨框架 |
| 机器可读 | YAML/JSON 格式，支持自动化工具链 |
| 交互式文档 | Swagger UI 揁供可视化调试界面 |
| 代码生成 | 自动生成客户端 SDK 和服务端存根 |
| 设计优先 | 先定义 API 规范，再编写代码 |
| 类型安全 | 严格的 Schema 定义，参数和响应类型明确 |

### 1.4 版本信息
| 组件 | 版本 | 说明 |
|------|------|------|
| OpenAPI 规范 | 3.1.0 | 最新版本，JSON Schema 兼容 |
| Swagger UI | 5.x | 交互式 API 文档界面 |
| Swagger Codegen | 3.x | 代码生成工具 |
| Swagger Editor | 4.x | 在线 API 规范编辑器 |

---

## 二、核心概念

### 2.1 OpenAPI 规范

OpenAPI 规范文档（通常为 `openapi.yaml` 或 `openapi.json`）定义了 API 的完整描述：

| 字段 | 说明 |
|------|------|
| openapi | 规范版本号，如 3.1.0 |
| info | API 基本信息（标题、版本、描述） |
| servers | API 服务器地址列表 |
| paths | API 路径和操作定义 |
| components | 可复用的 Schema、参数、响应 |
| security | 全局安全定义 |
| tags | API 分组标签 |

**完整 OpenAPI 规范示例：**
```yaml
openapi: 3.1.0
info:
  title: User Management API
  description: 用户管理服务 API 文档
  version: 1.0.0
  contact:
    name: API Support
    email: support@example.com

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: http://localhost:8080/v1
    description: Development

tags:
  - name: Users
    description: 用户管理
  - name: Auth
    description: 认证授权

paths:
  /users:
    get:
      tags: [Users]
      operationId: listUsers
      summary: 获取用户列表
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
        - name: keyword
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
                $ref: '#/components/schemas/UserList'
        '400':
          $ref: '#/components/responses/BadRequest'
    post:
      tags: [Users]
      operationId: createUser
      summary: 创建用户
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
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/BadRequest'

  /users/{id}:
    get:
      tags: [Users]
      operationId: getUser
      summary: 获取用户详情
      parameters:
        - $ref: '#/components/parameters/UserId'
      responses:
        '200':
          description: 成功返回用户详情
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'
    put:
      tags: [Users]
      operationId: updateUser
      summary: 更新用户
      parameters:
        - $ref: '#/components/parameters/UserId'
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
                $ref: '#/components/schemas/User'
    delete:
      tags: [Users]
      operationId: deleteUser
      summary: 删除用户
      parameters:
        - $ref: '#/components/parameters/UserId'
      responses:
        '204':
          description: 删除成功

components:
  parameters:
    UserId:
      name: id
      in: path
      required: true
      schema:
        type: integer
        format: int64

  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
          maxLength: 100
        email:
          type: string
          format: email
        avatar:
          type: string
          format: uri
        createdAt:
          type: string
          format: date-time
      required: [id, name, email]

    CreateUserRequest:
      type: object
      properties:
        name:
          type: string
          maxLength: 100
        email:
          type: string
          format: email
        avatar:
          type: string
          format: uri
      required: [name, email]

    UpdateUserRequest:
      type: object
      properties:
        name:
          type: string
          maxLength: 100
        email:
          type: string
          format: email
        avatar:
          type: string
          format: uri

    UserList:
      type: object
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/User'
        total:
          type: integer
        page:
          type: integer
        pageSize:
          type: integer

    ErrorResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        details:
          type: array
          items:
            type: string
      required: [code, message]

  responses:
    BadRequest:
      description: 请求参数错误
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

    NotFound:
      description: 资源不存在
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key

security:
  - BearerAuth: []
```

### 2.2 Swagger UI

Swagger UI 是 OpenAPI 规范的可视化渲染工具，生成交互式 API 文档页面，支持在线调试。

| 功能 | 说明 |
|------|------|
| 文档渲染 | 自动生成美观的 API 文档 |
| 在线调试 | Try it out 功能，直接发送请求 |
| Schema 展示 | 请求/响应数据结构可视化 |
| 认证集成 | 支持 Bearer / API Key / OAuth 认证 |
| 多版本 | 支持多版本 API 文档切换 |

### 2.3 Swagger Codegen

Swagger Codegen 根据 OpenAPI 规范自动生成代码：

| 生成类型 | 支持语言/框架 |
|----------|--------------|
| 客户端 SDK | Java / Python / TypeScript / Go / C# / Ruby / PHP 等 |
| 服务端存根 | Node.js / Spring Boot / Flask / FastAPI / Go Gin 等 |
| 文档 | HTML / Markdown |
| 配置 | Postman Collection / AWS API Gateway |

```bash
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml \
  -g typescript-axios \
  -o ./client-sdk

npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml \
  -g python-fastapi \
  -o ./server-stub
```

### 2.4 API 文档自动化

主流框架的 OpenAPI 集成方案：

| 框架 | 工具 | 说明 |
|------|------|------|
| Spring Boot | SpringDoc / SpringFox | 注解驱动，自动生成 |
| FastAPI | 内置 | 原生支持 OpenAPI，自动生成 |
| Express | swagger-jsdoc + swagger-ui-express | JSDoc 注释生成 |
| NestJS | @nestjs/swagger | 装饰器驱动 |
| .NET | Swashbuckle | 内置集成，XML 注释 + 属性 |
| Go | Swag / Goa | 注释生成 |

---

## 三、安装与使用

### 3.1 Spring Boot 集成（SpringDoc）

**添加依赖：**
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.0</version>
</dependency>
```

**配置：**
```yaml
springdoc:
  api-docs:
    path: /v3/api-docs
  swagger-ui:
    path: /swagger-ui.html
    tags-sorter: alpha
    operations-sorter: method
```

**Controller 注解：**
```java
@Tag(name = "Users", description = "用户管理")
@RestController
@RequestMapping("/api/users")
public class UserController {

    @Operation(summary = "获取用户列表", description = "分页查询用户列表")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "成功"),
        @ApiResponse(responseCode = "400", description = "参数错误")
    })
    @GetMapping
    public Page<UserDto> listUsers(
            @Parameter(description = "页码") @RequestParam(defaultValue = "1") int page,
            @Parameter(description = "每页数量") @RequestParam(defaultValue = "20") int pageSize,
            @Parameter(description = "搜索关键词") @RequestParam(required = false) String keyword) {
        return userService.listUsers(page, pageSize, keyword);
    }

    @Operation(summary = "创建用户")
    @ResponseStatus(HttpStatus.CREATED)
    @PostMapping
    public UserDto createUser(@RequestBody @Valid CreateUserRequest request) {
        return userService.createUser(request);
    }

    @Operation(summary = "获取用户详情")
    @GetMapping("/{id}")
    public UserDto getUser(@PathVariable Long id) {
        return userService.getUser(id);
    }
}
```

访问：`http://localhost:8080/swagger-ui.html`

### 3.2 FastAPI 集成（内置）

```python
from fastapi import FastAPI, Query, Path
from pydantic import BaseModel, EmailStr
from typing import Optional

app = FastAPI(
    title="User Management API",
    description="用户管理服务 API 文档",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc",
)

class CreateUserRequest(BaseModel):
    name: str = Field(max_length=100, description="用户名")
    email: EmailStr = Field(description="邮箱地址")
    avatar: Optional[str] = Field(None, description="头像 URL")

class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    avatar: Optional[str]
    created_at: datetime

@app.get("/api/users", response_model=list[UserResponse], tags=["Users"])
async def list_users(
    page: int = Query(1, ge=1, description="页码"),
    page_size: int = Query(20, ge=1, le=100, description="每页数量"),
    keyword: Optional[str] = Query(None, description="搜索关键词"),
):
    return await user_service.list_users(page, page_size, keyword)

@app.post("/api/users", response_model=UserResponse, status_code=201, tags=["Users"])
async def create_user(request: CreateUserRequest):
    return await user_service.create_user(request)

@app.get("/api/users/{id}", response_model=UserResponse, tags=["Users"])
async def get_user(id: int = Path(ge=1, description="用户 ID")):
    return await user_service.get_user(id)
```

访问：`http://localhost:8000/docs`（Swagger UI）或 `http://localhost:8000/redoc`（ReDoc）

### 3.3 Node.js 集成（swagger-jsdoc）

```bash
npm install swagger-jsdoc swagger-ui-express
```

```javascript
const express = require('express');
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');

const app = express();

const options = {
  definition: {
    openapi: '3.1.0',
    info: {
      title: 'User Management API',
      version: '1.0.0',
    },
    servers: [
      { url: 'http://localhost:3000', description: 'Development' },
    ],
  },
  apis: ['./routes/*.js'],
};

const specs = swaggerJsdoc(options);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(specs));

/**
 * @openapi
 * /api/users:
 *   get:
 *     tags: [Users]
 *     summary: 获取用户列表
 *     parameters:
 *       - name: page
 *         in: query
 *         schema:
 *           type: integer
 *           default: 1
 *       - name: pageSize
 *         in: query
 *         schema:
 *           type: integer
 *           default: 20
 *     responses:
 *       200:
 *         description: 成功返回用户列表
 */
app.get('/api/users', (req, res) => {
  res.json({ items: [], total: 0, page: 1, pageSize: 20 });
});

app.listen(3000);
```

访问：`http://localhost:3000/api-docs`

---

## 四、与GraphQL Schema对比

| 维度 | OpenAPI / Swagger | GraphQL Schema |
|------|-------------------|----------------|
| 描述对象 | REST API | GraphQL API |
| 格式 | YAML / JSON | GraphQL SDL |
| 端点 | 多端点描述 | 单端点，Schema 描述全部 |
| 文档工具 | Swagger UI / ReDoc | GraphiQL / Apollo Sandbox |
| 代码生成 | 客户端 SDK + 服务端存根 | 客户端类型 + Resolver 存根 |
| 类型系统 | JSON Schema 子集 | GraphQL 类型系统 |
| 请求灵活性 | 固定路径和参数 | 客户端按需查询 |
| 认证描述 | securitySchemes 字段 | HTTP Header（需额外文档） |
| 标准化 | OAS 是 ISO 标准 | GraphQL 规范由 GraphQL 基金会维护 |
| 生态工具 | Swagger / OpenAPI Generator | Apollo / Relay / Codegen |
| 适用场景 | REST API 文档与规范 | GraphQL API 类型契约 |

---

## 五、适用场景

| 场景 | 说明 |
|------|------|
| REST API 文档 | 自动生成交互式 API 文档 |
| API 设计优先 | 先定义规范，再编写代码（Design-First） |
| 前后端协作 | 规范即契约，前后端并行开发 |
| 客户端 SDK 生成 | 自动生成多语言客户端代码 |
| API 测试 | Swagger UI 在线调试 |
| API 网关集成 | AWS API Gateway / Kong / APISIX 等导入规范 |
| 微服务契约 | 服务间接口规范管理 |
| API 版本管理 | 规范版本化，变更追踪 |

---

## 六、学习资源

### 官方文档
- [OpenAPI 规范](https://spec.openapis.org/oas/v3.1.0) - OpenAPI 3.1.0 规范
- [Swagger 官方文档](https://swagger.io/docs/) - Swagger 工具文档
- [Swagger UI 文档](https://swagger.io/tools/swagger-ui/) - UI 组件文档
- [OpenAPI Generator](https://openapi-generator.tech/) - 代码生成工具

### 推荐教程
- [OpenAPI 入门教程](https://swagger.io/specification/) - 规范详解
- [Swagger Editor](https://editor.swagger.io/) - 在线编辑器
- [SpringDoc 文档](https://springdoc.org/) - Spring Boot 集成
- [FastAPI OpenAPI](https://fastapi.tiangolo.com/tutorial/extra-models/) - FastAPI 集成
- [API 设计最佳实践](https://swagger.io/resources/articles/best-practices-in-api-design/) - 设计指南

---

[← 上一篇](08-Nacos与Consul服务发现.md) | [返回目录](../README.md)
