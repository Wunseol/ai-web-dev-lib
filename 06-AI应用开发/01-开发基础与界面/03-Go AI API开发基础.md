# Go AI API开发基础

&gt; **Go AI API开发基础**：高性能AI后端服务开发

&gt; **文档版本**：v1.0
&gt; **更新时间**：2026-05-08
&gt; **官方文档**：[Go官方文档](https://go.dev/doc/)

Go语言在高性能、高并发API服务开发中有着天然优势，本教程专注于Go在AI API开发中的应用，包括HTTP服务开发、大模型API调用封装、并发处理等。

---

## 一、是什么

Go是一种静态类型、编译型编程语言，以简洁、高效、强大的并发支持著称。在AI API开发中，Go特别适合：

| 场景 | 说明 |
| --- | --- |
| 高性能AI服务 | 高并发、低延迟API服务 |
| 大模型API网关 | 请求转发、流量控制、速率限制 |
| 流式响应服务 | SSE/WebSocket流式输出 |
| 微服务架构 | 轻量级、可扩展的服务 |

### 优势对比

| 特性 | Python | Go |
| --- | --- | --- |
| 启动速度 | 较慢 | 快（编译型） |
| 并发性能 | 需要多进程/多线程 | Goroutine轻量级协程 |
| 内存占用 | 较高 | 较低 |
| 部署 | 依赖管理复杂 | 单一二进制文件 |
| AI生态 | 丰富 | 发展中 |

---

## 二、环境搭建

### 2.1 安装Go

**下载地址**：https://go.dev/dl/

**版本建议**：Go 1.22+

**Windows**：
1. 下载MSI安装程序
2. 运行安装，勾选"Add Go to PATH"

**macOS**：
```bash
# Homebrew安装
brew install go
```

**Linux**：
```bash
# 下载并解压
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# 配置环境变量
echo 'export PATH=$PATH:/usr/local/go/bin' &gt;&gt; ~/.bashrc
source ~/.bashrc
```

**验证安装**：
```bash
go version
go env
```

### 2.2 Go Modules

Go 1.11+使用Go Modules进行依赖管理：

```bash
# 初始化项目
go mod init github.com/username/myapi

# 添加依赖
go get github.com/gin-gonic/gin

# 整理依赖
go mod tidy

# 查看依赖
go list -m all
```

**go.mod示例**：
```go
module github.com/username/myapi

go 1.22

require (
    github.com/gin-gonic/gin v1.9.1
    github.com/sashabaranov/go-openai v1.30.0
)
```

### 2.3 常用库

| 库 | 用途 |
| --- | --- |
| net/http | 标准库HTTP服务 |
| gin-gonic/gin | Web框架 |
| gofiber/fiber | 高性能Web框架 |
| sashabaranov/go-openai | OpenAI SDK |
| spf13/viper | 配置管理 |
| uber-go/zap | 高性能日志 |

**安装常用库**：
```bash
go get github.com/gin-gonic/gin
go get github.com/sashabaranov/go-openai
go get github.com/spf13/viper
go get go.uber.org/zap
```

### 2.4 常用IDE

| IDE | 特点 |
| --- | --- |
| VS Code + Go插件 | 免费、插件丰富 |
| GoLand | JetBrains出品、功能强大 |
| Cursor | AI辅助编程 |

---

## 三、HTTP服务器开发

### 3.1 使用net/http（标准库）

```go
package main

import (
    "encoding/json"
    "log"
    "net/http"
)

type Message struct {
    Role    string `json:"role"`
    Content string `json:"content"`
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{
        "message": "Hello, Go API!",
    })
}

func chatHandler(w http.ResponseWriter, r *http.Request) {
    var req struct {
        Messages []Message `json:"messages"`
    }
    if err := json.NewDecoder(r.Body).Decode(&amp;req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }

    response := Message{
        Role:    "assistant",
        Content: "你好！我是AI助手",
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]interface{}{
        "choices": []map[string]Message{
            {"message": response},
        },
    })
}

func main() {
    http.HandleFunc("/", helloHandler)
    http.HandleFunc("/chat", chatHandler)

    log.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 3.2 使用Gin框架

```go
package main

import (
    "net/http"

    "github.com/gin-gonic/gin"
)

type ChatRequest struct {
    Messages []struct {
        Role    string `json:"role" binding:"required"`
        Content string `json:"content" binding:"required"`
    } `json:"messages" binding:"required"`
    Model string `json:"model" binding:"required"`
}

type ChatResponse struct {
    Choices []struct {
        Message struct {
            Role    string `json:"role"`
            Content string `json:"content"`
        } `json:"message"`
    } `json:"choices"`
}

func main() {
    r := gin.Default()

    r.GET("/", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{
            "message": "Hello, Gin API!",
        })
    })

    r.POST("/chat", func(c *gin.Context) {
        var req ChatRequest
        if err := c.ShouldBindJSON(&amp;req); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }

        resp := ChatResponse{
            Choices: []struct {
                Message struct {
                    Role    string `json:"role"`
                    Content string `json:"content"`
                } `json:"message"`
            }{
                {
                    Message: struct {
                        Role    string `json:"role"`
                        Content string `json:"content"`
                    }{
                        Role:    "assistant",
                        Content: "你好！我是AI助手",
                    },
                },
            },
        }

        c.JSON(http.StatusOK, resp)
    })

    r.Run(":8080")
}
```

---

## 四、大模型API调用

### 4.1 使用go-openai

```go
package main

