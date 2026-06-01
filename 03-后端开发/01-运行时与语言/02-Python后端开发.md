# Python后端开发

> **Python后端开发**：FastAPI与Django Web开发框架

> **文档版本**：v2.0  
> **更新时间**：2026-04-28  
> **官方文档**：[Python](https://www.python.org/)、[FastAPI中文文档](https://fastapi.tiangolo.com/zh/)、[Django 6.0文档](https://docs.djangoproject.com/en/6.0/)

Python是流行的后端开发语言，拥有FastAPI、Django等优秀的Web框架。

---

## 一、是什么

Python是一种简洁、易读的编程语言，在后端开发领域有广泛应用。

### 应用场景

| 场景 | 说明 |
|------|------|
| Web应用 | 网站后端、API服务 |
| 数据处理 | 数据分析、爬虫 |
| AI应用 | 机器学习、深度学习 |
| 自动化 | 脚本、自动化任务 |
| 微服务 | 服务端应用 |

---

## 二、环境配置

### 2.1 Python安装

> ⚠️ **版本说明**：Python最新稳定版为 **3.14.3**（截至2026-04-28）

#### Windows安装

1. **官网下载安装**
   ```powershell
   # 访问 https://www.python.org/downloads/windows/
   # 下载 Windows installer (64-bit)
   # 安装时勾选 "Add Python to PATH"
   ```

2. **使用 winget 安装（推荐）**
   ```powershell
   winget install Python.Python.3.14
   ```

3. **使用 Chocolatey 安装**
   ```powershell
   choco install python
   ```

4. **验证安装**
   ```powershell
   python --version
   pip --version
   ```

#### macOS安装

1. **使用 Homebrew 安装（推荐）**
   ```bash
   brew install python@3.14
   ```

2. **官网下载安装**
   ```bash
   # 访问 https://www.python.org/downloads/macos/
   # 下载 macOS 64-bit universal2 installer
   ```

3. **验证安装**
   ```bash
   python3 --version
   pip3 --version
   ```

#### Linux安装

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install python3.14 python3.14-venv python3-pip
```

**CentOS/RHEL:**
```bash
sudo yum install python314 python314-pip
```

**Arch Linux:**
```bash
sudo pacman -S python
```

**验证安装:**
```bash
python3 --version
pip3 --version
```

---

### 2.2 虚拟环境配置

> ⚠️ **重要**：每个项目都应使用独立的虚拟环境，避免依赖冲突

#### venv（Python内置）

**创建虚拟环境:**
```bash
# 创建名为 venv 的虚拟环境
python -m venv venv

# 或指定 Python 版本
python3.14 -m venv venv
```

**激活虚拟环境:**
```bash
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# Windows (CMD)
.\venv\Scripts\activate.bat

# macOS/Linux
source venv/bin/activate
```

**退出虚拟环境:**
```bash
deactivate
```

**删除虚拟环境:**
```bash
# 直接删除文件夹即可
rm -rf venv  # macOS/Linux
rmdir /s venv  # Windows
```

#### Conda（Anaconda/Miniconda）

**安装 Miniconda:**
```bash
# 下载地址: https://docs.conda.io/en/latest/miniconda.html
# Windows: 下载 .exe 安装程序
# macOS: brew install --cask miniconda
# Linux: 下载 .sh 脚本并执行
```

**创建虚拟环境:**
```bash
# 创建新环境
conda create --name myproject python=3.14

# 创建环境并指定位置
conda create --prefix ./envs/myproject python=3.14
```

**激活/退出环境:**
```bash
# 激活环境
conda activate myproject

# 退出环境
conda deactivate
```

**管理环境:**
```bash
# 列出所有环境
conda env list

# 删除环境
conda remove --name myproject --all

# 导出环境配置
conda env export > environment.yml

# 从配置文件创建环境
conda env create -f environment.yml
```

---

### 2.3 包管理工具

#### pip（Python默认包管理器）

**安装包:**
```bash
# 安装单个包
pip install fastapi

# 安装指定版本
pip install fastapi==0.136.0

# 安装最新版本
pip install fastapi --upgrade

# 从 requirements.txt 安装
pip install -r requirements.txt
```

**卸载包:**
```bash
pip uninstall fastapi

# 卸载多个包
pip uninstall fastapi uvicorn
```

**查看已安装的包:**
```bash
# 列出所有包
pip list

# 查看包详情
pip show fastapi

# 检查过时的包
pip list --outdated
```

**导出依赖:**
```bash
# 导出当前环境所有依赖
pip freeze > requirements.txt

# 导出时排除路径
pip freeze | grep -v "^\-e" > requirements.txt
```

**配置镜像源:**
```bash
# 临时使用镜像
pip install fastapi -i https://pypi.tuna.tsinghua.edu.cn/simple

# 永久配置镜像
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 常用国内镜像
# 清华: https://pypi.tuna.tsinghua.edu.cn/simple
# 阿里云: https://mirrors.aliyun.com/pypi/simple/
# 豆瓣: https://pypi.douban.com/simple/
```

#### Poetry（现代包管理工具）

**安装 Poetry:**
```bash
# Windows (PowerShell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -

# macOS/Linux
curl -sSL https://install.python-poetry.org | python3 -

# 使用 pip 安装
pip install poetry
```

**创建新项目:**
```bash
# 创建新项目
poetry new myproject

# 在现有项目中初始化
poetry init
```

**管理依赖:**
```bash
# 添加依赖
poetry add fastapi

# 添加开发依赖
poetry add pytest --group dev

# 添加指定版本
poetry add fastapi@^0.136.0

# 移除依赖
poetry remove fastapi

# 安装所有依赖
poetry install

# 只安装生产依赖
poetry install --only main
```

**虚拟环境管理:**
```bash
# 创建虚拟环境
poetry env use python3.14

# 激活虚拟环境
poetry shell

# 在虚拟环境中运行命令
poetry run python main.py

# 查看虚拟环境信息
poetry env info

# 列出所有虚拟环境
poetry env list
```

**导出依赖:**
```bash
# 导出为 requirements.txt
poetry export -f requirements.txt --output requirements.txt

# 包含开发依赖
poetry export -f requirements.txt --output requirements.txt --with dev
```

---

## 三、核心内容

### 3.1 Python基础

| 内容 | 说明 |
|------|------|
| 基础语法 | 变量、数据类型、运算符 |
| 控制流 | 条件、循环 |
| 函数 | 定义、参数、返回值、装饰器 |
| 类 | 面向对象、继承、多态 |
| 模块 | 导入、包管理 |
| 异常处理 | try/except/finally |
| 文件操作 | 读写文件、JSON处理 |

---

### 3.2 FastAPI框架

> ⚠️ **版本说明**：FastAPI最新版本为 **0.136.0**（截至2026-04-28）

#### 安装FastAPI

```bash
pip install fastapi uvicorn[standard]
```

#### 项目创建

**项目结构:**
```
my_fastapi_project/
├── app/
│   ├── __init__.py
│   ├── main.py          # 应用入口
│   ├── routers/         # 路由模块
│   │   ├── __init__.py
│   │   └── users.py
│   ├── models/          # 数据模型
│   │   ├── __init__.py
│   │   └── user.py
│   ├── schemas/         # Pydantic模型
│   │   ├── __init__.py
│   │   └── user.py
│   ├── services/        # 业务逻辑
│   │   └── user_service.py
│   └── dependencies.py  # 依赖项
├── tests/
│   └── test_main.py
├── requirements.txt
└── README.md
```

#### 基础示例

**创建 main.py:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(
    title="My API",
    description="A sample FastAPI application",
    version="1.0.0"
)

class Item(BaseModel):
    name: str
    price: float
    is_offer: bool = False

@app.get("/")
async def root():
    return {"message": "Hello World"}

@app.get("/items/{item_id}")
async def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}

@app.post("/items/")
async def create_item(item: Item):
    return item

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item):
    return {"item_id": item_id, **item.model_dump()}
```

**运行服务:**
```bash
uvicorn app.main:app --reload

# 指定端口和主机
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

#### 路由详解

**路径参数:**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
async def read_user(user_id: int):
    return {"user_id": user_id}

@app.get("/users/me")
async def read_user_me():
    return {"user_id": "current user"}

@app.get("/files/{file_path:path}")
async def read_file(file_path: str):
    return {"file_path": file_path}
```

**查询参数:**
```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/")
async def read_items(
    q: Annotated[str | None, Query(max_length=50)] = None,
    skip: int = 0,
    limit: int = 100
):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/search/")
async def search_items(
    q: Annotated[list[str] | None, Query()] = None
):
    query_items = {"q": q}
    return query_items
```

**请求体:**
```python
from typing import Annotated
from fastapi import FastAPI, Body
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

@app.post("/items/")
async def create_item(item: Item):
    return item

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item, q: str | None = None):
    result = {"item_id": item_id, **item.model_dump()}
    if q:
        result.update({"q": q})
    return result
```

#### 依赖注入

**基本依赖:**
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: Annotated[dict, Depends(common_parameters)]):
    return commons

