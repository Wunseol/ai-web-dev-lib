# Django框架学习文档

> **Django框架**：Python全功能Web框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Django

Django是Python全功能Web框架，遵循"电池包含"理念，提供ORM、Admin、认证等开箱即用的功能。

### 1.2 版本信息

| 版本 | 状态 | 说明 |
|------|------|------|
| Django 6.0.4 | Current | 最新版本 |
| Django 5.2 LTS | LTS | 长期支持到2028年 |

> ⚠️ **Django 6.0 重要变更**：不再支持Python 3.10和3.11。

---

## 二、安装与创建项目

### 2.1 安装

```bash
pip install django
```

### 2.2 创建项目

```bash
django-admin startproject myproject
cd myproject
python manage.py runserver
```

### 2.3 创建应用

```bash
python manage.py startapp blog
```

---

## 三、模型定义

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
```

### 数据库迁移

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 四、Admin后台

```python
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'published', 'created_at']
    list_filter = ['published']
    search_fields = ['title']
```

创建超级用户：
```bash
python manage.py createsuperuser
```

---

## 五、Django REST Framework

```bash
pip install djangorestframework
```

```python
from rest_framework import serializers, viewsets
from .models import Post

class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = '__all__'

class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
```

---

## 六、学习路径

```
1. 创建项目和应用 → 2. 模型定义 → 3. Admin后台
→ 4. 视图和模板 → 5. REST Framework → 6. 部署
```

---

## 七、学习资源

| 资源 | 链接 |
|------|------|
| Django官方文档 | https://docs.djangoproject.com/ |
| Django中文 | https://docs.djangoproject.com/zh-hans/ |
| DRF文档 | https://www.django-rest-framework.org/ |

---

---

[← 上一篇](06-FastAPI框架.md) | [返回目录](../README.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
