# SQLAlchemy ORM

> **SQLAlchemy ORM**：Python SQL工具包与ORM，异步支持成熟，Python后端数据层事实标准

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[SQLAlchemy](https://www.sqlalchemy.org/)

---

## 一、SQLAlchemy是什么

### 1.1 定义
SQLAlchemy 是 Python 生态中最强大、最成熟的 SQL 工具包与 ORM 框架。它分为 Core 层（SQL 表达式语言）和 ORM 层（对象关系映射），支持同步与异步操作，是 Python 后端数据层的事实标准。SQLAlchemy 2.x 引入了全新的类型提示支持和异步原生体验。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Core 层 | SQL 表达式语言，提供类型安全的 SQL 构建能力 |
| ORM 层 | 声明式模型映射，面向对象的数据操作方式 |
| 异步支持 | 原生 async/await 支持，与 FastAPI 完美配合 |
| 类型提示 | 2.x 全面支持 Python 类型提示，IDE 友好 |
| 多数据库 | 支持 PostgreSQL/MySQL/SQLite/Oracle/MSSQL 等 |
| 连接池 | 内置连接池管理，支持异步连接池 |
| 数据迁移 | 配合 Alembic 实现数据库版本管理 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| FastAPI 项目 | 异步 ORM 与 FastAPI 天然集成 |
| 数据密集应用 | 复杂查询、多表关联、事务管理 |
| 微服务数据层 | 需要精细控制 SQL 的服务端应用 |
| 数据分析管道 | ETL 流程中的数据库读写 |
| 遗留数据库 | 已有数据库的映射与操作 |

---

## 二、核心概念

### 2.1 Core 层与 ORM 层
SQLAlchemy 提供两种使用范式：

| 层级 | 特点 | 适用场景 |
|------|------|----------|
| Core | SQL 表达式语言、显式 SQL 构建 | 需要精细控制 SQL、批量操作 |
| ORM | 声明式模型、面向对象操作 | 业务逻辑开发、CRUD 操作 |

### 2.2 SQLAlchemy 2.x 新特性
- **Dataclass 声明式模型**：使用 `Mapped[type]` 声明列类型
- **2.0 风格查询**：`select()` 替代 `query()`，`Session.execute()` 替代 `Session.query()`
- **异步原生**：`AsyncSession` + `asyncio` 原生支持
- **类型提示**：完整的 `Mapped[]` 类型标注，IDE 自动补全
- **删除旧式 API**：移除 `Query.get()`、`Query.filter()` 等旧接口

### 2.3 Session 与连接管理
Session 是 ORM 层的核心接口，管理对象的生命周期和事务。异步场景使用 `AsyncSession`。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| SQLAlchemy | 双层架构、功能全面、异步支持 | 复杂业务、精细控制 |
| Django ORM | 模型驱动、内置迁移、简单易用 | Django 项目、快速开发 |
| Prisma | Schema-first、类型安全、多语言 | TypeScript 项目、全栈 |
| Tortoise ORM | 异步原生、Django 风格 | 异步项目、轻量需求 |
| SQLModel | SQLAlchemy+Pydantic、FastAPI 作者出品 | FastAPI 简单场景 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install sqlalchemy[asyncio] asyncpg alembic
```

### 4.2 模型定义
```python
from datetime import datetime
from sqlalchemy import String, DateTime, ForeignKey, Integer, select
from sqlalchemy.orm import Mapped, mapped_column, relationship, DeclarativeBase

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
    posts: Mapped[list["Post"]] = relationship(back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    content: Mapped[str] = mapped_column(String(10000))
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")
```

### 4.3 查询操作
```python
from sqlalchemy import select, func

stmt = select(User).where(User.name == "张三")
result = await session.execute(stmt)
user = result.scalar_one_or_none()

stmt = select(User).order_by(User.created_at.desc()).limit(10)
result = await session.execute(stmt)
users = result.scalars().all()

stmt = select(User.name, func.count(Post.id)).join(Post).group_by(User.id)
result = await session.execute(stmt)
stats = result.all()
```

---

## 五、异步使用

### 5.1 异步引擎与 Session
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
async_session = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session() as session:
        yield session
```

### 5.2 与 FastAPI 集成
```python
from fastapi import FastAPI, Depends
from pydantic import BaseModel

app = FastAPI()

class UserCreate(BaseModel):
    name: str
    email: str

@app.post("/users")
async def create_user(data: UserCreate, session: AsyncSession = Depends(get_session)):
    user = User(name=data.name, email=data.email)
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return {"id": user.id, "name": user.name}

@app.get("/users/{user_id}")
async def get_user(user_id: int, session: AsyncSession = Depends(get_session)):
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()
    if not user:
        from fastapi import HTTPException
        raise HTTPException(status_code=404, detail="用户不存在")
    return {"id": user.id, "name": user.name, "email": user.email}
```

---

## 六、最佳实践

1. **使用 2.0 风格**：新项目使用 `select()` + `session.execute()` 风格，类型提示更完善
2. **异步优先**：配合 FastAPI 使用 `AsyncSession`，避免阻塞事件循环
3. **合理使用 eager loading**：使用 `selectinload()` / `joinedload()` 避免 N+1 查询
4. **Alembic 迁移**：使用 Alembic 管理数据库变更，不要手动修改表结构
5. **连接池配置**：根据并发量调整 `pool_size` 和 `max_overflow`
6. **批量操作**：大批量数据使用 `session.execute(insert().values(list))` 批量插入

---

## 七、学习资源

- [SQLAlchemy 2.0 官方文档](https://docs.sqlalchemy.org/en/20/)
- [SQLAlchemy 异步教程](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Alembic 迁移工具](https://alembic.sqlalchemy.org/)
- [FastAPI SQLAlchemy 集成](https://fastapi.tiangolo.com/tutorial/sql-databases/)
- [SQLAlchemy 2.0 迁移指南](https://docs.sqlalchemy.org/en/20/changelog/migration_20.html)

---

[← 上一篇](01-Prisma ORM.md) | [返回目录](../README.md)
