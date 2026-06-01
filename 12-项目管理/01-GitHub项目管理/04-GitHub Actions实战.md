# GitHub Actions实战

> **GitHub Actions实战**：GitHub Actions配置、工作流编写和AI项目CI/CD

> **文档版本**：v1.1
> **更新时间**：2026-05-07

> **相关文档**：
> - GitHub官网设置详见：[GitHub实战指南](./01-GitHub实战指南.md)
> - GitHub项目协作详见：[GitHub项目协作](./05-GitHub项目协作.md)

---

## 一、基本概念

GitHub Actions是GitHub提供的CI/CD服务,可以自动化构建、测试、部署流程。

---

## 二、AI项目CI/CD工作流

### 2.1 测试工作流

```yaml
# .github/workflows/test.yml
name: AI Tests
on: [push, pull_request]

jobs:
  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pytest tests/

  prompt-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g promptfoo
      - run: promptfoo eval -c tests/prompt-config.yaml
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

### 2.2 部署工作流

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t my-ai-app .
      - name: Deploy
        run: docker push my-ai-app:latest
```

---

## 三、最佳实践

1. **Secret管理**: API Key等敏感信息使用GitHub Secrets
2. **缓存优化**: 使用缓存加速依赖安装
3. **并行执行**: 多个job并行执行
4. **条件触发**: 根据条件触发工作流


---

[← 上一篇](./03-GitHub分支管理.md) | [返回目录](../README.md) | [下一篇 →](./05-GitHub项目协作.md)

> 文档更新时间：2026-05-05
