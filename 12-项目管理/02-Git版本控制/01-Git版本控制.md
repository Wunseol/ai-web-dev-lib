# Git版本控制

> **Git版本控制**：代码版本管理的核心技能

> **文档版本**：v1.0
> **更新时间**：2026-05-03
> **官方文档**：[Git官方文档](https://git-scm.com/doc)

Git是分布式版本控制系统，是现代软件开发的基础设施，掌握Git是每位开发者的必备技能。

---

## 一、是什么

Git是一个开源的分布式版本控制系统，用于追踪文件的变更历史，支持多人协作开发。

### 应用场景

| 场景     | 说明         |
| ------ | ---------- |
| 代码版本管理 | 追踪代码变更历史   |
| 团队协作开发 | 多人并行开发同一项目 |
| 版本回退   | 恢复到历史版本    |
| 分支管理   | 并行开发不同功能   |

---

## 二、安装与配置

### 2.1 安装Git

**下载地址**：https://git-scm.com/downloads

**Windows**：

1. 下载安装程序
2. 运行安装程序，选择默认选项

**macOS**：

```bash
brew install git
```

**Linux**：

```bash
# Ubuntu/Debian
sudo apt install git

# CentOS/RHEL
sudo yum install git
```

**验证安装**：

```bash
git --version
```

### 2.2 基础配置

```bash
# 配置用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 查看配置
git config --list

# 配置默认编辑器
git config --global core.editor "code --wait"

# 配置换行符处理（Windows）
git config --global core.autocrlf true

# 配置换行符处理（macOS/Linux）
git config --global core.autocrlf input
```

### 2.3 SSH密钥配置

```bash
# 生成SSH密钥
ssh-keygen -t ed25519 -C "your.email@example.com"

# 查看公钥
cat ~/.ssh/id_ed25519.pub

# 测试SSH连接
ssh -T git@github.com
```

---

## 三、基础命令

### 3.1 仓库初始化

```bash
# 初始化新仓库
git init

# 克隆远程仓库
git clone https://github.com/user/repo.git

# 克隆指定分支
git clone -b branch_name https://github.com/user/repo.git
```

### 3.2 文件操作

```bash
# 查看状态
git status

# 添加文件到暂存区
git add filename
git add .
git add -A

# 提交更改
git commit -m "提交说明"

# 添加并提交
git commit -am "提交说明"

# 删除文件
git rm filename

# 重命名文件
git mv old_name new_name
```

### 3.3 查看历史

```bash
# 查看提交历史
git log
git log --oneline
git log --graph --oneline --all

# 查看文件变更
git diff
git diff --staged
git diff commit1 commit2

# 查看文件历史
git log --follow filename
git blame filename
```

### 3.4 版本回退

```bash
# 查看操作历史
git reflog

# 回退到上一版本
git reset --hard HEAD^
git reset --hard HEAD~1

# 回退到指定版本
git reset --hard commit_id

# 撤销修改（未add）
git checkout -- filename
git restore filename

# 撤销暂存（已add）
git reset HEAD filename
git restore --staged filename

# 撤销提交（已commit）
git revert commit_id
```

---

## 四、远程仓库操作

### 4.1 远程仓库管理

```bash
# 查看远程仓库
git remote -v

# 添加远程仓库
git remote add origin https://github.com/user/repo.git

# 修改远程仓库地址
git remote set-url origin https://github.com/user/new-repo.git

# 删除远程仓库
git remote remove origin
```

### 4.2 推送与拉取

```bash
# 推送到远程
git push origin main
git push -u origin main  # 首次推送，设置上游分支

# 拉取远程更新
git pull origin main

# 获取远程更新（不合并）
git fetch origin

# 查看远程分支
git branch -r
git branch -a
```

### 4.3 关联远程分支

```bash
# 本地分支关联远程分支
git branch --set-upstream-to=origin/main main

# 推送并关联
git push -u origin feature
```

---

## 五、.gitignore配置

### 5.1 基本语法

```gitignore
# 注释
*.log           # 忽略所有.log文件
/temp           # 忽略根目录下的temp目录
temp/           # 忽略所有temp目录
doc/*.txt       # 忽略doc目录下的所有.txt文件
**/foo         # 忽略所有foo目录或文件

# 不忽略
!important.log  # 不忽略important.log文件
```

### 5.2 常用模板

**Python项目**：

```gitignore
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
.env
*.egg-info/
dist/
build/
```

**Node.js项目**：

```gitignore
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.env
dist/
build/
```

**IDE配置**：

```gitignore
.idea/
.vscode/
*.swp
*.swo
.DS_Store
```

---

## 六、Git别名配置

```bash
# 常用别名
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --graph --oneline --all"
git config --global alias.unstage "reset HEAD"
git config --global alias.last "log -1 HEAD"
```

---

## 七、常见问题解决

### 7.1 撤销操作

```bash
# 撤销最后一次提交（保留修改）
git reset --soft HEAD^

# 撤销最后一次提交（丢弃修改）
git reset --hard HEAD^

# 修改最后一次提交信息
git commit --amend -m "新的提交信息"
```

### 7.2 解决冲突

```bash
# 查看冲突文件
git status

# 手动解决冲突后
git add .
git commit -m "解决冲突"
```

冲突标记说明：

```
<<<<<<< HEAD
当前分支的内容
=======
合并分支的内容
>>>>>>> branch_name
```

### 7.3 清理仓库

```bash
# 删除未跟踪的文件
git clean -f

# 删除未跟踪的文件和目录
git clean -fd

# 查看将被删除的文件
git clean -n
```

---

## 八、最佳实践

### 8.1 提交规范

**提交信息格式**：

```
<type>(<scope>): <subject>

<body>

<footer>
```

**类型（type）**：
| 类型 | 说明 |
| --- | --- |
| feat | 新功能 |
| fix | 修复bug |
| docs | 文档更新 |
| style | 代码格式调整 |
| refactor | 代码重构 |
| test | 测试相关 |
| chore | 构建/工具相关 |

**示例**：

```bash
git commit -m "feat(auth): 添加JWT认证功能"
git commit -m "fix(api): 修复用户登录接口超时问题"
git commit -m "docs(readme): 更新安装说明"
```

### 8.2 分支命名规范

| 分支类型  | 命名格式        | 示例                  |
| ----- | ----------- | ------------------- |
| 功能分支  | feature/xxx | feature/user-auth   |
| 修复分支  | fix/xxx     | fix/login-bug       |
| 发布分支  | release/xxx | release/v1.0.0      |
| 热修复分支 | hotfix/xxx  | hotfix/critical-bug |

### 8.3 工作流程建议

1. **开始工作前**：
   
   ```bash
   git pull origin main
   git checkout -b feature/new-feature
   ```

2. **开发过程中**：
   
   ```bash
   git add .
   git commit -m "feat: 实现新功能"
   ```

3. **完成开发后**：
   
   ```bash
   git push origin feature/new-feature
   # 创建Pull Request
   ```

---

## 九、学习建议

### 9.1 学习时长

| 基础情况    | 建议时长 |
| ------- | ---- |
| 有版本控制经验 | 1-2天 |
| 无版本控制经验 | 1周   |

### 9.2 学习重点

1. **必须掌握**：
   
   - 基础命令（add、commit、push、pull）
   - 版本回退与历史查看
   - 远程仓库操作

2. **进阶内容**：
   
   - 分支管理
   - 冲突解决
   - Git Flow工作流

---

## 十、学习资源

### 官方文档

- [Git官方文档](https://git-scm.com/doc)
- [Pro Git中文版](https://git-scm.com/book/zh/v2)

### 交互式学习

- [Learn Git Branching](https://learngitbranching.js.org/)
- [GitHub Skills](https://skills.github.com/)

### 可视化工具

- [GitKraken](https://www.gitkraken.com/)
- [SourceTree](https://www.sourcetreeapp.com/)


---

[返回目录](../README.md) | [下一篇 →](./02-Git Flow实战.md)

> 文档更新时间：2026-04-29
> Git版本：2.40+
> 维护者：镜星人工智能科技团队
