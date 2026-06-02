# SGLang推理引擎

> **SGLang推理引擎**：结构化生成语言与高性能推理引擎，推理速度超越vLLM

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[SGLang GitHub](https://github.com/sgl-project/sglang)

---

## 一、SGLang是什么

### 1.1 定义
SGLang（Structured Generation Language）是一个面向大语言模型的高性能推理引擎与结构化生成语言。它通过RadixAttention等创新技术，在推理吞吐量上显著超越vLLM等主流框架，同时提供简洁的编程接口用于约束解码与结构化输出。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| RadixAttention | 基于基数树的KV Cache复用，自动识别前缀共享 |
| 连续批处理 | 动态调度请求，最大化GPU利用率 |
| 约束解码 | 支持正则表达式、JSON Schema等结构化输出约束 |
| 多模态支持 | 原生支持视觉语言模型（LLaVA/Qwen-VL等） |
| OpenAI兼容API | 提供与OpenAI API兼容的服务接口 |
| 多节点部署 | 支持张量并行与流水线并行的分布式推理 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 高并发推理 | 需要高吞吐量的在线推理服务 |
| 结构化输出 | 需要严格JSON/正则约束的生成任务 |
| 多轮对话 | KV Cache前缀复用显著加速多轮对话场景 |
| Agent工作流 | 复杂提示词模板的批量执行 |
| 模型评估 | 大规模基准测试的高效推理 |

---

## 二、核心概念

### 2.1 RadixAttention
RadixAttention是SGLang的核心创新。它使用基数树（Radix Tree）管理KV Cache，自动检测不同请求之间的前缀共享。当多个请求共享相同前缀（如系统提示词）时，只需计算一次KV Cache，后续请求直接复用：

```
请求1: [系统提示] + [用户问题A] → 共享前缀KV Cache
请求2: [系统提示] + [用户问题B] → 复用前缀，仅计算差异部分
请求3: [系统提示] + [用户问题C] → 复用前缀，仅计算差异部分
```

### 2.2 约束解码
SGLang支持在生成过程中施加结构化约束，确保输出符合指定格式：

```python
import sglang as sgl

@sgl.function
def extract_info(s, text):
    s += sgl.system("You are a helpful assistant.")
    s += sgl.user(text)
    s += sgl.assistant(
        sgl.gen("name", regex=r"[A-Z][a-z]+"),
        sgl.gen("age", regex=r"[0-9]+"),
    )

result = extract_info.run("My name is Alice and I am 25 years old.")
print(f"姓名: {result['name']}, 年龄: {result['age']}")
```

### 2.3 连续批处理
SGLang采用迭代级调度，在每个解码步骤动态调整批处理中的请求，新请求可随时加入，已完成请求即时移出，避免传统静态批处理的资源浪费。

---

## 三、技术对比

| 特性 | SGLang | vLLM | TensorRT-LLM | TGI |
|------|--------|------|---------------|-----|
| KV Cache复用 | RadixAttention（自动前缀共享） | Automatic Prefix Caching | PagedAttention | 无 |
| 约束解码 | 正则/JSON Schema | 有限支持 | 有限支持 | 有限支持 |
| 吞吐量 | 最高 | 高 | 高 | 中 |
| 多模态 | 原生支持 | 支持 | 有限 | 有限 |
| 部署便捷性 | 一行命令启动 | 较便捷 | 配置复杂 | 较便捷 |
| 开源协议 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 |

---

## 四、快速上手

### 4.1 安装
```bash
pip install sglang[all]
pip install flashinfer -i https://flashinfer.ai/whl/cu121/torch2.4/
```

### 4.2 启动推理服务
```bash
python -m sglang.launch_server \
    --model-path Qwen/Qwen2.5-72B-Instruct \
    --tp 4 \
    --mem-fraction-static 0.88 \
    --chunked-prefill-size 8192 \
    --host 0.0.0.0 \
    --port 8000
```

### 4.3 基础使用
```python
import openai

client = openai.Client(base_url="http://localhost:8000/v1", api_key="none")

response = client.chat.completions.create(
    model="default",
    messages=[
        {"role": "system", "content": "你是一个有帮助的助手。"},
        {"role": "user", "content": "解释RadixAttention的原理"}
    ],
    max_tokens=512,
    temperature=0.7
)
print(response.choices[0].message.content)
```

### 4.4 结构化输出
```python
response = client.chat.completions.create(
    model="default",
    messages=[{"role": "user", "content": "生成一个用户档案"}],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "user_profile",
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "age": {"type": "integer"},
                    "skills": {"type": "array", "items": {"type": "string"}}
                },
                "required": ["name", "age", "skills"]
            }
        }
    }
)
print(response.choices[0].message.content)
```

---

## 五、最佳实践

1. **前缀复用优化**：将系统提示词置于请求前缀，最大化RadixAttention的KV Cache复用效果
2. **chunked prefill**：启用`--chunked-prefill-size`参数，避免长序列prefill阻塞短序列解码
3. **显存规划**：合理设置`--mem-fraction-static`，为KV Cache预留足够显存
4. **张量并行**：大模型（70B+）使用`--tp`参数进行张量并行，平衡延迟与吞吐
5. **约束解码**：对需要严格格式输出的场景使用JSON Schema约束，避免后处理解析失败
6. **监控调优**：通过`/health`和`/stats`端点监控GPU利用率和请求队列，动态调整并发参数

---

## 六、学习资源

- [SGLang GitHub仓库](https://github.com/sgl-project/sglang)
- [SGLang论文：SGLang: Efficient Execution of Structured Language Model Programs](https://arxiv.org/abs/2312.07104)
- [RadixAttention技术详解](https://lmsys.org/blog/2024-01-17-sglang/)
- [SGLang性能基准测试](https://github.com/sgl-project/sglang/tree/main/benchmark)
- [vLLM vs SGLang对比分析](https://blog.vllm.ai/)

---

[← 上一篇](06-世界模型与MoE架构.md) | [返回目录](../README.md)
