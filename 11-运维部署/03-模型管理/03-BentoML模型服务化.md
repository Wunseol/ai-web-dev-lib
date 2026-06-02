# BentoML模型服务化

> **BentoML模型服务化**：AI模型服务化框架，多框架支持，2025年AI模型部署标准之一

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[BentoML](https://bentoml.com/)

---

## 一、BentoML是什么

### 1.1 定义
BentoML 是一个开源的 AI 模型服务化框架，提供从模型保存、服务构建到容器化部署的全流程支持，兼容 PyTorch、TensorFlow、Hugging Face 等主流框架，是 AI 模型生产化部署的标准化方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 多框架支持 | PyTorch、TF、ONNX、HuggingFace 等无缝集成 |
| 自动容器化 | 一键生成 Docker 镜像，简化部署流程 |
| 模型商店 | 内置模型版本管理与注册中心 |
| 推理优化 | 动态批处理、多模型编排、自适应调度 |
| 云原生 | 支持 Kubernetes 部署与 BentoCloud 托管 |
| Python 原生 | 纯 Python API，学习成本低 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 模型 API 服务 | 将训练好的模型快速暴露为 REST/gRPC API |
| 多模型编排 | 多个模型串联/并联组成推理管线 |
| 边缘部署 | 轻量化容器部署到边缘节点 |
| A/B 测试 | 多版本模型并行服务与流量切分 |
| 批量推理 | 高吞吐的离线批量预测任务 |

---

## 二、核心概念

### 2.1 Bento（便当）
Bento 是 BentoML 的核心部署单元，包含模型、服务代码、依赖配置和运行环境的完整打包。

### 2.2 Service
Service 是模型服务的定义，包含推理逻辑、API 接口和资源需求。

### 2.3 Model Store
模型注册中心，管理模型版本、元数据和标签，支持模型的生命周期管理。

### 2.4 Runner
推理运行器，负责模型加载、批处理调度和资源管理，支持多 Worker 并行。

---

## 三、技术对比

| 对比维度 | BentoML | TorchServe | TF Serving | Triton |
|----------|---------|------------|------------|--------|
| 框架支持 | 多框架 | PyTorch | TensorFlow | 多框架 |
| 部署方式 | 容器/云 | 容器 | 容器 | 容器 |
| API 类型 | REST/gRPC | REST/gRPC | REST/gRPC | REST/gRPC |
| 动态批处理 | ✅ | ✅ | ✅ | ✅ |
| 模型版本管理 | ✅ | ✅ | ✅ | ✅ |
| 多模型编排 | ✅ | ❌ | ❌ | 有限 |
| Python 原生 | ✅ | ❌ | ❌ | ❌ |
| 云托管 | BentoCloud | AWS | GCP | NVIDIA |
| 学习曲线 | 低 | 中 | 中 | 高 |

---

## 四、快速上手

### 4.1 安装

```bash
pip install bentoml
```

### 4.2 保存模型

```python
import bentoml
from transformers import pipeline

classifier = pipeline("sentiment-analysis")
bentoml.transformers.save_model("sentiment", classifier)
```

### 4.3 创建 Service

```python
import bentoml

@bentoml.service(
    resources={"gpu": 1, "memory": "4Gi"},
    traffic={"timeout": 30},
)
class SentimentService:
    def __init__(self):
        self.classifier = bentoml.transformers.get("sentiment:latest").load_model()

    @bentoml.api
    def predict(self, text: str) -> dict:
        result = self.classifier(text)
        return {"label": result[0]["label"], "score": result[0]["score"]}

    @bentoml.api(batch=True, max_batch_size=32)
    def predict_batch(self, texts: list[str]) -> list[dict]:
        results = self.classifier(texts)
        return [{"label": r["label"], "score": r["score"]} for r in results]
```

### 4.4 容器化部署

```bash
bentoml build
bentoml containerize sentiment-service:latest
docker run -p 3000:3000 sentiment-service:latest
```

### 4.5 BentoCloud 部署

```bash
bentoml deploy sentiment-service:latest --cloud
```

---

## 五、最佳实践

1. **模型版本管理**：使用语义化版本号，保留生产版本标签，便于回滚
2. **动态批处理**：对高并发场景启用批处理，设置合理的 max_batch_size 和等待时间
3. **资源隔离**：为不同模型设置独立的 GPU/CPU 资源配额，避免资源争抢
4. **健康检查**：配置 readiness/liveness 探针，确保服务可用性
5. **监控告警**：集成 Prometheus 指标采集，监控推理延迟和吞吐量
6. **渐进式发布**：使用 BentoCloud 的流量切分功能进行灰度发布
7. **依赖锁定**：在 bentofile.yaml 中明确依赖版本，确保构建可复现

---

## 六、学习资源

- [BentoML 官方文档](https://docs.bentoml.com/)
- [BentoML GitHub](https://github.com/bentoml/BentoML)
- [BentoCloud](https://cloud.bentoml.com/)
- [BentoML 示例仓库](https://github.com/bentoml/BentoML/tree/main/examples)
- [BentoML 博客](https://bentoml.com/blog)

---

[← 上一篇](02-模型版本管理.md) | [返回目录](../README.md)
