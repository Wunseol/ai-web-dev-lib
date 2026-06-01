# GitHub Desktop实战

> **GitHub Desktop实战**：GitHub官方图形化客户端完整实操手册

> **文档版本**：v1.0
> **更新时间**：2026-05-07
> **官方文档**：[GitHub Desktop](https://desktop.github.com/)

## 文档前言

1. 编写依据：完全参照 GitHub 官方最新技术文档编写，无凭空杜撰内容。

2. 编排规则：严格按新手学习顺序编排，从安装配置到日常开发全流程。

3. 时效性：适配 2026 年 GitHub Desktop 最新稳定版；所有功能、配置均为当前官方推荐方案。

4. 严谨性：所有操作步骤均遵循 GitHub 官方标准；易过时配置、功能变动点单独标注提醒。

5. 文档定位：纯实操向，零基础可跟着一步步操作，作为永久查阅参考手册。

> **相关文档**：
> 
> - GitHub官网操作详见：[GitHub实战指南](./01-GitHub实战指南.md)
> - GitHub分支管理详见：[GitHub分支管理](./03-GitHub分支管理.md)

---

## 概念速览

### GitHub Desktop是什么？

GitHub Desktop是GitHub官方推出的免费Git图形化客户端，提供直观的图形界面来完成Git操作，无需记忆命令行指令。

### 与命令行Git的区别

| 对比项   | 命令行Git       | GitHub Desktop  |
| ----- | ------------ | --------------- |
| 学习曲线  | 陡峭，需记忆命令     | 平缓，可视化操作        |
| 功能完整性 | 完整，支持所有Git功能 | 常用功能，部分高级功能需命令行 |
| 效率    | 高（熟练后）       | 中等              |
| 适用场景  | 专业开发者、自动化脚本  | 初学者、日常使用        |
| 跨平台   | 所有平台         | Windows、macOS   |

### 适用人群

| 人群      | 说明              |
| ------- | --------------- |
| Git初学者  | 通过图形界面理解Git概念   |
| 非技术背景用户 | 设计师、产品经理等需要版本控制 |
| 轻度使用者   | 偶尔需要提交代码的用户     |
| 快速预览    | 查看提交历史、分支状态     |

---

# 目录

1. GitHub Desktop 安装、环境适配与初始化配置

2. GitHub Desktop 仓库实操：新建、克隆、导入本地项目

3. GitHub Desktop 日常开发流程：提交、分支、合并、拉取、推送

---

# 1 GitHub Desktop 安装、环境适配与初始化配置

## 1.1 官方系统支持要求（时效标注：长期有效）

- Windows：仅支持 Win10 64 位及以上，不支持 32 位系统。

- macOS：10.15 Catalina 及以上版本。

- Linux：官方无原生客户端，不推荐新手使用兼容方案。

## 1.2 官方下载安装

1. 官网下载地址：[https://desktop.github.com/](https://desktop.github.com/)

2. 自动识别系统，点击下载对应安装包。

3. Windows 双击 exe 默认安装，**自带内置 Git 环境，无需额外手动安装 Git**。

4. macOS 拖拽应用到程序文件夹即可。

## 1.3 账号登录与认证

1. 首次启动点击 `Sign in to GitHub.com`。

2. 输入账号邮箱 / 用户名 + 密码登录。

3. 若开启双重验证 2FA，输入验证码完成授权。

4. 登录后自动同步个人所有远程仓库列表。

## 1.4 全局基础配置（官方推荐）

### 1.4.1 Git 用户名与邮箱配置

1. Windows：顶部 `File` → `Options`

2. macOS：顶部 `GitHub Desktop` → `Settings`

3. 切换到 `Git` 选项卡：
   
   1. Name：填写提交记录显示名称，建议和 GitHub 用户名一致。
   
   2. Email：必须填写 GitHub 绑定的邮箱，否则提交记录无法关联账号。

4. 保存配置。

### 1.4.2 编辑器与终端关联

1. 进入设置 `Integrations` 面板。

2. External Editor：自动识别已安装 VS Code、WebStorm 等，选择默认代码编辑器。

3. Terminal：选择系统默认终端 PowerShell / 系统终端。

4. 配置后可一键从客户端打开项目代码和终端。

---

# 2 GitHub Desktop 仓库实操：新建、克隆、导入

## 2.1 新建本地仓库并发布到远程

1. 首页点击 `Create a New Repository on your Hard Drive`。

2. 必填项填写规范：
   
   1. Name：仓库名，无中文无空格。
   
   2. Local Path：本地存放路径**禁止中文、中文文件夹**。
   
   3. 必勾：Initialize this repository with a README（自动生成项目说明文件）。
   
   4. Git Ignore：选择项目技术栈，自动生成忽略文件，过滤编译缓存、依赖包。
   
   5. License：可选开源协议。

3. 点击创建本地仓库。

4. 顶部点击 `Publish repository`：
   
   1. 选择归属个人账号。
   
   2. 可勾选 Keep this code private 设置私有仓库。
   
   3. 点击 Publish，自动在 GitHub 官网创建远程仓库并双向关联。

## 2.2 克隆远程仓库到本地

### 方式一：GitHub Desktop 内克隆

1. 首页 `Clone a Repository from the Internet`。

2. 切换 URL 标签，粘贴仓库 HTTPS 地址。

3. 选择本地无中文路径，点击 Clone 自动下载全部代码与版本。

### 方式二：GitHub 网页端一键克隆

1. 仓库主页点击绿色 `Code` 按钮。

2. 选择 `Open with GitHub Desktop`。

3. 自动唤起客户端，确认路径后克隆即可。

## 2.3 导入已有本地项目

1. 首页 `Add an Existing Repository from your Hard Drive`。

2. 选择本地项目文件夹。

3. 若项目无 Git 初始化记录，需先新建仓库再迁移文件；有 `.git` 文件夹可直接添加。

4. 添加后可一键发布到远程 GitHub。

---

# 3 GitHub Desktop 日常开发全流程

## 3.1 修改代码与本地提交

1. 用关联编辑器修改、新增、删除文件。

2. 客户端左侧 `Changes` 自动识别所有变动文件。

3. 勾选需要提交的文件，底部填写：
   
   1. Summary：简短修改说明，50 字以内。
   
   2. Description：详细备注（选填）。

4. 点击 `Commit to 对应分支`，完成本地版本快照保存。

## 3.2 分支创建、切换与管理

1. 顶部 `Branch` → `New Branch` 新建分支。

2. 分支命名规范（官方推荐）：
   
   1. feature/xxx 新功能开发
   
   2. fix/xxx 漏洞修复
   
   3. docs/xxx 文档更新

3. 基于 main 主分支创建，自动切换到新分支。

4. 顶部分支下拉菜单可随时切换已有分支，切换后本地文件自动同步对应版本。

## 3.3 分支合并操作

1. 功能分支开发完成并全部提交、推送。

2. 切换回 main 主分支。

3. `Branch` → `Merge into Current Branch`。

4. 选择待合并分支，确认合并。

5. 若出现代码冲突，手动编辑冲突文件，删除冲突标记后重新提交合并。

## 3.4 拉取、推送与一键同步

- Push origin：将本地已提交内容上传到远程仓库。

- Pull origin：拉取远程仓库他人修改、网页端修改的最新代码到本地。

- Sync：官方整合按钮，先拉取远程更新、再推送本地修改，日常开发优先使用。


---

[← 上一篇](./01-GitHub实战指南.md) | [返回目录](../README.md) | [下一篇 →](./03-GitHub分支管理.md)

> 文档更新时间：2026-05-07
> 维护者：镜星人工智能科技团队
