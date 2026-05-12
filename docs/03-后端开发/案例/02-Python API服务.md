# 案例：Python API服务

> **Python 3.13+ + FastAPI 0.135 + SQLAlchemy 2.0 + SQLite + Pydantic v2 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

构建一个用户管理API服务，包含用户CRUD、JWT认证、数据库操作、依赖注入、自动文档生成，串联Python后端核心技术栈。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| Python | 3.14.x | 编程语言 | [python.org](https://docs.python.org/3/) | 活跃维护 ⚠️ 3.14引入free-threaded无GIL模式 |
| FastAPI | 0.135.x/0.136.x | Web框架 | [fastapi.tiangolo.com](https://fastapi.tiangolo.com/) | 活跃维护 |
| SQLAlchemy | 2.0.48 | ORM | [sqlalchemy.org](https://docs.sqlalchemy.org/en/20/) | 活跃维护 |
| SQLite | 3.x | 嵌入式数据库 | [sqlite.org](https://www.sqlite.org/docs.html) | 活跃维护 |
| Pydantic | v2 | 数据验证 | [docs.pydantic.dev](https://docs.pydantic.dev/latest/) | 活跃维护，FastAPI内置 |
| Uvicorn | 0.34.x | ASGI服务器 | [uvicorn.org](https://www.uvicorn.org/) | 活跃维护 |
| python-jose | 3.3.x | JWT处理 | [python-jose.readthedocs.io](https://python-jose.readthedocs.io/en/latest/) | 维护模式 |
| passlib | 1.7.x | 密码加密 | [passlib.readthedocs.io](https://passlib.readthedocs.io/en/stable/) | 维护模式 |
| bcrypt | 4.2.x | 加密后端 | [pypi.org/project/bcrypt](https://pypi.org/project/bcrypt/) | 活跃维护 |
| python-dotenv | 1.1.x | 环境变量 | [pypi.org/project/python-dotenv](https://pypi.org/project/python-dotenv/) | 活跃维护 |

> ⚠️ **版本时效性**：以上版本号为2026年4月验证结果，实际使用时请以官方最新发布为准。

---

## 二、环境准备

### 2.1 Python安装验证

```bash
python --version
```

预期输出：
```
Python 3.14.x
```

> ⚠️ Python 3.14引入了free-threaded（无GIL）构建模式，安装时需注意选择标准构建还是free-threaded构建。当前案例使用标准构建。free-threaded模式可能影响部分C扩展库的兼容性，详见 [PEP 703](https://peps.python.org/pep-0703/)。

### 2.2 创建虚拟环境

**为什么需要虚拟环境？** 隔离项目依赖，避免不同项目间的包版本冲突。

```bash
mkdir python-api && cd python-api
python -m venv .venv
```

激活虚拟环境：

```bash
.venv\Scripts\activate
```

验证虚拟环境已激活：
```bash
python -c "import sys; print(sys.prefix)"
```

输出应指向 `.venv` 目录。

### 2.3 包管理工具

#### 使用pip

```bash
pip install fastapi uvicorn sqlalchemy python-jose[cryptography] passlib[bcrypt] python-dotenv
```

#### 使用uv（推荐，更快）

> [uv官方文档](https://docs.astral.sh/uv/)

```bash
pip install uv
uv venv
uv pip install fastapi uvicorn sqlalchemy python-jose[cryptography] passlib[bcrypt] python-dotenv
```

**为什么推荐uv？** uv是Rust编写的Python包管理器，安装速度比pip快10-100倍，且兼容requirements.txt。

生成依赖锁定文件：
```bash
pip freeze > requirements.txt
```

---

## 三、从零搭建

### 3.1 项目结构

```
python-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── user.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   └── users.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── auth.py
│   └── dependencies/
│       ├── __init__.py
│       └── auth.py
├── .env
├── requirements.txt
└── .gitignore
```

**为什么采用分层架构？** 将路由、模型、Schema、服务、依赖分离，各层职责清晰，便于维护和测试。

### 3.2 配置管理

创建 `.env` 文件：

```bash
SECRET_KEY=your-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
DATABASE_URL=sqlite:///./app.db
```

创建 `app/config.py`：

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    SECRET_KEY: str = "your-secret-key-change-in-production"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    DATABASE_URL: str = "sqlite:///./app.db"

    model_config = {"env_file": ".env"}


settings = Settings()
```

**为什么使用pydantic-settings？** 它继承Pydantic的验证能力，自动从环境变量和.env文件读取配置，类型安全且支持默认值。

> ⚠️ `pydantic-settings` 需要单独安装：`pip install pydantic-settings`，它不随FastAPI自动安装。

### 3.3 数据库配置

创建 `app/database.py`：

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

from app.config import settings

engine = create_engine(
    settings.DATABASE_URL,
    connect_args={"check_same_thread": False},
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


class Base(DeclarativeBase):
    pass


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**为什么 `connect_args={"check_same_thread": False}`？** SQLite默认只允许创建连接的线程访问，FastAPI的异步请求可能在不同线程中处理数据库操作，需要禁用此限制。生产环境使用PostgreSQL/MySQL时不需要此参数。

**为什么使用 `yield`？** `get_db` 作为生成器函数，`yield` 前创建会话，`finally` 中确保关闭，配合FastAPI依赖注入实现自动资源管理。

### 3.4 数据模型

创建 `app/models/user.py`：

```python
from sqlalchemy import Column, Integer, String, DateTime, func
from sqlalchemy.orm import relationship

from app.database import Base


class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True, nullable=False)
    name = Column(String, nullable=False)
    hashed_password = Column(String, nullable=False)
    role = Column(String, default="user")
    created_at = Column(DateTime, server_default=func.now())
    updated_at = Column(DateTime, server_default=func.now(), onupdate=func.now())

    posts = relationship("Post", back_populates="author")
```

创建 `app/models/post.py`：

```python
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey, func
from sqlalchemy.orm import relationship

from app.database import Base


class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    content = Column(Text, nullable=True)
    author_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    created_at = Column(DateTime, server_default=func.now())
    updated_at = Column(DateTime, server_default=func.now(), onupdate=func.now())

    author = relationship("User", back_populates="posts")
```

创建 `app/models/__init__.py`：

```python
from app.models.user import User
from app.models.post import Post
```

**为什么使用 `DeclarativeBase`？** SQLAlchemy 2.0推荐使用声明式基类继承方式定义模型，比旧的 `declarative_base()` 函数更符合Python类型提示风格。

**为什么 `email` 和 `id` 添加 `index=True`？** 频繁按邮箱和ID查询，索引加速查询性能。

### 3.5 Pydantic Schema

创建 `app/schemas/user.py`：

```python
from datetime import datetime

from pydantic import BaseModel, EmailStr, field_validator


class UserBase(BaseModel):
    email: str
    name: str


class UserCreate(UserBase):
    password: str

    @field_validator("password")
    @classmethod
    def password_min_length(cls, v: str) -> str:
        if len(v) < 6:
            raise ValueError("密码长度不能少于6位")
        return v


class UserUpdate(BaseModel):
    name: str | None = None
    email: str | None = None


class UserResponse(UserBase):
    id: int
    role: str
    created_at: datetime

    model_config = {"from_attributes": True}


class UserListResponse(BaseModel):
    users: list[UserResponse]
    total: int
```

创建 `app/schemas/post.py`：

```python
from datetime import datetime

from pydantic import BaseModel, field_validator


class PostBase(BaseModel):
    title: str
    content: str | None = None


class PostCreate(PostBase):
    pass


class PostUpdate(BaseModel):
    title: str | None = None
    content: str | None = None


class PostResponse(PostBase):
    id: int
    author_id: int
    created_at: datetime

    model_config = {"from_attributes": True}


class PostWithAuthorResponse(PostResponse):
    author: "UserResponse"

    model_config = {"from_attributes": True}


from app.schemas.user import UserResponse

PostWithAuthorResponse.model_rebuild()
```

创建 `app/schemas/auth.py`：

```python
from pydantic import BaseModel


class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"


class TokenData(BaseModel):
    user_id: int | None = None
```

创建 `app/schemas/__init__.py`：

```python
from app.schemas.user import UserCreate, UserUpdate, UserResponse, UserListResponse
from app.schemas.post import PostCreate, PostUpdate, PostResponse, PostWithAuthorResponse
from app.schemas.auth import Token, TokenData
```

**为什么分离Create/Update/Response模型？** 不同场景需要不同字段：创建时需要密码但响应时不应返回密码；更新时字段可选。这种分离确保每个接口只暴露必要数据。

**为什么 `model_config = {"from_attributes": True}`？** Pydantic v2中，`from_attributes=True`（原 `orm_mode`）允许从SQLAlchemy模型对象直接读取属性构造Pydantic模型。

**为什么 `PostWithAuthorResponse` 需要 `model_rebuild()`？** 嵌套模型存在前向引用时，Pydantic v2需要手动重建模型以解析类型。

### 3.6 认证服务

创建 `app/services/auth.py`：

```python
from datetime import datetime, timedelta, timezone

from jose import JWTError, jwt
from passlib.context import CryptContext

from app.config import settings

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)


def create_access_token(data: dict, expires_delta: timedelta | None = None) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + (
        expires_delta or timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)


def decode_access_token(token: str) -> dict | None:
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
        return payload
    except JWTError:
        return None
```

**为什么使用 `timezone.utc` 而非 `utcnow()`？** `datetime.utcnow()` 在Python 3.12中已被标记为弃用，推荐使用 `datetime.now(timezone.utc)` 获取时区感知的UTC时间。

**为什么 `CryptContext(schemes=["bcrypt"], deprecated="auto")`？** passlib通过CryptContext统一密码加密接口，`deprecated="auto"` 允许自动迁移到更强的算法，同时仍能验证旧哈希。

### 3.7 认证依赖

创建 `app/dependencies/auth.py`：

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session

from app.database import get_db
from app.models.user import User
from app.services.auth import decode_access_token

oauth2-scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")


def get_current_user(
    token: str = Depends(oauth2-scheme),
    db: Session = Depends(get_db),
) -> User:
    payload = decode_access_token(token)
    if payload is None:
        raise HTTPException(
            status_code=status.HTTP_401-UNAUTHORIZED,
            detail="无效的认证凭据",
            headers={"WWW-Authenticate": "Bearer"},
        )
    user_id = payload.get("sub")
    if user_id is None:
        raise HTTPException(
            status_code=status.HTTP_401-UNAUTHORIZED,
            detail="无效的认证凭据",
            headers={"WWW-Authenticate": "Bearer"},
        )
    user = db.query(User).filter(User.id == int(user_id)).first()
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401-UNAUTHORIZED,
            detail="用户不存在",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return user


def require_admin(current_user: User = Depends(get_current_user)) -> User:
    if current_user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403-FORBIDDEN,
            detail="需要管理员权限",
        )
    return current_user
```

**为什么 `OAuth2PasswordBearer` 的 `tokenUrl` 指向登录路由？** FastAPI据此在Swagger UI中生成"Authorize"按钮，点击后跳转到该URL获取Token。

**为什么 `get_current_user` 和 `require_admin` 分开定义？** 部分接口只需登录即可访问（`get_current_user`），部分需要管理员权限（`require_admin`），分层定义实现细粒度权限控制。

### 3.8 路由实现

创建 `app/routers/auth.py`：

```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.orm import Session

from app.database import get_db
from app.models.user import User
from app.schemas.auth import Token
from app.schemas.user import UserCreate, UserResponse
from app.services.auth import hash_password, verify_password, create_access_token

router = APIRouter(prefix="/api/auth", tags=["认证"])


@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201-CREATED)
def register(user_in: UserCreate, db: Session = Depends(get_db)):
    existing = db.query(User).filter(User.email == user_in.email).first()
    if existing:
        raise HTTPException(
            status_code=status.HTTP_400-BAD_REQUEST,
            detail="邮箱已被注册",
        )
    user = User(
        email=user_in.email,
        name=user_in.name,
        hashed_password=hash_password(user_in.password),
    )
    db.add(user)
    db.commit()
    db.refresh(user)
    return user


@router.post("/login", response_model=Token)
def login(form_data: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
    user = db.query(User).filter(User.email == form_data.username).first()
    if not user or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401-UNAUTHORIZED,
            detail="邮箱或密码错误",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(data={"sub": str(user.id)})
    return Token(access_token=access_token)
```

**为什么登录使用 `OAuth2PasswordRequestForm`？** 这是OAuth2密码流的标准表单，FastAPI自动从 `application/x-www-form-urlencoded` 请求体中提取 `username` 和 `password` 字段，Swagger UI的Authorize功能依赖此格式。

创建 `app/routers/users.py`：

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session, joinedload

from app.database import get_db
from app.dependencies.auth import get_current_user, require_admin
from app.models.user import User
from app.models.post import Post
from app.schemas.user import UserUpdate, UserResponse, UserListResponse
from app.schemas.post import PostResponse
from app.services.auth import hash_password

router = APIRouter(prefix="/api/users", tags=["用户"])


@router.get("/", response_model=UserListResponse)
def list_users(
    skip: int = 0,
    limit: int = 10,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    query = db.query(User)
    total = query.count()
    users = query.offset(skip).limit(limit).all()
    return UserListResponse(users=users, total=total)


@router.get("/me", response_model=UserResponse)
def read_current_user(current_user: User = Depends(get_current_user)):
    return current_user


@router.get("/{user_id}", response_model=UserResponse)
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="用户不存在",
        )
    return user


@router.put("/{user_id}", response_model=UserResponse)
def update_user(
    user_id: int,
    user_in: UserUpdate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="用户不存在",
        )
    if user.id != current_user.id and current_user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403-FORBIDDEN,
            detail="无权修改此用户",
        )
    update_data = user_in.model_dump(exclude_unset=True)
    if "email" in update_data:
        existing = db.query(User).filter(User.email == update_data["email"]).first()
        if existing and existing.id != user_id:
            raise HTTPException(
                status_code=status.HTTP_400-BAD_REQUEST,
                detail="邮箱已被使用",
            )
    for key, value in update_data.items():
        setattr(user, key, value)
    db.commit()
    db.refresh(user)
    return user


@router.delete("/{user_id}", status_code=status.HTTP_204-NO_CONTENT)
def delete_user(
    user_id: int,
    db: Session = Depends(get_db),
    current_user: User = Depends(require_admin),
):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="用户不存在",
        )
    db.delete(user)
    db.commit()
```

创建 `app/routers/posts.py`：

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session, selectinload

from app.database import get_db
from app.dependencies.auth import get_current_user
from app.models.user import User
from app.models.post import Post
from app.schemas.post import PostCreate, PostUpdate, PostResponse, PostWithAuthorResponse

router = APIRouter(prefix="/api/posts", tags=["文章"])


@router.post("/", response_model=PostResponse, status_code=status.HTTP_201-CREATED)
def create_post(
    post_in: PostCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    post = Post(
        title=post_in.title,
        content=post_in.content,
        author_id=current_user.id,
    )
    db.add(post)
    db.commit()
    db.refresh(post)
    return post


@router.get("/", response_model=list[PostResponse])
def list_posts(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    posts = db.query(Post).offset(skip).limit(limit).all()
    return posts


@router.get("/{post_id}", response_model=PostWithAuthorResponse)
def read_post(post_id: int, db: Session = Depends(get_db)):
    post = (
        db.query(Post)
        .options(selectinload(Post.author))
        .filter(Post.id == post_id)
        .first()
    )
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="文章不存在",
        )
    return post


@router.put("/{post_id}", response_model=PostResponse)
def update_post(
    post_id: int,
    post_in: PostUpdate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    post = db.query(Post).filter(Post.id == post_id).first()
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="文章不存在",
        )
    if post.author_id != current_user.id and current_user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403-FORBIDDEN,
            detail="无权修改此文章",
        )
    update_data = post_in.model_dump(exclude_unset=True)
    for key, value in update_data.items():
        setattr(post, key, value)
    db.commit()
    db.refresh(post)
    return post


@router.delete("/{post_id}", status_code=status.HTTP_204-NO_CONTENT)
def delete_post(
    post_id: int,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    post = db.query(Post).filter(Post.id == post_id).first()
    if not post:
        raise HTTPException(
            status_code=status.HTTP_404-NOT_FOUND,
            detail="文章不存在",
        )
    if post.author_id != current_user.id and current_user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403-FORBIDDEN,
            detail="无权删除此文章",
        )
    db.delete(post)
    db.commit()
```

创建 `app/routers/__init__.py`：

```python
from app.routers.auth import router as auth_router
from app.routers.users import router as users_router
from app.routers.posts import router as posts_router
```

**为什么路由使用 `prefix` 和 `tags`？** `prefix` 避免在每个路由装饰器中重复写 `/api/users` 等前缀；`tags` 用于Swagger UI中的接口分组显示。

**为什么 `model_dump(exclude_unset=True)`？** Pydantic v2的 `model_dump(exclude_unset=True)` 只返回用户实际传入的字段，未传入的字段不包含在字典中，避免将可选字段更新为 `None`。

### 3.9 应用入口

创建 `app/main.py`：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.database import engine, Base
from app.models import User, Post
from app.routers import auth_router, users_router, posts_router

Base.metadata.create_all(bind=engine)

app = FastAPI(
    title="用户管理API",
    description="Python + FastAPI + SQLAlchemy + SQLite 用户管理服务",
    version="1.0.0",
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(auth_router)
app.include_router(users_router)
app.include_router(posts_router)


@app.get("/")
def root():
    return {"message": "用户管理API服务运行中", "docs": "/docs"}
```

**为什么 `Base.metadata.create_all(bind=engine)` 在导入模型之后？** 必须先导入所有模型类，让它们注册到 `Base.metadata` 中，然后 `create_all` 才能根据所有模型创建对应的数据库表。

**为什么CORS配置 `allow_origins=["*"]`？** 开发阶段允许所有来源访问。生产环境应替换为具体的前端域名，如 `allow_origins=["https://yourdomain.com"]`。

> ⚠️ `allow_origins=["*"]` 与 `allow_credentials=True` 同时使用时，浏览器会拒绝携带凭据的请求。生产环境需指定具体域名。

### 3.10 辅助文件

创建 `app/__init__.py`（空文件）：

```python
```

创建 `.gitignore`：

```
.venv/
__pycache__/
*.db
.env
```

---

## 四、工具使用详解

### 4.1 FastAPI核心功能

#### 4.1.1 路由定义

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

| 参数类型 | 示例 | 说明 |
|----------|------|------|
| 路径参数 | `{item_id}` | URL路径的一部分，必需 |
| 查询参数 | `q: str \| None = None` | URL中 `?q=xxx` 部分，可选 |
| 请求体 | `item: ItemCreate` | JSON请求体，通过Pydantic模型定义 |

**路径参数验证**：

```python
from enum import Enum


class ItemType(str, Enum):
    book = "book"
    electronics = "electronics"


@app.get("/items/{item_type}/{item_id}")
def read_typed_item(item_type: ItemType, item_id: int):
    return {"type": item_type, "id": item_id}
```

> 官方文档：[路径参数](https://fastapi.tiangolo.com/zh/tutorial/path-params/) | [查询参数](https://fastapi.tiangolo.com/zh/tutorial/query-params/)

#### 4.1.2 依赖注入

FastAPI的依赖注入系统是其核心特性，通过 `Depends()` 声明依赖关系。

**基本依赖**：

```python
from fastapi import Depends


def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}


@app.get("/items")
def read_items(commons: dict = Depends(common_parameters)):
    return commons
```

**可复用依赖**：

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


def get_current_user(token: str = Depends(oauth2-scheme), db: Session = Depends(get_db)):
    ...


def require_admin(user: User = Depends(get_current_user)):
    ...
```

依赖可以嵌套组合：`require_admin` → `get_current_user` → `get_db`，FastAPI自动按依赖图解析执行。

> 官方文档：[依赖注入](https://fastapi.tiangolo.com/zh/tutorial/dependencies/)

#### 4.1.3 Pydantic模型

**基本模型**：

```python
from pydantic import BaseModel, EmailStr, field_validator


class UserCreate(BaseModel):
    name: str
    email: EmailStr
    age: int | None = None

    @field_validator("name")
    @classmethod
    def name_must_not_be_empty(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("姓名不能为空")
        return v.strip()
```

**嵌套模型**：

```python
class Address(BaseModel):
    city: str
    street: str


class UserWithAddress(BaseModel):
    name: str
    address: Address
```

**模型配置**：

```python
class UserResponse(BaseModel):
    id: int
    name: str

    model_config = {"from_attributes": True}
```

> 官方文档：[Pydantic v2](https://docs.pydantic.dev/latest/concepts/models/)

#### 4.1.4 自动文档

FastAPI自动生成两种交互式API文档：

| 文档类型 | 访问路径 | 说明 |
|----------|----------|------|
| Swagger UI | `/docs` | 交互式测试界面，可直接发送请求 |
| ReDoc | `/redoc` | 精美的只读文档界面，适合展示 |

自定义文档URL：

```python
app = FastAPI(
    docs_url="/api/docs",
    redoc_url="/api/redoc",
)
```

> 官方文档：[自动文档](https://fastapi.tiangolo.com/zh/tutorial/metadata/)

#### 4.1.5 请求体和响应模型

```python
from fastapi import APIRouter
from app.schemas.user import UserCreate, UserResponse

router = APIRouter()


@router.post("/", response_model=UserResponse, status_code=201)
def create_user(user_in: UserCreate):
    ...


@router.get("/", response_model=list[UserResponse])
def list_users():
    ...
```

`response_model` 的作用：
- 自动过滤返回数据（如移除密码字段）
- 在自动文档中展示响应格式
- 自动序列化为JSON

> 官方文档：[响应模型](https://fastapi.tiangolo.com/zh/tutorial/response-model/)

#### 4.1.6 异步支持

```python
@app.get("/async-example")
async def async_endpoint():
    await some_async_operation()
    return {"status": "ok"}


@app.get("/sync-example")
def sync_endpoint():
    some_sync_operation()
    return {"status": "ok"}
```

**何时使用async？** 如果路由中调用了异步I/O操作（如httpx异步请求、异步数据库驱动），使用 `async def`；如果使用同步数据库驱动（如本案例的SQLAlchemy同步模式），使用普通 `def`，FastAPI会在线程池中执行以避免阻塞事件循环。

> ⚠️ 在 `async def` 路由中调用同步阻塞操作（如同步数据库查询），会阻塞整个事件循环。应使用 `asyncio.to_thread()` 或改用 `def`。

> 官方文档：[async/await](https://fastapi.tiangolo.com/zh/async/)

### 4.2 SQLAlchemy核心功能

#### 4.2.1 模型定义

```python
from sqlalchemy import Column, Integer, String, Text, DateTime, ForeignKey
from sqlalchemy.orm import DeclarativeBase, relationship
from sqlalchemy import func


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    email = Column(String, unique=True, index=True, nullable=False)
    name = Column(String, nullable=False)
    hashed_password = Column(String, nullable=False)

    posts = relationship("Post", back_populates="author", lazy="selectin")


class Post(Base):
    __tablename__ = "posts"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    content = Column(Text)
    author_id = Column(Integer, ForeignKey("users.id"))

    author = relationship("User", back_populates="posts")
```

**常用Column类型**：

| 类型 | Python类型 | 说明 |
|------|-----------|------|
| `Integer` | int | 整数 |
| `String(N)` | str | 定长字符串 |
| `Text` | str | 不限长文本 |
| `Boolean` | bool | 布尔值 |
| `DateTime` | datetime | 日期时间 |
| `Float` | float | 浮点数 |
| `JSON` | dict/list | JSON数据 |

> 官方文档：[SQLAlchemy模型定义](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)

#### 4.2.2 会话管理

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine("sqlite:///./app.db")
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**为什么 `autocommit=False`？** 显式控制事务，避免部分写入导致数据不一致。需要手动调用 `db.commit()` 提交或 `db.rollback()` 回滚。

**为什么 `autoflush=False`？** 避免在每次查询前自动将未提交的变更刷新到数据库，给予更精确的控制。

> 官方文档：[会话管理](https://docs.sqlalchemy.org/en/20/orm/session.html)

#### 4.2.3 CRUD操作

**Create（创建）**：

```python
user = User(email="test@example.com", name="张三", hashed_password="...")
db.add(user)
db.commit()
db.refresh(user)
```

**Read（读取）**：

```python
user = db.query(User).filter(User.id == user_id).first()
users = db.query(User).offset(skip).limit(limit).all()
count = db.query(User).count()
```

SQLAlchemy 2.0风格（推荐）：

```python
from sqlalchemy import select

stmt = select(User).where(User.id == user_id)
user = db.execute(stmt).scalar_one_or_none()

stmt = select(User).offset(skip).limit(limit)
users = db.execute(stmt).scalars().all()
```

**Update（更新）**：

```python
user.name = "新名字"
db.commit()
db.refresh(user)
```

**Delete（删除）**：

```python
db.delete(user)
db.commit()
```

> 官方文档：[CRUD操作](https://docs.sqlalchemy.org/en/20/orm/queryguide.html)

#### 4.2.4 关系查询

**joinedload（急加载，JOIN查询）**：

```python
from sqlalchemy.orm import joinedload

post = (
    db.query(Post)
    .options(joinedload(Post.author))
    .filter(Post.id == post_id)
    .first()
)
```

生成一条JOIN SQL，适合一对一或需要一起加载的一对多关系。

**selectinload（急加载，IN查询）**：

```python
from sqlalchemy.orm import selectinload

posts = (
    db.query(Post)
    .options(selectinload(Post.author))
    .all()
)
```

生成一条SELECT ... WHERE id IN (...) SQL，适合一对多集合加载，避免JOIN导致的笛卡尔积。

**lazy（延迟加载）**：

```python
class User(Base):
    posts = relationship("Post", back_populates="author", lazy="select")
```

| 策略 | SQL方式 | 适用场景 |
|------|---------|----------|
| `joinedload` | JOIN | 一对一、少量一对多 |
| `selectinload` | IN子查询 | 一对多集合 |
| `lazy="select"` | 延迟查询 | 不确定是否需要关联数据 |
| `lazy="noload"` | 不加载 | 明确不需要关联数据 |

> 官方文档：[关系加载](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html)

### 4.3 认证和安全

#### 4.3.1 OAuth2密码流

```python
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

oauth2-scheme = OAuth2PasswordBearer(tokenUrl="/api/auth/login")


@router.post("/login")
def login(form_data: OAuth2PasswordRequestForm = Depends()):
    ...
```

`OAuth2PasswordBearer` 从请求头 `Authorization: Bearer <token>` 中提取Token。`OAuth2PasswordRequestForm` 处理标准OAuth2登录表单。

> 官方文档：[OAuth2密码流](https://fastapi.tiangolo.com/zh/tutorial/security/oauth2-jwt/)

#### 4.3.2 JWT Token

```python
from jose import jwt

token = jwt.encode({"sub": str(user.id), "exp": expire}, SECRET_KEY, algorithm=ALGORITHM)
payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
```

JWT结构：`Header.Payload.Signature`，Payload中 `sub` 存储用户标识，`exp` 存储过期时间。

> 官方文档：[python-jose](https://python-jose.readthedocs.io/en/latest/) | [JWT标准](https://jwt.io/)

#### 4.3.3 密码加密

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

hashed = pwd_context.hash("password123")
is_valid = pwd_context.verify("password123", hashed)
```

**为什么不用明文存储密码？** 数据库泄露时，明文密码直接暴露。bcrypt自动加盐（salt），且计算成本可调，抵御暴力破解。

> 官方文档：[passlib](https://passlib.readthedocs.io/en/stable/) | [bcrypt](https://pypi.org/project/bcrypt/)

#### 4.3.4 CORS配置

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

| 参数 | 说明 |
|------|------|
| `allow_origins` | 允许的来源域名列表 |
| `allow_credentials` | 是否允许携带Cookie |
| `allow_methods` | 允许的HTTP方法 |
| `allow_headers` | 允许的请求头 |

> 官方文档：[CORS中间件](https://fastapi.tiangolo.com/zh/tutorial/cors/)

---

## 五、运行与验证

### 5.1 安装依赖

```bash
pip install fastapi uvicorn sqlalchemy python-jose[cryptography] passlib[bcrypt] python-dotenv pydantic-settings
```

### 5.2 启动服务

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

| 参数 | 说明 |
|------|------|
| `--reload` | 文件变更时自动重启（仅开发环境） |
| `--host` | 监听地址 |
| `--port` | 监听端口 |

> ⚠️ `--reload` 仅用于开发，生产环境使用 `gunicorn` + `uvicorn.workers.UvicornWorker`。

### 5.3 验证API

**访问自动文档**：

- Swagger UI：http://localhost:8000/docs
- ReDoc：http://localhost:8000/redoc

**注册用户**：

```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"name\":\"张三\",\"password\":\"123456\"}"
```

**登录获取Token**：

```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test@example.com&password=123456"
```

**使用Token访问受保护接口**：

```bash
curl http://localhost:8000/api/users/me \
  -H "Authorization: Bearer <your-token>"
```

**创建文章**：

```bash
curl -X POST http://localhost:8000/api/posts/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-token>" \
  -d "{\"title\":\"我的第一篇文章\",\"content\":\"Hello World\"}"
```

**查询文章（含作者信息）**：

```bash
curl http://localhost:8000/api/posts/1 \
  -H "Authorization: Bearer <your-token>"
```

---

## 六、常见问题

### 6.1 `ImportError: No module named 'app'`

**原因**：Python模块搜索路径未包含项目根目录。

**解决**：在项目根目录下运行 `uvicorn`，或设置 `PYTHONPATH`：

```bash
set PYTHONPATH=.
uvicorn app.main:app --reload
```

### 6.2 `pydantic_core._pydantic_core.ValidationError`

**原因**：请求数据不符合Pydantic模型定义。

**解决**：检查请求体字段名、类型是否与Schema一致，FastAPI返回的422错误中包含详细的验证失败信息。

### 6.3 SQLAlchemy `DetachedInstanceError`

**原因**：在Session关闭后访问懒加载的关联属性。

**解决**：在Session活跃时使用 `joinedload` 或 `selectinload` 急加载关联数据，或在Schema中只序列化已加载的字段。

### 6.4 `bcrypt` 安装失败

**原因**：bcrypt需要C编译环境。

**解决**：安装Visual Studio Build Tools，或使用预编译包：

```bash
pip install bcrypt --only-binary=bcrypt
```

### 6.5 SQLite并发写入报错

**原因**：SQLite不支持高并发写入，多个写入请求会互相锁定。

**解决**：开发阶段可接受；生产环境切换到PostgreSQL或MySQL，修改 `DATABASE_URL` 即可，SQLAlchemy代码无需改动。

### 6.6 Swagger UI中Authorize按钮无法使用

**原因**：登录接口未使用 `OAuth2PasswordRequestForm`，或 `tokenUrl` 配置不正确。

**解决**：确保 `OAuth2PasswordBearer(tokenUrl="/api/auth/login")` 中的路径与实际登录路由一致，登录接口参数使用 `OAuth2PasswordRequestForm = Depends()`。

### 6.7 `python-jose` 与 `cryptography` 版本冲突

**原因**：`python-jose[cryptography]` 依赖的 `cryptography` 版本可能与其他包冲突。

**解决**：使用 `pip install python-jose[cryptography] --upgrade` 更新到兼容版本，或考虑使用 [PyJWT](https://pypi.org/project/PyJWT/) 替代。

---

## 七、学习要点总结

| 技术点 | 本案例中的使用 | 核心概念 |
|--------|---------------|----------|
| FastAPI路由 | `@app.get`、`@app.post`、路径参数、查询参数 | 声明式路由定义 |
| FastAPI依赖注入 | `Depends(get_db)`、`Depends(get_current_user)` | IoC容器、自动解析依赖图 |
| Pydantic模型 | `BaseModel`、`field_validator`、`model_config` | 数据验证、序列化、类型安全 |
| 自动文档 | Swagger UI (`/docs`)、ReDoc (`/redoc`) | OpenAPI规范自动生成 |
| SQLAlchemy模型 | `DeclarativeBase`、`Column`、`relationship` | ORM映射、关系定义 |
| SQLAlchemy会话 | `sessionmaker`、`get_db`生成器 | 事务管理、连接池 |
| SQLAlchemy CRUD | `db.add`、`db.query`、`db.commit`、`db.delete` | 数据库操作 |
| SQLAlchemy关系查询 | `joinedload`、`selectinload` | N+1问题、加载策略 |
| OAuth2密码流 | `OAuth2PasswordBearer`、`OAuth2PasswordRequestForm` | 标准认证流程 |
| JWT | `python-jose` 编解码Token | 无状态认证 |
| 密码加密 | `passlib` + `bcrypt` | 单向哈希、盐值 |
| CORS | `CORSMiddleware` | 跨域安全策略 |
| 分层架构 | routers / models / schemas / services / dependencies | 关注点分离 |
| 配置管理 | `pydantic-settings` + `.env` | 环境隔离、类型安全配置 |

---

[← 返回导航](../README.md)
