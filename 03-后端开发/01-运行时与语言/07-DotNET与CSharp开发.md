# .NET与C#开发

> **.NET与C#开发**：ASP.NET Core 企业级后端，微软技术栈，跨平台高性能 Web API

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[.NET](https://dotnet.microsoft.com/) · [ASP.NET Core](https://learn.microsoft.com/aspnet/core/) · [C#](https://learn.microsoft.com/dotnet/csharp/)

---

## 一、.NET与C#是什么

### 1.1 定义
**.NET** 是微软开发的跨平台开发框架，支持 Windows、macOS、Linux 运行。**C#** 是 .NET 的主力编程语言，语法优雅、类型安全、功能强大。**ASP.NET Core** 是 .NET 上的 Web 开发框架，性能卓越，是企业级后端开发的重要选择。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 跨平台 | Windows / macOS / Linux 原生运行 |
| 高性能 | ASP.NET Core 性能位居主流 Web 框架前列 |
| 强类型 | C# 编译期类型检查，减少运行时错误 |
| 异步优先 | async/await 原生支持，高并发场景表现优异 |
| 统一生态 | 一套框架覆盖 Web / 桌面 / 移动 / 云 / AI |
| 开源 | .NET 完全开源，MIT 协议，社区活跃 |

### 1.3 版本演进
| 版本 | 发布时间 | 类型 | 说明 |
|------|----------|------|------|
| .NET 8 | 2023-11 | LTS | 长期支持版本，生产推荐 |
| .NET 9 | 2024-11 | STS | 最新标准支持版本 |
| .NET 10 | 2025-11 | LTS | 下一代长期支持版本 |
| C# 12 | 2023-11 | - | 主构造函数、集合表达式 |
| C# 13 | 2024-11 | - | params 集合、扩展类型 |

---

## 二、核心概念

### 2.1 ASP.NET Core

ASP.NET Core 是 .NET 平台的 Web 开发框架，采用模块化设计，内置依赖注入、中间件管道、配置系统等基础设施。

| 组件 | 说明 |
|------|------|
| Kestrel | 跨平台 Web 服务器，高性能 |
| Middleware | 中间件管道，请求/响应处理 |
| Routing | 端点路由，支持属性路由和约定路由 |
| DI Container | 内置依赖注入容器 |
| Configuration | 统一配置系统，支持多数据源 |
| Logging | 内置日志框架，可扩展 |

### 2.2 中间件（Middleware）

中间件是 ASP.NET Core 请求处理管道的核心组件，每个中间件可以处理请求、传递给下一个中间件或短路返回。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine($"Request: {context.Request.Path}");
    await next();
    Console.WriteLine($"Response: {context.Response.StatusCode}");
});

app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

app.MapGet("/hello", () => "Hello, .NET!");

app.Run();
```

### 2.3 依赖注入（DI）

ASP.NET Core 内置依赖注入容器，支持构造函数注入、属性注入等方式。

| 生命周期 | 说明 |
|----------|------|
| Singleton | 全局单例，应用生命周期内唯一 |
| Scoped | 每个请求一个实例 |
| Transient | 每次注入都创建新实例 |

```csharp
builder.Services.AddSingleton<ICacheService, RedisCacheService>();
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddTransient<IEmailService, SmtpEmailService>();

public class UserController : ControllerBase
{
    private readonly IUserService _userService;
    private readonly IEmailService _emailService;

    public UserController(IUserService userService, IEmailService emailService)
    {
        _userService = userService;
        _emailService = emailService;
    }
}
```

### 2.4 Entity Framework Core

Entity Framework Core（EF Core）是 .NET 的官方 ORM 框架，支持 Code First、Database First 两种开发模式。

| 功能 | 说明 |
|------|------|
| Code First | C# 类定义模型，自动生成数据库 |
| Migration | 数据库迁移，版本化管理 Schema 变更 |
| LINQ 查询 | 用 C# 代码编写数据库查询 |
| 事务支持 | 自动事务与手动事务 |
| 关联映射 | 一对一、一对多、多对多 |
| 并发控制 | 乐观并发令牌 |

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users => Set<User>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<User>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.Email).IsUnique();
            entity.Property(e => e.Name).HasMaxLength(100).IsRequired();
        });

        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasOne(e => e.User)
                  .WithMany(u => u.Orders)
                  .HasForeignKey(e => e.UserId);
        });
    }
}

public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public List<Order> Orders { get; set; } = [];
}

public class Order
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public decimal Amount { get; set; }
    public DateTime OrderDate { get; set; }
    public User User { get; set; } = null!;
}
```