@app.get("/users/")
async def read_users(commons: Annotated[dict, Depends(common_parameters)]):
    return commons
```

**类作为依赖:**
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

class CommonParams:
    def __init__(self, q: str | None = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: Annotated[CommonParams, Depends()]):
    return {
        "q": commons.q,
        "skip": commons.skip,
        "limit": commons.limit
    }
```

**子依赖:**
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def query_extractor(q: str | None = None):
    return q

def query_or_cookie_extractor(
    q: Annotated[str, Depends(query_extractor)],
    last_query: str | None = None
):
    if not q:
        return last_query
    return q

@app.get("/items/")
async def read_query(
    query: Annotated[str, Depends(query_or_cookie_extractor)]
):
    return {"query": query}
```

#### 数据验证（Pydantic）

**基础模型:**
```python
from datetime import datetime
from typing import Annotated
from pydantic import BaseModel, Field, EmailStr

class User(BaseModel):
    id: int
    name: Annotated[str, Field(min_length=2, max_length=50)]
    email: EmailStr
    age: Annotated[int, Field(ge=0, le=150)]
    created_at: datetime
    is_active: bool = True

class UserCreate(BaseModel):
    name: Annotated[str, Field(min_length=2, max_length=50)]
    email: EmailStr
    password: Annotated[str, Field(min_length=8)]

