# GitHub项目协作

> **GitHub项目协作**：基于GitHub平台的团队协作完整指南

> **文档版本**：v1.0
> **更新时间**：2026-05-07
> **官方文档**：[GitHub Docs](https://docs.github.com/)

GitHub不仅是代码托管平台，更是团队协作的核心枢纽。本文档整合GitHub上的代码审查、Issue管理、项目看板等协作功能，帮助团队建立高效的GitHub协作流程。

> **相关文档**：
> 
> - GitHub官网设置详见：[GitHub实战指南](./01-GitHub实战指南.md)
> - GitHub分支管理详见：[GitHub分支管理](./03-GitHub分支管理.md)
> - GitHub Actions自动化详见：[GitHub Actions实战](./04-GitHub Actions实战.md)

---

# 目录

1. GitHub代码审查：Pull Request完整流程

2. GitHub Issue与项目管理看板

3. GitHub团队协作最佳实践

---

# 1 GitHub代码审查：Pull Request完整流程

## 1.1 PR创建规范

1. 分支命名规范：
   
   - feature/xxx 新功能开发
   - fix/xxx 漏洞修复
   - docs/xxx 文档更新
   - refactor/xxx 代码重构

2. PR标题规范：
   
   - 使用动词开头：Add/Fix/Update/Remove/Refactor
   - 简洁描述变更内容，50字以内
   - 关联Issue编号：Fix #123

3. PR描述模板：
   
   ```markdown
   ## 变更说明
   简要描述本次变更的目的和内容
   
   ## 变更类型
   - [ ] 新功能
   - [ ] Bug修复
   - [ ] 文档更新
   - [ ] 代码重构
   
   ## 测试情况
   描述测试方法和结果
   
   ## 截图/录屏
   （如有界面变更，附截图）
   ```

## 1.2 代码审查要点

| 审查维度  | 审查内容       | 重点关注        |
| ----- | ---------- | ----------- |
| 功能正确性 | 代码是否实现预期功能 | 边界条件、异常处理   |
| 代码质量  | 可读性、可维护性   | 命名规范、函数长度   |
| 规范遵守  | 编码规范、文档规范  | Lint检查是否通过  |
| 安全性   | 安全漏洞、敏感信息  | 硬编码密钥、SQL注入 |
| 性能    | 性能影响       | N+1查询、内存泄漏  |

## 1.3 审查流程

1. 提交PR后自动触发CI检查
2. 至少1位团队成员审查通过
3. 所有CI检查通过
4. 所有评论问题解决
5. 合并代码，自动删除源分支

---

# 2 GitHub Issue与项目管理看板

## 2.1 Issue管理规范

**Issue类型标签**：

| 标签               | 颜色  | 用途    |
| ---------------- | --- | ----- |
| bug              | 红色  | Bug报告 |
| feature          | 绿色  | 新功能需求 |
| docs             | 蓝色  | 文档相关  |
| question         | 橙色  | 问题咨询  |
| good first issue | 浅绿  | 新手友好  |

**Issue模板**：

```markdown
## 问题描述
清晰描述遇到的问题

## 复现步骤
1. 步骤一
2. 步骤二
3. 步骤三

## 期望行为
描述期望的正确行为

## 实际行为
描述实际发生的行为

## 环境信息
- 操作系统：
- 浏览器/版本：
- 相关版本号：
```

## 2.2 GitHub Projects看板

GitHub Projects是内置的项目管理工具，支持看板、表格、路线图视图。

**看板列设计**：

| 列名          | 说明     | 流转规则              |
| ----------- | ------ | ----------------- |
| Backlog     | 待规划的需求 | 评审后移入Todo         |
| Todo        | 待开发任务  | 开始开发移入In Progress |
| In Progress | 开发中    | 提交PR后移入Review     |
| Review      | 代码审查中  | 审查通过后移入Done       |
| Done        | 已完成    | 归档                |

**自动化规则**：

- PR创建时自动移入Review列
- PR合并后自动移入Done列
- Issue关闭时自动移入Done列

## 2.3 里程碑管理

使用GitHub Milestones管理版本发布：

1. 创建里程碑，设置截止日期
2. 将Issue分配到里程碑
3. 跟踪完成进度（百分比）
4. 里程碑完成后创建Release

---

# 3 GitHub团队协作最佳实践

## 3.1 仓库权限配置

| 角色       | 权限        | 适用人员  |
| -------- | --------- | ----- |
| Admin    | 全部权限      | 项目负责人 |
| Maintain | 管理仓库设置    | 技术负责人 |
| Write    | 推送代码、创建PR | 开发人员  |
| Read     | 查看代码      | 外部顾问  |

## 3.2 分支保护规则

- main分支：禁止直接推送，必须走PR流程
- 至少1人审查通过才能合并
- CI检查必须通过
- 合并前必须同步最新代码
- 管理员同样遵守保护规则

## 3.3 通知与沟通

- GitHub Notifications：关注仓库动态
- @mention：在评论中提及团队成员
- Review请求：主动请求特定成员审查
- Slack/飞书集成：通过GitHub App推送通知

## 3.4 协作工具集成

| 工具             | 集成方式                   | 用途        |
| -------------- | ---------------------- | --------- |
| Slack/飞书       | GitHub App             | 推送通知、PR提醒 |
| VS Code        | GitHub Pull Requests插件 | IDE内审查代码  |
| Jira           | GitHub Integration     | 双向关联Issue |
| Vercel/Netlify | GitHub App             | PR预览部署    |


---

[← 上一篇](./04-GitHub Actions实战.md) | [返回目录](../README.md) | [下一篇 →](./06-GitHub仓库路径迁移.md)

> 文档更新时间：2026-05-07
> 维护者：镜星人工智能科技团队
