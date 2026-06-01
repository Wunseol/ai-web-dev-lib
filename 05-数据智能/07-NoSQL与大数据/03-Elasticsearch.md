# Elasticsearch

> **搜索引擎**

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[Elasticsearch官网](https://www.elastic.co/)

Elasticsearch是分布式搜索和分析引擎，用于全文搜索、日志分析等场景。

---

## 一、是什么

Elasticsearch是一个基于Lucene的分布式搜索和分析引擎，提供全文搜索、结构化搜索、分析等功能。

### 应用场景

| 场景 | 说明 |
|------|------|
| 全文搜索 | 网站搜索功能 |
| 日志分析 | ELK Stack |
| 监控指标 | 指标分析 |
| 安全分析 | 安全日志分析 |
| 向量搜索 | AI/ML应用、RAG系统 |

### ⚠️ 版本说明

> **当前稳定版本**：Elasticsearch 9.3.1（2026-02-03发布）
>
> Elasticsearch 9.3 主要新特性：
> - **Elastic Workflows**（技术预览）：工作流自动化引擎，支持规则驱动和智能体自动化
> - **Elastic Agent Builder**（GA）：AI智能体构建平台，支持自然语言交互
> - **NVIDIA cuVS集成**：GPU加速向量索引，索引速度提升最高12倍
> - **Jina AI模型集成**：内置jina-embeddings-v3、jina-reranker-v2/v3模型

---

## 二、核心内容

### 2.1 核心概念

| 概念 | 说明 |
|------|------|
| Index | 索引，类似数据库中的表 |
| Document | 文档，类似记录，JSON格式 |
| Field | 字段，文档中的属性 |
| Mapping | 映射定义，定义字段类型和分析器 |
| Shard | 分片，索引的物理存储单元 |
| Replica | 副本，分片的备份 |
| Node | 节点，Elasticsearch实例 |
| Cluster | 集群，多个节点的集合 |

### 2.2 数据操作

| 操作 | 说明 |
|------|------|
| 索引文档 | PUT /index/_doc/id |
| 获取文档 | GET /index/_doc/id |
| 更新文档 | POST /index/_update/id |
| 删除文档 | DELETE /index/_doc/id |
| 批量操作 | _bulk API |

### 2.3 查询DSL

| 查询 | 说明 |
|------|------|
| match | 全文搜索 |
| term | 精确匹配 |
| range | 范围查询 |
| bool | 布尔组合 |
| agg | 聚合分析 |

### 2.4 映射Mapping

| 内容 | 说明 |
|------|------|
| 字段类型 | text、keyword、integer、date、nested等 |
| 分析器 | 分词器配置 |
| 动态映射 | 自动映射 |

### 2.5 集群管理

| 内容 | 说明 |
|------|------|
| 节点类型 | Master、Data、Ingest、Coordinating |
| 分片策略 | 主分片、副本分片 |
| 健康状态 | Green、Yellow、Red |

### 2.6 ELK Stack

| 组件 | 说明 |
|------|------|
| Elasticsearch | 搜索引擎 |
| Logstash | 数据处理管道 |
| Kibana | 可视化界面 |
| Beats | 轻量级数据采集器 |

---

## 三、工具使用方法

### 3.1 Elasticsearch安装

#### 方式一：Docker安装（推荐）

```bash
# 拉取镜像
docker pull docker.elastic.co/elasticsearch/elasticsearch:9.3.1

# 单节点启动
docker run -d \
  --name elasticsearch \
  -p 9200:9200 \
  -p 9300:9300 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  docker.elastic.co/elasticsearch/elasticsearch:9.3.1

# 验证安装
curl http://localhost:9200
```

#### 方式二：Docker Compose（集群模式）

```yaml
# docker-compose.yml
version: '3.8'
services:
  es01:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.3.1
    container_name: es01
    environment:
      - node.name=es01
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es02,es03
      - cluster.initial_master_nodes=es01,es02,es03
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports:
      - 9200:9200
    volumes:
      - es01-data:/usr/share/elasticsearch/data

  es02:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.3.1
    container_name: es02
    environment:
      - node.name=es02
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es01,es03
      - cluster.initial_master_nodes=es01,es02,es03
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    volumes:
      - es02-data:/usr/share/elasticsearch/data

  es03:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.3.1
    container_name: es03
    environment:
      - node.name=es03
      - cluster.name=es-docker-cluster
      - discovery.seed_hosts=es01,es02
      - cluster.initial_master_nodes=es01,es02,es03
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    volumes:
      - es03-data:/usr/share/elasticsearch/data

volumes:
  es01-data:
  es02-data:
  es03-data:
```

```bash
# 启动集群
docker-compose up -d
```

#### 方式三：本地安装（Windows）

```powershell
# 下载并解压
# 从 https://www.elastic.co/downloads/elasticsearch 下载ZIP包

# 启动（bin目录下）
.\elasticsearch.bat

# 后台运行
.\elasticsearch-service.bat install
.\elasticsearch-service.bat start
```

#### 方式四：本地安装（Linux/macOS）

```bash
# 下载并解压
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.3.1-linux-x86-64.tar.gz
tar -xzf elasticsearch-9.3.1-linux-x86-64.tar.gz
cd elasticsearch-9.3.1

# 启动
./bin/elasticsearch

# 后台运行
./bin/elasticsearch -d
```

### 3.2 Kibana安装和使用

#### Docker安装

```bash
# 拉取镜像
docker pull docker.elastic.co/kibana/kibana:9.3.1

# 启动Kibana（连接本地Elasticsearch）
docker run -d \
  --name kibana \
  -p 5601:5601 \
  -e "ELASTICSEARCH_HOSTS=http://host.docker.internal:9200" \
  docker.elastic.co/kibana/kibana:9.3.1
```

#### Docker Compose配置

```yaml
# 添加到docker-compose.yml
kibana:
  image: docker.elastic.co/kibana/kibana:9.3.1
  container_name: kibana
  environment:
    - ELASTICSEARCH_HOSTS=http://es01:9200
  ports:
    - 5601:5601
  depends_on:
    - es01
```

#### Kibana主要功能

| 功能 | 说明 |
|------|------|
| Discover | 数据探索和查询 |
| Dashboard | 可视化仪表板 |
| Dev Tools | 开发者工具（Console） |
| Stack Management | 集群和索引管理 |
| AI Assistant | AI助手（9.3+） |

#### 访问Kibana

```
http://localhost:5601
```

### 3.3 索引创建和管理

#### 创建索引

```bash
# 创建简单索引
PUT /products
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}

# 创建带映射的索引
PUT /products
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "my_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "my_analyzer"
      },
      "description": {
        "type": "text"
      },
      "price": {
        "type": "float"
      },
      "category": {
        "type": "keyword"
      },
      "tags": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date"
      },
      "in_stock": {
        "type": "boolean"
      }
    }
  }
}
```

#### 索引管理操作

```bash
# 查看索引信息
GET /products

# 查看索引设置
GET /products/_settings

# 查看索引映射
GET /products/_mapping

# 更新索引设置
PUT /products/_settings
{
  "number_of_replicas": 2
}

# 打开/关闭索引
POST /products/_close
POST /products/_open

# 删除索引
DELETE /products

# 查看所有索引
GET /_cat/indices?v

# 查看索引健康状态
GET /_cat/health?v
```

### 3.4 文档CRUD操作

#### 创建文档

```bash
# 指定ID创建
PUT /products/_doc/1
{
  "title": "iPhone 15 Pro",
  "description": "Apple最新款智能手机，搭载A17 Pro芯片",
  "price": 8999.00,
  "category": "手机",
  "tags": ["苹果", "5G", "旗舰"],
  "created_at": "2024-01-15",
  "in_stock": true
}

# 自动生成ID
POST /products/_doc
{
  "title": "MacBook Pro 14",
  "description": "M3 Pro芯片，专业级笔记本电脑",
  "price": 16999.00,
  "category": "笔记本",
  "tags": ["苹果", "M3", "专业"],
  "created_at": "2024-01-15",
  "in_stock": true
}

# 批量创建（_bulk API）
POST /_bulk
{"index": {"_index": "products", "_id": "2"}}
{"title": "iPad Pro", "description": "M2芯片平板电脑", "price": 6999.00, "category": "平板", "tags": ["苹果", "M2"], "created_at": "2024-01-15", "in_stock": true}
{"index": {"_index": "products", "_id": "3"}}
{"title": "AirPods Pro", "description": "主动降噪无线耳机", "price": 1899.00, "category": "耳机", "tags": ["苹果", "降噪"], "created_at": "2024-01-15", "in_stock": true}
```

#### 查询文档

```bash
# 根据ID获取
GET /products/_doc/1

# 获取多个文档
GET /products/_mget
{
  "ids": [1, 2, 3]
}

# 检查文档是否存在
HEAD /products/_doc/1

# 查询所有文档
GET /products/_search
{
  "query": {
    "match_all": {}
  }
}

# 只返回指定字段
GET /products/_doc/1?_source=title,price

# 搜索指定字段
GET /products/_search
{
  "query": {
    "match": {
      "title": "iPhone"
    }
  }
}
```

#### 更新文档

```bash
# 部分更新
POST /products/_update/1
{
  "doc": {
    "price": 8499.00,
    "in_stock": false
  }
}

# 使用脚本更新
POST /products/_update/1
{
  "script": {
    "source": "ctx._source.price += params.discount",
    "params": {
      "discount": -500
    }
  }
}

# Upsert（存在则更新，不存在则创建）
POST /products/_update/4
{
  "doc": {
    "title": "Apple Watch",
    "price": 2999.00
  },
  "doc_as_upsert": true
}

# 批量更新
POST /_bulk
{"update": {"_index": "products", "_id": "1"}}
{"doc": {"price": 8799.00}}
{"update": {"_index": "products", "_id": "2"}}
{"doc": {"price": 6599.00}}
```

#### 删除文档

```bash
# 根据ID删除
DELETE /products/_doc/1

# 根据查询删除
POST /products/_delete_by_query
{
  "query": {
    "match": {
      "category": "已下架"
    }
  }
}

# 批量删除
POST /_bulk
{"delete": {"_index": "products", "_id": "2"}}
{"delete": {"_index": "products", "_id": "3"}}
```

### 3.5 查询DSL使用方法

#### match查询（全文搜索）

```bash
# 基本match查询
GET /products/_search
{
  "query": {
    "match": {
      "description": "苹果手机"
    }
  }
}

# 指定操作符（AND/OR）
GET /products/_search
{
  "query": {
    "match": {
      "description": {
        "query": "苹果 手机",
        "operator": "and"
      }
    }
  }
}

# match_phrase短语查询
GET /products/_search
{
  "query": {
    "match_phrase": {
      "description": "A17 Pro芯片"
    }
  }
}

# multi_match多字段查询
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "苹果",
      "fields": ["title", "description", "tags"],
      "type": "best_fields"
    }
  }
}
```

#### term查询（精确匹配）

```bash
# term精确匹配
GET /products/_search
{
  "query": {
    "term": {
      "category": "手机"
    }
  }
}

# terms多值匹配
GET /products/_search
{
  "query": {
    "terms": {
      "category": ["手机", "笔记本"]
    }
  }
}

# range范围查询
GET /products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 5000,
        "lte": 10000
      }
    }
  }
}

# 日期范围查询
GET /products/_search
{
  "query": {
    "range": {
      "created_at": {
        "gte": "2024-01-01",
        "lte": "2024-12-31",
        "format": "yyyy-MM-dd"
      }
    }
  }
}

# exists查询（字段存在）
GET /products/_search
{
  "query": {
    "exists": {
      "field": "tags"
    }
  }
}

# prefix前缀查询
GET /products/_search
{
  "query": {
    "prefix": {
      "title": "iPh"
    }
  }
}

# wildcard通配符查询
GET /products/_search
{
  "query": {
    "wildcard": {
      "title": "i*Pro"
    }
  }
}
```

#### bool查询（布尔组合）

```bash
# bool组合查询
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "description": "苹果"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "price": {
              "lte": 10000
            }
          }
        },
        {
          "term": {
            "in_stock": true
          }
        }
      ],
      "should": [
        {
          "term": {
            "category": "手机"
          }
        },
        {
          "term": {
            "category": "笔记本"
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "tags": "停产"
          }
        }
      ]
    }
  }
}

# bool查询说明：
# must: 必须匹配，参与评分
# filter: 必须匹配，不参与评分（性能更好）
# should: 可选匹配，至少匹配一个（可通过minimum_should_match控制）
# must_not: 必须不匹配

# 嵌套bool查询
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              { "match": { "title": "iPhone" } },
              { "match": { "title": "MacBook" } }
            ]
          }
        }
      ],
      "filter": [
        { "range": { "price": { "gte": 1000 } } }
      ]
    }
  }
}
```

#### 分页和排序

```bash
# 分页查询
GET /products/_search
{
  "query": {
    "match_all": {}
  },
  "from": 0,
  "size": 10
}

# 排序
GET /products/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    { "price": "desc" },
    { "created_at": "asc" }
  ]
}

# 高亮显示
GET /products/_search
{
  "query": {
    "match": {
      "description": "苹果"
    }
  },
  "highlight": {
    "fields": {
      "description": {}
    },
    "pre_tags": ["<em>"],
    "post_tags": ["</em>"]
  }
}

# 返回指定字段
GET /products/_search
{
  "query": {
    "match_all": {}
  },
  "_source": ["title", "price", "category"]
}
```

### 3.6 聚合分析使用方法

#### 基本聚合类型

```bash
# 指标聚合（Metric Aggregations）
GET /products/_search
{
  "size": 0,
  "aggs": {
    "avg_price": {
      "avg": {
        "field": "price"
      }
    },
    "max_price": {
      "max": {
        "field": "price"
      }
    },
    "min_price": {
      "min": {
        "field": "price"
      }
    },
    "sum_price": {
      "sum": {
        "field": "price"
      }
    },
    "stats_price": {
      "stats": {
        "field": "price"
      }
    }
  }
}

# 桶聚合（Bucket Aggregations）- terms分组
GET /products/_search
{
  "size": 0,
  "aggs": {
    "group_by_category": {
      "terms": {
        "field": "category",
        "size": 10
      }
    }
  }
}

# 嵌套聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "group_by_category": {
      "terms": {
        "field": "category"
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        },
        "max_price": {
          "max": {
            "field": "price"
          }
        }
      }
    }
  }
}
```

#### 范围聚合和日期聚合

```bash
# range范围聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 3000, "key": "低价" },
          { "from": 3000, "to": 8000, "key": "中价" },
          { "from": 8000, "key": "高价" }
        ]
      }
    }
  }
}

# date_histogram日期直方图聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "products_over_time": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "month",
        "format": "yyyy-MM"
      }
    }
  }
}

# histogram直方图聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "price_histogram": {
      "histogram": {
        "field": "price",
        "interval": 2000
      }
    }
  }
}
```

#### 过滤器和管道聚合

```bash
# filter过滤器聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "in_stock_products": {
      "filter": {
        "term": {
          "in_stock": true
        }
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        }
      }
    }
  }
}

# filters多过滤器聚合
GET /products/_search
{
  "size": 0,
  "aggs": {
    "messages": {
      "filters": {
        "filters": {
          "apple": { "match": { "title": "苹果" } },
          "samsung": { "match": { "title": "三星" } }
        }
      }
    }
  }
}

# 管道聚合（计算各分类平均价格的百分比）
GET /products/_search
{
  "size": 0,
  "aggs": {
    "group_by_category": {
      "terms": {
        "field": "category"
      },
      "aggs": {
        "sum_price": {
          "sum": {
            "field": "price"
          }
        }
      }
    },
    "total_price": {
      "sum_bucket": {
        "buckets_path": "group_by_category>sum_price"
      }
    }
  }
}
```

### 3.7 映射Mapping配置方法

#### 字段类型

```bash
# 常用字段类型
PUT /example_mapping
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "standard"
      },
      "title_keyword": {
        "type": "keyword"
      },
      "content": {
        "type": "text",
        "analyzer": "ik_max_word"
      },
      "price": {
        "type": "float"
      },
      "quantity": {
        "type": "integer"
      },
      "is_active": {
        "type": "boolean"
      },
      "created_at": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||epoch_millis"
      },
      "tags": {
        "type": "keyword"
      },
      "author": {
        "properties": {
          "name": { "type": "text" },
          "email": { "type": "keyword" }
        }
      },
      "comments": {
        "type": "nested",
        "properties": {
          "user": { "type": "keyword" },
          "content": { "type": "text" },
          "date": { "type": "date" }
        }
      },
      "location": {
        "type": "geo_point"
      },
      "suggest": {
        "type": "completion",
        "analyzer": "simple"
      },
      "embedding": {
        "type": "dense_vector",
        "dims": 768
      }
    }
  }
}
```

#### text vs keyword

```bash
# text类型：用于全文搜索，会被分词
PUT /articles/_doc/1
{
  "title": "Elasticsearch搜索引擎入门教程"
}
# 搜索 "教程" 可以匹配

# keyword类型：用于精确匹配、排序、聚合，不分词
PUT /articles/_doc/2
{
  "status": "published"
}
# 只能精确匹配 "published"

# 同时使用两种类型
PUT /articles
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword"
          }
        }
      }
    }
  }
}
# text用于搜索，keyword用于排序和聚合
```

#### 动态映射

```bash
# 动态映射配置
PUT /dynamic_example
{
  "mappings": {
    "dynamic": "true",
    "dynamic_templates": [
      {
        "strings_as_keyword": {
          "match_mapping_type": "string",
          "match": "*_code",
          "mapping": {
            "type": "keyword"
          }
        }
      },
      {
        "strings_as_text": {
          "match_mapping_type": "string",
          "mapping": {
            "type": "text",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          }
        }
      }
    ]
  }
}

# dynamic参数说明：
# true: 自动添加新字段（默认）
# false: 忽略新字段
# strict: 遇到新字段报错
# runtime: 新字段作为运行时字段
```

#### 自定义分析器

```bash
PUT /custom_analyzer
{
  "settings": {
    "analysis": {
      "char_filter": {
        "my_char_filter": {
          "type": "mapping",
          "mappings": ["& => and", "| => or"]
        }
      },
      "tokenizer": {
        "my_tokenizer": {
          "type": "pattern",
          "pattern": "[\\W_]+"
        }
      },
      "filter": {
        "my_stopwords": {
          "type": "stop",
          "stopwords": ["the", "a", "an", "is", "are"]
        },
        "my_synonyms": {
          "type": "synonym",
          "synonyms": [
            "quick,fast",
            "big,large,huge"
          ]
        }
      },
      "analyzer": {
        "my_analyzer": {
          "type": "custom",
          "char_filter": ["my_char_filter"],
          "tokenizer": "my_tokenizer",
          "filter": [
            "lowercase",
            "my_stopwords",
            "my_synonyms"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "my_analyzer"
      }
    }
  }
}
```

### 3.8 集群管理方法

#### 集群健康检查

```bash
# 查看集群健康状态
GET /_cluster/health

# 查看集群状态（详细信息）
GET /_cluster/state

# 查看节点信息
GET /_nodes/stats

# 查看节点列表
GET /_cat/nodes?v

# 查看分片信息
GET /_cat/shards?v

# 查看分配解释（排查问题）
GET /_cluster/allocation/explain
```

#### 索引管理

```bash
# 查看索引设置
GET /products/_settings

# 更新副本数
PUT /products/_settings
{
  "number_of_replicas": 2
}

# 索引别名
POST /_aliases
{
  "actions": [
    { "add": { "index": "products-2024-01", "alias": "products" } },
    { "add": { "index": "products-2024-02", "alias": "products" } }
  ]
}

# 查看别名
GET /products/_alias

# 删除别名
POST /_aliases
{
  "actions": [
    { "remove": { "index": "products-2024-01", "alias": "products" } }
  ]
}
```

#### 索引模板

```bash
# 创建索引模板
PUT /_index_template/products_template
{
  "index_patterns": ["products-*"],
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "title": { "type": "text" },
        "price": { "type": "float" },
        "created_at": { "type": "date" }
      }
    }
  },
  "priority": 100
}

# 查看模板
GET /_index_template/products_template

# 删除模板
DELETE /_index_template/products_template
```

#### 快照和恢复

```bash
# 注册仓库
PUT /_snapshot/my_backup
{
  "type": "fs",
  "settings": {
    "location": "/mount/backups/my_backup"
  }
}

# 创建快照
PUT /_snapshot/my_backup/snapshot_1?wait_for_completion=true
{
  "indices": "products,orders",
  "ignore_unavailable": true,
  "include_global_state": false
}

# 查看快照
GET /_snapshot/my_backup/snapshot_1

# 恢复快照
POST /_snapshot/my_backup/snapshot_1/_restore
{
  "indices": "products",
  "ignore_unavailable": true,
  "include_global_state": false
}
```

#### 集群设置

```bash
# 查看集群设置
GET /_cluster/settings?include_defaults=true

# 更新集群设置（持久化）
PUT /_cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "all"
  }
}

# 更新集群设置（临时）
PUT /_cluster/settings
{
  "transient": {
    "cluster.routing.allocation.enable": "all"
  }
}
```

---

## 四、代码示例

### 4.1 Python客户端示例

```python
# 安装：pip install elasticsearch

from elasticsearch import Elasticsearch
from datetime import datetime

# 连接Elasticsearch
es = Elasticsearch(
    ["http://localhost:9200"],
    basic_auth=("elastic", "password")
)

# 创建索引
if not es.indices.exists(index="articles"):
    es.indices.create(
        index="articles",
        mappings={
            "properties": {
                "title": {"type": "text"},
                "content": {"type": "text"},
                "author": {"type": "keyword"},
                "published_at": {"type": "date"},
                "views": {"type": "integer"}
            }
        }
    )

# 索引文档
doc = {
    "title": "Elasticsearch入门教程",
    "content": "本文介绍Elasticsearch的基本概念和使用方法",
    "author": "张三",
    "published_at": datetime.now(),
    "views": 0
}
es.index(index="articles", id=1, document=doc)

# 批量索引
from elasticsearch.helpers import bulk

actions = [
    {
        "_index": "articles",
        "_id": i,
        "_source": {
            "title": f"文章{i}",
            "content": f"这是第{i}篇文章的内容",
            "author": "李四",
            "published_at": datetime.now(),
            "views": i * 100
        }
    }
    for i in range(2, 100)
]
bulk(es, actions)

# 搜索
result = es.search(
    index="articles",
    query={
        "match": {
            "content": "Elasticsearch"
        }
    },
    size=10
)

for hit in result["hits"]["hits"]:
    print(f"标题: {hit['_source']['title']}")
    print(f"内容: {hit['_source']['content']}")
    print("---")

# 聚合
result = es.search(
    index="articles",
    size=0,
    aggs={
        "author_count": {
            "terms": {
                "field": "author",
                "size": 10
            }
        },
        "avg_views": {
            "avg": {
                "field": "views"
            }
        }
    }
)

print(f"作者分布: {result['aggregations']['author_count']['buckets']}")
print(f"平均浏览量: {result['aggregations']['avg_views']['value']}")
```

### 4.2 Java客户端示例

```java
// Maven依赖
// <dependency>
//     <groupId>co.elastic.clients</groupId>
//     <artifactId>elasticsearch-java</artifactId>
//     <version>9.3.1</version>
// </dependency>

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import co.elastic.clients.elasticsearch.core.search.Hit;
import co.elastic.clients.json.jackson.JacksonJsonpMapper;
import co.elastic.clients.transport.rest_client.RestClientTransport;
import org.apache.http.HttpHost;
import org.elasticsearch.client.RestClient;

import java.io.IOException;

public class ElasticsearchExample {
    
    public static void main(String[] args) throws IOException {
        RestClient restClient = RestClient.builder(
            HttpHost.create("http://localhost:9200")
        );
        
        ElasticsearchClient client = new ElasticsearchClient(
            new RestClientTransport(restClient, new JacksonJsonpMapper())
        );
        
        Article article = new Article();
        article.setTitle("Elasticsearch Java客户端教程");
        article.setContent("使用Java客户端操作Elasticsearch");
        article.setAuthor("王五");
        article.setViews(100);
        
        client.index(i -> i
            .index("articles")
            .id("1")
            .document(article)
        );
        
        SearchResponse<Article> search = client.search(s -> s
            .index("articles")
            .query(q -> q
                .match(m -> m
                    .field("content")
                    .query("Elasticsearch")
                )
            ),
            Article.class
        );
        
        for (Hit<Article> hit : search.hits().hits()) {
            Article a = hit.source();
            System.out.println("标题: " + a.getTitle());
            System.out.println("内容: " + a.getContent());
        }
        
        restClient.close();
    }
    
    static class Article {
        private String title;
        private String content;
        private String author;
        private int views;
        
        // getters and setters
        public String getTitle() { return title; }
        public void setTitle(String title) { this.title = title; }
        public String getContent() { return content; }
        public void setContent(String content) { this.content = content; }
        public String getAuthor() { return author; }
        public void setAuthor(String author) { this.author = author; }
        public int getViews() { return views; }
        public void setViews(int views) { this.views = views; }
    }
}
```

### 4.3 Node.js客户端示例

```javascript
// 安装：npm install @elastic/elasticsearch

const { Client } = require('@elastic/elasticsearch')

const client = new Client({
  node: 'http://localhost:9200',
  auth: {
    username: 'elastic',
    password: 'password'
  }
})

async function main() {
  // 创建索引
  const indexExists = await client.indices.exists({ index: 'articles' })
  if (!indexExists) {
    await client.indices.create({
      index: 'articles',
      mappings: {
        properties: {
          title: { type: 'text' },
          content: { type: 'text' },
          author: { type: 'keyword' },
          published_at: { type: 'date' },
          views: { type: 'integer' }
        }
      }
    })
  }

  // 索引文档
  await client.index({
    index: 'articles',
    id: '1',
    document: {
      title: 'Elasticsearch Node.js客户端教程',
      content: '使用Node.js客户端操作Elasticsearch',
      author: '赵六',
      published_at: new Date(),
      views: 100
    }
  })

  // 批量索引
  const body = []
  for (let i = 2; i <= 10; i++) {
    body.push({ index: { _index: 'articles', _id: i.toString() } })
    body.push({
      title: `文章${i}`,
      content: `这是第${i}篇文章`,
      author: i % 2 === 0 ? '张三' : '李四',
      published_at: new Date(),
      views: i * 10
    })
  }
  await client.bulk({ body })

  // 搜索
  const { hits } = await client.search({
    index: 'articles',
    query: {
      match: {
        content: 'Elasticsearch'
      }
    },
    size: 10
  })

  console.log('搜索结果:')
  hits.hits.forEach(hit => {
    console.log(`- ${hit._source.title}: ${hit._source.content}`)
  })

  // 聚合
  const result = await client.search({
    index: 'articles',
    size: 0,
    aggs: {
      author_count: {
        terms: {
          field: 'author',
          size: 10
        }
      },
      avg_views: {
        avg: {
          field: 'views'
        }
      }
    }
  })

  console.log('\n聚合结果:')
  console.log('作者分布:', result.aggregations.author_count.buckets)
  console.log('平均浏览量:', result.aggregations.avg_views.value)
}

main().catch(console.error)
```

---

## 五、学习路径

```
核心概念 → 数据操作 → 查询DSL → 映射 → 集群管理
```

### 5.1 核心概念

**学习内容**：
- 索引和文档
- 映射概念
- 集群架构

**实践项目**：搭建Elasticsearch环境

### 5.2 数据操作

**学习内容**：
- 文档CRUD
- 批量操作
- 索引管理

**实践项目**：实现数据索引

### 5.3 查询DSL

**学习内容**：
- 全文搜索
- 复合查询
- 聚合分析

**实践项目**：实现搜索功能

### 5.4 进阶学习

**学习内容**：
- 向量搜索（RAG应用）
- ⚠️ Elastic Agent Builder（9.3+）
- ⚠️ Elastic Workflows（9.3+技术预览）
- 性能优化

---

## 六、最佳实践

### 6.1 索引设计

- 合理设置分片数：一般每个分片10-50GB
- 使用别名管理索引
- 避免过度嵌套，使用扁平化设计
- 使用keyword类型进行精确匹配和聚合

### 6.2 查询优化

- 使用filter代替must进行过滤（不计算评分）
- 避免使用通配符开头的查询
- 使用routing提高查询效率
- 合理使用分页，避免深度分页

### 6.3 集群运维

- 监控集群健康状态
- 合理配置JVM堆内存（不超过31GB）
- 定期清理或归档旧数据
- 配置快照备份策略

---

## 七、学习资源

- [Elasticsearch官网](https://www.elastic.co/)
- [Elasticsearch官方文档](https://www.elastic.co/guide/)
- [Kibana](https://www.elastic.co/kibana)
- [Elasticsearch Python客户端](https://elasticsearch-py.readthedocs.io/)
- [Elasticsearch Java客户端](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/index.html)

---

## 八、更新日志

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v2.0 | 2026-04-29 | 添加详细工具使用方法、代码示例、Elasticsearch 9.3新特性 |
| v1.0 | 2026-04-28 | 初始版本 |

---

**维护者**：互联网开发科技树项目组

**最后更新**：2026-04-29

---

[← 上一篇](02-Redis缓存.md) | [返回目录](../README.md) | [下一篇 →](04-Hive大数据存储.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
