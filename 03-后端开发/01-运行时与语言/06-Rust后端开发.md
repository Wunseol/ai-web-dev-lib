# Rust后端开发

> **Rust后端开发**：Rust Web开发（Axum/Actix-web），极致性能与内存安全

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Axum](https://github.com/tokio-rs/axum) · [Actix-web](https://actix.rs/)

---

## 一、Rust后端开发是什么

### 1.1 定义
Rust 后端开发指使用 Rust 语言及其 Web 框架（主要是 Axum 和 Actix-web）构建高性能、内存安全的服务端应用。Rust 通过所有权系统在编译期保证内存安全，无需垃圾回收器，同时提供零成本抽象，实现接近 C/C++ 的运行时性能。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 内存安全 | 所有权系统在编译期消除内存错误，无需 GC |
| 零成本抽象 | 高级语言特性不引入运行时开销 |
| 高并发 | async/await + Tokio 异步运行时，轻松处理万级并发 |
| 类型安全 | 强类型系统 + 枚举 + 模式匹配，减少运行时错误 |
| 极致性能 | TechEmpower 基准测试中 Rust 框架长期位居前列 |
| 跨平台 | 支持 Linux/macOS/Windows，交叉编译友好 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 高性能 API | 低延迟、高吞吐的微服务 API |
| 实时系统 | WebSocket 服务、消息推送、游戏服务端 |
| 嵌入式服务 | 资源受限环境中的轻量级服务 |
| 基础设施 | 代理、网关、数据库、消息队列等基础设施软件 |
| AI 推理服务 | 模型推理 API，对延迟敏感的 AI 服务 |
| 区块链 | 节点服务、智能合约执行引擎 |

---

## 二、核心概念

### 2.1 Axum 框架
Axum 是 Tokio 团队开发的 Web 框架，与 Tokio 生态深度集成：

| 特性 | 说明 |
|------|------|
| Tower 生态 | 中间件基于 Tower，与 tonic/hyper 生态无缝集成 |
| 提取器 | 从请求中提取参数、Body、Header 等的优雅机制 |
| 路由 | 声明式路由，支持嵌套和组合 |
| 状态共享 | 通过 State 提取器共享应用状态 |
| 错误处理 | 统一的错误处理机制，自动转换为 HTTP 响应 |

### 2.2 Actix-web 框架
Actix-web 是基于 Actor 模型的 Web 框架，长期霸占性能基准榜首：

| 特性 | 说明 |
|------|------|
| Actor 模型 | 基于 Actix Actor 系统，天然支持并发消息处理 |
| 性能标杆 | TechEmpower 基准测试中表现最优秀的框架之一 |
| 中间件 | 丰富的内置中间件（日志/CORS/认证/压缩） |
| WebSocket | 原生 WebSocket 支持 |
| 类型安全提取 | 类似 Axum 的提取器机制 |

### 2.3 异步运行时
Rust Web 开发依赖 Tokio 异步运行时，提供事件循环、定时器、IO 驱动等基础能力。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Rust (Axum) | 内存安全、Tower生态、Tokio集成 | 高性能API、微服务 |
| Rust (Actix-web) | Actor模型、极致性能、功能丰富 | 高并发服务、实时系统 |
| Go (Gin) | 简单易用、goroutine并发、快速开发 | 通用后端、微服务 |
| Node.js (Fastify) | JavaScript生态、插件体系 | 全栈项目、快速迭代 |
| Java (Spring) | 企业级、生态完善、成熟稳定 | 大型企业应用 |

---

## 四、快速上手

### 4.1 安装
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo new my-api && cd my-api
cargo add axum tokio --features tokio/full
cargo add serde --features serde/derive
```

### 4.2 Axum 示例
```rust
use axum::{Json, Router, extract::{State, Path}, routing::{get, post}};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;

#[derive(Serialize, Deserialize, Clone)]
struct User { id: u64, name: String, email: String }

type AppState = Arc<Mutex<Vec<User>>>;

#[tokio::main]
async fn main() {
    let state: AppState = Arc::new(Mutex::new(Vec::new()));
    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user))
        .with_state(state);
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

async fn list_users(State(state): State<AppState>) -> Json<Vec<User>> {
    Json(state.lock().await.clone())
}

async fn create_user(
    State(state): State<AppState>,
    Json(input): Json<User>,
) -> Json<User> {
    state.lock().await.push(input.clone());
    Json(input)
}

async fn get_user(Path(id): Path<u64>, State(state): State<AppState>) -> Result<Json<User>, StatusCode> {
    state.lock().await.iter().find(|u| u.id == id)
        .cloned().map(Json).ok_or(StatusCode::NOT_FOUND)
}
```

### 4.3 Actix-web 示例
```rust
use actix_web::{web, App, HttpServer, HttpResponse, get, post};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct User { name: String, email: String }

#[get("/users")]
async fn list_users() -> HttpResponse {
    HttpResponse::Ok().json(vec!["user1", "user2"])
}

#[post("/users")]
async fn create_user(user: web::Json<User>) -> HttpResponse {
    HttpResponse::Created().json(user.into_inner())
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    HttpServer::new(|| App::new().service(list_users).service(create_user))
        .bind("0.0.0.0:3000")?
        .run().await
}
```

---

## 五、生态工具

| 工具 | 说明 |
|------|------|
| Tokio | 异步运行时，Rust 异步生态基础 |
| Tower | 中间件和服务抽象层 |
| Sqlx | 异步 SQL 工具，编译期 SQL 检查 |
| SeaORM | 异步 ORM，基于 Sqlx |
| Reqwest | HTTP 客户端 |
| Tracing | 结构化日志与追踪 |
| Tower-http | HTTP 中间件集合（CORS/压缩/限流等） |

---

## 六、最佳实践

1. **优先选择 Axum**：Axum 与 Tokio/Tower 生态集成更好，社区活跃度更高
2. **使用提取器**：利用 Axum 提取器从请求中解耦数据获取逻辑
3. **状态管理**：使用 `Arc<Mutex<T>>` 或 `Arc<RwLock<T>>` 管理共享状态
4. **错误处理**：定义统一的错误类型，实现 `IntoResponse` trait
5. **分层架构**：路由层 → 业务层 → 数据层，保持代码清晰
6. **编译期检查**：利用 Rust 类型系统在编译期捕获尽可能多的错误

---

## 七、学习资源

- [Rust 官方书](https://doc.rust-lang.org/book/)
- [Axum 官方示例](https://github.com/tokio-rs/axum/tree/main/examples)
- [Actix-web 文档](https://actix.rs/docs/)
- [Zero to Production in Rust](https://www.zero2prod.com/)
- [Rust Web 开发指南](https://github.com/rust-lang-nursery/rust-cookbook)

---

[← 上一篇](05-Bun运行时.md) | [返回目录](../README.md)
