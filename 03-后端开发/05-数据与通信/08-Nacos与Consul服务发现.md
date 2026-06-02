# Nacos与Consul服务发现

> **Nacos与Consul服务发现**：微服务注册发现与配置管理，Nacos 阿里开源，Consul HashiCorp 出品

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Nacos](https://nacos.io/zh-cn/docs/what-is-nacos.html) · [Consul](https://developer.hashicorp.com/consul/docs)

---

## 一、服务发现是什么

### 1.1 定义
在微服务架构中，服务实例的地址（IP + 端口）是动态变化的——服务会扩容缩容、重启迁移。**服务发现**机制让服务消费者无需硬编码服务地址，而是通过注册中心动态获取可用实例列表，实现服务的自动注册、发现和负载均衡。

### 1.2 为什么需要服务发现

| 问题 | 说明 |
|------|------|
| 动态扩缩容 | 实例数量频繁变化，静态配置无法跟上 |
| 故障转移 | 实例宕机后需要自动剔除，流量切换 |
| 多环境管理 | 开发/测试/生产环境服务地址不同 |
| 负载均衡 | 多实例间流量分配 |
| 配置集中管理 | 统一管理各服务配置，动态更新 |

### 1.3 核心流程

```
服务提供者启动 → 注册到注册中心（IP/端口/元数据）
服务消费者启动 → 订阅注册中心（获取实例列表）
服务消费者调用 → 从实例列表中选择一个发起请求
服务提供者下线 → 注册中心剔除实例 → 通知消费者更新列表
```

---

## 二、核心概念

### 2.1 服务注册

服务实例启动时，将自己的信息（IP、端口、服务名、元数据）注册到注册中心。

| 注册方式 | 说明 |
|----------|------|
| 主动注册 | 服务启动时主动调用注册中心 API |
| 自动注册 | 通过框架/Agent 自动完成注册 |
| 健康检查 | 定期心跳或 TCP/HTTP 探测确认实例存活 |

### 2.2 服务发现

服务消费者从注册中心获取服务实例列表，并监听变化。

| 发现模式 | 说明 |
|----------|------|
| 客户端发现 | 客户端从注册中心获取列表，自行负载均衡 |
| 服务端发现 | 通过代理/网关转发，代理端负责发现和负载均衡 |

### 2.3 配置中心

集中管理所有微服务的配置，支持动态推送，无需重启服务。

| 功能 | 说明 |
|------|------|
| 集中管理 | 统一管理所有环境、所有服务配置 |
| 动态推送 | 配置变更实时推送到服务实例 |
| 版本管理 | 配置历史版本，支持回滚 |
| 灰度发布 | 按比例推送配置到部分实例 |
| 命名空间隔离 | 不同环境（dev/test/prod）配置隔离 |

### 2.4 健康检查

| 检查方式 | Nacos | Consul |
|----------|-------|--------|
| 客户端心跳 | 支持（临时实例） | 不支持 |
| TCP 探测 | 支持 | 支持 |
| HTTP 探测 | 支持 | 支持 |
| gRPC 探测 | 不支持 | 支持 |
| Script 检查 | 不支持 | 支持 |
| TTL 检查 | 不支持 | 支持 |

---

## 三、Nacos详解

### 3.1 Nacos 概述

**Nacos**（Naming and Configuration Service）是阿里巴巴开源的服务发现与配置管理平台，在 Spring Cloud 生态中广泛使用。

| 特点 | 说明 |
|------|------|
| 双模式 | 支持临时实例（客户端心跳）和持久实例（服务端探测） |
| 配置管理 | 内置配置中心，支持灰度发布、回滚 |
| 命名空间 | 多环境、多租户隔离 |
| 权重路由 | 实例权重调整，灰度流量控制 |
| AP/CP 切换 | 临时实例 AP 模式，持久实例 CP 模式 |
| 控制台 | Web 管理界面，可视化操作 |

### 3.2 Nacos 安装

**Docker 方式（推荐）：**
```bash
docker run -d \
  --name nacos \
  -e MODE=standalone \
  -p 8848:8848 \
  -p 9848:9848 \
  nacos/nacos-server:v3.0.0
```

**集群模式：**
```bash
docker run -d \
  --name nacos \
  -e MODE=cluster \
  -e SPRING_DATASOURCE_PLATFORM=mysql \
  -e MYSQL_SERVICE_HOST=mysql-host \
  -e MYSQL_SERVICE_PORT=3306 \
  -e MYSQL_SERVICE_DB_NAME=nacos \
  -e MYSQL_SERVICE_USER=root \
  -e MYSQL_SERVICE_PASSWORD=password \
  -p 8848:8848 \
  nacos/nacos-server:v3.0.0
```

访问控制台：`http://localhost:8848/nacos`（默认账号密码：nacos/nacos）

### 3.3 Spring Cloud 集成 Nacos

**添加依赖：**
```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

**application.yml：**
```yaml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        namespace: dev
        group: DEFAULT_GROUP
        weight: 1
        metadata:
          version: v2
          region: east
      config:
        server-addr: localhost:8848
        namespace: dev
        group: DEFAULT_GROUP
        file-extension: yaml
        shared-configs:
          - data-id: common.yaml
            group: DEFAULT_GROUP
            refresh: true
```

**启动类：**
```java
@SpringBootApplication
@EnableDiscoveryClient
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

**动态配置：**
```java
@RestController
@RefreshScope
public class ConfigController {

    @Value("${app.max-retry:3}")
    private int maxRetry;

    @Value("${app.timeout:5000}")
    private int timeout;

    @GetMapping("/config")
    public Map<String, Object> getConfig() {
        return Map.of("maxRetry", maxRetry, "timeout", timeout);
    }
}
```

### 3.4 Nacos Open API

```bash
curl -X POST "http://localhost:8848/nacos/v1/ns/instance" \
  -d "serviceName=order-service&ip=192.168.1.10&port=8080&weight=1"

curl "http://localhost:8848/nacos/v1/ns/instance/list?serviceName=order-service"

curl -X PUT "http://localhost:8848/nacos/v1/ns/instance" \
  -d "serviceName=order-service&ip=192.168.1.10&port=8080&weight=2"

curl -X DELETE "http://localhost:8848/nacos/v1/ns/instance" \
  -d "serviceName=order-service&ip=192.168.1.10&port=8080"

curl -X POST "http://localhost:8848/nacos/v1/cs/configs" \
  -d "data-id=app.yaml&group=DEFAULT_GROUP&content=app.max-retry: 5%0Aapp.timeout: 10000"

curl "http://localhost:8848/nacos/v1/cs/configs?dataId=app.yaml&group=DEFAULT_GROUP"
```

---

## 四、Consul详解

### 4.1 Consul 概述

**Consul** 是 HashiCorp 出品的服务发现与配置管理工具，内置服务网格功能，支持多数据中心。

| 特点 | 说明 |
|------|------|
| CP 模式 | 基于 Raft 协议，强一致性 |
| 多数据中心 | 原生支持多数据中心互联 |
| KV 存储 | 内置 Key-Value 存储，可做配置中心 |
| 服务网格 | Connect 功能，mTLS 安全通信 |
| DNS 接口 | 支持 DNS 查询服务实例 |
| HTTP API | 完整的 RESTful API |
| 健康检查 | 多种检查方式：HTTP/TCP/gRPC/Script/TTL |

### 4.2 Consul 安装

**Docker 方式（推荐）：**
```bash
docker run -d \
  --name consul \
  -p 8500:8500 \
  -p 8600:8600/udp \
  consul:1.20 agent -dev -client=0.0.0.0
```

**集群模式：**
```bash
docker run -d \
  --name consul-server \
  consul:1.20 agent -server \
  -bootstrap-expect=3 \
  -data-dir=/consul/data \
  -client=0.0.0.0 \
  -bind=0.0.0.0 \
  -retry-join=consul-server1 \
  -retry-join=consul-server2
```

访问控制台：`http://localhost:8500`

### 4.3 服务注册与发现

**服务注册（配置文件方式）：**
```json
{
  "service": {
    "name": "order-service",
    "id": "order-service-1",
    "address": "192.168.1.10",
    "port": 8080,
    "tags": ["v2", "primary"],
    "meta": {
      "version": "2.0.0",
      "env": "production"
    },
    "check": {
      "id": "order-service-health",
      "name": "HTTP Health Check",
      "http": "http://192.168.1.10:8080/health",
      "interval": "10s",
      "timeout": "3s"
    }
  }
}
```

**服务注册（API 方式）：**
```bash
curl -X PUT "http://localhost:8500/v1/agent/service/register" -d '{
  "ID": "order-service-1",
  "Name": "order-service",
  "Address": "192.168.1.10",
  "Port": 8080,
  "Tags": ["v2", "primary"],
  "Check": {
    "HTTP": "http://192.168.1.10:8080/health",
    "Interval": "10s",
    "Timeout": "3s"
  }
}'
```

**服务发现：**
```bash
curl "http://localhost:8500/v1/health/service/order-service?passing"

dig @localhost -p 8600 order-service.service.consul
```

### 4.4 KV 配置管理

```bash
curl -X PUT "http://localhost:8500/v1/kv/config/order-service/max-retry" -d '5'
curl -X PUT "http://localhost:8500/v1/kv/config/order-service/timeout" -d '10000'

curl "http://localhost:8500/v1/kv/config/order-service?recurse"

curl -X DELETE "http://localhost:8500/v1/kv/config/order-service/max-retry"
```

### 4.5 Spring Cloud 集成 Consul

**添加依赖：**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-config</artifactId>
</dependency>
```

**application.yml：**
```yaml
spring:
  application:
    name: order-service
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: order-service
        health-check-path: /health
        health-check-interval: 10s
        tags: v2, primary
        instance-id: order-service-1
      config:
        enabled: true
        prefix: config
        default-context: order-service
        format: yaml
```

---

## 五、Nacos与Consul对比

| 维度 | Nacos | Consul |
|------|-------|--------|
| 开源方 | 阿里巴巴 | HashiCorp |
| 一致性模型 | AP/CP 可切换 | CP（Raft 协议） |
| 配置中心 | 内置，功能完善 | KV 存储，功能基础 |
| 控制台 | Web UI，功能丰富 | Web UI，简洁 |
| 健康检查 | 心跳 + TCP/HTTP | HTTP/TCP/gRPC/Script/TTL |
| 多数据中心 | 支持（需额外配置） | 原生支持 |
| 服务网格 | 不支持 | Connect（内置 mTLS） |
| DNS 接口 | 不支持 | 支持 |
| Spring Cloud | 深度集成（Alibaba） | 官方支持 |
| Dubbo 集成 | 原生支持 | 需适配 |
| 语言生态 | Java 为主 | 语言无关 |
| 社区 | 国内活跃 | 国际活跃 |
| 学习曲线 | 低（中文文档完善） | 中等 |
| 适用场景 | Spring Cloud / Dubbo 微服务 | 多语言、多数据中心、服务网格 |

---

## 六、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| Spring Cloud 微服务 | Nacos | 深度集成，开箱即用 |
| Dubbo 微服务 | Nacos | 原生支持，国内生态 |
| 多语言微服务 | Consul | 语言无关，HTTP/DNS 接口 |
| 多数据中心 | Consul | 原生支持跨数据中心 |
| 服务网格 | Consul | Connect 功能，mTLS |
| 配置中心需求强 | Nacos | 配置管理功能更完善 |
| Kubernetes 环境 | Consul | Helm Chart 部署，原生集成 |

---

## 七、学习资源

### 官方文档
- [Nacos 官方文档](https://nacos.io/zh-cn/docs/what-is-nacos.html) - Nacos 中文文档
- [Consul 官方文档](https://developer.hashicorp.com/consul/docs) - Consul 英文文档
- [Spring Cloud Alibaba](https://sca.aliyun.com/) - Spring Cloud Alibaba 文档
- [Spring Cloud Consul](https://spring.io/projects/spring-cloud-consul) - Spring Cloud Consul 文档

### 推荐教程
- [Nacos 架构设计](https://nacos.io/zh-cn/docs/architecture.html) - Nacos 架构详解
- [Consul 入门教程](https://developer.hashicorp.com/consul/tutorials) - HashiCorp 官方教程
- [微服务注册中心对比](https://nacos.io/zh-cn/docs/nacos-sync.html) - 主流注册中心对比
- [Nacos 配置管理最佳实践](https://nacos.io/zh-cn/docs/config-best-practices.html) - 配置管理指南

---

[← 上一篇](07-WebSocket实时通信.md) | [下一篇 →](09-Swagger与OpenAPI规范.md) | [返回目录](../README.md)
