# CI/CD持续集成

> **自动化部署**

> **文档版本**：v1.0
> **更新时间**：2026-04-28
> **官方文档**：[GitHub Actions](https://github.com/features/actions)

CI/CD是自动化构建、测试、部署的流程，提高开发效率和代码质量。

---

## 一、是什么

CI/CD（持续集成/持续部署）是一种软件开发实践，通过自动化流程实现代码的构建、测试和部署。

### 应用场景

| 场景 | 说明 |
|------|------|
| 自动构建 | 代码提交自动构建 |
| 自动测试 | 自动运行测试用例 |
| 自动部署 | 自动部署到服务器 |
| 代码质量 | 自动代码检查 |

---

## 二、核心内容

### 2.1 CI/CD概念

| 概念 | 说明 |
|------|------|
| CI | 持续集成，自动构建和测试 |
| CD | 持续部署/交付，自动部署 |
| Pipeline | 流水线，定义构建流程 |
| Artifact | 构建产物 |

### 2.2 GitHub Actions

| 内容 | 说明 |
|------|------|
| Workflow | 工作流，定义在YAML文件中 |
| Job | 任务，包含多个步骤 |
| Step | 步骤，执行具体操作 |
| Action | 可复用的操作 |
| Event | 触发事件，如push、pull_request |

### 2.3 GitLab CI

| 内容 | 说明 |
|------|------|
| .gitlab-ci.yml | 配置文件 |
| Stages | 阶段定义 |
| Jobs | 任务定义 |
| Variables | 环境变量 |
| Runners | 执行器 |

### 2.4 Jenkins

| 内容 | 说明 |
|------|------|
| Pipeline | 流水线定义 |
| Job | 任务配置 |
| Plugin | 插件扩展 |
| Agent | 执行节点 |

### 2.5 流水线设计

| 阶段 | 说明 |
|------|------|
| 构建 | 编译、打包 |
| 测试 | 单元测试、集成测试 |
| 代码检查 | Lint、安全扫描 |
| 部署 | 部署到服务器 |
| 通知 | 构建结果通知 |

---

## 三、学习路径

```
CI/CD概念 → GitHub Actions → GitLab CI → Jenkins → 流水线设计 → 实战项目
```

### 3.1 CI/CD概念

**学习内容**：
- 持续集成概念
- 持续部署概念
- 流水线设计

**实践项目**：理解CI/CD流程

### 3.2 GitHub Actions

**学习内容**：
- Workflow配置
- Job和Step
- Action使用

**实践项目**：配置GitHub Actions

### 3.3 GitLab CI

**学习内容**：
- 配置文件语法
- Runner配置
- 变量和密钥

**实践项目**：配置GitLab CI

### 3.4 流水线设计

**学习内容**：
- 构建流程设计
- 测试集成
- 部署策略

**实践项目**：设计完整流水线

---

## 四、学习资源

- [GitHub Actions](https://github.com/features/actions)
- [GitLab CI](https://docs.gitlab.com/ee/ci/)
- [Jenkins](https://www.jenkins.io/)
- [CI/CD最佳实践](https://www.atlassian.com/continuous-delivery)


---

[← 上一篇](./05-Ansible自动化.md) | [返回目录](../README.md)

> 文档更新时间：2026-04-28
> 维护者：镜星人工智能科技团队
