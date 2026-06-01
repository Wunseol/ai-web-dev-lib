# NestJS框架学习文档

> **NestJS框架**：渐进式Node.js服务端应用框架

## 技术概述

NestJS是一个用于构建高效、可扩展的Node.js服务器端应用程序的框架。它使用渐进式JavaScript，完全支持TypeScript，并结合了OOP（面向对象编程）、FP（函数式编程）和FRP（函数响应式编程）的元素。

### 核心特性

- **TypeScript原生支持**：使用TypeScript编写，提供强类型和装饰器
- **模块化架构**：基于模块的组织结构，代码清晰可维护
- **依赖注入**：内置强大的IoC容器
- **装饰器驱动**：使用装饰器定义路由、模块、服务等
- **多种传输层**：支持HTTP、WebSocket、gRPC、GraphQL
- **丰富的生态**：官方提供数据库、认证、配置等模块

### 架构理念

NestJS深受Angular启发，采用了类似的架构模式：

- **Module（模块）**：组织代码的基本单元
- **Controller（控制器）**：处理HTTP请求
- **Service（服务）**：业务逻辑层
- **Provider（提供者）**：可注入的组件
- **Pipe（管道）**：数据验证和转换
- **Guard（守卫）**：认证和授权
- **Interceptor（拦截器）**：请求/响应处理
- **Filter（过滤器）**：异常处理

## 安装方法

### 安装CLI

```bash
npm install -g @nestjs/cli
```

### 创建新项目

```bash
nest new project-name
```

选择包管理器：
- npm
- yarn
- pnpm

### 项目结构

```
project-name/
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   └── main.ts
├── test/
├── nest-cli.json
├── package.json
├── tsconfig.json
└── tsconfig.build.json
```

### 启动项目

```bash
npm run start
npm run start:dev
npm run start:debug
npm run start:prod
```

## 核心概念

### 模块（Module）

模块是组织代码的基本单元，使用`@Module`装饰器定义：

```typescript
import { Module } from "@nestjs/common";
import { UsersController } from "./users.controller";
import { UsersService } from "./users.service";

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

在根模块中导入：

```typescript
import { Module } from "@nestjs/common";
import { UsersModule } from "./users/users.module";

@Module({
  imports: [UsersModule],
})
export class AppModule {}
```

### 控制器（Controller）

控制器处理HTTP请求，使用装饰器定义路由：

```typescript
import { Controller, Get, Post, Body, Param, Put, Delete } from "@nestjs/common";
import { UsersService } from "./users.service";
import { CreateUserDto, UpdateUserDto } from "./dto";

@Controller("users")
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(":id")
  findOne(@Param("id") id: string) {
    return this.usersService.findOne(+id);
  }

  @Post()
  create(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  @Put(":id")
  update(@Param("id") id: string, @Body() updateUserDto: UpdateUserDto) {
    return this.usersService.update(+id, updateUserDto);
  }

  @Delete(":id")
  remove(@Param("id") id: string) {
    return this.usersService.remove(+id);
  }
}
```

### 服务（Service）

服务包含业务逻辑，使用`@Injectable`装饰器：

```typescript
import { Injectable, NotFoundException } from "@nestjs/common";

@Injectable()
export class UsersService {
  private users = [
    { id: 1, name: "Alice", email: "alice@example.com" },
    { id: 2, name: "Bob", email: "bob@example.com" },
  ];

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    const user = this.users.find((u) => u.id === id);
    if (!user) {
      throw new NotFoundException(`User with ID ${id} not found`);
    }
    return user;
  }

  create(createUserDto: CreateUserDto) {
    const user = {
      id: this.users.length + 1,
      ...createUserDto,
    };
    this.users.push(user);
    return user;
  }

  update(id: number, updateUserDto: UpdateUserDto) {
    const index = this.users.findIndex((u) => u.id === id);
    if (index === -1) {
      throw new NotFoundException(`User with ID ${id} not found`);
    }
    this.users[index] = { ...this.users[index], ...updateUserDto };
    return this.users[index];
  }

  remove(id: number) {
    const index = this.users.findIndex((u) => u.id === id);
    if (index === -1) {
      throw new NotFoundException(`User with ID ${id} not found`);
    }
    this.users.splice(index, 1);
    return { deleted: true };
  }
}
```

### 依赖注入

NestJS内置IoC容器，自动管理依赖：

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly databaseService: DatabaseService,
    private readonly loggerService: LoggerService,
  ) {}
}
```

