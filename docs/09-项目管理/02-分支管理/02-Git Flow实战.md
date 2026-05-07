# Git Flow实战

> **Git Flow实战**: Git Flow工作流的实践指南,包括分支创建、合并、冲突解决

> **文档版本**: v1.0
> **更新时间**: 2026-05-05

---

## 一、Git Flow工作流概述

```
main ──────────────────────────────────────────
  │                                    │
  └── develop ─────────────────────────┤
       │     │     │                    │
       └── feature/xxx ──┘              │
                                  └── release/1.0 ──┘
```

**核心分支**:
- `main`: 生产分支,只接受merge
- `develop`: 开发分支,日常开发基础
- `feature/*`: 功能分支,开发新功能
- `release/*`: 发布分支,准备发布
- `hotfix/*`: 热修复分支,紧急修复

---

## 二、实战操作

### 2.1 初始化Git Flow

```bash
git flow init
```

### 2.2 开发新功能

```bash
git flow feature start user-auth
# 开发...
git flow feature finish user-auth
```

### 2.3 准备发布

```bash
git flow release start v1.0.0
# 修复bug、更新版本号...
git flow release finish v1.0.0
```

### 2.4 紧急修复

```bash
git flow hotfix start fix-login-bug
# 修复...
git flow hotfix finish fix-login-bug
```

---

## 三、冲突解决

```bash
git merge feature/xxx
# 出现冲突
git status  # 查看冲突文件
# 手动解决冲突
git add .
git commit
```

---

## 四、AI项目Git Flow建议

1. **功能分支命名**: `feature/ai-agent`、`feature/rag-system`
2. **提交信息规范**: `feat: 添加RAG检索功能`
3. **Code Review**: 合并前必须Code Review
4. **CI/CD集成**: 合并到develop自动运行测试

---

[← 上一章：分支管理策略](./01-分支管理策略.md) | [下一章：分支管理最佳实践 →](./03-分支管理最佳实践.md)

---

> 文档更新时间：2026-05-05
