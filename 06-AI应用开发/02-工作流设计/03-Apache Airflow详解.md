# Apache Airflow详解（开源）

> **Apache Airflow**：企业级工作流调度平台

Apache Airflow（开源）是开源的企业级工作流调度平台，用于开发、调度和监控数据管道和批处理作业。

---

## 一、是什么

Apache Airflow（开源）是开源的工作流管理平台，用于开发、调度和监控数据管道，支持复杂的任务依赖关系，广泛应用于数据处理和ETL场景。

### 应用场景

| 场景      | 说明         |
| ------- | ---------- |
| ETL数据处理 | 数据抽取、转换、加载 |
| 数据管道    | 构建复杂数据处理流程 |
| 定时任务    | 定期执行批处理作业  |
| ML管道    | 机器学习工作流调度  |
| 报表生成    | 定期生成和分发报表  |

---

## 二、核心特点

| 特点    | 说明            |
| ----- | ------------- |
| 开源免费  | Apache顶级项目    |
| 可视化界面 | Web UI监控和管理   |
| 代码定义  | Python代码定义工作流 |
| 丰富插件  | 支持多种集成        |
| 分布式   | 支持分布式执行       |
| 可扩展   | 自定义Operator   |

---

## 三、安装部署

### 3.1 pip安装

```bash
pip install apache-airflow

airflow db init

airflow users create \
    --username admin \
    --password admin \
    --firstname Admin \
    --lastname User \
    --role Admin \
    --email admin@example.com

airflow webserver --port 8080

airflow scheduler
```

### 3.2 Docker Compose部署

```yaml
version: '3.8'
x-airflow-common:
  &airflow-common
  image: apache/airflow:2.7.0
  environment:
    - AIRFLOW__CORE__EXECUTOR=CeleryExecutor
    - AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql+psycopg2://airflow:airflow@postgres/airflow
    - AIRFLOW__CELERY__RESULT_BACKEND=db+postgresql://airflow:airflow@postgres/airflow
    - AIRFLOW__CELERY__BROKER_URL=redis://:@redis:6379/0
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
    - ./plugins:/opt/airflow/plugins
  depends_on:
    - redis
    - postgres

services:
  postgres:
    image: postgres:13
    environment:
      - POSTGRES_USER=airflow
      - POSTGRES_PASSWORD=airflow
      - POSTGRES_DB=airflow
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:latest

  airflow-webserver:
    <<: *airflow-common
    ports:
      - "8080:8080"
    command: webserver

  airflow-scheduler:
    <<: *airflow-common
    command: scheduler

  airflow-worker:
    <<: *airflow-common
    command: celery worker

volumes:
  postgres_data:
```

### 3.3 访问界面

部署后访问 http://localhost:8080

---

## 四、核心概念

### 4.1 DAG（有向无环图）

DAG是工作流的定义，描述任务之间的依赖关系。

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def task1():
    print("执行任务1")

def task2():
    print("执行任务2")

with DAG(
    'example_dag',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@daily',
    catchup=False
) as dag:

    t1 = PythonOperator(
        task_id='task1',
        python_callable=task1
    )

    t2 = PythonOperator(
        task_id='task2',
        python_callable=task2
    )

    t1 >> t2
```

### 4.2 Task（任务）

Task是DAG中的基本执行单元。

### 4.3 Operator（操作符）

| Operator       | 说明         |
| -------------- | ---------- |
| PythonOperator | 执行Python函数 |
| BashOperator   | 执行Bash命令   |
| HttpOperator   | 发送HTTP请求   |
| SqlOperator    | 执行SQL语句    |
| DockerOperator | 执行Docker容器 |

### 4.4 Task依赖

```python
t1 >> t2 >> t3

t1 >> [t2, t3]

[t1, t2] >> t3
```

---

## 五、常用Operator

### 5.1 PythonOperator

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def process_data(**context):
    data = context['ti'].xcom_pull(task_ids='extract_data')
    processed = [x * 2 for x in data]
    return processed

with DAG('python_example', start_date=datetime(2024, 1, 1), schedule_interval='@daily') as dag:

    process_task = PythonOperator(
        task_id='process_data',
        python_callable=process_data
    )
```

### 5.2 BashOperator

