# Spring Boot框架学习文档

> **Spring Boot框架**：Java最主流开发框架

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Spring Boot

Spring Boot是Java最主流的开发框架，简化Spring应用的开发，提供自动配置和起步依赖。

### 1.2 版本信息

| 版本 | 状态 | 说明 |
|------|------|------|
| Spring Boot 4.0.5 | Current | 最新版本 |
| Spring Boot 3.x | Maintenance | 维护中 |

> ⚠️ **Spring Boot 4.0 重要变更**：需要JDK 17+，部分配置方式已变更。

---

## 二、创建项目

### 2.1 Spring Initializr

1. 访问 https://start.spring.io/
2. 选择项目配置（Maven/Gradle、Java版本、Spring Boot版本）
3. 添加依赖（Spring Web、Spring Data JPA等）
4. 点击Generate下载项目

### 2.2 最简REST API

```java
@RestController
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/hello")
    public Map<String, String> hello() {
        return Map.of("message", "Hello Spring Boot!");
    }
}
```

---

## 三、控制器

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public List<User> getUsers() {
        return userService.findAll();
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User createUser(@RequestBody @Valid UserDto dto) {
        return userService.create(dto);
    }

    @PutMapping("/{id}")
    public User updateUser(@PathVariable Long id, @RequestBody @Valid UserDto dto) {
        return userService.update(id, dto);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

---

## 四、数据访问

### 4.1 Spring Data JPA

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(nullable = false, unique = true)
    private String email;
}

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

### 4.2 配置数据源

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: user
    password: password
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

---

## 五、学习路径

```
1. 创建项目 → 2. REST API开发 → 3. 数据访问
→ 4. 服务层设计 → 5. 安全配置 → 6. 部署
```

---

## 六、学习资源

| 资源 | 链接 |
|------|------|
| Spring Boot文档 | https://docs.spring.io/spring-boot/docs/current/reference/html/ |
| Spring Initializr | https://start.spring.io/ |
| Spring Guides | https://spring.io/guides |

---

[← 返回导航](../README.md)

---

*文档更新时间：2026-04-29*
*维护者：技术团队*
