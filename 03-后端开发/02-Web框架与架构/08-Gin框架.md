# Gin框架学习文档

> **Gin框架**：Go语言高性能Web框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Gin

Gin是Go语言最流行的高性能Web框架，API简洁，性能优秀，适合构建RESTful API。

### 1.2 版本信息

> ⚠️ **时效性标注**：Gin 1.10.x，持续活跃更新。

---

## 二、安装与创建项目

### 2.1 安装

```bash
go get -u github.com/gin-gonic/gin
```

### 2.2 最简服务器

```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "pong"})
    })
    
    r.Run(":8080")
}
```

---

## 三、路由与参数

### 3.1 路由定义

```go
r.GET("/users", getUsers)
r.POST("/users", createUser)
r.PUT("/users/:id", updateUser)
r.DELETE("/users/:id", deleteUser)
```

### 3.2 路径参数

```go
r.GET("/users/:id", func(c *gin.Context) {
    id := c.Param("id")
    c.JSON(200, gin.H{"id": id})
})
```

### 3.3 查询参数

```go
r.GET("/search", func(c *gin.Context) {
    q := c.Query("q")
    page := c.DefaultQuery("page", "1")
    c.JSON(200, gin.H{"query": q, "page": page})
})
```

### 3.4 请求体绑定

```go
type User struct {
    Name  string `json:"name" binding:"required"`
    Email string `json:"email" binding:"required,email"`
}

r.POST("/users", func(c *gin.Context) {
    var user User
    if err := c.ShouldBindJSON(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(201, user)
})
```

---

## 四、中间件

```go
func Logger() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()
        c.Next()
        fmt.Printf("%s %s %v\n", c.Request.Method, c.Request.URL, time.Since(start))
    }
}

r.Use(Logger())
```

### 分组路由

```go
api := r.Group("/api")
{
    api.GET("/users", getUsers)
    api.POST("/users", createUser)
    
    auth := api.Group("/auth")
    {
        auth.POST("/login", login)
        auth.POST("/register", register)
    }
}
```

---

## 五、学习路径

```
1. 创建基本服务器 → 2. 路由和参数 → 3. 请求体绑定
→ 4. 中间件 → 5. 分组路由 → 6. GORM数据库集成
```

---

## 六、学习资源

| 资源 | 链接 |
|------|------|
| Gin中文文档 | https://gin-gonic.com/zh-cn/docs/ |
| Gin GitHub | https://github.com/gin-gonic/gin |

---

[← 返回导航](../README.md)

---

*文档更新时间：2026-04-29*
*维护者：技术团队*
