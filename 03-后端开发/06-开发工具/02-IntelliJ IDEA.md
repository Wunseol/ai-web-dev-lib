# IntelliJ IDEA

> **IntelliJ IDEA**：JetBrains专业Java开发IDE

> **最新版本**：2026.1
> **维护状态**：活跃
> **官方文档**：[IntelliJ IDEA官网](https://www.jetbrains.com/idea/)

---

## 一、工具简介

IntelliJ IDEA是JetBrains公司开发的Java IDE，分为社区版（免费）和旗舰版（付费）。它是Java开发最流行的IDE之一，功能强大，智能程度高。

### 版本对比

| 功能 | 社区版 | 旗舰版 |
|------|--------|--------|
| Java开发 | ✓ | ✓ |
| Kotlin开发 | ✓ | ✓ |
| Maven/Gradle | ✓ | ✓ |
| Git集成 | ✓ | ✓ |
| 数据库工具 | ✗ | ✓ |
| Spring支持 | ✗ | ✓ |
| Web开发 | ✗ | ✓ |
| JavaScript | 基础 | 完整 |

---

## 二、安装方法

### Windows安装

1. 访问 https://www.jetbrains.com/idea/download/
2. 选择社区版或旗舰版
3. 下载安装包
4. 运行安装程序
5. 选择安装选项：
   - 创建桌面快捷方式
   - 添加到PATH
   - 关联.java文件

### macOS安装

**方法一：官网下载**
1. 访问 https://www.jetbrains.com/idea/download/
2. 下载macOS版本
3. 打开dmg文件，拖动到Applications

**方法二：Homebrew安装**
```bash
# 社区版
brew install --cask intellij-idea-ce

# 旗舰版
brew install --cask intellij-idea
```

### Linux安装

**方法一：Snap安装**
```bash
# 社区版
sudo snap install intellij-idea-community --classic

# 旗舰版
sudo snap install intellij-idea-ultimate --classic
```

**方法二：Tar包安装**
```bash
# 下载并解压
tar -xzf ideaIC-2026.1.tar.gz

# 运行
cd idea-IC-*/bin
./idea.sh
```

---

## 三、基本使用

### 创建项目

**新建Java项目：**
1. File → New → Project
2. 选择"New Project"
3. 配置项目：
   - 项目名称
   - 项目位置
   - 语言：Java
   - 构建系统：IntelliJ / Maven / Gradle
   - JDK版本
4. 点击Create

**新建Maven项目：**
1. File → New → Project
2. 选择"Maven"
3. 选择JDK
4. 填写GroupId、ArtifactId
5. 点击Create

### 界面布局

| 区域 | 说明 |
|------|------|
| 项目视图 | 左侧文件树 |
| 编辑区 | 代码编辑区域 |
| 结构视图 | 当前文件结构 |
| 工具窗口 | 底部和右侧面板 |
| 导航栏 | 顶部导航 |

### 运行项目

**运行Java类：**
1. 打开包含main方法的类
2. 点击行号旁的绿色运行按钮
3. 或右键 → Run 'ClassName.main()'

**配置运行：**
1. Run → Edit Configurations
2. 点击"+"添加配置
3. 配置参数：
   - Main class
   - VM options
   - Program arguments
   - Working directory

### 调试项目

**设置断点：**
- 点击行号左侧，添加红色断点

**启动调试：**
1. 点击调试图标（虫子）
2. 或右键 → Debug 'ClassName.main()'

**调试控制：**
- Step Over (F8)：单步跳过
- Step Into (F7)：单步进入
- Step Out (Shift+F8)：跳出
- Resume (F9)：继续执行

---

## 四、常用快捷键

### 通用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 查找操作 | Ctrl+Shift+A | Cmd+Shift+A |
| 查找文件 | Ctrl+Shift+N | Cmd+Shift+O |
| 查找类 | Ctrl+N | Cmd+O |
| 全局搜索 | Ctrl+Shift+F | Cmd+Shift+F |
| 最近文件 | Ctrl+E | Cmd+E |
| 项目视图 | Alt+1 | Cmd+1 |

### 编辑快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 格式化代码 | Ctrl+Alt+L | Cmd+Option+L |
| 优化导入 | Ctrl+Alt+O | Ctrl+Option+O |
| 重命名 | Shift+F6 | Shift+F6 |
| 提取变量 | Ctrl+Alt+V | Cmd+Option+V |
| 提取方法 | Ctrl+Alt+M | Cmd+Option+M |
| 复制行 | Ctrl+D | Cmd+D |
| 删除行 | Ctrl+Y | Cmd+Delete |

### 导航快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 跳转到定义 | Ctrl+B | Cmd+B |
| 查看定义 | Ctrl+Shift+I | Option+Space |
| 返回 | Ctrl+Alt+Left | Cmd+[ |
| 前进 | Ctrl+Alt+Right | Cmd+] |
| 查看文件结构 | Ctrl+F12 | Cmd+F12 |

### 调试快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 调试 | Shift+F9 | Shift+F9 |
| 单步跳过 | F8 | F8 |
| 单步进入 | F7 | F7 |
| 单步跳出 | Shift+F8 | Shift+F8 |
| 继续 | F9 | F9 |

---

## 五、Java开发配置

### JDK配置

**添加JDK：**
1. File → Project Structure → Project
2. 选择SDK
3. 或点击"Add SDK" → "Download JDK"

**多JDK版本：**
1. File → Project Structure → SDKs
2. 点击"+"添加多个JDK
3. 项目可切换不同版本

### Maven配置

**设置Maven：**
1. Settings → Build, Execution, Deployment → Build Tools → Maven
2. 配置Maven home path
3. 配置settings.xml
4. 配置本地仓库路径

**Maven操作：**
- 右键pom.xml → Maven → Reload Project
- Maven面板 → 执行生命周期命令

### 代码风格

**设置代码风格：**
1. Settings → Editor → Code Style → Java
2. 配置缩进、空格、大括号等

**导入代码风格：**
1. Settings → Editor → Code Style
2. 点击齿轮 → Import Scheme

---

## 六、Spring Boot开发

### 创建Spring Boot项目

**方法一：New Project**
1. File → New → Project
2. 选择"Spring Initializr"
3. 配置项目信息
4. 选择依赖
5. 点击Create

**方法二：网站生成**
1. 访问 https://start.spring.io/
2. 配置项目
3. 生成并下载
4. 在IDEA中打开

### Spring Boot功能

**自动配置：**
- 自动补全配置属性
- 配置文件提示
- 配置类导航

**运行Spring Boot：**
1. 打开主类（@SpringBootApplication）
2. 点击运行按钮
3. 或使用Spring Boot Dashboard

### 数据库工具（旗舰版）

**连接数据库：**
1. Database面板 → "+" → Data Source
2. 选择数据库类型
3. 输入连接信息
4. 测试连接

**执行SQL：**
1. 右键数据库 → New → Query Console
2. 编写SQL
3. 执行查询

---

## 七、Git集成

### 基本操作

**克隆仓库：**
1. File → New → Project from Version Control
2. 输入仓库URL
3. 选择本地目录
4. Clone

**提交更改：**
1. Commit面板（Alt+9 / Cmd+9）
2. 选择要提交的文件
3. 输入提交信息
4. 点击Commit

**推送和拉取：**
- Push：Ctrl+Shift+K / Cmd+Shift+K
- Pull：VCS → Update Project

### 分支管理

**创建分支：**
1. Git → New Branch
2. 输入分支名
3. Create

**切换分支：**
1. 点击右下角分支名
2. 选择分支
3. Checkout

**合并分支：**
1. Git → Merge Changes
2. 选择要合并的分支
3. Merge

---

## 八、实用技巧

### 代码模板

**Live Templates：**
1. Settings → Editor → Live Templates
2. 选择Java分组
3. 输入缩写触发

**常用模板：**
- `psvm`：public static void main
- `sout`：System.out.println
- `fori`：for循环
- `ifn`：if (xxx == null)

### 代码检查

**查看问题：**
- Problems面板显示所有警告和错误
- 点击跳转到问题位置

**快速修复：**
- Alt+Enter / Option+Enter
- 选择修复方案

### 重构

**常用重构：**
| 操作 | 快捷键 |
|------|--------|
| 重命名 | Shift+F6 |
| 提取变量 | Ctrl+Alt+V / Cmd+Option+V |
| 提取方法 | Ctrl+Alt+M / Cmd+Option+M |
| 提取常量 | Ctrl+Alt+C / Cmd+Option+C |
| 内联变量 | Ctrl+Alt+N / Cmd+Option+N |

---

## 九、常见问题

### Q: 如何提高IDEA性能？

1. 增加内存：
   - Help → Edit Custom VM Options
   - 修改 `-Xmx` 参数

2. 排除目录：
   - 右键目录 → Mark Directory as → Excluded

3. 禁用插件：
   - Settings → Plugins

### Q: 如何导入Eclipse项目？

1. File → New → Project from Existing Sources
2. 选择Eclipse项目目录
3. 选择"Import project from external model"
4. 选择Eclipse
5. 完成导入

### Q: 如何解决Maven依赖下载慢？

配置国内镜像：
```xml
<!-- settings.xml -->
<mirror>
  <id>aliyun</id>
  <mirrorOf>central</mirrorOf>
  <name>Aliyun Maven</name>
  <url>https://maven.aliyun.com/repository/public</url>
</mirror>
```

---

## 十、学习资源

- [IntelliJ IDEA官网](https://www.jetbrains.com/idea/)
- [IntelliJ IDEA文档](https://www.jetbrains.com/help/idea/)
- [IntelliJ IDEA博客](https://blog.jetbrains.com/idea/)
- [JetBrains Academy](https://www.jetbrains.com/academy/)

---

---

[← 上一篇](01-VS Code后端开发.md) | [返回目录](../README.md) | [下一篇 →](03-PyCharm.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照IntelliJ IDEA官网最新发布*
