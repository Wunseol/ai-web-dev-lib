# CI/CD基础

> **CI/CD基础**：自动化软件开发的核心实践

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[GitHub Actions](https://docs.github.com/actions)

CI/CD（持续集成/持续部署）是自动化软件开发流程的方法，实现代码的自动测试、构建和部署。

---

## 一、是什么

### 1.1 CI（持续集成）

持续集成是一种开发实践，开发者频繁地将代码集成到主分支，每次集成都通过自动化构建和测试来验证。

### 1.2 CD（持续部署/交付）

- **持续交付（Continuous Delivery）**：代码随时可以部署到生产环境
- **持续部署（Continuous Deployment）**：代码自动部署到生产环境

### 1.3 应用场景

| 场景     | 说明            |
| ------ | ------------- |
| 自动化测试  | 每次提交自动运行测试    |
| 自动化构建  | 自动构建应用包       |
| 自动化部署  | 自动部署到服务器      |
| 代码质量检查 | 自动运行Lint、安全扫描 |

---

## 二、CI/CD流程

### 2.1 基本流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  代码提交   │ ──▶ │  自动构建   │ ──▶ │  自动测试   │
└─────────────┘     └─────────────┘     └─────────────┘
                                              │
                    ┌─────────────────────────┘
                    ▼
              ┌─────────────┐     ┌─────────────┐
              │  代码检查   │ ──▶ │  自动部署   │
              └─────────────┘     └─────────────┘
```

### 2.2 流水线阶段

| 阶段      | 说明        | 工具                |
| ------- | --------- | ----------------- |
| Build   | 编译、打包     | Maven、npm、Docker  |
| Test    | 单元测试、集成测试 | Jest、pytest、JUnit |
| Analyze | 代码质量、安全扫描 | SonarQube、ESLint  |
| Deploy  | 部署到环境     | Kubernetes、Docker |

---

## 三、GitHub Actions

### 3.1 基本概念

| 概念       | 说明             |
| -------- | -------------- |
| Workflow | 工作流，定义在YAML文件中 |
| Job      | 任务，包含多个步骤      |
| Step     | 步骤，执行具体操作      |
| Action   | 可复用的操作单元       |
| Runner   | 执行任务的虚拟机       |

### 3.2 Workflow配置

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test

    - name: Build
      run: npm run build
```

### 3.3 常用触发器

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * *'  # 每天执行
  workflow_dispatch:      # 手动触发
  release:
    types: [published]
```

### 3.4 环境变量与密钥

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      NODE_ENV: production

    steps:
    - name: Deploy
      env:
        API_KEY: ${{ secrets.API_KEY }}
      run: |
        echo "Deploying with API key..."
```

### 3.5 矩阵构建

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [18, 20, 22]

    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node }}
    - run: npm test
```

---

## 四、GitLab CI

### 4.1 基本配置

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  image: node:20
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  image: node:20
  script:
    - npm ci
    - npm test

deploy:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Deploying..."
  only:
    - main
```

### 4.2 环境与变量

```yaml
variables:
  NODE_ENV: production

deploy_production:
  stage: deploy
  environment:
    name: production
    url: https://example.com
  script:
    - deploy-command
  only:
    - main
```

---

## 五、常用CI/CD场景

### 5.1 Node.js项目

```yaml
# .github/workflows/nodejs.yml
name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
    - uses: actions/checkout@v4

    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'

    - run: npm ci
    - run: npm run build --if-present
    - run: npm test
```

### 5.2 Python项目

```yaml
# .github/workflows/python.yml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']

    steps:
    - uses: actions/checkout@v4

    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v5
      with:
        python-version: ${{ matrix.python-version }}

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Lint with flake8
      run: |
        pip install flake8
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

    - name: Test with pytest
      run: |
        pip install pytest pytest-cov
        pytest --cov=src tests/
```

### 5.3 Docker构建

```yaml
# .github/workflows/docker.yml
name: Docker Build

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Login to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: user/app:latest
```

### 5.4 自动部署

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

    - name: Deploy to server
      uses: appleboy/ssh-action@v1.0.0
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /app
          git pull
          npm install
          npm run build
          pm2 restart app
```

---

## 六、代码质量检查

### 6.1 Lint检查

```yaml
lint:
  runs-on: ubuntu-latest
  steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: '20'
  - run: npm ci
  - run: npm run lint
```

### 6.2 测试覆盖率

```yaml
coverage:
  runs-on: ubuntu-latest
  steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
  - run: npm ci
  - run: npm test -- --coverage
  - uses: codecov/codecov-action@v3
    with:
      token: ${{ secrets.CODECOV_TOKEN }}
```

### 6.3 安全扫描

```yaml
security:
  runs-on: ubuntu-latest
  steps:
  - uses: actions/checkout@v4
  - name: Run Snyk
    uses: snyk/actions/node@master
    env:
      SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

---

## 七、最佳实践

### 7.1 Workflow设计原则

1. **保持简洁**：每个Job只做一件事
2. **并行执行**：独立任务并行运行
3. **缓存依赖**：加速构建过程
4. **使用矩阵**：多版本、多平台测试

### 7.2 安全建议

| 建议          | 说明              |
| ----------- | --------------- |
| 使用Secrets   | 敏感信息存储在Secrets中 |
| 限制权限        | 使用最小权限原则        |
| 审查第三方Action | 确保Action来源可信    |
| 扫描依赖漏洞      | 使用Dependabot等工具 |

### 7.3 性能优化

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Cache dependencies
      uses: actions/cache@v4
      with:
        path: ~/.npm
        key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
        restore-keys: |
          ${{ runner.os }}-node-

    - run: npm ci
```

---

## 八、常见问题

### 8.1 Workflow失败怎么办？

1. 查看错误日志
2. 本地复现问题
3. 修复后重新提交

### 8.2 如何调试Workflow？

```yaml
- name: Debug
  run: |
    echo "Environment variables:"
    env | sort
    echo "Current directory:"
    pwd
    ls -la
```

### 8.3 如何跳过CI？

```bash
# 提交信息中包含[skip ci]或[ci skip]
git commit -m "docs: update README [skip ci]"
```

---

## 九、学习建议

### 9.1 学习时长

| 基础情况      | 建议时长 |
| --------- | ---- |
| 有DevOps经验 | 2-3天 |
| 无DevOps经验 | 1周   |

### 9.2 学习重点

1. **必须掌握**：
   
   - CI/CD基本概念
   - GitHub Actions配置
   - 常用Workflow编写

2. **进阶内容**：
   
   - 自定义Action开发
   - 多环境部署
   - 安全与性能优化

---

## 十、学习资源

### 官方文档

- [GitHub Actions](https://docs.github.com/actions)
- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Jenkins](https://www.jenkins.io/doc/)

### Actions市场

- [GitHub Marketplace](https://github.com/marketplace?type=actions)

### 最佳实践

- [GitHub Actions最佳实践](https://docs.github.com/actions/learn-github-actions/best-practices-for-workflows)


---

[返回目录](../README.md) | [下一篇 →](./02-AI项目自动化部署.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
