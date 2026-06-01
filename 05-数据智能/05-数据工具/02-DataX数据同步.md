# DataX数据同步

> **DataX数据同步**：阿里巴巴开源离线数据同步工具

> **文档版本**：v1.0
> **更新时间**：2026-05-03

> **项目状态**：低活跃度维护（最近更新较少，建议关注DataX Web替代方案）
> **GitHub**：[alibaba/DataX](https://github.com/alibaba/DataX)
> **官方文档**：[DataX Wiki](https://github.com/alibaba/DataX/wiki)

---

## 一、是什么

DataX是阿里巴巴开源的离线数据同步工具，用于在异构数据源之间进行高效的数据同步。支持MySQL、Oracle、HDFS、Hive等多种数据源。

### 应用场景

| 场景   | 说明         |
| ---- | ---------- |
| 数据迁移 | 数据库之间的数据迁移 |
| 数据仓库 | 数据同步到数据仓库  |
| 数据备份 | 定期数据备份     |
| 数据集成 | 多源数据集成     |

---

## 二、核心概念

### 2.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                        DataX 架构                            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Reader    │  │   Channel   │  │   Writer    │          │
│  │  (数据读取)  │  │  (数据通道)  │  │  (数据写入)  │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   Framework                          │    │
│  │  任务调度、容错处理、流量控制、数据统计               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件

| 组件        | 说明                      |
| --------- | ----------------------- |
| Reader    | 数据读取插件，从源端读取数据          |
| Writer    | 数据写入插件，向目标端写入数据         |
| Channel   | 数据通道，Reader和Writer之间的缓冲 |
| Framework | 框架，负责调度、容错、统计           |

### 2.3 支持的数据源

| 类型     | 支持的数据源                             |
| ------ | ---------------------------------- |
| 关系型数据库 | MySQL、Oracle、SQL Server、PostgreSQL |
| 大数据系统  | HDFS、Hive、HBase                    |
| NoSQL  | MongoDB、Redis                      |
| 文件     | CSV、TXT、Excel                      |
| 云存储    | OSS、S3                             |

---

## 三、安装部署

### 3.1 下载安装

```bash
wget https://datax-opensource.oss-cn-hangzhou.aliyuncs.com/202303/datax.tar.gz
tar -zxvf datax.tar.gz
cd datax
```

### 3.2 环境要求

- JDK 1.8+
- Python 2.7+ 或 Python 3.x

### 3.3 验证安装

```bash
cd datax
python bin/datax.py job/job.json
```

---

## 四、配置文件

### 4.1 配置结构

```json
{
  "job": {
    "content": [
      {
        "reader": {
          "name": "mysqlreader",
          "parameter": {
            "username": "root",
            "password": "password",
            "column": ["id", "name", "age"],
            "connection": [
              {
                "table": ["user"],
                "jdbcUrl": ["jdbc:mysql://localhost:3306/mydb"]
              }
            ]
          }
        },
        "writer": {
          "name": "mysqlwriter",
          "parameter": {
            "username": "root",
            "password": "password",
            "column": ["id", "name", "age"],
            "connection": [
              {
                "table": ["user_copy"],
                "jdbcUrl": "jdbc:mysql://localhost:3306/mydb"
              }
            ]
          }
        }
      }
    ],
    "setting": {
      "speed": {
        "channel": 3,
        "byte": 1048576
      },
      "errorLimit": {
        "record": 0,
        "percentage": 0.02
      }
    }
  }
}
```

### 4.2 MySQL Reader配置

```json
{
  "reader": {
    "name": "mysqlreader",
    "parameter": {
      "username": "root",
      "password": "password",
      "column": ["*"],
      "splitPk": "id",
      "where": "created_at > '2024-01-01'",
      "connection": [
        {
          "table": ["orders"],
          "jdbcUrl": ["jdbc:mysql://localhost:3306/mydb"]
        }
      ]
    }
  }
}
```

### 4.3 MySQL Writer配置

```json
{
  "writer": {
    "name": "mysqlwriter",
    "parameter": {
      "username": "root",
      "password": "password",
      "column": ["id", "name", "amount", "created_at"],
      "preSql": ["truncate table orders_backup"],
      "postSql": ["update orders_backup set sync_time = now()"],
      "connection": [
        {
          "table": ["orders_backup"],
          "jdbcUrl": "jdbc:mysql://localhost:3306/mydb"
        }
      ]
    }
  }
}
```

### 4.4 HDFS Reader配置

```json
{
  "reader": {
    "name": "hdfsreader",
    "parameter": {
      "path": "/user/hive/warehouse/mytable",
      "defaultFS": "hdfs://localhost:9000",
      "column": [
        {"index": 0, "type": "long"},
        {"index": 1, "type": "string"},
        {"index": 2, "type": "double"}
      ],
      "fileType": "text",
      "fieldDelimiter": ",",
      "encoding": "UTF-8"
    }
  }
}
```

### 4.5 CSV Writer配置

```json
{
  "writer": {
    "name": "txtfilewriter",
    "parameter": {
      "path": "/data/export",
      "fileName": "export_data",
      "writeMode": "truncate",
      "fieldDelimiter": ",",
      "encoding": "UTF-8"
    }
  }
}
```

---

## 五、执行任务

### 5.1 命令行执行

```bash
python bin/datax.py job/mysql_to_mysql.json
```

### 5.2 指定参数执行

```bash
python bin/datax.py job/mysql_to_mysql.json \
  -p "-Dreader.password=xxx -Dwriter.password=xxx"
```

### 5.3 执行结果

```
任务启动时刻                    : 2024-01-01 10:00:00
任务结束时刻                    : 2024-01-01 10:05:00
任务总计耗时                    : 300s
任务平均流量                    : 10.00MB/s
记录写入速度                    : 10000rec/s
读出记录总数                    : 300000
读写失败总数                    : 0
```

---

## 六、性能优化

### 6.1 并发配置

```json
{
  "setting": {
    "speed": {
      "channel": 5,
      "byte": 10485760,
      "record": 10000
    }
  }
}
```

| 参数      | 说明     |
| ------- | ------ |
| channel | 并发通道数  |
| byte    | 字节流速限制 |
| record  | 记录流速限制 |

### 6.2 内存配置

```bash
python bin/datax.py job/job.json -j "-Xms4g -Xmx4g"
```

### 6.3 切分策略

```json
{
  "reader": {
    "parameter": {
      "splitPk": "id",
      "where": "id > 0"
    }
  }
}
```

---

## 七、容错处理

### 7.1 错误限制

```json
{
  "setting": {
    "errorLimit": {
      "record": 100,
      "percentage": 0.01
    }
  }
}
```

### 7.2 重试机制

```json
{
  "setting": {
    "speed": {
      "retry": 3,
      "retryInterval": 1000
    }
  }
}
```

### 7.3 数据校验

```json
{
  "setting": {
    "check": {
      "enable": true,
      "type": "md5"
    }
  }
}
```

---

## 八、实战案例

### 8.1 MySQL到Hive同步

```json
{
  "job": {
    "content": [
      {
        "reader": {
          "name": "mysqlreader",
          "parameter": {
            "username": "root",
            "password": "password",
            "column": ["*"],
            "splitPk": "id",
            "connection": [
              {
                "table": ["orders"],
                "jdbcUrl": ["jdbc:mysql://localhost:3306/mydb"]
              }
            ]
          }
        },
        "writer": {
          "name": "hdfswriter",
          "parameter": {
            "defaultFS": "hdfs://localhost:9000",
            "fileType": "text",
            "path": "/user/hive/warehouse/orders",
            "fileName": "orders",
            "column": [
              {"name": "id", "type": "BIGINT"},
              {"name": "order_no", "type": "STRING"},
              {"name": "amount", "type": "DOUBLE"},
              {"name": "created_at", "type": "STRING"}
            ],
            "writeMode": "append",
            "fieldDelimiter": "\t",
            "compress": "gzip"
          }
        }
      }
    ],
    "setting": {
      "speed": {
        "channel": 5
      }
    }
  }
}
```

### 8.2 定时同步脚本

```bash
#!/bin/bash

DATE=$(date +%Y%m%d)
LOG_FILE="/var/log/datax/sync_${DATE}.log"

echo "开始同步: $(date)" >> ${LOG_FILE}

python /opt/datax/bin/datax.py \
  /opt/datax/job/mysql_to_hive.json \
  -p "-Ddate=${DATE}" \
  >> ${LOG_FILE} 2>&1

if [ $? -eq 0 ]; then
  echo "同步成功: $(date)" >> ${LOG_FILE}
else
  echo "同步失败: $(date)" >> ${LOG_FILE}
  exit 1
fi
```

### 8.3 Crontab定时任务

```bash
0 2 * * * /opt/scripts/datax_sync.sh
```

---

## 九、常见问题

### 9.1 编码问题

```json
{
  "parameter": {
    "encoding": "UTF-8"
  }
}
```

### 9.2 字段类型转换

```json
{
  "column": [
    {"index": 0, "type": "long"},
    {"index": 1, "type": "string"},
    {"index": 2, "type": "double", "format": "yyyy-MM-dd HH:mm:ss"}
  ]
}
```

### 9.3 空值处理

```json
{
  "parameter": {
    "nullFormat": "\\N"
  }
}
```

---

## 十、学习资源

- [DataX GitHub](https://github.com/alibaba/DataX)
- [DataX Wiki](https://github.com/alibaba/DataX/wiki)
- [DataX插件开发指南](https://github.com/alibaba/DataX/blob/master/dataxPluginDev.md)
- [DataX性能调优](https://github.com/alibaba/DataX/wiki/DataX性能调优)

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[← 上一篇](01-Grafana监控平台.md) | [返回目录](../README.md)