### 2.5 LINQ

LINQ（Language Integrated Query）是 C# 的内置查询语言，可以统一查询内存集合、数据库、XML 等数据源。

```csharp
var activeUsers = dbContext.Users
    .Where(u => u.CreatedAt >= DateTime.UtcNow.AddMonths(-6))
    .OrderByDescending(u => u.CreatedAt)
    .Select(u => new { u.Name, u.Email, OrderCount = u.Orders.Count })
    .Take(20)
    .ToList();

var orderStats = dbContext.Orders
    .GroupBy(o => o.UserId)
    .Select(g => new
    {
        UserId = g.Key,
        TotalAmount = g.Sum(o => o.Amount),
        OrderCount = g.Count()
    })
    .OrderByDescending(s => s.TotalAmount)
    .ToList();

var names = new[] { "Alice", "Bob", "Charlie", "David" };
var filtered = names
    .Where(n => n.Length > 3)
    .Select(n => n.ToUpper())
    .OrderBy(n => n)
    .ToArray();
```

---

## 三、安装与使用

### 3.1 安装 .NET SDK

**Windows：**
```powershell
winget install Microsoft.DotNet.SDK.9
```

**macOS：**
```bash
brew install dotnet@9
```

**Linux（Ubuntu）：**
```bash
sudo apt-get update
sudo apt-get install -y dotnet-sdk-9.0
```

验证安装：
```bash
dotnet --version
dotnet --list-sdks
```

### 3.2 创建 Web API 项目

```bash
dotnet new webapi -n MyApi --framework net9.0
cd MyApi
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Serilog.AspNetCore
dotnet add package Swashbuckle.AspNetCore
```

### 3.3 项目结构

```
MyApi/
├── Controllers/
│   └── UsersController.cs
├── Models/
│   ├── User.cs
│   └── UserDto.cs
├── Services/
│   ├── IUserService.cs
│   └── UserService.cs
├── Data/
│   └── AppDbContext.cs
├── Middleware/
│   └── ExceptionHandlerMiddleware.cs
├── Program.cs
├── appsettings.json
└── MyApi.csproj
```

### 3.4 完整 Web API 示例

**Program.cs：**
```csharp
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddScoped<IUserService, UserService>();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

**Controllers/UsersController.cs：**
```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    public UsersController(IUserService userService)
    {
        _userService = userService;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<UserDto>>> GetAll(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 20)
    {
        var users = await _userService.GetAllAsync(page, pageSize);
        return Ok(users);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<UserDto>> GetById(int id)
    {
        var user = await _userService.GetByIdAsync(id);
        if (user is null) return NotFound();
        return Ok(user);
    }

    [HttpPost]
    public async Task<ActionResult<UserDto>> Create([FromBody] CreateUserDto dto)
    {
        var user = await _userService.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = user.Id }, user);
    }

    [HttpPut("{id:int}")]
    public async Task<ActionResult<UserDto>> Update(int id, [FromBody] UpdateUserDto dto)
    {
        var user = await _userService.UpdateAsync(id, dto);
        if (user is null) return NotFound();
        return Ok(user);
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _userService.DeleteAsync(id);
        if (!deleted) return NotFound();
        return NoContent();
    }
}
```

**Services/IUserService.cs：**
```csharp
public interface IUserService
{
    Task<IEnumerable<UserDto>> GetAllAsync(int page, int pageSize);
    Task<UserDto?> GetByIdAsync(int id);
    Task<UserDto> CreateAsync(CreateUserDto dto);
    Task<UserDto?> UpdateAsync(int id, UpdateUserDto dto);
    Task<bool> DeleteAsync(int id);
}
```

**Services/UserService.cs：**
```csharp
public class UserService : IUserService
{
    private readonly AppDbContext _context;