class UserOut(BaseModel):
    id: int
    name: str
    email: EmailStr
    created_at: datetime

    model_config = {"from_attributes": True}
```

**嵌套模型:**
```python
from pydantic import BaseModel

class Image(BaseModel):
    url: str
    name: str

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
    tags: list[str] = []
    image: Image | None = None
```

**验证器:**
```python
from typing import Annotated
from pydantic import BaseModel, Field, field_validator

class User(BaseModel):
    name: Annotated[str, Field(min_length=2)]
    email: str
    
    @field_validator("email")
    @classmethod
    def email_must_contain_at(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError("must contain @")
        return v
```

#### 自动文档

FastAPI自动生成Swagger UI和ReDoc文档：

**访问文档:**
```
Swagger UI: http://localhost:8000/docs
ReDoc:      http://localhost:8000/redoc
OpenAPI:    http://localhost:8000/openapi.json
```

**自定义文档:**
```python
from fastapi import FastAPI

app = FastAPI(
    title="My API",
    description="API文档描述",
    version="1.0.0",
    docs_url="/documentation",
    redoc_url="/redocumentation",
    openapi_url="/openapi.json"
)

@app.get("/items/", tags=["items"], summary="获取所有项目")
async def read_items():
    """
    获取所有项目的列表
    
    - **返回**: 项目列表
    """
    return [{"name": "Item 1"}, {"name": "Item 2"}]
```

#### 完整RESTful API示例

```python
from datetime import datetime
from typing import Annotated
from fastapi import FastAPI, HTTPException, Depends, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel, Field, EmailStr
from uuid import uuid4

app = FastAPI(title="User Management API", version="1.0.0")
security = HTTPBearer()

fake_db: dict[str, dict] = {}

class UserCreate(BaseModel):
    name: Annotated[str, Field(min_length=2, max_length=50)]
    email: EmailStr
    age: Annotated[int, Field(ge=0, le=150)]

class UserUpdate(BaseModel):
    name: Annotated[str | None, Field(min_length=2, max_length=50)] = None
    email: EmailStr | None = None
    age: Annotated[int | None, Field(ge=0, le=150)] = None

class UserOut(BaseModel):
    id: str
    name: str
    email: EmailStr
    age: int
    created_at: datetime

def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials
    if token != "valid-token":
        raise HTTPException(
            status_code=status.HTTP_401-UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )
    return {"username": "user"}

@app.post("/users/", response_model=UserOut, status_code=status.HTTP_201-CREATED)
async def create_user(user: UserCreate):
    user_id = str(uuid4())
    now = datetime.now()
    fake_db[user_id] = {
        "id": user_id,
        "name": user.name,
        "email": user.email,
        "age": user.age,
        "created_at": now
    }
    return fake_db[user_id]

@app.get("/users/", response_model=list[UserOut])
async def list_users(skip: int = 0, limit: int = 100):
    users = list(fake_db.values())
    return users[skip : skip + limit]

@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(user_id: str):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    return fake_db[user_id]

@app.put("/users/{user_id}", response_model=UserOut)
async def update_user(user_id: str, user: UserUpdate):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    
    stored_user = fake_db[user_id]
    update_data = user.model_dump(exclude_unset=True)
    stored_user.update(update_data)
    fake_db[user_id] = stored_user
    return stored_user

@app.delete("/users/{user_id}", status_code=status.HTTP_204-NO_CONTENT)
async def delete_user(user_id: str):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    del fake_db[user_id]
    return None

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

### 3.3 Django框架

> ⚠️ **版本说明**：Django最新版本为 **6.0.4**（截至2026-04-28）  
> ⚠️ **LTS版本**：Django 5.2是LTS版本，支持到2028年  
> ⚠️ **重要变更**：Django 6.0不再支持Python 3.10和3.11，需要Python 3.12+

#### 安装Django

```bash
pip install django==6.0.4
```

#### 项目创建

**创建项目:**
```bash
django-admin startproject myproject

# 在当前目录创建
django-admin startproject myproject .
```

**项目结构:**
```
myproject/
├── manage.py
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── apps/
    └── __init__.py
```

**创建应用:**
```bash
python manage.py startapp users
```

**应用结构:**
```
users/
├── __init__.py
├── admin.py
├── apps.py
├── migrations/
│   └── __init__.py
├── models.py
├── tests.py
└── views.py
```

**注册应用（settings.py）:**
```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "users.apps.UsersConfig",
]
```

#### 模型定义

**基础模型:**
```python
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        verbose_name_plural = "Categories"
        ordering = ["-created_at"]
    
    def __str__(self):
        return self.name

class Article(models.Model):
    STATUS_CHOICES = [
        ("draft", "Draft"),
        ("published", "Published"),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    author = models.ForeignKey(
        User, 
        on_delete=models.CASCADE,
        related_name="articles"
    )
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        related_name="articles"
    )
    tags = models.ManyToManyField("Tag", blank=True)
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default="draft"
    )
    views = models.PositiveIntegerField(default=0)
    is_published = models.BooleanField(default=False)
    published_at = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["slug"]),
            models.Index(fields=["status"]),
        ]
    
    def __str__(self):
        return self.title

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    
    def __str__(self):
        return self.name
```

**字段类型:**
```python
from django.db import models

class AllFields(models.Model):
    char_field = models.CharField(max_length=100)
    text_field = models.TextField()
    integer_field = models.IntegerField()
    float_field = models.FloatField()
    decimal_field = models.DecimalField(max_digits=10, decimal_places=2)
    boolean_field = models.BooleanField(default=False)
    date_field = models.DateField()
    time_field = models.TimeField()
    datetime_field = models.DateTimeField()
    email_field = models.EmailField()
    url_field = models.URLField()
    file_field = models.FileField(upload_to="files/")
    image_field = models.ImageField(upload_to="images/")
    json_field = models.JSONField(default=dict)
    uuid_field = models.UUIDField()
```

#### 数据库迁移

```bash
# 生成迁移文件
python manage.py makemigrations

# 指定应用生成迁移
python manage.py makemigrations users

# 查看迁移SQL
python manage.py sqlmigrate users 0001

# 执行迁移
python manage.py migrate

# 查看迁移状态
python manage.py showmigrations

# 回滚迁移
python manage.py migrate users 0001
```

#### 视图

**函数视图:**
```python
from django.shortcuts import render, get_object_or_404
from django.http import JsonResponse, HttpResponse
from django.views.decorators.http import require_http_methods
from .models import Article

@require_http_methods(["GET"])
def article_list(request):
    articles = Article.objects.filter(is_published=True)
    data = [
        {
            "id": article.id,
            "title": article.title,
            "content": article.content[:100],
        }
        for article in articles
    ]
    return JsonResponse({"articles": data})

@require_http_methods(["GET"])
def article_detail(request, pk):
    article = get_object_or_404(Article, pk=pk, is_published=True)
    return JsonResponse({
        "id": article.id,
        "title": article.title,
        "content": article.content,
        "author": article.author.username,
        "created_at": article.created_at.isoformat(),
    })
```

**类视图:**
```python
from django.views import View
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.urls import reverse_lazy
from django.http import JsonResponse
from .models import Article
from .forms import ArticleForm

class ArticleListView(ListView):
    model = Article
    template_name = "articles/article_list.html"
    context_object_name = "articles"
    paginate_by = 10
    
    def get_queryset(self):
        return Article.objects.filter(is_published=True)

class ArticleDetailView(DetailView):
    model = Article
    template_name = "articles/article_detail.html"
    context_object_name = "article"

class ArticleCreateView(CreateView):
    model = Article
    form_class = ArticleForm
    template_name = "articles/article_form.html"
    success_url = reverse_lazy("article-list")

class ArticleUpdateView(UpdateView):
    model = Article
    form_class = ArticleForm
    template_name = "articles/article_form.html"
    success_url = reverse_lazy("article-list")

class ArticleDeleteView(DeleteView):
    model = Article
    success_url = reverse_lazy("article-list")
```

**API视图（使用Django REST Framework）:**
```python
from rest_framework import viewsets, status
from rest_framework.decorators import api_view, action
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticatedOrReadOnly
from .models import Article
from .serializers import ArticleSerializer

@api_view(["GET", "POST"])
def article_list_api(request):
    if request.method == "GET":
        articles = Article.objects.filter(is_published=True)
        serializer = ArticleSerializer(articles, many=True)
        return Response(serializer.data)
    
    elif request.method == "POST":
        serializer = ArticleSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(author=request.user)
            return Response(serializer.data, status=status.HTTP_201-CREATED)
        return Response(serializer.errors, status=status.HTTP_400-BAD_REQUEST)

class ArticleViewSet(viewsets.ModelViewSet):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
    permission_classes = [IsAuthenticatedOrReadOnly]
    
    def perform_create(self, serializer):
        serializer.save(author=self.request.user)
    
    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):
        article = self.get_object()
        article.is_published = True
        article.save()
        return Response({"status": "published"})
```

#### URL配置

**项目URL（urls.py）:**
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/", include("users.urls")),
    path("articles/", include("articles.urls")),
]
```

**应用URL（users/urls.py）:**
```python
from django.urls import path
from . import views

