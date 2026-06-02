# HTMX超媒体框架

> **HTMX超媒体框架**：HTML属性驱动AJAX交互，回归超媒体理念，后端开发者友好

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[HTMX](https://htmx.org/)

---

## 一、HTMX是什么

### 1.1 定义
HTMX 是一个轻量级 JavaScript 库（约 14KB），通过在 HTML 标签上添加属性（如 `hx-get`、`hx-post`）即可实现 AJAX 请求、CSS 过渡、WebSocket 等现代交互能力，无需编写 JavaScript 代码。它回归了 Web 的超媒体本源理念——服务器返回 HTML 而非 JSON。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| hx-get / hx-post | 通过 HTML 属性声明 HTTP 请求，无需手写 fetch |
| hx-target | 指定服务端响应 HTML 片段的替换目标 |
| hx-swap | 控制内容替换策略（innerHTML/outerHTML/beforeend 等） |
| 无需 JavaScript | 核心交互完全通过 HTML 属性声明，零 JS 代码 |
| 超媒体驱动 | 服务端返回 HTML 片段，遵循 HATEOAS 理念 |
| 渐进增强 | 在无 JS 环境下仍可通过原生表单提交降级运行 |
| 极小体积 | 约 14KB gzipped，无依赖，对页面加载零负担 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 后端渲染应用 | Django/Flask/Rails 等后端渲染项目添加动态交互 |
| 管理后台 | 快速为 CRUD 后台添加无刷新交互 |
| 内容网站 | 博客、文档站等需要局部更新的内容站点 |
| 小团队项目 | 无需前端工程化，后端开发者独立交付 |
| 遗留系统增强 | 为传统服务端渲染项目渐进添加现代交互 |

---

## 二、核心概念

### 2.1 超媒体理念
传统 SPA 通过 JavaScript 调用 API 获取 JSON 数据，再由前端渲染 HTML。HTMX 回归超媒体模型：浏览器发送请求，服务器返回 HTML 片段，HTMX 负责将片段插入页面指定位置。

### 2.2 请求触发
HTMX 支持多种触发方式，通过 `hx-trigger` 属性控制：

| 触发方式 | 说明 |
|----------|------|
| `click` | 默认触发方式，点击时发送请求 |
| `load` | 元素加载时自动触发 |
| `revealed` | 元素进入视口时触发 |
| `input` | 输入框内容变化时触发 |
| `keyup changed` | 按键抬起且值变化时触发 |
| `every 5s` | 每 5 秒定时触发 |
| `intersect` | 元素与视口交叉时触发 |

### 2.3 内容替换策略
`hx-swap` 属性控制服务端响应的插入方式：

| 策略 | 说明 |
|------|------|
| `innerHTML` | 替换目标元素内部内容（默认） |
| `outerHTML` | 替换目标元素本身 |
| `beforebegin` | 在目标元素前插入 |
| `afterbegin` | 在目标元素内部开头插入 |
| `beforeend` | 在目标元素内部末尾插入 |
| `afterend` | 在目标元素后插入 |
| `delete` | 删除目标元素 |
| `none` | 不替换，仅处理响应头 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| HTMX | HTML属性驱动、服务端返回HTML、零JS | 后端渲染项目、管理后台 |
| React SPA | 组件化、虚拟DOM、JSON API | 复杂交互应用、大型前端团队 |
| Alpine.js | 轻量JS、声明式、直接操作DOM | 简单交互增强、轻量动态 |
| Livewire | Laravel生态、全栈组件 | Laravel 项目 |
| Hotwire | Rails生态、Turbo框架 | Rails 项目 |

---

## 四、快速上手

### 4.1 安装
```html
<script src="https://unpkg.com/htmx.org@2.0.4"></script>
```

### 4.2 基础使用
```html
<button hx-get="/api/users" hx-target="#user-list" hx-swap="innerHTML">
  加载用户列表
</button>
<div id="user-list"></div>

<form hx-post="/api/users" hx-target="#user-list" hx-swap="beforeend">
  <input type="text" name="name" placeholder="用户名" required />
  <button type="submit">添加用户</button>
</form>

<div hx-get="/api/notifications" hx-trigger="every 10s" hx-swap="innerHTML">
  加载中...
</div>

<input type="text" name="search"
  hx-get="/api/search" hx-trigger="keyup changed delay:300ms"
  hx-target="#results" />
<div id="results"></div>
```

### 4.3 进阶用法
```html
<button hx-delete="/api/users/1"
  hx-confirm="确定删除该用户？"
  hx-target="closest tr"
  hx-swap="outerHTML swap:0.5s">
  删除
</button>

<div hx-get="/api/stats"
  hx-trigger="load, refreshStats from:body"
  hx-indicator="#stats-spinner">
  <img id="stats-spinner" class="htmx-indicator" src="/spinner.svg" />
</div>
```

---

## 五、与后端集成

### 5.1 Python (Flask)
```python
from flask import Flask, render_template_string, request

app = Flask(__name__)

@app.route('/')
def index():
    return render_template_string('''
        <button hx-get="/greet" hx-target="#output">打招呼</button>
        <div id="output"></div>
    ''')

@app.route('/greet')
def greet():
    name = request.args.get('name', '世界')
    return f'<p>你好，{name}！</p>'
```

### 5.2 Go (Gin)
```go
r.GET("/items", func(c *gin.Context) {
    items := []Item{{ID: 1, Name: "项目A"}, {ID: 2, Name: "项目B"}}
    c.HTML(200, "items.html", gin.H{"Items": items})
})
```

### 5.3 Java (Spring Boot)
```java
@GetMapping("/fragment/users")
public String users(Model model) {
    model.addAttribute("users", userRepository.findAll());
    return "fragments/users :: userList";
}
```

---

## 六、最佳实践

1. **服务端返回 HTML**：HTMX 的核心理念是服务端渲染 HTML 片段，不要返回 JSON 再前端拼接
2. **合理拆分片段**：将页面拆分为可独立更新的 HTML 片段，每个片段对应一个服务端路由
3. **使用 hx-indicator**：为异步请求添加加载指示器，提升用户体验
4. **渐进增强**：确保表单在无 JS 时仍可通过原生提交正常工作
5. **合理使用 hx-trigger**：为搜索等场景添加 `delay` 防抖，避免频繁请求
6. **错误处理**：使用 `htmx:responseError` 事件统一处理服务端错误

---

## 七、学习资源

- [HTMX 官方文档](https://htmx.org/docs/)
- [HTMX 示例集](https://htmx.org/examples/)
- [HTMX Essay 集](https://htmx.org/essays/)
- [Hypermedia Systems 书籍](https://hypermedia.systems/)
- [HTMX GitHub](https://github.com/bigskysoftware/htmx)

---

[← 上一篇](08-Solid.js框架.md) | [返回目录](../README.md)
