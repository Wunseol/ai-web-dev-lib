# API成本优化实战

> **API成本优化实战**：大模型API成本分析、优化策略与成本监控

> **官方文档**：[LiteLLM](https://docs.litellm.ai) · [OpenAI Usage](https://platform.openai.com/usage) · [Anthropic Console](https://console.anthropic.com/)
> **GitHub**：[BerriAI/litellm](https://github.com/BerriAI/litellm)
> **最新版本**：LiteLLM v1.83.0
> **文档版本**：v1.0
> **更新时间**：2026-05-06

⚠️ **版本变更警告**：
- LiteLLM 更新频繁，API 可能有细微变化
- 各模型定价可能随时调整，请以官方定价页面为准
- Token 计算方式在不同模型间有差异
- 缓存策略需要根据业务场景调整

📌 **版本要求**：
- Python >= 3.8
- litellm >= 1.50.0（推荐 1.83.0+）
- openai >= 1.0.0
- redis >= 4.0.0（如使用缓存）

---

## 一、成本构成分析

### 1.1 API调用成本

| 模型 | 输入价格(/1M Token) | 输出价格(/1M Token) | 适用场景 |
|------|---------------------|---------------------|----------|
| GPT-4o | $2.50 | $10.00 | 复杂推理 |
| GPT-4o-mini | $0.15 | $0.60 | 日常对话 |
| Claude 3.5 Sonnet | $3.00 | $15.00 | 长文本分析 |
| Claude 3.5 Haiku | $0.80 | $4.00 | 快速响应 |
| Qwen-Max | ¥4.00 | ¥12.00 | 中文场景 |
| Qwen-Plus | ¥0.80 | ¥2.00 | 通用场景 |
| DeepSeek-V3 | ¥1.00 | ¥2.00 | 性价比高 |

### 1.2 成本计算

```python
def calculate_cost(input_tokens, output_tokens, model_pricing):
    input_cost = (input_tokens / 1_000_000) * model_pricing["input"]
    output_cost = (output_tokens / 1_000_000) * model_pricing["output"]
    return input_cost + output_cost

pricing = {
    "gpt-4o-mini": {"input": 0.15, "output": 0.60},
    "gpt-4o": {"input": 2.50, "output": 10.00},
    "claude-3.5-haiku": {"input": 0.80, "output": 4.00},
}

daily_cost = calculate_cost(500_000, 100_000, pricing["gpt-4o-mini"])
print(f"日成本: ${daily_cost:.2f}")
```

---

## 二、优化策略

### 2.1 模型路由

```python
from litellm import completion
import re

class ModelRouter:
    def __init__(self):
        self.routing_rules = [
            {"pattern": r"(代码|编程|debug)", "model": "gpt-4o"},
            {"pattern": r"(翻译|总结|简单问答)", "model": "gpt-4o-mini"},
            {"pattern": r"(长文|文档|报告)", "model": "claude-3.5-sonnet"},
        ]
        self.default_model = "gpt-4o-mini"

    def route(self, user_input):
        for rule in self.routing_rules:
            if re.search(rule["pattern"], user_input):
                return rule["model"]
        return self.default_model

    def chat(self, user_input, **kwargs):
        model = self.route(user_input)
        response = completion(
            model=model,
            messages=[{"role": "user", "content": user_input}],
            **kwargs
        )
        return response

router = ModelRouter()
```

### 2.2 Prompt压缩

```python
class PromptCompressor:
    def __init__(self):
        self.removal_patterns = [
            r"请详细说明", r"请尽可能详细地", r"请全面地",
            r"请一步一步地", r"请仔细地",
        ]

    def compress(self, prompt):
        compressed = prompt
        for pattern in self.removal_patterns:
            compressed = re.sub(pattern, "", compressed)
        compressed = re.sub(r'\s+', ' ', compressed).strip()
        return compressed

    def estimate_savings(self, original, compressed, tokenizer):
        original_tokens = len(tokenizer.encode(original))
        compressed_tokens = len(tokenizer.encode(compressed))
        savings = (1 - compressed_tokens / original_tokens) * 100
        return {
            "original_tokens": original_tokens,
            "compressed_tokens": compressed_tokens,
            "savings_percent": round(savings, 1)
        }
```

### 2.3 语义缓存

```python
import hashlib
import json
import redis

class SemanticCache:
    def __init__(self, redis_url="redis://localhost:6379", ttl=3600, similarity_threshold=0.95):
        self.redis = redis.from_url(redis_url)
        self.ttl = ttl
        self.similarity_threshold = similarity_threshold

    def get(self, prompt):
        cache_key = self._generate_key(prompt)
        cached = self.redis.get(cache_key)
        if cached:
            return json.loads(cached)
        return None

    def set(self, prompt, response):
        cache_key = self._generate_key(prompt)
        self.redis.setex(cache_key, self.ttl, json.dumps(response))

    def _generate_key(self, prompt):
        normalized = prompt.lower().strip()
        return f"llm_cache:{hashlib.md5(normalized.encode()).hexdigest()}"

cache = SemanticCache()

def cached_chat(prompt, **kwargs):
    cached = cache.get(prompt)
    if cached:
        return cached

    response = completion(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        **kwargs
    )

    cache.set(prompt, response.json())
    return response
```

### 2.4 批量请求

```python
import asyncio
from litellm import acompletion

async def batch_chat(prompts, model="gpt-4o-mini", concurrency=10):
    semaphore = asyncio.Semaphore(concurrency)

    async def process_one(prompt):
        async with semaphore:
            response = await acompletion(
                model=model,
                messages=[{"role": "user", "content": prompt}]
            )
            return response

    tasks = [process_one(prompt) for prompt in prompts]
    results = await asyncio.gather(*tasks)
    return results

async def main():
    prompts = ["什么是AI？", "什么是机器学习？", "什么是深度学习？"]
    results = await batch_chat(prompts)
    for r in results:
        print(r.choices[0].message.content[:50])

asyncio.run(main())
```

---

## 三、成本监控

### 3.1 用量追踪

```python
import time
import json
from datetime import datetime, timedelta
from collections import defaultdict

class CostTracker:
    def __init__(self, pricing_config=None):
        self.pricing = pricing_config or {
            "gpt-4o-mini": {"input": 0.15 / 1_000_000, "output": 0.60 / 1_000_000},
            "gpt-4o": {"input": 2.50 / 1_000_000, "output": 10.00 / 1_000_000},
        }
        self.usage_log = []

    def log_usage(self, model, input_tokens, output_tokens):
        cost = (
            input_tokens * self.pricing.get(model, {}).get("input", 0) +
            output_tokens * self.pricing.get(model, {}).get("output", 0)
        )
        self.usage_log.append({
            "timestamp": datetime.now().isoformat(),
            "model": model,
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
            "cost": cost
        })

    def get_daily_summary(self, date=None):
        target_date = date or datetime.now().strftime("%Y-%m-%d")
        daily = [log for log in self.usage_log if log["timestamp"].startswith(target_date)]

        summary = defaultdict(lambda: {"calls": 0, "input_tokens": 0, "output_tokens": 0, "cost": 0})
        for log in daily:
            model = log["model"]
            summary[model]["calls"] += 1
            summary[model]["input_tokens"] += log["input_tokens"]
            summary[model]["output_tokens"] += log["output_tokens"]
            summary[model]["cost"] += log["cost"]

        return dict(summary)

    def get_cost_alert(self, daily_budget=10.0):
        today_summary = self.get_daily_summary()
        total_cost = sum(s["cost"] for s in today_summary.values())
        if total_cost > daily_budget * 0.8:
            return {
                "level": "warning" if total_cost < daily_budget else "critical",
                "current_cost": round(total_cost, 4),
                "budget": daily_budget,
                "usage_percent": round(total_cost / daily_budget * 100, 1)
            }
        return None

tracker = CostTracker()
```

### 3.2 LiteLLM代理

```python
# litellm_config.yaml
model_list:
  - model_name: gpt-4o-mini
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY

general_settings:
  max_budget: 100
  budget_duration: 30d

router_settings:
  routing_strategy: cost-based-routing
```

```bash
litellm --config litellm_config.yaml --port 4000
```

---

## 四、优化效果评估

### 4.1 优化前后对比

| 优化措施 | 成本降低 | 延迟影响 | 实施难度 |
|----------|----------|----------|----------|
| 模型路由 | 40-60% | 无 | 低 |
| Prompt压缩 | 20-30% | 无 | 低 |
| 语义缓存 | 30-50% | 降低 | 中 |
| 批量请求 | 10-20% | 无 | 低 |
| 模型降级 | 50-80% | 可能增加 | 低 |

---

## 五、学习资源

- [LiteLLM文档](https://docs.litellm.ai/)
- [OpenAI定价](https://openai.com/pricing)
- [Anthropic定价](https://www.anthropic.com/pricing)
- [成本优化最佳实践](https://platform.openai.com/docs/guides/production-best-practices)

---

> **详细学习请参考**: [成本控制](./01-成本控制.md) · [API性能优化](./04-API性能优化.md)


---

[← 上一篇](./01-成本控制.md) | [返回目录](../README.md) | [下一篇 →](./03-GPU资源管理.md)

> 文档更新时间：2026-05-06
> 维护者：镜星人工智能科技团队