    public UserService(AppDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<UserDto>> GetAllAsync(int page, int pageSize)
    {
        return await _context.Users
            .OrderByDescending(u => u.CreatedAt)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .Select(u => new UserDto
            {
                Id = u.Id,
                Name = u.Name,
                Email = u.Email,
                CreatedAt = u.CreatedAt
            })
            .ToListAsync();
    }

    public async Task<UserDto?> GetByIdAsync(int id)
    {
        return await _context.Users
            .Where(u => u.Id == id)
            .Select(u => new UserDto
            {
                Id = u.Id,
                Name = u.Name,
                Email = u.Email,
                CreatedAt = u.CreatedAt
            })
            .FirstOrDefaultAsync();
    }

    public async Task<UserDto> CreateAsync(CreateUserDto dto)
    {
        var user = new User
        {
            Name = dto.Name,
            Email = dto.Email,
            CreatedAt = DateTime.UtcNow
        };
        _context.Users.Add(user);
        await _context.SaveChangesAsync();
        return new UserDto { Id = user.Id, Name = user.Name, Email = user.Email, CreatedAt = user.CreatedAt };
    }

    public async Task<UserDto?> UpdateAsync(int id, UpdateUserDto dto)
    {
        var user = await _context.Users.FindAsync(id);
        if (user is null) return null;
        user.Name = dto.Name;
        user.Email = dto.Email;
        await _context.SaveChangesAsync();
        return new UserDto { Id = user.Id, Name = user.Name, Email = user.Email, CreatedAt = user.CreatedAt };
    }

    public async Task<bool> DeleteAsync(int id)
    {
        var user = await _context.Users.FindAsync(id);
        if (user is null) return false;
        _context.Users.Remove(user);
        await _context.SaveChangesAsync();
        return true;
    }
}
```

**appsettings.json：**
```json
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=myapi_db;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  }
}
```

### 3.5 数据库迁移

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet ef migrations add AddOrderTable
dotnet ef database update
```

### 3.6 运行项目

```bash
dotnet run
dotnet run --environment Production
dotnet run --urls "http://0.0.0.0:5000"
```

---

## 四、与Java/Spring Boot对比

| 维度 | .NET / ASP.NET Core | Java / Spring Boot |
|------|---------------------|-------------------|
| 语言 | C#，语法简洁，特性丰富 | Java，语法严谨，生态庞大 |
| 运行时 | .NET Runtime（CLR） | JVM |
| 性能 | 极高，TechEmpower 排名靠前 | 高，JIT 优化后性能良好 |
| 启动速度 | 快，AOT 编译更快 | 较慢，Spring Boot 启动较重 |
| 内存占用 | 较低 | 较高 |
| 跨平台 | Windows / macOS / Linux | Windows / macOS / Linux |
| ORM | EF Core（官方，功能全面） | JPA / MyBatis（选择多） |
| 依赖注入 | 内置，轻量 | Spring IoC，功能强大 |
| 生态 | 微软生态，NuGet | 开源生态，Maven Central |
| 企业采用 | 微软技术栈企业、游戏后端 | 金融、电商、传统企业 |
| 学习曲线 | 中等，C# 语法友好 | 中等偏高，Spring 体系庞大 |
| 社区规模 | 较大，增长中 | 极大，成熟稳定 |

---

## 五、适用场景

| 场景 | 说明 |
|------|------|
| 企业级 Web API | 高性能 RESTful / gRPC 服务 |
| 微服务架构 | 轻量级服务，Docker 友好 |
| 游戏后端 | 游戏服务器、实时通信 |
| 金融系统 | 高并发、低延迟交易系统 |
| 桌面应用 | WPF / WinUI / MAUI |
| 云原生应用 | Azure 深度集成，容器化部署 |

---

## 六、学习资源

### 官方文档
- [Microsoft .NET 文档](https://learn.microsoft.com/dotnet/) - .NET 官方文档
- [ASP.NET Core 文档](https://learn.microsoft.com/aspnet/core/) - Web 开发指南
- [C# 指南](https://learn.microsoft.com/dotnet/csharp/) - C# 语言文档
- [EF Core 文档](https://learn.microsoft.com/ef/core/) - ORM 框架文档

### 推荐教程
- [.NET 官方教程](https://dotnet.microsoft.com/learn) - 入门到进阶
- [C# in Depth](https://csharpindepth.com/) - C# 深度解析
- [ASP.NET Core 实战](https://learn.microsoft.com/aspnet/core/tutorials/) - 官方实战教程
- [NuGet 包管理](https://www.nuget.org/) - .NET 包仓库

---

[← 上一篇](06-Rust后端开发.md) | [返回目录](../README.md)