app_name = "users"

urlpatterns = [
    path("", views.article_list, name="article-list"),
    path("<int:pk>/", views.article_detail, name="article-detail"),
]
```

#### Admin后台

**注册模型:**
```python
from django.contrib import admin
from .models import Article, Category, Tag

@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):
    list_display = ["title", "author", "status", "created_at"]
    list_filter = ["status", "category", "is_published"]
    search_fields = ["title", "content"]
    prepopulated_fields = {"slug": ("title",)}
    raw_id_fields = ["author"]
    date_hierarchy = "created_at"
    ordering = ["-created_at"]
    
    fieldsets = (
        ("基本信息", {
            "fields": ("title", "slug", "content")
        }),
        ("分类和标签", {
            "fields": ("category", "tags")
        }),
        ("发布信息", {
            "fields": ("author", "status", "is_published")
        }),
    )

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ["name", "created_at"]
    search_fields = ["name"]

admin.site.register(Tag)
```

**自定义Admin站点:**
```python
from django.contrib import admin

admin.site.site_header = "我的管理后台"
admin.site.site_title = "管理后台"
admin.site.index_title = "欢迎使用管理后台"
```

#### 完整项目示例

**models.py:**
```python
from django.db import models
from django.contrib.auth.models import User

class BlogPost(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_published = models.BooleanField(default=False)
    
    class Meta:
        ordering = ["-created_at"]
    
    def __str__(self):
        return self.title
```

**views.py:**
```python
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from .models import BlogPost
from .forms import BlogPostForm

def post_list(request):
    posts = BlogPost.objects.filter(is_published=True)
    return render(request, "blog/post_list.html", {"posts": posts})

def post_detail(request, pk):
    post = get_object_or_404(BlogPost, pk=pk)
    return render(request, "blog/post_detail.html", {"post": post})

@login_required
def post_create(request):
    if request.method == "POST":
        form = BlogPostForm(request.POST)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            messages.success(request, "文章创建成功！")
            return redirect("post-detail", pk=post.pk)
    else:
        form = BlogPostForm()
    return render(request, "blog/post_form.html", {"form": form})

@login_required
def post_update(request, pk):
    post = get_object_or_404(BlogPost, pk=pk, author=request.user)
    if request.method == "POST":
        form = BlogPostForm(request.POST, instance=post)
        if form.is_valid():
            form.save()
            messages.success(request, "文章更新成功！")
            return redirect("post-detail", pk=post.pk)
    else:
        form = BlogPostForm(instance=post)
    return render(request, "blog/post_form.html", {"form": form})

@login_required
def post_delete(request, pk):
    post = get_object_or_404(BlogPost, pk=pk, author=request.user)
    if request.method == "POST":
        post.delete()
        messages.success(request, "文章删除成功！")
        return redirect("post-list")
    return render(request, "blog/post_confirm_delete.html", {"post": post})
```

**forms.py:**
```python
from django import forms
from .models import BlogPost

class BlogPostForm(forms.ModelForm):
    class Meta:
        model = BlogPost
        fields = ["title", "content", "is_published"]
        widgets = {
            "title": forms.TextInput(attrs={"class": "form-control"}),
            "content": forms.Textarea(attrs={"class": "form-control", "rows": 10}),
        }
```

**urls.py:**
```python
from django.urls import path
from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="post-list"),
    path("<int:pk>/", views.post_detail, name="post-detail"),
    path("create/", views.post_create, name="post-create"),
    path("<int:pk>/update/", views.post_update, name="post-update"),
    path("<int:pk>/delete/", views.post_delete, name="post-delete"),
]
```

---

### 3.4 数据库操作

#### SQLAlchemy

**安装:**
```bash
pip install sqlalchemy asyncpg
```

**同步操作:**
```python
from sqlalchemy import create_engine, Column, Integer, String, DateTime, ForeignKey
from sqlalchemy.orm import declarative_base, Session, relationship, sessionmaker
from datetime import datetime

