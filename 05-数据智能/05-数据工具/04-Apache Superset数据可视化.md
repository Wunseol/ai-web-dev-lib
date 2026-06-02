# Apache Superset数据可视化

> **Apache Superset数据可视化**：企业级BI可视化平台，Airbnb开源，40+图表类型，SQL Lab交互分析

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Apache Superset](https://superset.apache.org/)

---

## 一、Apache Superset是什么

### 1.1 定义
Apache Superset是一个开源的企业级商业智能（BI）可视化平台，最初由Airbnb开发并开源。它提供丰富的可视化图表类型、交互式SQL编辑器（SQL Lab）和仪表盘构建能力，支持30+数据源连接。Superset 4.x版本进一步增强了协作分析、嵌入式分析和权限管理能力。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 丰富图表 | 40+可视化类型，覆盖折线/柱状/饼图/地图/桑基图等 |
| SQL Lab | 交互式SQL编辑器，支持多标签查询与结果缓存 |
| 仪表盘 | 拖拽式仪表盘构建，支持交叉过滤与全局过滤 |
| 多数据源 | 支持30+数据库连接，统一查询接口 |
| 权限管理 | 细粒度RBAC权限控制，行级数据权限 |
| 嵌入式分析 | 支持将图表和仪表盘嵌入第三方应用 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 企业BI平台 | 统一的数据分析与可视化平台 |
| 自助分析 | 业务人员自助创建报表与仪表盘 |
| SQL探索 | 数据工程师交互式SQL查询与调试 |
| 数据看板 | 实时业务指标监控大屏 |
| 嵌入式分析 | 将分析能力嵌入SaaS产品 |

---

## 二、核心概念

### 2.1 数据源连接
Superset通过SQLAlchemy连接各种数据源：

| 数据源类型 | 连接器 | 说明 |
|-----------|--------|------|
| PostgreSQL | psycopg2 | 生产环境首选 |
| MySQL | pymysql | 常用关系型数据库 |
| ClickHouse | clickhouse-driver | OLAP分析场景 |
| Hive | pyhive | 大数据数仓查询 |
| Presto/Trino | trino-python-client | 联邦查询引擎 |
| Snowflake | snowflake-connector | 云数仓 |
| BigQuery | google-cloud-bigquery | GCP云数仓 |
| DuckDB | duckdb-engine | 本地分析场景 |
| SQLite | 内置 | 轻量级演示 |

```python
superset_config.py:

SQLALCHEMY_DATABASE_URI = "postgresql://superset:password@localhost:5432/superset"

DATA_SOURCES = {
    "analytics_db": "postgresql://analyst:pass@db-host:5432/analytics",
    "clickhouse": "clickhouse+native://default:@ch-host:9000/default",
}
```

### 2.2 图表类型
Superset提供40+可视化类型，按类别划分：

| 类别 | 图表类型 | 适用场景 |
|------|---------|----------|
| 时序类 | 折线图/面积图/时间序列图 | 趋势分析/指标监控 |
| 对比类 | 柱状图/条形图/瀑布图 | 分类对比/差异分析 |
| 占比类 | 饼图/环形图/矩形树图 | 占比分析/构成分析 |
| 分布类 | 直方图/箱线图/小提琴图 | 数据分布/离群值检测 |
| 关系类 | 散点图/桑基图/力导向图 | 相关性/流向分析 |
| 地理类 | 地图/热力图/散点地图 | 地理分布/区域分析 |
| 指标类 | 指标卡/仪表盘/趋势指标 | KPI展示/关键指标 |
| 表格类 | 数据表/透视表 | 明细数据/多维分析 |

### 2.3 仪表盘
仪表盘是图表的集合，支持丰富的交互能力：

| 功能 | 说明 |
|------|------|
| 拖拽布局 | 自由拖拽调整图表位置与大小 |
| 交叉过滤 | 点击一个图表自动过滤其他图表 |
| 全局过滤 | 仪表盘级过滤条件，影响所有图表 |
| 自动刷新 | 定时自动刷新数据，支持实时监控 |
| 标签页 | 仪表盘内分标签页组织内容 |
| CSS定制 | 自定义仪表盘样式 |
| 嵌入分享 | 生成嵌入代码或分享链接 |

### 2.4 SQL Lab
SQL Lab是Superset内置的交互式SQL编辑器：

| 功能 | 说明 |
|------|------|
| 多标签编辑 | 同时打开多个SQL查询标签 |
| 自动补全 | 表名/列名/关键字自动补全 |
| 查询历史 | 保存所有查询历史，支持搜索 |
| 结果缓存 | 查询结果缓存，避免重复执行 |
| 可视化 | 查询结果一键生成图表 |
| 保存为视图 | 查询结果保存为虚拟数据集 |
| 异步执行 | 长查询后台执行，不阻塞界面 |

```sql
SELECT
    DATE_TRUNC('day', created_at) AS date,
    COUNT(DISTINCT user_id) AS dau,
    COUNT(*) AS events,
    COUNT(DISTINCT CASE WHEN event_type = 'purchase' THEN user_id END) AS buyers,
    ROUND(
        COUNT(DISTINCT CASE WHEN event_type = 'purchase' THEN user_id END)::DECIMAL
        / NULLIF(COUNT(DISTINCT user_id), 0) * 100,
        2
    ) AS conversion_rate
FROM user_events
WHERE created_at >= DATE_TRUNC('day', CURRENT_DATE - INTERVAL '30 days')
GROUP BY 1
ORDER BY 1;
```

### 2.5 权限管理
Superset提供细粒度的RBAC权限体系：

| 权限级别 | 说明 |
|----------|------|
| 角色管理 | 预设Alpha/Beta/Gamma角色，支持自定义角色 |
| 数据集权限 | 控制角色可访问的数据集 |
| 仪表盘权限 | 控制仪表盘的查看/编辑权限 |
| 行级权限 | 基于用户属性过滤数据行 |
| SQL Lab权限 | 控制SQL Lab的访问与数据源权限 |

---

## 三、安装与使用

### 3.1 Docker安装（推荐）
```bash
curl -O https://raw.githubusercontent.com/apache/superset/master/docker-compose-non-dev.yml
docker compose -f docker-compose-non-dev.yml up -d
```

### 3.2 Pip安装
```bash
pip install apache-superset
superset db upgrade
superset fab create-admin --username admin --password admin --firstname Admin --lastname User --email admin@example.com
superset load_examples
superset init
superset run -p 8088 --with-threads --reload
```

### 3.3 配置数据源
```python
superset_config.py:

SECRET_KEY = "your-secret-key-change-in-production"
SQLALCHEMY_DATABASE_URI = "postgresql://superset:password@localhost:5432/superset"
REDIS_URL = "redis://localhost:6379/0"

RESULTS_BACKEND = {
    "type": "redis",
    "connection_string": REDIS_URL,
}

CACHE_CONFIG = {
    "CACHE_TYPE": "redis",
    "CACHE_DEFAULT_TIMEOUT": 300,
    "CACHE_KEY_PREFIX": "superset_",
    "CACHE_REDIS_URL": REDIS_URL,
}

DATA_CACHE_CONFIG = CACHE_CONFIG

FEATURE_FLAGS = {
    "EMBEDDED_SUPERSET": True,
    "DASHBOARD_CACHE": True,
    "ENABLE_TEMPLATE_PROCESSING": True,
}
```

### 3.4 创建图表与仪表盘
```python
from superset import db
from superset.models.core import Database
from superset.connectors.sqla.models import SqlaTable

database = Database(
    database_name="analytics",
    sqlalchemy_uri="postgresql://analyst:pass@localhost:5432/analytics",
)
db.session.add(database)
db.session.commit()

table = SqlaTable(
    table_name="user_events",
    database=database,
    schema="public",
)
db.session.add(table)
table.fetch_metadata()
db.session.commit()
```

---

## 四、与Metabase/Grafana对比

| 特性 | Apache Superset | Metabase | Grafana |
|------|----------------|----------|---------|
| 开源协议 | Apache 2.0 | AGPL 3.0 | AGPL 3.0 |
| 定位 | 企业级BI平台 | 轻量级BI工具 | 监控可视化平台 |
| 图表类型 | 40+ | 15+ | 20+ |
| SQL编辑器 | SQL Lab功能强大 | 原生查询编辑器 | 基础查询编辑器 |
| 仪表盘 | 拖拽式，功能丰富 | 简洁易用 | 面板式，监控导向 |
| 权限管理 | 细粒度RBAC | 基础权限 | 基于组织的权限 |
| 数据源 | 30+ | 20+ | 30+（插件生态） |
| 告警能力 | 有限 | 基础 | 强大（Alerting） |
| 嵌入式 | 支持 | Pro版支持 | 支持 |
| 学习曲线 | 较陡 | 平缓 | 中等 |
| 适用场景 | 企业级自助分析 | 小团队快速分析 | 基础设施监控 |

---

## 五、适用场景

| 场景 | 说明 | 推荐架构 |
|------|------|----------|
| 企业数据平台 | 统一BI门户，多部门自助分析 | Superset+ClickHouse+dbt |
| 实时监控大屏 | 业务指标实时展示 | Superset+Redis缓存+自动刷新 |
| 数据探索分析 | 数据工程师SQL探索与可视化 | SQL Lab+虚拟数据集 |
| 嵌入式分析 | SaaS产品内嵌分析能力 | 嵌入式SDK+JWT认证 |
| 多租户分析 | 不同租户数据隔离与分析 | 行级权限+角色管理 |

---

## 六、学习资源

- [Apache Superset官方文档](https://superset.apache.org/docs/intro)
- [Superset安装指南](https://superset.apache.org/docs/installation/installing-superset-using-docker-compose)
- [Superset GitHub仓库](https://github.com/apache/superset)
- [Superset可视化库ECharts](https://echarts.apache.org/)
- [Superset社区](https://github.com/apache/superset/discussions)
- [Superset教程 - Preset](https://preset.io/blog/)

---

[← 上一篇](03-dbt数据转换.md) | [返回目录](../README.md)