import (
    "context"
    "log"
    "os"

    "github.com/sashabaranov/go-openai"
)

func main() {
    client := openai.NewClient(os.Getenv("OPENAI_API_KEY"))

    resp, err := client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model: openai.GPT3Dot5Turbo,
            Messages: []openai.ChatCompletionMessage{
                {
                    Role:    openai.ChatMessageRoleUser,
                    Content: "你好",
                },
            },
        },
    )

    if err != nil {
        log.Fatal(err)
    }

    log.Println(resp.Choices[0].Message.Content)
}
```

### 4.2 封装API客户端

```go
package main

import (
    "context"
    "fmt"

    "github.com/sashabaranov/go-openai"
)

type AIClient struct {
    client *openai.Client
    model  string
}

func NewAIClient(apiKey string, model string) *AIClient {
    return &amp;AIClient{
        client: openai.NewClient(apiKey),
        model:  model,
    }
}

func (c *AIClient) Chat(ctx context.Context, messages []map[string]string) (string, error) {
    oaiMessages := make([]openai.ChatCompletionMessage, len(messages))
    for i, m := range messages {
        oaiMessages[i] = openai.ChatCompletionMessage{
            Role:    m["role"],
            Content: m["content"],
        }
    }

    resp, err := c.client.CreateChatCompletion(
        ctx,
        openai.ChatCompletionRequest{
            Model:    c.model,
            Messages: oaiMessages,
        },
    )

    if err != nil {
        return "", err
    }

    return resp.Choices[0].Message.Content, nil
}

func (c *AIClient) ChatStream(ctx context.Context, messages []map[string]string) (&lt;-chan string, error) {
    oaiMessages := make([]openai.ChatCompletionMessage, len(messages))
    for i, m := range messages {
        oaiMessages[i] = openai.ChatCompletionMessage{
            Role:    m["role"],
            Content: m["content"],
        }
    }

    stream, err := c.client.CreateChatCompletionStream(
        ctx,
        openai.ChatCompletionRequest{
            Model:    c.model,
            Messages: oaiMessages,
            Stream:   true,
        },
    )

    if err != nil {
        return nil, err
    }

    ch := make(chan string)
    go func() {
        defer stream.Close()
        defer close(ch)

        for {
            resp, err := stream.Recv()
            if err != nil {
                break
            }
            if len(resp.Choices) &gt; 0 {
                ch &lt;- resp.Choices[0].Delta.Content
            }
        }
    }()

    return ch, nil
}

