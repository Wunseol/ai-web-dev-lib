# GitHub实战指南

> **GitHub实战指南**：GitHub官网操作与项目管理的完整实战手册

> **文档版本**：v1.0
> **更新时间**：2026-05-07
> **官方文档**：[GitHub Docs](https://docs.github.com/)

## 文档前言

1. 编写依据：完全参照 GitHub 官方最新技术文档编写，无凭空杜撰内容。

2. 编排规则：同类工具**功能越强、官方原生、越好用**的放在前面；严格按新手学习顺序编排。

3. 时效性：适配 2026 年 GitHub 官网界面；所有功能、配置均为当前官方推荐方案，后续若有界面改版、功能下线会在文档中标注适配说明。

4. 严谨性：所有操作步骤、权限配置、分支规则均遵循 GitHub 官方标准；易过时配置、功能变动点单独标注提醒。

5. 文档定位：纯实操向，零基础可跟着一步步操作，作为永久查阅参考手册。

---

# 目录

1. 前期准备：GitHub 账号注册与核心基础概念

2. GitHub 官网仓库超详细全项目设置（核心重点・完整版）

3. GitHub 协作流程：PR 提交、审核、合并完整流程

4. 官方推荐 .gitignore 与开源许可证选择规范

5. 常见报错、冲突问题官方标准解决方案

6. 文档维护与版本时效说明

---

# 1 前期准备：GitHub 账号注册与核心基础概念

## 1.1 官方账号注册流程

1. 访问官网：[https://github.com/](https://github.com/)

2. 右上角点击 `Sign up` 注册。

3. 填写信息规范：
   
   1. Username：唯一用户名，一旦确定不建议随意修改，仅英文、数字、短横线。
   
   2. Email：常用真实邮箱，用于验证、通知、提交记录绑定。
   
   3. Password：不少于 8 位，大小写 + 数字 + 特殊符号。

4. 同意服务条款，创建账号，进入邮箱点击验证链接**激活账号**，未激活无法使用私有仓库、协作、提交等核心功能。

## 1.2 必懂核心基础概念

- 仓库（Repository）：存放项目代码、版本记录、文档的云端容器，分 Public 公开、Private 私有。

- 分支（Branch）：独立开发线路，互不干扰，官方默认主分支为 `main`（替代旧版 `master`）。

- 提交（Commit）：保存本地代码修改快照，附带说明文字，可回溯任意历史版本。

- 克隆（Clone）：把远程完整仓库下载到本地，包含全部版本记录。

- 推送（Push）：本地代码同步上传到 GitHub 远程仓库。

- 拉取（Pull）：把远程仓库最新代码同步下载到本地。

- PR（Pull Request）：分支合并请求，团队协作核心流程，必须审核后才能并入主分支。

- Fork：复刻别人的开源仓库到自己账号下，可二次开发。

---

# 2 GitHub 官网仓库超详细全项目设置（重点完整版）

入口：任意仓库主页顶部导航栏 → `Settings`

## 2.1 General 常规基础设置

### 2.1.1 基础信息

- Repository name：修改仓库名称，修改后远程地址变更，本地需重新关联远程地址。

- Description：仓库一句话简介，展示在首页与搜索结果。

- Website：填写项目官网、在线文档地址。

- Topics：添加技术标签，提升开源项目搜索曝光，最多 20 个。

### 2.1.2 可见性设置

- Public 公开：所有人可查看、Fork、提 Issue/PR，免费账号无数量限制。

- Private 私有：仅协作者可访问，免费个人账号有私有仓库数量限制。

- Internal 企业内部：仅组织成员可见，企业版专属。

> ⚠️ 可见性切换风险说明（官方标准）：
> 公开 ↔ 私有切换不存在数据丢失风险，**核心风险是敏感信息泄露**：
> 
> 1. 公开转私有：已存在的公开 Fork 仓库不会自动转为私有，会脱离原仓库独立保留，若原公开仓库曾包含敏感信息，这些 Fork 仓库的代码已无法收回，永久泄露。
> 
> 2. 私有转公开：所有仓库代码、Actions 运行日志、历史提交记录会全部对外公开，切换前必须彻底检查是否存在硬编码密钥、密码、敏感配置，否则会直接泄露。
> 
> 3. 切换后仓库的 Star、Watcher 数据会永久清除，影响仓库排名。
> 
> 4. 公开转私有会自动下线 GitHub Pages 站点，若绑定了自定义域名，需提前更新 DNS 避免域名劫持风险。

### 2.1.3 默认分支设置

- Default branch：设置仓库默认分支，新建 PR、克隆、访问首页默认加载该分支。

- 官方标准：统一使用 `main` 作为主分支。

### 2.1.4 功能模块开关

可按需开启 / 关闭：

- Issues：任务、Bug、需求跟踪面板

- Projects：看板任务管理

- Discussions：社区讨论区

- Wiki：独立项目文档库

- Packages：包制品发布

- Releases：版本发布与二进制包上传

### 2.1.5 Pull Requests 合并规则（团队协作必配）

1. 拉到页面下方 `Pull Requests` 板块：
   
   1. **Allow merge commits**：允许常规合并（保留所有提交历史）
   
   2. **Allow squash merging**：允许压缩合并（把分支所有提交压缩为 1 个，保持主干整洁，推荐）
   
   3. **Allow rebase merging**：允许变基合并（重写提交历史，适合小型项目）
   
   4. **Automatically delete head branches**：PR 合并后自动删除源分支，避免仓库残留无用分支，必勾。

### 2.1.6 模板仓库设置

- 勾选 `Template repository`：将当前仓库设为项目模板，其他人可一键基于该模板生成全新仓库，无需手动复制代码，适合团队项目模板、脚手架仓库。

### 2.1.7 危险区域 Danger Zone（谨慎操作）

- Transfer ownership：转移仓库归属到其他个人 / 组织。

- Archive this repository：归档仓库，将仓库设为只读，无法修改代码、提交 PR，适合旧项目归档，可随时取消归档恢复。

- Change repository visibility：公开与私有互相切换，详见上文泄露风险说明。

- Delete this repository：永久删除仓库，删除后**90 天内可恢复**，超时无法找回；操作需手动输入完整仓库名确认。

---

## 2.2 Collaborators and teams 协作者与团队权限

### 2.2.1 官方 5 级权限细则

1. Read 只读：查看代码、Issue、PR，无任何修改权限。

2. Triage 分类：拥有只读权限，可管理标签、指派任务、关闭 Issue，不可改代码。

3. Write 读写：可创建分支、提交代码、发起 PR，普通开发标配权限。

4. Maintain 维护：包含读写权限，可管理仓库设置、分支规则、协作者。

5. Admin 管理员：全部权限，可删仓库、转移归属，仅核心负责人配置。

### 2.2.2 添加个人协作者

1. 点击 Add people。

2. 搜索对方用户名 / 邮箱。

3. 分配对应权限，发送邀请。

4. 对方接受邀请后权限立即生效。

### 2.2.3 团队批量授权（组织仓库）

1. Add teams 选择组织内已有团队。

2. 给团队统一配置权限，团队成员自动继承，无需逐个添加。

### 2.2.4 权限修改与移除

协作者列表右侧 Edit 修改权限，Remove 直接移除访问权限，即时生效。

---

## 2.3 Branches 分支保护规则（团队必配置）

### 2.3.1 添加保护规则

1. 点击 Add rule。

2. Branch name pattern：填写 main 保护主分支；也可填写 release/* 匹配所有发布分支。

### 2.3.2 官方推荐必勾选配置

- Require a pull request before merging：禁止直接推送代码到主分支，必须走 PR 审核流程。

- Require approvals：设置审核通过人数，团队建议至少 1 人。

- Dismiss stale pull request approvals when new commits are pushed：新增提交后自动作废原有审核。

- Require status checks to pass before merging：必须通过 CI 代码检测、编译、单元测试才能合并。

- Require branches to be up to date before merging：合并前必须同步主干最新代码，减少冲突。

- Require conversation resolution before merging：所有评论问题必须解决才可合并。

- Include administrators：管理员同样遵守保护规则，防止特权绕过。

### 2.3.3 高危选项禁止勾选

- Allow force pushes：禁止勾选，会覆盖历史版本，不可逆。

- Allow deletions：禁止勾选，防止误删主分支。

---

## 2.4 Security & analysis 安全与代码分析

### 2.4.1 基础安全功能（免费全开）

- Dependency review：自动扫描 PR 中的依赖库漏洞。

- Secret scanning：检测代码中硬编码密钥、密码、API 密钥，自动告警。

- Push protection：拦截含有敏感密钥的代码推送到公开仓库。

- CodeQL analysis：官方代码漏洞静态扫描，支持多语言，免费开启，自动检测注入、内存泄漏等风险。

### 2.4.2 Dependabot 依赖自动更新（必开）

1. 开启后 Dependabot 会自动检测依赖库的版本更新与漏洞，自动创建 PR 帮你升级依赖。

2. 配置：
   
   1. 开启 `Dependabot alerts`：接收依赖漏洞告警。
   
   2. 开启 `Dependabot security updates`：自动创建 PR 修复漏洞。
   
   3. 开启 `Dependabot version updates`：自动创建 PR 升级依赖到最新版。

### 2.4.3 私有漏洞报告

- 开启 `Private vulnerability reporting`：允许安全研究者私下向你报告仓库漏洞，无需公开 Issue，避免漏洞信息公开被利用。

### 2.4.4 安全策略配置

- 可在仓库根目录添加 `SECURITY.md`，说明漏洞报告方式、支持版本，GitHub 会自动在仓库安全页展示，引导用户正确上报问题。

---

## 2.5 Actions 自动化 CI/CD 设置

### 2.5.1 权限控制

- Allow all actions：开源项目推荐，允许所有第三方自动化脚本。

- Allow select actions：企业内部项目推荐，仅允许官方和可信脚本。

### 2.5.2 运行器配置

- GitHub-hosted：官方云端服务器运行，公开仓库免费额度充足，私有仓库有额度限制。

- Self-hosted：自建服务器部署运行器，适合私有项目、大负载编译。

### 2.5.3 仓库 Secrets 与 Variables（CI 敏感配置）

1. 左侧导航 `Secrets and variables` → `Actions`

2. Secrets：存储 CI 用的敏感密钥（如部署密钥、API Token），不会在日志中暴露，仅工作流可读取。
   
   1. 点击 `New repository secret`，填写名称与值，保存即可。

3. Variables：存储非敏感的环境变量，可公开查看，用于统一配置工作流参数。

---

## 2.6 Deploy keys 部署密钥（私有仓库拉取专用）

### 2.6.1 作用

给服务器、CI 服务单独配置仓库级的 SSH 密钥，仅拥有该密钥的设备可拉取这个私有仓库的代码，无需暴露你的个人账号权限，安全可控。

### 2.6.2 配置步骤

1. 左侧导航找到 `Deploy keys`

2. 点击 `Add deploy key`

3. Title：填写密钥备注（如 "服务器部署密钥"）

4. Key：粘贴服务器生成的 SSH 公钥

5. 勾选 `Allow write access`（如果需要推送权限，否则只读即可）

6. 保存后，服务器就可以用这个密钥拉取仓库代码了。

---

## 2.7 Webhooks 网络钩子高级配置

1. 作用：仓库发生推送、PR、版本发布等事件时，自动向自定义服务器地址推送事件数据。

2. Add webhook 配置项：
   
   1. Payload URL：自己后端接收接口地址。
   
   2. Content type 固定选择 application/json。
   
   3. Secret 设置随机密钥，用于校验请求合法性，防止伪造请求。
   
   4. SSL verification：默认开启，校验服务器 SSL 证书，仅测试环境可关闭。
   
   5. Events：可选择仅推送 push 事件，或接收全部事件。

3. 可在 Recent Deliveries 查看推送日志、失败重试记录。

---

## 2.8 Pages 静态网站部署

1. 可将仓库直接部署为免费静态网站，适合项目文档、个人主页。

2. 基础部署：
   
   1. Source 选择 Deploy from a branch。
   
   2. 选择 main 分支，文件夹选择 /root 或 /docs。

3. 自定义域名配置：
   
   1. Custom domain：填写你的域名（如 `docs.example.com`）
   
   2. 到你的域名 DNS 后台，添加 CNAME 记录指向 `用户名.github.io`，或 A 记录指向 GitHub Pages 的 IP。
   
   3. 勾选 `Enforce HTTPS`：强制 HTTPS 访问，GitHub 会自动申请免费 SSL 证书，必勾。

4. 保存后等待几分钟自动生效，访问域名即可查看站点。

---

## 2.9 Integrations 第三方集成

- GitHub Apps：细粒度授权，推荐优先使用，对接 Slack、Vercel、Jira 等工具。

- OAuth Apps：旧版粗粒度授权，仅用于历史兼容，不推荐新接入使用。

---

## 2.10 Git LFS 大文件存储

开启后支持上传超过 100MB 的二进制文件、模型、视频、安装包，有免费流量额度，超大资源需付费扩容。

---

## 2.11 Autolinks 自动关联外部工单

配置工单前缀，如 Jira 工单编号，在仓库评论、提交记录中输入编号可自动转为超链接跳转外部工单系统。

---

# 3 GitHub PR 完整协作流程

1. 开发者新建功能分支，本地开发、提交、推送到远程。

2. 仓库主页切换 Pull requests → New pull request。

3. 选择源分支（自己的功能分支）→ 目标分支（main 主分支）。

4. 填写 PR 标题、修改说明、关联对应 Issue。

5. 提交 PR，等待管理员 / 团队成员审核。

6. 审核通过、CI 检测无问题后，执行合并。

7. 合并后可删除无用功能分支，保持仓库整洁。

---

# 4 官方推荐 .gitignore 与开源许可证

## 4.1 .gitignore 规范

1. 新建仓库时按技术栈自动生成官方标准 ignore 文件。

2. 必须忽略：编译产物、node_modules、虚拟环境、IDE 配置、系统隐藏文件、密钥配置文件。

## 4.2 开源许可证官方选择

- MIT：最宽松，允许任意使用、修改、商用，开源项目首选。

- Apache 2.0：包含专利授权声明。

- GPL：传染性开源，衍生项目必须同样开源，商用受限。

---

# 5 常见报错与冲突官方标准解决方案

1. 推送被拒绝：先 Pull 拉取远程最新代码，解决冲突后再 Push。

2. 分支合并冲突：手动删除 `<<<<<<<` `=======` `>>>>>>>` 冲突标记，保留正确代码，重新提交合并。

3. 登录认证失败：更新 GitHub Desktop 版本、核对邮箱密码、关闭网络代理重试。

4. 私有仓库无法访问：检查协作者权限是否被移除、账号是否接受邀请。

5. 本地仓库地址失效：修改本地远程仓库地址，关联新的 GitHub 仓库地址。

---

# 6 文档维护与时效说明

1. 本文档所有配置、操作流程基于 **2026 年 GitHub 官方界面**。

2. GitHub 若后续改版界面、下线功能、变更默认规则，可对照官方文档同步更新本学习手册。

3. 所有配置均为**官方推荐最优实践**，无第三方非标准偏方，可长期作为学习、工作参照标准。


---

[返回目录](../README.md) | [下一篇 →](./02-GitHub Desktop实战.md)

> 文档更新时间：2026-05-07
> 维护者：镜星人工智能科技团队
