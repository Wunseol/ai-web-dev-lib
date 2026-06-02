# Celery任务队列

> **Celery任务队列**：Python分布式任务队列，异步任务处理标准，支持定时任务与工作流

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Celery](https://docs.celeryq.dev/)

---

## 一、Celery是什么

### 1.1 定义
Celery 是 Python 生态中最成熟、最广泛使用的分布式任务队列框架。它通过消息队列（Broker）分发任务，由 Worker 进程异步执行，支持定时调度、任务链、任务分组等高级工作流模式，是 Python 后端异步任务处理的事实标准。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 分布式 | 多台 Worker 机器并行处理任务，水平扩展 |
| 定时任务 | 类 Cron 调度，支持 interval/crontab/solar 触发 |
| 任务链 | Chain/Group/Chord/Chunk 等工作流原语 |
| 结果后端 | 支持 Redis/Database/RPC 等多种结果存储 |
| 消息 Broker | 支持 Redis/RabbitMQ/SQS 等，灵活选择 |
| 重试机制 | 自动重试、指数退避、最大重试次数 |
| 任务优先级 | 支持任务优先级队列和路由 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 邮件发送 | 注册邮件、通知邮件异步发送 |
| 数据处理 | 报表生成、数据清洗、批量导入 |
| AI 任务 | 模型训练、批量推理、特征计算 |
| 定时调度 | 数据同步、缓存刷新、定时清理 |
| 文件处理 | 图片压缩、视频转码、文档转换 |
| 第三方 API | 调用慢速外部 API，避免阻塞主流程 |

---

## 二、核心概念

### 2.1 架构组件
| 组件 | 说明 |
|------|------|
| Producer | 生产者，发送任务到队列（通常是 Web 应用） |
| Broker | 消息代理，存储和分发任务消息（Redis/RabbitMQ） |
| Worker | 消费者，从队列获取任务并执行 |
| Result Backend | 结果后端，存储任务执行结果 |
| Beat | 定时调度器，按计划发送任务 |

### 2.2 任务生命周期
```
Producer → Broker → Worker → Result Backend
   ↓          ↓         ↓          ↓
 发送任务   存储任务   执行任务   存储结果
```

任务状态：PENDING → STARTED → SUCCESS / FAILURE / RETRY / REVOKED

### 2.3 序列化
Celery 支持多种消息序列化格式：

| 格式 | 说明 |
|------|------|
| json | 默认格式，安全通用 |
| pickle | Python 对象序列化，有安全风险 |
| msgpack | 高效二进制格式 |
| yaml | 可读性好，性能一般 |

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Celery | 功能全面、生态成熟、Python原生 | Python后端、复杂工作流 |
| RQ (Redis Queue) | 轻量简洁、Redis专用、易上手 | 简单异步任务、小项目 |
| Huey | 轻量级、多后端、API简洁 | 中小型项目 |
| Dramatiq | 现代设计、可靠交付、中间件 | 新项目、替代Celery |
| Apache Airflow | DAG工作流、数据管道、调度 | 数据工程、ETL流水线 |

---

## 四、快速上手

### 4.1 安装配置
```bash
pip install celery[redis]
```

```python
from celery import Celery

app = Celery(
    'myapp',
    broker='redis://localhost:6379/0',
    backend='redis://localhost:6379/1',
)

app.conf.update(
    task_serializer='json',
    accept_content=['json'],
    result_serializer='json',
    timezone='Asia/Shanghai',
    enable_utc=True,
    task_track_started=True,
    task_acks_late=True,
    worker_prefetch_multiplier=1,
)
```

### 4.2 任务定义与调用
```python
@app.task(bind=True, max_retries=3, default_retry_delay=60)
def send_email(self, to, subject, body):
    try:
        smtp_send(to, subject, body)
    except SMTPException as exc:
        raise self.retry(exc=exc)

@app.task
def generate_report(user_id, date_range):
    data = fetch_data(user_id, date_range)
    report = build_report(data)
    path = save_report(report)
    return {'path': path, 'size': len(report)}

result = send_email.delay('user@example.com', '欢迎', '注册成功')
result = generate_report.apply_async(args=[42, '2026-01'], countdown=60)

status = result.status
result_data = result.get(timeout=30)
```

### 4.3 启动 Worker
```bash
celery -A myapp worker --loglevel=info --concurrency=4
celery -A myapp worker -Q high_priority,low_priority --loglevel=info
```

---

## 五、定时任务

### 5.1 Crontab 调度
```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    'sync-data-every-hour': {
        'task': 'tasks.sync_data',
        'schedule': crontab(minute=0),
    },
    'cleanup-every-night': {
        'task': 'tasks.cleanup',
        'schedule': crontab(hour=2, minute=30),
        'args': (30,),
    },
    'health-check-every-5min': {
        'task': 'tasks.health_check',
        'schedule': 300,
    },
}
```

```bash
celery -A myapp beat --loglevel=info
```

---

## 六、任务链与分组

### 6.1 Chain（顺序执行）
```python
from celery import chain

workflow = chain(
    fetch_data.s(user_id),
    process_data.s(),
    generate_report.s(),
    send_notification.s(email),
)
workflow.apply_async()
```

### 6.2 Group（并行执行）
```python
from celery import group

job = group(
    process_item.s(item_id) for item_id in item_ids
)
result = job.apply_async()
results = result.get(timeout=60)
```

### 6.3 Chord（并行 + 回调）
```python
from celery import chord

callback = merge_results.s()
chord([process_chunk.s(chunk) for chunk in chunks])(callback)
```

---

## 七、监控与运维

### 7.1 Flower 监控
```bash
pip install flower
celery -A myapp flower --port=5555
```

Flower 提供 Web 界面查看 Worker 状态、任务进度、执行历史等。

### 7.2 常用运维命令
```bash
celery -A myapp inspect active
celery -A myapp inspect reserved
celery -A myapp inspect stats
celery -A myapp purge
celery -A myapp control rate_limit tasks.send_email 10/m
```

---

## 八、最佳实践

1. **使用 Redis 作为 Broker**：Redis 性能好、部署简单，适合大多数场景
2. **幂等性设计**：任务可能重复执行，确保任务逻辑幂等
3. **合理设置超时**：使用 `time_limit` 和 `soft_time_limit` 防止任务卡死
4. **任务路由**：将 IO 密集和 CPU 密集任务路由到不同队列和 Worker
5. **acks_late 模式**：设置 `task_acks_late=True`，任务完成后才确认，避免丢失
6. **监控告警**：使用 Flower + Prometheus 监控队列积压和 Worker 健康

---

## 九、学习资源

- [Celery 官方文档](https://docs.celeryq.dev/en/stable/)
- [Celery 最佳实践](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- [Flower 监控文档](https://flower.readthedocs.io/)
- [Celery 与 FastAPI 集成](https://docs.celeryq.dev/en/stable/getting-started/first-steps-with-celery.html)
- [Celery Patterns](https://docs.celeryq.dev/en/stable/userguide/canvas.html)

---

[← 上一篇](04-gRPC与Protobuf.md) | [返回目录](../README.md)