func main() {
    client := NewAIClient("your-api-key", "gpt-3.5-turbo")

    // 普通调用
    content, err := client.Chat(context.Background(), []map[string]string{
        {"role": "user", "content": "你好"},
    })
    if err != nil {
        panic(err)
    }
    fmt.Println(content)

    // 流式调用
    stream, err := client.ChatStream(context.Background(), []map[string]string{
        {"role": "user", "content": "写一首诗"},
    })
    if err != nil {
        panic(err)
    }

    for chunk := range stream {
        fmt.Print(chunk)
    }
}
```

---

## 五、并发编程

### 5.1 Goroutine基础

```go
package main

import (
    "fmt"
    "time"
)

func sayHello(name string, delay time.Duration) {
    time.Sleep(delay)
    fmt.Printf("Hello, %s!\n", name)
}

func main() {
    go sayHello("Alice", 1*time.Second)
    go sayHello("Bob", 500*time.Millisecond)

    time.Sleep(2 * time.Second)
    fmt.Println("All done!")
}
```

### 5.2 Channel通信

```go
package main

import (
    "fmt"
    "time"
)

func worker(id int, jobs &lt;-chan string, results chan&lt;- string) {
    for job := range jobs {
        fmt.Printf("Worker %d processing: %s\n", id, job)
        time.Sleep(500 * time.Millisecond)
        results &lt;- fmt.Sprintf("Worker %d: %s done", id, job)
    }
}

func main() {
    jobs := make(chan string, 5)
    results := make(chan string, 5)

    // 启动3个worker
    for w := 1; w &lt;= 3; w++ {
        go worker(w, jobs, results)
    }

    // 发送任务
    for j := 1; j &lt;= 5; j++ {
        jobs &lt;- fmt.Sprintf("job-%d", j)
    }
    close(jobs)

    // 收集结果
    for a := 1; a &lt;= 5; a++ {
        fmt.Println(&lt;-results)
    }
}
```

### 5.3 Select多路复用

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(1 * time.Second)
        ch1 &lt;- "from channel 1"
    }()

    go func() {
        time.Sleep(2 * time.Second)
        ch2 &lt;- "from channel 2"
    }()

    for i := 0; i &lt; 2; i++ {
        select {
        case msg1 := &lt;-ch1:
            fmt.Println("Received:", msg1)
        case msg2 := &lt;-ch2:
            fmt.Println("Received:", msg2)
        case &lt;-time.After(3 * time.Second):
            fmt.Println("Timeout")
        }
    }
}
```

---

## 六、中间件

### 6.1 日志中间件

```go
package main

import (
    "log"
    "time"

    "github.com/gin-gonic/gin"
)

func LoggerMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()

        c.Next()

        log.Printf(
            "[%s] %s %s %d %s",
            time.Now().Format(time.RFC3339),
            c.Request.Method,
            c.Request.URL.Path,
            c.Writer.Status(),
            time.Since(start),
        )
    }
}

func main() {
    r := gin.Default()
    r.Use(LoggerMiddleware())

    r.GET("/", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "Hello"})
    })

    r.Run(":8080")
}
```

### 6.2 认证中间件

```go
package main

import (
    "net/http"
    "strings"

    "github.com/gin-gonic/gin"
)

func AuthMiddleware(validAPIKey string) gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Authorization header required"})
            c.Abort()
            return
        }

        parts := strings.SplitN(authHeader, " ", 2)
        if len(parts) != 2 || parts[0] != "Bearer" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid authorization format"})
            c.Abort()
            return
        }

        if parts[1] != validAPIKey {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid API key"})
            c.Abort()
            return
        }

        c.Next()
    }
}

func main() {
    r := gin.Default()
    r.Use(AuthMiddleware("your-secret-key"))

    r.GET("/protected", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "Protected data"})
    })

    r.Run(":8080")
}
```

---

## 七、配置管理

### 7.1 使用Viper