### 提供者（Provider）

提供者是可注入的组件：

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class LoggerService {
  log(message: string) {
    console.log(`[${new Date().toISOString()}] ${message}`);
  }

  error(message: string) {
    console.error(`[ERROR] ${message}`);
  }
}
```

注册提供者：

```typescript
@Module({
  providers: [LoggerService],
  exports: [LoggerService],
})
export class LoggerModule {}
```

## 路由

### 路由装饰器

```typescript
@Controller("api/v1/users")
export class UsersController {
  @Get()
  findAll() {}

  @Get(":id")
  findOne(@Param("id") id: string) {}

  @Post()
  create(@Body() body: CreateUserDto) {}

  @Put(":id")
  update(@Param("id") id: string, @Body() body: UpdateUserDto) {}

  @Delete(":id")
  remove(@Param("id") id: string) {}

  @Patch(":id")
  partialUpdate(@Param("id") id: string, @Body() body: Partial<UpdateUserDto>) {}
}
```

### 请求装饰器

```typescript
import {
  Controller,
  Get,
  Post,
  Body,
  Param,
  Query,
  Headers,
  Ip,
  Req,
  Res,
} from "@nestjs/common";

@Controller("example")
export class ExampleController {
  @Get()
  getExample(
    @Req() request: Request,
    @Query("page") page: string,
    @Headers("authorization") auth: string,
    @Ip() ip: string,
  ) {
    return { page, auth, ip };
  }

  @Post()
  postExample(@Body() body: any, @Res() response: Response) {
    response.status(201).json({ created: body });
  }
}
```

### 通配符路由

```typescript
@Get("users/*")
findAllUsers() {
  return "This route matches users/anything";
}
```

## 管道（Pipe）

管道用于数据验证和转换：

### 内置管道

- `ValidationPipe`：验证请求数据
- `ParseIntPipe`：转换为整数
- `ParseFloatPipe`：转换为浮点数
- `ParseBoolPipe`：转换为布尔值
- `ParseArrayPipe`：转换为数组
- `ParseUUIDPipe`：验证UUID
- `ParseEnumPipe`：验证枚举值
- `DefaultValuePipe`：设置默认值

### 使用管道

```typescript
@Get(":id")
findOne(@Param("id", ParseIntPipe) id: number) {
  return this.usersService.findOne(id);
}
```

### 全局验证管道

```typescript
import { ValidationPipe } from "@nestjs/common";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
  await app.listen(3000);
}
bootstrap();
```

### 自定义管道

```typescript
import { PipeTransform, Injectable, BadRequestException } from "@nestjs/common";

@Injectable()
export class ParseIntPipe implements PipeTransform<string, number> {
  transform(value: string): number {
    const val = parseInt(value, 10);
    if (isNaN(val)) {
      throw new BadRequestException("Validation failed");
    }
    return val;
  }
}
```

### DTO验证

使用class-validator进行验证：

```bash
npm install class-validator class-transformer
```

```typescript
import { IsString, IsEmail, IsInt, Min, IsOptional } from "class-validator";

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(0)
  @IsOptional()
  age?: number;
}
```

## 守卫（Guard）

守卫用于认证和授权：

### 创建守卫

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
} from "@nestjs/common";

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const authHeader = request.headers.authorization;

    if (!authHeader) {
      throw new UnauthorizedException();
    }

    return true;
  }
}
```

### 使用守卫

```typescript
import { Controller, Get, UseGuards } from "@nestjs/common";
import { AuthGuard } from "./auth.guard";

@Controller("protected")
@UseGuards(AuthGuard)
export class ProtectedController {
  @Get()
  getProtected() {
    return { message: "This is protected" };
  }
}
```

### 全局守卫

```typescript
const app = await NestFactory.create(AppModule);
app.useGlobalGuards(new AuthGuard());
```

### 角色守卫

```typescript
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from "@nestjs/common";
import { Reflector } from "@nestjs/core";

export const ROLES_KEY = "roles";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles) {
      return true;
    }

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    if (!user || !requiredRoles.includes(user.role)) {
      throw new ForbiddenException();
    }

    return true;
  }
}
```

```typescript
import { SetMetadata } from "@nestjs/common";

export const Roles = (...roles: string[]) => SetMetadata("roles", roles);
```

```typescript
@Get("admin")
@Roles("admin")
@UseGuards(RolesGuard)
getAdminData() {
  return { message: "Admin data" };
}
```

## 拦截器（Interceptor）