```python
from airflow.operators.bash import BashOperator

run_script = BashOperator(
    task_id='run_script',
    bash_command='python /path/to/script.py'
)
```

### 5.3 HttpOperator

```python
from airflow.providers.http.operators.http import SimpleHttpOperator

call_api = SimpleHttpOperator(
    task_id='call_api',
    http_conn_id='http_default',
    endpoint='api/data',
    method='GET'
)
```

### 5.4 DockerOperator

```python
from airflow.providers.docker.operators.docker import DockerOperator

run_container = DockerOperator(
    task_id='run_container',
    image='python:3.9',
    command='python script.py',
    volumes=['/host/path:/container/path']
)
```

---

## 六、数据传递

### 6.1 XCom

XCom用于任务间数据传递。

```python
def push_data(**context):
    data = [1, 2, 3, 4, 5]
    context['ti'].xcom_push(key='my_data', value=data)

def pull_data(**context):
    data = context['ti'].xcom_pull(task_ids='push_task', key='my_data')
    print(f"接收数据: {data}")
```

### 6.2 变量

```python
from airflow.models import Variable

my_var = Variable.get("my_variable")

Variable.set("my_variable", "new_value")
```

---

## 七、实战案例

### 7.1 ETL工作流

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.providers.postgres.operators.postgres import PostgresOperator
from datetime import datetime

def extract_data():
    import requests
    response = requests.get('https://api.example.com/data')
    return response.json()

def transform_data(**context):
    data = context['ti'].xcom_pull(task_ids='extract')
    transformed = []
    for item in data:
        transformed.append({
            'id': item['id'],
            'name': item['name'].upper()
        })
    return transformed

def load_data(**context):
    data = context['ti'].xcom_pull(task_ids='transform')
    print(f"加载数据: {len(data)} 条")

with DAG(
    'etl_pipeline',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@daily',
    catchup=False
) as dag:

    extract = PythonOperator(
        task_id='extract',
        python_callable=extract_data
    )

    transform = PythonOperator(
        task_id='transform',
        python_callable=transform_data
    )

    load = PythonOperator(
        task_id='load',
        python_callable=load_data
    )

    extract >> transform >> load
```

### 7.2 AI模型训练工作流

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def prepare_data():
    print("准备训练数据")

def train_model():
    print("训练模型")

def evaluate_model():
    print("评估模型")

def deploy_model():
    print("部署模型")

with DAG(
    'ml_pipeline',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@weekly'
) as dag:

    prepare = PythonOperator(task_id='prepare_data', python_callable=prepare_data)
    train = PythonOperator(task_id='train_model', python_callable=train_model)
    evaluate = PythonOperator(task_id='evaluate_model', python_callable=evaluate_model)
    deploy = PythonOperator(task_id='deploy_model', python_callable=deploy_model)

    prepare >> train >> evaluate >> deploy
```

---

## 八、监控与告警

### 8.1 邮件告警

```python
from airflow.utils.email import send_email

def notify_failure(context):
    subject = f"Airflow任务失败: {context['task_instance'].task_id}"
    body = f"""
    任务失败详情:
    DAG: {context['dag'].dag_id}
    Task: {context['task_instance'].task_id}
    时间: {context['execution_date']}
    """
    send_email('admin@example.com', subject, body)

with DAG(
    'alert_example',
    start_date=datetime(2024, 1, 1),
    default_args={
        'on_failure_callback': notify_failure
    }
) as dag:
    pass
```

### 8.2 Slack告警

```python
from airflow.providers.slack.operators.slack_webhook import SlackWebhookOperator

def slack_alert(context):
    return SlackWebhookOperator(
        task_id='slack_alert',
        http_conn_id='slack',
        message=f"""
        任务失败:
        DAG: {context['dag'].dag_id}
        Task: {context['task_instance'].task_id}
        """
    ).execute(context=context)
```

---

## 九、学习资源

- [Apache Airflow官网](https://airflow.apache.org/)
- [Airflow文档](https://airflow.apache.org/docs/)
- [Airflow GitHub](https://github.com/apache/airflow)
- [Airflow教程](https://airflow.apache.org/docs/apache-airflow/stable/tutorial.html)

---

[← 上一篇](02-n8n平台详解.md) | [返回目录](../README.md) | [下一篇 →](04-低代码平台.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