```go
package main

import (
    "fmt"

    "github.com/spf13/viper"
)

type Config struct {
    Server    ServerConfig    `mapstructure:"server"`
    OpenAI    OpenAIConfig    `mapstructure:"openai"`
    Database  DatabaseConfig  `mapstructure:"database"`
}

type ServerConfig struct {
    Port string `mapstructure:"port"`
}

type OpenAIConfig struct {
    APIKey string `mapstructure:"api_key"`
    Model  string `mapstructure:"model"`
}

type DatabaseConfig struct {
    URL string `mapstructure:"url"`
}

func LoadConfig() (*Config, error) {
    viper.SetConfigName("config")
    viper.SetConfigType("yaml")
    viper.AddConfigPath(".")
    viper.AddConfigPath("/etc/myapp")

    viper.AutomaticEnv()
    viper.SetEnvPrefix("MYAPP")

    if err := viper.ReadInConfig(); err != nil {
        return nil, err
    }

    var config Config
    if err := viper.Unmarshal(&amp;config); err != nil {
        return nil, err
    }

    return &amp;config, nil
}

func main() {
    config, err := LoadConfig()
    if err != nil {
        panic(err)
    }

    fmt.Printf("Server Port: %s\n", config.Server.Port)
    fmt.Printf("Model: %s\n", config.OpenAI.Model)
}
```

**config.yaml**：
```yaml
server:
  port: ":8080"

openai:
  api_key: "your-api-key"
  model: "gpt-3.5-turbo"

database:
  url: "postgresql://localhost/mydb"
```

---

## 八、错误处理

### 8.1 自定义错误

```go
package main

import (
    "errors"
    "fmt"
    "net/http"

    "github.com/gin-gonic/gin"
)

type APIError struct {
    StatusCode int    `json:"status_code"`
    Message    string `json:"message"`
    Code       string `json:"code"`
}

func (e *APIError) Error() string {
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

var (
    ErrInvalidRequest = &amp;APIError{
        StatusCode: http.StatusBadRequest,
        Message:    "Invalid request",
        Code:       "INVALID_REQUEST",
    }
    ErrUnauthorized = &amp;APIError{
        StatusCode: http.StatusUnauthorized,
        Message:    "Unauthorized",
        Code:       "UNAUTHORIZED",
    }
    ErrInternal = &amp;APIError{
        StatusCode: http.StatusInternalServerError,
        Message:    "Internal server error",
        Code:       "INTERNAL_ERROR",
    }
)

func ErrorHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        for _, err := range c.Errors {
            var apiErr *APIError
            if errors.As(err.Err, &amp;apiErr) {
                c.JSON(apiErr.StatusCode, apiErr)
            } else {
                c.JSON(ErrInternal.StatusCode, ErrInternal)
            }
        }
    }
}

func main() {
    r := gin.Default()
    r.Use(ErrorHandler())

    r.GET("/test", func(c *gin.Context) {
        c.Error(ErrInvalidRequest)
    })

    r.Run(":8080")
}
```

---

## 九、流式响应（SSE）

```go
package main

import (
    "fmt"
    "net/http"
    "time"

    "github.com/gin-gonic/gin"
)

func streamHandler(c *gin.Context) {
    c.Writer.Header().Set("Content-Type", "text/event-stream")
    c.Writer.Header().Set("Cache-Control", "no-cache")
    c.Writer.Header().Set("Connection", "keep-alive")
    c.Writer.Header().Set("Access-Control-Allow-Origin", "*")

    for i := 1; i &lt;= 10; i++ {
        fmt.Fprintf(c.Writer, "data: %d\n\n", i)
        c.Writer.Flush()
        time.Sleep(500 * time.Millisecond)
    }
}

func main() {
    r := gin.Default()
    r.GET("/stream", streamHandler)
    r.Run(":8080")
}
```

---

## 十、学习资源

- [Go官方文档](https://go.dev/doc/)
- [Gin框架文档](https://gin-gonic.com/docs/)
- [go-openai文档](https://pkg.go.dev/github.com/sashabaranov/go-openai)
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队

[← 上一篇](02-FastAPI基础.md) | [返回目录](../README.md) | [下一篇 →](04-Gradio应用开发.md)