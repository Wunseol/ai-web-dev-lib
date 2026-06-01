# OpenTelemetry — 可观测性标准

> OpenTelemetry是一个开源的可观测性框架，提供统一的追踪、指标和日志收集标准。

> **官方文档**：[OpenTelemetry](https://opentelemetry.io/docs)
> **GitHub**：[open-telemetry/opentelemetry-python](https://github.com/open-telemetry/opentelemetry-python)
> **最新版本**：Python SDK v1.33.0
> **GitHub Stars**：2k+（Python SDK）
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：
- OpenTelemetry Python SDK v1.33.0 新增了 GenAI 语义约定
- OTLP 协议版本保持稳定
- 语义约定（Semantic Conventions）可能随版本更新
- Collector 配置格式在不同版本间可能有变化

📌 **版本要求**：
- Python >= 3.8
- opentelemetry-api >= 1.20.0（推荐 1.33.0+）
- opentelemetry-sdk >= 1.20.0（推荐 1.33.0+）
- opentelemetry-exporter-otlp >= 1.20.0

## 前置知识

学习本文档前，建议先掌握：
- [ ] 应用监控基础
- [ ] 分布式系统概念
- [ ] Python基础编程

## 1. 工具简介

OpenTelemetry（OTel）是一个CNCF项目，提供统一的API、SDK和工具，用于收集分布式追踪、指标和日志数据。它已成为可观测性领域的事实标准。

**核心特点**：
- 统一API标准
- 多语言SDK支持
- 厂商中立
- 与多种后端集成
- CNCF项目

**与其他工具对比**：

| 工具 | 特点 | 适用场景 |
|------|------|----------|
| OpenTelemetry | 标准化，全面 | 新项目 |
| Prometheus | 指标专用 | 监控系统 |
| Jaeger | 追踪专用 | 分布式追踪 |
| Zipkin | 追踪专用 | 分布式追踪 |

## 2. 核心概念

### 2.1 三大信号

- **Traces（追踪）**：请求在分布式系统中的完整路径
- **Metrics（指标）**：系统性能的数值测量
- **Logs（日志）**：系统事件的文本记录

### 2.2 核心组件

- **API**：定义如何产生遥测数据
- **SDK**：实现API的具体逻辑
- **Collector**：收集、处理和导出数据

### 2.3 数据模型

- **Span**：追踪的基本单元
- **Trace**：多个Span组成的DAG
- **Metric**：指标数据点
- **Log Record**：日志记录

## 3. 安装与配置

### 3.1 Python SDK

```bash
pip install opentelemetry-api
pip install opentelemetry-sdk
pip install opentelemetry-exporter-otlp
```

### 3.2 Node.js SDK

```bash
npm install @opentelemetry/api
npm install @opentelemetry/sdk-node
npm install @opentelemetry/exporter-trace-otlp-grpc
```

### 3.3 Collector部署

```yaml
# docker-compose.yaml
version: '3.8'
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otelcol-contrib/config.yaml"]
    volumes:
      - ./config.yaml:/etc/otelcol-contrib/config.yaml
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
```

## 4. 使用指南

### 4.1 Python追踪

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# 配置追踪
provider = TracerProvider()
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint="localhost:4317"))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

# 创建追踪器
tracer = trace.get_tracer(__name__)

# 使用追踪
with tracer.start_as_current_span("my-operation") as span:
    span.set_attribute("key", "value")
    # 业务逻辑
    print("执行操作")
```

### 4.2 Python指标

```python
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter

# 配置指标
provider = MeterProvider()
metrics.set_meter_provider(provider)

# 创建指标
meter = metrics.get_meter(__name__)
counter = meter.create_counter("requests", unit="1")

# 记录指标
counter.add(1, {"endpoint": "/api/data"})
```

### 4.3 自动埋点

```python
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor
from flask import Flask

# 自动埋点Flask
app = Flask(__name__)
FlaskInstrumentor().instrument_app(app)

# 自动埋点requests
RequestsInstrumentor().instrument()

@app.route("/api/data")
def data():
    return {"status": "ok"}
```

## 5. Collector配置

### 5.1 基础配置

```yaml
# config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024

exporters:
  otlp:
    endpoint: jaeger:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
```

### 5.2 数据处理

```yaml
processors:
  # 过滤
  filter:
    traces:
      span:
        - 'attributes["environment"] == "test"'
  
  # 属性处理
  attributes:
    actions:
      - key: environment
        value: production
        action: insert
  
  # 采样
  probabilistic_sampler:
    sampling_percentage: 50
```

## 6. 与后端集成

### 6.1 Jaeger

```yaml
exporters:
  jaeger:
    endpoint: jaeger:14250
    tls:
      insecure: true
```

### 6.2 Prometheus

```yaml
exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
```

### 6.3 Grafana Tempo

```yaml
exporters:
  otlp:
    endpoint: tempo:4317
    tls:
      insecure: true
```

## 7. 最佳实践

### 7.1 命名规范

- Span名称使用动词+名词格式
- 属性名称使用命名空间
- 使用语义约定

### 7.2 性能优化

- 使用批量导出
- 合理设置采样率
- 异步处理

### 7.3 安全建议

- 使用TLS加密
- 启用认证
- 限制数据量

## 8. 学习资源

### 官方资源

- **官网**：https://opentelemetry.io
- **文档**：https://opentelemetry.io/docs
- **GitHub**：https://github.com/open-telemetry

### 相关教程

- 入门教程：https://opentelemetry.io/docs/getting-started
- Python SDK：https://opentelemetry.io/docs/instrumentation/python
- Collector配置：https://opentelemetry.io/docs/collector

### 学习路径

1. 理解可观测性概念
2. 学习追踪API
3. 掌握指标收集
4. 配置Collector
5. 集成后端系统


---

[← 上一篇](./04-Phoenix.md) | [返回目录](../README.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
