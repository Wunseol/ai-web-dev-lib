# GraphRAG详解

> **GraphRAG详解**：微软知识图谱RAG技术

> **官方文档**：[GraphRAG Docs](https://microsoft.github.io/graphrag/)
> **GitHub**：[microsoft/graphrag](https://github.com/microsoft/graphrag)
> **最新版本**：v3.0.9
> **GitHub Stars**：持续增长
> **文档版本**：v1.1
> **更新时间**：2026-05-03

⚠️ **版本变更警告**：GraphRAG v3.0.0是重大版本更新，采用Monorepo结构重构。API有较大变化，请以[官方文档](https://microsoft.github.io/graphrag/)为准。

📌 **版本要求**：

- Python >= 3.10
- graphrag >= 3.0

---

## 一、是什么

GraphRAG是微软开源的知识图谱RAG技术，将知识图谱与检索增强生成相结合，通过构建知识图谱来提升检索效果和推理能力。

**核心定位**：基于知识图谱的RAG解决方案，支持复杂推理。

**GitHub**：https://github.com/microsoft/graphrag

**特点**：

- 知识图谱构建
- 社区检测
- 层次化摘要
- 支持复杂推理

---

## 二、核心特点

### 2.1 知识图谱构建

| 特点   | 说明         |
| ---- | ---------- |
| 实体识别 | 自动识别文档中的实体 |
| 关系抽取 | 自动抽取实体间关系  |
| 图谱构建 | 构建结构化知识图谱  |
| 图谱存储 | 支持多种图谱存储方式 |

### 2.2 社区检测

| 功能   | 说明           |
| ---- | ------------ |
| 社区发现 | 自动发现知识图谱中的社区 |
| 层次聚类 | 构建层次化的社区结构   |
| 社区摘要 | 为每个社区生成摘要    |
| 全局理解 | 通过社区理解全局知识   |

### 2.3 核心功能

| 功能   | 说明        |
| ---- | --------- |
| 文档处理 | 处理非结构化文档  |
| 图谱索引 | 构建图谱索引    |
| 全局检索 | 基于社区的全局检索 |
| 局部检索 | 基于实体的局部检索 |
| 混合检索 | 结合全局和局部检索 |

---

## 三、安装使用

### 3.1 安装

**pip安装**：

```bash
pip install graphrag
```

### 3.2 初始化项目

```bash
# 创建项目目录
mkdir my-graphrag-project
cd my-graphrag-project

# 初始化
graphrag init

# 目录结构
# ./input/      - 输入文档
# ./output/     - 输出结果
# ./settings.yaml - 配置文件
```

### 3.3 配置

**settings.yaml**：

```yaml
llm:
  api_key: "your_api_key"
  model: "gpt-4"

embedding:
  api_key: "your_api_key"
  model: "text-embedding-3-small"

input:
  file_type: txt
  base_dir: "./input"

output:
  base_dir: "./output"
```

### 3.4 构建索引

```bash
# 放置文档到input目录
cp your_documents/*.txt ./input/

# 构建索引
graphrag index

# 索引结果保存在output目录
```

### 3.5 查询

**全局查询**：

```bash
graphrag query --method global --query "文档的主要主题是什么？"
```

**局部查询**：

```bash
graphrag query --method local --query "关于AI的具体内容有哪些？"
```

**Python API**：

```python
from graphrag.query import query

# 全局查询
result = query(
    method="global",
    query="文档的主要主题是什么？",
    index_path="./output"
)

# 局部查询
result = query(
    method="local",
    query="关于AI的具体内容有哪些？",
    index_path="./output"
)
```

---

## 四、应用场景

### 4.1 企业知识管理

| 场景    | 使用方式       |
| ----- | ---------- |
| 企业知识库 | 构建企业级知识图谱  |
| 文档分析  | 分析和理解大量文档  |
| 知识发现  | 发现文档中的隐含关系 |

### 4.2 研究分析

| 场景   | 使用方式     |
| ---- | -------- |
| 学术研究 | 分析学术文献   |
| 行业研究 | 构建行业知识图谱 |
| 竞品分析 | 分析竞品关系   |

### 4.3 智能问答

| 场景   | 使用方式     |
| ---- | -------- |
| 全局问答 | 回答宏观问题   |
| 局部问答 | 回答具体问题   |
| 推理问答 | 基于图谱推理回答 |

---

## 五、高级功能

### 5.1 社区检测

GraphRAG自动对知识图谱进行社区检测，将相关实体聚类到社区中。

```python
# 查看社区信息
from graphrag.index import read_index

index = read_index("./output")
communities = index.get_communities()
for community in communities:
    print(f"社区: {community.title}")
    print(f"摘要: {community.summary}")
```

### 5.2 层次化摘要

每个社区都有层次化的摘要，支持不同粒度的查询。

```python
# 获取不同层次的摘要
summaries = index.get_community_summaries(level=0)  # 最细粒度
summaries = index.get_community_summaries(level=1)  # 中等粒度
summaries = index.get_community_summaries(level=2)  # 最粗粒度
```

### 5.3 自定义实体类型

```yaml
# settings.yaml
entity_extraction:
  entity_types:
    - "Person"
    - "Organization"
    - "Location"
    - "Concept"
    - "Event"
```

---

## 六、与其他框架对比

| 对比项  | GraphRAG | LightRAG | LangChain RAG |
| ---- | -------- | -------- | ------------- |
| 知识图谱 | 核心功能     | 支持       | 需插件           |
| 全局理解 | 强        | 中        | 弱             |
| 复杂推理 | 强        | 中        | 中             |
| 易用性  | 中        | 高        | 中             |
| 资源消耗 | 高        | 低        | 中             |

---

## 七、最佳实践

### 7.1 文档准备

1. **文档质量**：确保文档内容清晰、结构完整
2. **文档格式**：支持txt、csv、json等格式
3. **文档分块**：合理分块提高处理效率
4. **文档去重**：避免重复内容影响效果

### 7.2 配置优化

1. **模型选择**：根据任务选择合适的LLM
2. **实体类型**：定义领域相关的实体类型
3. **社区参数**：调整社区检测参数
4. **并行处理**：启用并行处理加速构建

### 7.3 查询优化

1. **查询类型**：根据问题类型选择全局或局部查询
2. **查询优化**：优化查询语句提高效果
3. **上下文控制**：控制返回的上下文大小

---

## 八、学习内容与深度

| 深度  | 学习内容           | 学习要点              | 验收标准            |
| --- | -------------- | ----------------- | --------------- |
| 了解  | GraphRAG是什么    | 知识图谱RAG、核心功能、应用场景 | 能说出GraphRAG核心功能 |
| 掌握  | 使用GraphRAG构建应用 | 索引构建、查询、社区检测      | 能独立构建GraphRAG应用 |
| 精通  | 优化和扩展GraphRAG  | 配置优化、自定义实体、效果优化   | 能优化和扩展GraphRAG  |

---

## 九、学习资源

- [GraphRAG GitHub](https://github.com/microsoft/graphrag)
- [GraphRAG文档](https://microsoft.github.io/graphrag/)
- [微软研究博客](https://www.microsoft.com/en-us/research/blog/)
- [知识图谱教程](https://github.com/jbarrasa/goingmeta)

---

[← 上一篇](01-LightRAG详解.md) | [返回目录](../README.md) | [下一篇 →](03-Contextual Retrieval详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
