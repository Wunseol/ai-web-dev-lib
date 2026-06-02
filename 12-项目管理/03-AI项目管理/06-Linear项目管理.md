# Linear项目管理

> **Linear项目管理**：现代化项目管理工具，开发团队首选，极简设计+自动化工作流

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Linear](https://linear.app/)

---

## 一、Linear是什么

### 1.1 定义
Linear 是一款面向开发团队的现代化项目管理工具，以极简设计、键盘优先操作和自动化工作流著称，深度集成 GitHub/GitLab，提供 Issue 跟踪、项目规划、路线图和团队协作的一站式解决方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 极简设计 | 简洁直观的界面，减少认知负担 |
| 键盘优先 | 完整的键盘快捷键支持，高效操作 |
| 自动化 | 内置工作流自动化，状态变更自动触发 |
| 实时同步 | 多端实时同步，离线可用 |
| GitHub 集成 | PR 关联、自动状态更新、代码链接 |
| 高性能 | 原生级响应速度，流畅交互体验 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 敏捷开发 | Sprint 规划、迭代管理、看板视图 |
| Bug 跟踪 | 缺陷报告、优先级排序、修复追踪 |
| 产品路线图 | 季度规划、里程碑管理、进度可视化 |
| 跨团队协作 | 多团队项目协调、依赖管理 |
| 开源项目 | 社区 Issue 管理、贡献者协作 |

---

## 二、核心概念

### 2.1 Workspace
工作空间是 Linear 的顶层组织单元，包含团队、项目和成员。

### 2.2 Team
团队是 Issue 的归属单元，每个团队有独立的工作流和标签体系。

### 2.3 Issue
Issue 是最小的任务单元，包含标题、描述、状态、优先级、指派人等属性。

| 属性 | 说明 |
|------|------|
| Status | 待办 → 进行中 → 已完成 |
| Priority | 紧急/高/中/低/无 |
| Label | 自定义标签分类 |
| Assignee | 责任人 |
| Cycle | 所属迭代周期 |
| Project | 所属项目 |

### 2.4 Project
项目是 Issue 的集合，用于管理跨团队的长期目标，包含里程碑和进度追踪。

### 2.5 Cycle
迭代周期，类似 Sprint，固定时间盒内的 Issue 规划与追踪。

---

## 三、技术对比

| 对比维度 | Linear | Jira | Notion | GitHub Projects |
|----------|--------|------|--------|-----------------|
| 定位 | 开发团队项目管理 | 企业项目管理 | 全能协作 | 代码项目管理 |
| 设计风格 | 极简现代 | 功能密集 | 灵活自由 | 简洁实用 |
| 键盘操作 | ✅ 完整 | 有限 | 有限 | 有限 |
| 自动化 | 内置 | 需配置 | 有限 | Actions |
| GitHub 集成 | ✅ 深度 | 插件 | 无 | 原生 |
| 离线支持 | ✅ | ❌ | ✅ | ❌ |
| 学习曲线 | 低 | 高 | 中 | 低 |
| 响应速度 | 极快 | 慢 | 中 | 快 |
| 定价 | 免费起步 | 较贵 | 中等 | 免费 |

---

## 四、快速上手

### 4.1 项目配置

```bash
# 安装 Linear CLI
npm install -g @linear/cli

# 认证
linear auth
```

### 4.2 Issue 管理

```
# 快捷键操作
C       - 创建新 Issue
E       - 编辑 Issue
1-5     - 设置优先级
S       - 修改状态
@       - 指派成员
#       - 添加标签
.       - 移动到项目
Cmd+K   - 命令面板
```

### 4.3 工作流自动化

```yaml
automations:
  - name: "PR创建自动更新状态"
    trigger: "github.pr_opened"
    action: "update_issue_status"
    config:
      from: "Backlog"
      to: "In Progress"

  - name: "PR合并自动关闭Issue"
    trigger: "github.pr_merged"
    action: "update_issue_status"
    config:
      to: "Done"

  - name: "Bug报告自动标记"
    trigger: "issue_created"
    condition: "label == 'bug'"
    action: "set_priority"
    config:
      priority: "High"
```

### 4.4 GitHub 集成

```bash
# 在 PR 描述中关联 Issue
# 格式: LINEAR-123 或 linear: LINEAR-123

git commit -m "feat: add user auth LINEAR-456"
git push

# PR 合并后自动更新 Issue 状态
```

### 4.5 API 使用

```python
from linear_client import LinearClient

client = LinearClient(api_key="your-api-key")

issues = client.issues(
    filter={"team": {"key": {"eq": "ENG"}}},
    include=["assignee", "labels"]
)

for issue in issues:
    print(f"{issue.identifier}: {issue.title} [{issue.status}]")
```

---

## 五、最佳实践

1. **团队划分**：按功能域而非技术层划分团队，减少跨团队依赖
2. **模板复用**：为常见 Issue 类型创建模板，统一信息规范
3. **自动化优先**：将重复性操作配置为自动化规则，减少手动操作
4. **Cycle 节奏**：固定 2 周迭代周期，保持团队节奏稳定
5. **优先级纪律**：严格控制紧急/高优先级数量，避免优先级膨胀
6. **GitHub 联动**：养成在 commit/PR 中引用 Issue 编号的习惯
7. **定期回顾**：每轮 Cycle 结束进行回顾，优化工作流和自动化规则

---

## 六、学习资源

- [Linear 官方文档](https://linear.app/docs)
- [Linear API 文档](https://developers.linear.app/)
- [Linear GitHub 集成指南](https://linear.app/docs/github)
- [Linear 键盘快捷键](https://linear.app/docs/shortcuts)
- [Linear Method 方法论](https://linear.app/method)

---

[← 上一篇](05-项目管理工具.md) | [下一篇](07-AI辅助项目管理.md) | [返回目录](../README.md)