拦截器用于处理请求前后的逻辑：

### 创建拦截器

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from "@nestjs/common";
import { Observable } from "rxjs";
import { map } from "rxjs/operators";

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, Response<T>> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<Response<T>> {
    return next.handle().pipe(
      map((data) => ({
        statusCode: context.switchToHttp().getResponse().statusCode,
        data,
        timestamp: new Date().toISOString(),
      })),
    );
  }
}

interface Response<T> {
  statusCode: number;
  data: T;
  timestamp: string;
}
```

### 日志拦截器

```typescript
import { Injectable, NestInterceptor, ExecutionContext, CallHandler, Logger } from "@nestjs/common";
import { Observable } from "rxjs";
import { tap } from "rxjs/operators";

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(LoggingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const method = request.method;
    const url = request.url;
    const now = Date.now();

    return next.handle().pipe(
      tap(() => {
        this.logger.log(`${method} ${url} - ${Date.now() - now}ms`);
      }),
    );
  }
}
```

### 使用拦截器

```typescript
@Controller("users")
@UseInterceptors(TransformInterceptor)
export class UsersController {}
```

## 过滤器（Filter）

过滤器用于异常处理：

### 创建过滤器

```typescript
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
} from "@nestjs/common";
import { Response } from "express";

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.getResponse()
        : "Internal server error";

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message,
    });
  }
}
```

### 使用过滤器

```typescript
@Post()
@UseFilters(new HttpExceptionFilter())
async create(@Body() createUserDto: CreateUserDto) {
  return this.usersService.create(createUserDto);
}
```

### 全局过滤器

```typescript
const app = await NestFactory.create(AppModule);
app.useGlobalFilters(new AllExceptionsFilter());
```

## 数据库集成

### TypeORM集成

```bash
npm install @nestjs/typeorm typeorm mysql2
```

```typescript
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: "mysql",
      host: "localhost",
      port: 3306,
      username: "root",
      password: "password",
      database: "test",
      entities: [],
      synchronize: true,
    }),
  ],
})
export class AppModule {}
```

定义实体：

```typescript
import { Entity, Column, PrimaryGeneratedColumn } from "typeorm";

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;
}
```

使用Repository：

```typescript
import { Injectable } from "@nestjs/common";
import { InjectRepository } from "@nestjs/typeorm";
import { Repository } from "typeorm";
import { User } from "./user.entity";

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>,
  ) {}

  findAll(): Promise<User[]> {
    return this.usersRepository.find();
  }

  findOne(id: number): Promise<User | null> {
    return this.usersRepository.findOneBy({ id });
  }

  async remove(id: number): Promise<void> {
    await this.usersRepository.delete(id);
  }
}
```

### Prisma集成

```bash
npm install prisma @prisma/client
npx prisma init
```

schema.prisma:

```prisma
model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
  posts Post[]
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
}
```

```typescript
import { Injectable, OnModuleInit, OnModuleDestroy } from "@nestjs/common";
import { PrismaClient } from "@prisma/client";

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

```typescript
import { Injectable } from "@nestjs/common";
import { PrismaService } from "./prisma.service";

@Injectable()
export class UsersService {
  constructor(private prisma: PrismaService) {}

  findAll() {
    return this.prisma.user.findMany();
  }

  findOne(id: number) {
    return this.prisma.user.findUnique({ where: { id } });
  }

  create(data: { email: string; name: string }) {
    return this.prisma.user.create({ data });
  }
}
```

## 配置管理

```bash
npm install @nestjs/config
```

```typescript
import { Module } from "@nestjs/common";
import { ConfigModule } from "@nestjs/config";

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ".env",
    }),
  ],
})
export class AppModule {}
```

使用配置：

```typescript
import { Injectable } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";

@Injectable()
export class AppService {
  constructor(private configService: ConfigService) {}

  getDatabaseHost(): string {
    return this.configService.get<string>("DATABASE_HOST");
  }
}
```

## 官方文档链接

- 官方网站：https://nestjs.com/
- 官方文档：https://docs.nestjs.com/
- GitHub仓库：https://github.com/nestjs/nest
- 官方示例：https://github.com/nestjs/nest/tree/master/sample

## 时效性标注

- 文档版本：NestJS 11.x
- 最后更新：2026年4月
- 注意：NestJS持续更新中，API可能有所变化，请以官方文档为准

---

[← 上一篇](01-Express框架.md) | [返回目录](../README.md) | [下一篇 →](03-Fastify框架.md)
