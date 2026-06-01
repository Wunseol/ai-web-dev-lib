# GitHub分支管理

> **GitHub分支管理**：基于GitHub的分支策略与协作规范

> **文档版本**：v1.1
> **更新时间**：2026-05-07
> **官方文档**：[GitHub Flow](https://docs.github.com/get-started/quickstart/github-flow) · [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)

GitHub分支管理是团队在GitHub平台上进行协作开发的核心规范，涵盖分支策略选择、命名规范、保护规则和合并流程。

> **相关文档**：
> - GitHub官网设置详见：[GitHub实战指南](./01-GitHub实战指南.md)
> - GitHub项目协作详见：[GitHub项目协作](./05-GitHub项目协作.md)

---

## 一、是什么

分支管理策略定义了团队如何创建、使用和合并分支，是保证代码质量和开发效率的重要手段。

### 应用场景

| 场景     | 说明                   |
| ------ | -------------------- |
| 多人并行开发 | 不同功能在不同分支开发          |
| 版本发布管理 | 管理不同版本的代码            |
| 热修复处理  | 快速修复生产环境问题           |
| 代码审查   | 通过Pull Request进行代码审查 |

---

## 二、主流分支策略

### 2.1 Git Flow

**适用场景**：大型项目、有明确版本发布周期

**分支结构**：

```
master (main)     ──●────●────●────●──  生产环境代码
                     │         │
release            ─┴─●──●──●─┴──       发布准备
                   │         │
develop      ──●──●──●──●──●──●──●──    开发主分支
             │    │    │    │
feature      ─●──●─┘    │    │          功能开发
             │          │    │
feature      ─┴──●──●──┴────┘          功能开发
```

**分支类型**：

| 分支类型        | 命名规范         | 说明     | 生命周期 |
| ----------- | ------------ | ------ | ---- |
| master/main | master, main | 生产环境代码 | 永久   |
| develop     | develop      | 开发主分支  | 永久   |
| feature     | feature/xxx  | 功能开发   | 临时   |
| release     | release/xxx  | 发布准备   | 临时   |
| hotfix      | hotfix/xxx   | 热修复    | 临时   |

**工作流程**：

```bash
# 1. 从develop创建feature分支
git checkout develop
git checkout -b feature/user-auth

# 2. 开发完成后合并回develop
git checkout develop
git merge --no-ff feature/user-auth
git branch -d feature/user-auth

# 3. 创建release分支
git checkout -b release/v1.0.0

# 4. release测试通过后合并到master和develop
git checkout master
git merge --no-ff release/v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"

git checkout develop
git merge --no-ff release/v1.0.0
git branch -d release/v1.0.0

# 5. 热修复流程
git checkout -b hotfix/critical-bug master
# 修复后合并到master和develop
git checkout master
git merge --no-ff hotfix/critical-bug
git checkout develop
git merge --no-ff hotfix/critical-bug
```

### 2.2 GitHub Flow

**适用场景**：持续部署项目、快速迭代

**分支结构**：

```
main      ──●────●────●────●──  主分支
            │    │    │
feature    ─●────┘    │        功能分支
            │         │
feature    ─┴──●──●──┴──       功能分支
```

**分支类型**：

| 分支类型    | 命名规范              | 说明        |
| ------- | ----------------- | --------- |
| main    | main              | 主分支，随时可部署 |
| feature | xxx 或 feature/xxx | 功能分支      |

**工作流程**：

```bash
# 1. 从main创建分支
git checkout main
git checkout -b feature/new-feature

# 2. 开发并提交
git add .
git commit -m "feat: 实现新功能"

# 3. 推送并创建Pull Request
git push origin feature/new-feature

# 4. 代码审查通过后合并到main
# 通过GitHub/GitLab界面操作

# 5. 合并后自动部署
```

### 2.3 GitLab Flow

**适用场景**：企业级项目、多环境部署

**分支结构**：

```
production    ──●────●────●──  生产环境
                │         │
pre-production ─┴─●──●──●─┴──  预发布环境
                │         │
staging       ──●──●──●──●──    测试环境
             │    │    │
main         ──●──●──●──●──    开发主分支
```

**分支类型**：

| 分支类型           | 说明    |
| -------------- | ----- |
| main           | 开发主分支 |
| staging        | 测试环境  |
| pre-production | 预发布环境 |
| production     | 生产环境  |
| feature        | 功能分支  |

---

## 三、分支操作命令

### 3.1 分支创建与切换

```bash
# 查看分支
git branch              # 本地分支
git branch -r           # 远程分支
git branch -a           # 所有分支

# 创建分支
git branch feature/new-feature

# 切换分支
git checkout feature/new-feature
git switch feature/new-feature

# 创建并切换
git checkout -b feature/new-feature
git switch -c feature/new-feature

# 基于远程分支创建
git checkout -b feature/new-feature origin/feature/new-feature
```

### 3.2 分支合并

```bash
# 合并分支
git merge feature/new-feature

# 不使用快进模式（保留分支历史）
git merge --no-ff feature/new-feature

# 压缩合并（多个提交压缩为一个）
git merge --squash feature/new-feature

# 变基合并
git rebase feature/new-feature
```

### 3.3 分支删除

```bash
# 删除本地分支
git branch -d feature/new-feature

# 强制删除未合并的分支
git branch -D feature/new-feature

# 删除远程分支
git push origin --delete feature/new-feature
```

### 3.4 分支重命名

```bash
# 重命名本地分支
git branch -m old-name new-name

# 重命名当前分支
git branch -m new-name

# 重命名远程分支（需要删除旧的，推送新的）
git push origin --delete old-name
git push origin new-name
```

---

## 四、冲突解决

### 4.1 冲突产生原因

当两个分支修改了同一文件的同一位置时，Git无法自动合并，产生冲突。

### 4.2 冲突标记

```
<<<<<<< HEAD
当前分支的内容
=======
要合并分支的内容
>>>>>>> feature/branch
```

### 4.3 解决流程

```bash
# 1. 尝试合并
git merge feature/new-feature

# 2. 查看冲突文件
git status

# 3. 手动编辑冲突文件，解决冲突

# 4. 标记为已解决
git add resolved-file.txt

# 5. 完成合并
git commit -m "merge: 解决合并冲突"
```

### 4.4 使用工具解决冲突

```bash
# 使用VS Code解决冲突
git config --global merge.tool "code"

# 使用合并工具
git mergetool
```

---

## 五、Git Flow工具

### 5.1 git-flow扩展

**安装**：

```bash
# macOS
brew install git-flow

# Ubuntu/Debian
sudo apt install git-flow

# Windows (通过Git for Windows自带)
```

**使用**：

```bash
# 初始化Git Flow
git flow init

# 开始新功能
git flow feature start user-auth

# 完成功能开发
git flow feature finish user-auth

# 开始发布
git flow release start v1.0.0

# 完成发布
git flow release finish v1.0.0

# 开始热修复
git flow hotfix start critical-bug

# 完成热修复
git flow hotfix finish critical-bug
```

---

## 六、最佳实践

### 6.1 分支命名规范

| 分支类型  | 命名格式            | 示例                    |
| ----- | --------------- | --------------------- |
| 功能分支  | feature/xxx-xxx | feature/user-auth     |
| 修复分支  | fix/xxx-xxx     | fix/login-error       |
| 发布分支  | release/vX.X.X  | release/v1.0.0        |
| 热修复分支 | hotfix/xxx-xxx  | hotfix/security-patch |

### 6.2 分支保护规则

**主分支保护**：

- 禁止直接推送
- 必须通过Pull Request合并
  | 需要代码审查通过 |

**GitHub设置**：

1. Settings → Branches → Add rule
2. 设置分支名称模式（如：main）
3. 勾选保护规则

### 6.3 合并策略选择

| 场景               | 推荐策略          | 原因     |
| ---------------- | ------------- | ------ |
| 功能分支合并到develop   | --no-ff       | 保留分支历史 |
| release合并到master | --no-ff       | 标记发布节点 |
| 同步上游更新           | rebase        | 保持历史整洁 |
| 个人分支整理           | rebase/squash | 简化历史   |

---

## 七、策略选择指南

### 7.1 按项目类型选择

| 项目类型   | 推荐策略        | 原因           |
| ------ | ----------- | ------------ |
| 大型企业项目 | Git Flow    | 流程规范，适合版本发布  |
| 开源项目   | GitHub Flow | 简单灵活，便于贡献者参与 |
| SaaS产品 | GitLab Flow | 支持多环境部署      |
| 小型团队项目 | GitHub Flow | 简单高效         |

### 7.2 按团队规模选择

| 团队规模  | 推荐策略                   |
| ----- | ---------------------- |
| 1-5人  | GitHub Flow            |
| 5-20人 | Git Flow / GitLab Flow |
| 20人以上 | Git Flow + 严格规范        |

---

## 八、常见问题

### 8.1 分支过多怎么办？

```bash
# 查看已合并的分支
git branch --merged

# 批量删除已合并的分支
git branch --merged | grep -v "\*" | xargs -n 1 git branch -d
```

### 8.2 如何同步fork的仓库？

```bash
# 添加上游仓库
git remote add upstream https://github.com/original/repo.git

# 获取上游更新
git fetch upstream

# 合并到本地
git checkout main
git merge upstream/main
```

### 8.3 如何撤销错误的合并？

```bash
# 撤销最近一次合并（未推送）
git reset --hard HEAD^

# 撤销已推送的合并
git revert -m 1 <merge-commit>
```

---

## 九、学习建议

### 9.1 学习时长

| 基础情况     | 建议时长 |
| -------- | ---- |
| 已掌握Git基础 | 2-3天 |
| Git初学者   | 1周   |

### 9.2 学习重点

1. **必须掌握**：
   
   - 分支创建、切换、合并
   - 冲突解决
   - 至少一种分支策略

2. **进阶内容**：
   
   - Git Flow完整流程
   - 分支保护规则
   - 团队协作规范

---

## 十、学习资源

### 官方文档

- [Git Flow原文](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
- [GitLab Flow](https://docs.gitlab.com/ee/topics/gitlab_flow.html)

### 可视化学习

- [Learn Git Branching](https://learngitbranching.js.org/)
- [Git Branch可视化](https://git-school.github.io/visualizing-git/)


---

[← 上一篇](./02-GitHub Desktop实战.md) | [返回目录](../README.md) | [下一篇 →](./04-GitHub Actions实战.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
