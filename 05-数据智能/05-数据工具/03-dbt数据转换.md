# dbt数据转换

> **dbt数据转换**：数据转换与建模工具，现代数据栈核心，ELT范式标准

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[dbt](https://docs.getdbt.com/)

---

## 一、dbt是什么

### 1.1 定义
dbt（data build tool）是一个命令行工具，使数据分析师和工程师能够直接在数据仓库中使用SQL进行数据转换。它将软件工程的最佳实践（版本控制、代码审查、测试、文档）引入数据转换领域，是现代数据栈ELT范式的核心组件。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| SQL转换 | 用纯SQL编写转换逻辑，降低技术门槛 |
| 版本控制 | 所有模型代码纳入Git管理，支持协作与回溯 |
| 数据测试 | 内置数据质量测试，确保转换结果正确 |
| 自动文档 | 从模型定义自动生成数据文档与血缘图 |
| 增量模型 | 支持增量处理，只处理新增数据，提升效率 |
| 模块化 | 支持宏（Macro）和包（Package），实现代码复用 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 数据仓库建模 | 在Snowflake/BigQuery/Redshift中构建数据模型 |
| 数据管道开发 | ELT流程中的转换层（Transform） |
| 数据质量管理 | 自动化数据测试与监控 |
| 数据团队协作 | 版本控制+代码审查的数据开发流程 |
| 分析工程 | 从原始数据到业务指标的标准化转换 |

---

## 二、核心概念

### 2.1 dbt Core vs dbt Cloud
| 特性 | dbt Core | dbt Cloud |
|------|----------|-----------|
| 部署方式 | 本地CLI安装 | 云端SaaS服务 |
| 调度执行 | 需外部调度器 | 内置调度功能 |
| CI/CD | 手动配置 | 内置CI/CD流水线 |
| 文档托管 | 需自行托管 | 自动托管文档站点 |
| 费用 | 免费开源 | 按席位收费 |
| 适用团队 | 技术能力强的团队 | 追求开箱即用的团队 |

### 2.2 项目结构
```
my_dbt_project/
├── dbt_project.yml
├── profiles.yml
├── models/
│   ├── staging/
│   │   └── stg_orders.sql
│   ├── intermediate/
│   │   └── int_order_items.sql
│   └── marts/
│       └── fct_orders.sql
├── tests/
│   └── unique_order_id.sql
├── macros/
│   └── cents_to_dollars.sql
├── seeds/
│   └── country_codes.csv
└── snapshots/
    └── orders_snapshot.sql
```

### 2.3 模型（Model）
模型是dbt的核心抽象，一个`.sql`文件即一个模型：

```sql
-- models/staging/stg_orders.sql
with source as (
    select * from {{ source('raw', 'orders') }}
),
renamed as (
    select
        order_id,
        customer_id,
        order_date,
        status,
        amount_cents / 100 as amount_dollars
    from source
)
select * from renamed
```

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| dbt | SQL转换/版本控制/测试/文档 | 数据仓库建模/ELT转换层 |
| Informatica | 传统ETL/图形化/企业级 | 传统企业ETL/复杂集成 |
| Airflow | 工作流调度/Python/通用 | 任务调度/编排/非SQL场景 |
| Dataform | SQL转换/Google生态 | BigQuery用户/轻量转换 |
| Fivetran | 数据同步/托管/SaaS | 数据抽取与加载（EL） |

---

## 四、快速上手

### 4.1 安装
```bash
pip install dbt-core
pip install dbt-snowflake
```

### 4.2 初始化项目
```bash
dbt init my_project
cd my_project
```

### 4.3 模型开发
```sql
-- models/marts/fct_orders.sql
{{ config(materialized='table') }}

with orders as (
    select * from {{ ref('stg_orders') }}
),
customers as (
    select * from {{ ref('stg_customers') }}
)
select
    o.order_id,
    o.order_date,
    c.customer_name,
    o.amount_dollars
from orders o
left join customers c on o.customer_id = c.customer_id
```

### 4.4 测试与文档
```yaml
# models/schema.yml
version: 2
models:
  - name: fct_orders
    description: "订单事实表"
    columns:
      - name: order_id
        description: "订单唯一ID"
        tests:
          - unique
          - not_null
      - name: amount_dollars
        description: "订单金额（美元）"
        tests:
          - dbt_expectations.expect_column_values_to_be_between:
              min_value: 0
```

```bash
dbt test
dbt docs generate
dbt docs serve
```

### 4.5 增量模型
```sql
-- models/marts/fct_orders_incremental.sql
{{ config(
    materialized='incremental',
    unique_key='order_id',
    incremental_strategy='merge'
) }}

select * from {{ ref('stg_orders') }}

{% if is_incremental() %}
where order_date > (select max(order_date) from {{ this }})
{% endif %}
```

---

## 五、最佳实践

1. **分层建模**：采用staging→intermediate→marts三层架构，staging层只做重命名和类型转换，marts层面向业务
2. **引用而非硬编码**：使用`ref()`引用模型、`source()`引用源表，确保血缘追踪和依赖管理
3. **全面测试**：为每个模型的关键列添加`unique`、`not_null`测试，业务逻辑添加自定义测试
4. **增量优先**：大数据量表优先使用增量模型，显著减少计算成本和执行时间
5. **文档驱动**：在schema.yml中为每个模型和列编写描述，保持文档与代码同步

---

## 六、学习资源

- [dbt官方文档](https://docs.getdbt.com/)
- [dbt入门教程](https://docs.getdbt.com/guides)
- [dbt包注册中心](https://hub.getdbt.com/)
- [dbt社区论坛](https://community.getdbt.com/)
- [The Analytics Engineering Reference](https://www.getdbt.com/analytics-engineering/)

---

[← 上一篇](02-DataX数据同步.md) | [返回目录](../README.md)
