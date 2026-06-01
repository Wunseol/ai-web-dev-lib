# Grafana监控平台

> **Grafana监控平台**：开源监控可视化平台

> **文档版本**：v1.0
> **更新时间**：2026-05-03

> **项目状态**：活跃维护
> **最新版本**：v12.3.0 (2025-11-19)
> **官方文档**：[Grafana官网](https://grafana.com/)
> **GitHub**：[grafana/grafana](https://github.com/grafana/grafana)

---

## 一、是什么

Grafana是一个开源的数据可视化和监控平台，可以将多种数据源的数据以图表、仪表盘的形式展示，广泛应用于系统监控、业务分析、AI应用监控等场景。

### 应用场景

| 场景     | 说明                |
| ------ | ----------------- |
| 系统监控   | 服务器、容器、网络监控       |
| AI应用监控 | 模型调用、Token消耗、响应时间 |
| 业务分析   | 数据趋势、关键指标         |
| 告警管理   | 异常检测、告警通知         |

---

## 二、核心概念

### 2.1 基本组件

| 组件          | 说明                    |
| ----------- | --------------------- |
| Dashboard   | 仪表盘，包含多个Panel         |
| Panel       | 面板，单个图表或指标            |
| Data Source | 数据源，如Prometheus、MySQL |
| Alert       | 告警规则                  |
| User        | 用户和权限管理               |

### 2.2 数据源支持

| 类型               | 说明        |
| ---------------- | --------- |
| Prometheus       | 时序数据库（推荐） |
| MySQL/PostgreSQL | 关系型数据库    |
| InfluxDB         | 时序数据库     |
| Elasticsearch    | 搜索引擎      |
| Loki             | 日志系统      |
| Tempo            | 链路追踪      |

---

## 三、安装部署

### 3.1 Docker部署（推荐）

```bash
docker run -d \
  --name=grafana \
  -p 3000:3000 \
  -v grafana-storage:/var/lib/grafana \
  grafana/grafana:latest
```

### 3.2 Docker Compose部署

```yaml
version: '3.8'

services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-storage:/var/lib/grafana
      - ./provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    restart: unless-stopped

volumes:
  grafana-storage:
```

### 3.3 访问界面

- 默认地址：http://localhost:3000
- 默认账号：admin
- 默认密码：admin

---

## 四、数据源配置

### 4.1 添加Prometheus数据源

1. 进入 Configuration → Data Sources
2. 点击 "Add data source"
3. 选择 "Prometheus"
4. 配置URL：http://prometheus:9090
5. 点击 "Save & Test"

### 4.2 添加MySQL数据源

```yaml
apiVersion: 1

datasources:
  - name: MySQL
    type: mysql
    url: mysql:3306
    database: mydb
    user: root
    secureJsonData:
      password: root123
    jsonData:
      maxOpenConns: 10
      maxIdleConns: 5
      connMaxLifetime: 14400
```

---

## 五、Dashboard创建

### 5.1 创建仪表盘

1. 点击 "+" → "Create Dashboard"
2. 添加新的Panel
3. 选择数据源
4. 编写查询语句
5. 选择可视化类型
6. 保存仪表盘

### 5.2 Panel类型

| 类型          | 适用场景   |
| ----------- | ------ |
| Time Series | 时间序列数据 |
| Stat        | 单个指标值  |
| Gauge       | 仪表盘    |
| Bar Chart   | 柱状图    |
| Pie Chart   | 饼图     |
| Table       | 表格     |
| Log         | 日志展示   |

### 5.3 查询示例

**Prometheus查询**：

```promql
rate(http_requests_total[5m])
```

**MySQL查询**：

```sql
SELECT 
  time_column as time,
  value_column as value,
  metric_name as metric
FROM metrics_table
WHERE time_column > NOW() - INTERVAL 1 HOUR
ORDER BY time_column
```

---

## 六、AI应用监控

### 6.1 监控指标

| 指标      | 说明         | Prometheus表达式                  |
| ------- | ---------- | ------------------------------ |
| 请求总数    | API调用次数    | `api_requests_total`           |
| 响应时间    | 请求处理时间     | `api_request_duration_seconds` |
| Token消耗 | 大模型Token使用 | `ai_tokens_used_total`         |
| 错误率     | 请求失败比例     | `rate(api_errors_total[5m])`   |

### 6.2 Python应用埋点

```python
from prometheus_client import Counter, Histogram, start_http_server
import time

REQUEST_COUNT = Counter(
    'api_requests_total',
    'Total API requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'api_request_duration_seconds',
    'API request latency',
    ['method', 'endpoint']
)

TOKENS_USED = Counter(
    'ai_tokens_used_total',
    'Total AI tokens used',
    ['model', 'type']
)

def track_request(method: str, endpoint: str, status: int, duration: float):
    REQUEST_COUNT.labels(method=method, endpoint=endpoint, status=status).inc()
    REQUEST_LATENCY.labels(method=method, endpoint=endpoint).observe(duration)

def track_tokens(model: str, token_type: str, count: int):
    TOKENS_USED.labels(model=model, type=token_type).inc(count)

start_http_server(8001)
```

### 6.3 FastAPI集成

```python
from fastapi import FastAPI, Request
from prometheus_client import Counter, Histogram, generate_latest
from starlette.responses import Response
import time

app = FastAPI()

REQUEST_COUNT = Counter(
    'api_requests_total',
    'Total API requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'api_request_duration_seconds',
    'API request latency',
    ['method', 'endpoint']
)

@app.middleware("http")
async def prometheus_middleware(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    duration = time.time() - start_time

    REQUEST_COUNT.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()

    REQUEST_LATENCY.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(duration)

    return response

@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(),
        media_type="text/plain"
    )
```

---

## 七、告警配置

### 7.1 告警规则

```yaml
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(api_errors_total[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High API error rate"
          description: "Error rate is {{ $value }} errors/s"

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(api_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High API latency"
          description: "95th percentile latency is {{ $value }}s"
```

### 7.2 通知渠道

| 渠道        | 配置方式    |
| --------- | ------- |
| 邮件        | SMTP配置  |
| 钉钉        | Webhook |
| 企业微信      | Webhook |
| Slack     | Webhook |
| PagerDuty | 集成配置    |

### 7.3 钉钉通知配置

```json
{
  "name": "DingTalk",
  "type": "webhook",
  "settings": {
    "url": "https://oapi.dingtalk.com/robot/send?access_token=YOUR_TOKEN",
    "httpMethod": "POST",
    "message": {
      "msgtype": "markdown",
      "markdown": {
        "title": "Grafana Alert",
        "text": "### 告警通知\n- 告警名称: {{ .GroupLabels.alertname }}\n- 告警级别: {{ .GroupLabels.severity }}\n- 告警详情: {{ .Annotations.description }}"
      }
    }
  }
}
```

---

## 八、最佳实践

### 8.1 Dashboard组织

| 原则   | 说明           |
| ---- | ------------ |
| 分层展示 | 概览 → 详细 → 下钻 |
| 合理分组 | 按服务/模块分组     |
| 颜色规范 | 统一颜色含义       |
| 变量使用 | 使用变量实现动态切换   |

### 8.2 查询优化

| 优化项  | 说明           |
| ---- | ------------ |
| 时间范围 | 合理设置查询时间范围   |
| 聚合粒度 | 根据时间范围调整聚合粒度 |
| 预计算  | 使用记录规则预计算    |
| 缓存   | 启用查询缓存       |

### 8.3 安全配置

```ini
[security]
admin_user = admin
admin_password = your_secure_password
disable_gravatar = true
cookie_secure = true
cookie_httponly = true

[auth.anonymous]
enabled = false

[auth.basic]
enabled = false
```

---

## 九、学习资源

- [Grafana官方文档](https://grafana.com/docs/)
- [Prometheus查询语法](https://prometheus.io/docs/prometheus/latest/querying/)
- [Grafana Dashboard市场](https://grafana.com/grafana/dashboards/)
- [Prometheus Python客户端](https://github.com/prometheus/client_python)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[返回目录](../README.md) | [下一篇 →](02-DataX数据同步.md)