DATABASE_URL = "postgresql://user:password@localhost/mydb"

engine = create_engine(DATABASE_URL, echo=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(50), nullable=False)
    email = Column(String(100), unique=True, index=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    posts = relationship("Post", back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False)
    content = Column(String)
    author_id = Column(Integer, ForeignKey("users.id"))
    created_at = Column(DateTime, default=datetime.utcnow)
    author = relationship("User", back_populates="posts")

Base.metadata.create_all(bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def create_user(db: Session, name: str, email: str):
    user = User(name=name, email=email)
    db.add(user)
    db.commit()
    db.refresh(user)
    return user

def get_users(db: Session, skip: int = 0, limit: int = 100):
    return db.query(User).offset(skip).limit(limit).all()

def get_user_by_email(db: Session, email: str):
    return db.query(User).filter(User.email == email).first()

def update_user(db: Session, user_id: int, name: str):
    user = db.query(User).filter(User.id == user_id).first()
    if user:
        user.name = name
        db.commit()
        db.refresh(user)
    return user

def delete_user(db: Session, user_id: int):
    user = db.query(User).filter(User.id == user_id).first()
    if user:
        db.delete(user)
        db.commit()
    return user

if __name__ == "__main__":
    db = SessionLocal()
    
    user = create_user(db, "张三", "zhangsan@example.com")
    print(f"创建用户: {user.name}")
    
    users = get_users(db)
    for u in users:
        print(f"用户: {u.name}, 邮箱: {u.email}")
    
    db.close()
```

**异步操作:**
```python
from sqlalchemy import Column, Integer, String, select
from sqlalchemy.orm import declarative_base
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

DATABASE_URL = "postgresql+asyncpg://user:password@localhost/mydb"

engine = create_async_engine(DATABASE_URL, echo=True)
AsyncSessionLocal = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(50), nullable=False)
    email = Column(String(100), unique=True, index=True)

async def create_user_async(name: str, email: str):
    async with AsyncSessionLocal() as session:
        async with session.begin():
            user = User(name=name, email=email)
            session.add(user)
            await session.flush()
            await session.refresh(user)
            return user

async def get_users_async():
    async with AsyncSessionLocal() as session:
        result = await session.execute(select(User))
        return result.scalars().all()

import asyncio

async def main():
    user = await create_user_async("李四", "lisi@example.com")
    print(f"创建用户: {user.name}")
    
    users = await get_users_async()
    for u in users:
        print(f"用户: {u.name}")

asyncio.run(main())
```

#### Django ORM

**查询操作:**
```python
from django.db.models import Q, F, Count, Avg, Sum, Max, Min
from myapp.models import Article, Category

articles = Article.objects.all()

articles = Article.objects.filter(is_published=True)

articles = Article.objects.filter(title__icontains="python")

articles = Article.objects.filter(
    Q(title__icontains="python") | Q(content__icontains="django")
)

article = Article.objects.get(pk=1)

article, created = Article.objects.get_or_create(
    title="Unique Title",
    defaults={"content": "Content", "author_id": 1}
)

articles = Article.objects.select_related("author", "category")

articles = Article.objects.prefetch_related("tags")

articles = Article.objects.filter(
    views__gt=100
).annotate(
    comment_count=Count("comments")
).order_by("-views")

result = Article.objects.aggregate(
    avg_views=Avg("views"),
    total_views=Sum("views"),
    max_views=Max("views")
)

Article.objects.filter(pk=1).update(views=F("views") + 1)

Article.objects.filter(is_published=False).delete()
```

**创建和更新:**
```python
article = Article.objects.create(
    title="New Article",
    content="Content",
    author_id=1
)

article = Article(title="New Article", content="Content", author_id=1)
article.save()

article.title = "Updated Title"
article.save()

Article.objects.filter(author_id=1).update(status="published")

category = Category.objects.get(pk=1)
article.category = category
article.save()

article.tags.add(tag1, tag2)
article.tags.remove(tag1)
article.tags.clear()
article.tags.set([tag1, tag2, tag3])
```

**事务处理:**
```python
from django.db import transaction

@transaction.atomic
def create_order_with_items(order_data, items_data):
    order = Order.objects.create(**order_data)
    for item_data in items_data:
        OrderItem.objects.create(order=order, **item_data)
    return order

def transfer_money(from_id, to_id, amount):
    with transaction.atomic():
        from_account = Account.objects.select_for_update().get(pk=from_id)
        to_account = Account.objects.select_for_update().get(pk=to_id)
        
        if from_account.balance < amount:
            raise ValueError("余额不足")
        
        from_account.balance -= amount
        to_account.balance += amount
        
        from_account.save()
        to_account.save()
```

---

### 3.5 异步编程

| 内容 | 说明 |
|------|------|
| asyncio | 异步I/O框架 |
| async/await | 异步语法 |
| 异步Web | FastAPI异步支持 |
| 异步数据库 | asyncpg、motor |

**基础示例:**
```python
import asyncio

async def fetch_data(url: str) -> str:
    await asyncio.sleep(1)
    return f"Data from {url}"

async def main():
    urls = ["url1", "url2", "url3"]
    tasks = [fetch_data(url) for url in urls]
    results = await asyncio.gather(*tasks)
    for result in results:
        print(result)

asyncio.run(main())
```

---

## 四、学习路径

```
Python基础 → FastAPI/Django → 数据库操作 → 异步编程 → 实战项目
```

### 4.1 Python基础

**学习内容**：
- 基础语法
- 函数和类
- 模块和包
- 文件操作

**实践项目**：实现命令行工具

### 4.2 FastAPI框架

**学习内容**：
- 路由和请求处理
- 数据验证
- 依赖注入
- 自动文档

**实践项目**：实现RESTful API

### 4.3 Django框架

**学习内容**：
- 项目结构
- 模型和ORM
- 视图和模板
- Admin后台

**实践项目**：实现博客系统

### 4.4 数据库操作

**学习内容**：
- SQLAlchemy
- Django ORM
- 数据库迁移

**实践项目**：实现数据CRUD

---

## 五、学习资源

### 官方文档
- [Python官网](https://www.python.org/)
- [FastAPI中文文档](https://fastapi.tiangolo.com/zh/)
- [Django 6.0文档](https://docs.djangoproject.com/en/6.0/)
- [SQLAlchemy文档](https://www.sqlalchemy.org/)
- [Pydantic文档](https://docs.pydantic.dev/)

### 推荐教程
- [Python官方教程](https://docs.python.org/zh-cn/3/tutorial/)
- [Django Girls教程](https://tutorial.djangogirls.org/zh/)
- [FastAPI教程](https://fastapi.tiangolo.com/zh/tutorial/)

### 工具推荐
- **IDE**: PyCharm、VS Code
- **调试**: pdb、ipdb、debugpy
- **测试**: pytest、unittest
- **代码质量**: ruff、black、mypy

---

## 六、版本信息

> ⚠️ 以下版本信息截至2026-04-28，可能随时间变化

| 工具/框架 | 版本 | 说明 |
|-----------|------|------|
| Python | 3.14.3 | 最新稳定版 |
| FastAPI | 0.136.0 | 最新版本 |
| Django | 6.0.4 | 最新版本 |
| Django LTS | 5.2 | 长期支持版本，支持到2028年 |
| SQLAlchemy | 2.0.x | 最新版本 |
| Pydantic | 2.x | 最新版本 |

> ⚠️ **重要提示**：Django 6.0不再支持Python 3.10和3.11，需要Python 3.12+

---

## 七、更新日志

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v2.0 | 2026-04-28 | 添加详细工具使用方法、代码示例、版本信息 |
| v1.0 | 2026-04-28 | 初始版本 |

---

[← 上一篇](01-Node.js开发.md) |  | [下一篇 →](03-Go语言开发.md)

**维护者**: 开发团队  
**最后更新**: 2026-04-28  
**反馈渠道**: 请通过项目Issue提交问题和建议

[← 上一篇](01-Node.js开发.md) | [返回目录](../README.md) | [下一篇 →](03-Go语言开发.md)
