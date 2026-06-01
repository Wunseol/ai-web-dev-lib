# PyCharm

> **PyCharm**：JetBrains专业Python开发IDE

> **最新版本**：2026.1
> **维护状态**：活跃
> **官方文档**：[PyCharm官网](https://www.jetbrains.com/pycharm/)

---

## 一、工具简介

PyCharm是JetBrains公司开发的Python IDE，分为社区版（免费）和专业版（付费）。它是Python开发最流行的IDE之一，功能强大，智能程度高。

### 版本对比

| 功能 | 社区版 | 专业版 |
|------|--------|--------|
| Python开发 | ✓ | ✓ |
| 调试器 | ✓ | ✓ |
| 代码检查 | ✓ | ✓ |
| Git集成 | ✓ | ✓ |
| 数据库工具 | ✗ | ✓ |
| Django支持 | ✗ | ✓ |
| Flask支持 | ✗ | ✓ |
| 科学工具 | ✗ | ✓ |

---

## 二、安装方法

### Windows安装

1. 访问 https://www.jetbrains.com/pycharm/download/
2. 选择社区版或专业版
3. 下载安装包
4. 运行安装程序
5. 选择安装选项

### macOS安装

**方法一：官网下载**
1. 访问 https://www.jetbrains.com/pycharm/download/
2. 下载macOS版本
3. 打开dmg文件，拖动到Applications

**方法二：Homebrew安装**
```bash
# 社区版
brew install --cask pycharm-ce

# 专业版
brew install --cask pycharm
```

### Linux安装

**方法一：Snap安装**
```bash
# 社区版
sudo snap install pycharm-community --classic

# 专业版
sudo snap install pycharm-professional --classic
```

**方法二：Tar包安装**
```bash
# 下载并解压
tar -xzf pycharm-community-2026.1.tar.gz

# 运行
cd pycharm-community-*/bin
./pycharm.sh
```

---

## 三、基本使用

### 创建项目

**新建Python项目：**
1. File → New → Project
2. 配置项目：
   - 项目名称和位置
   - 解释器类型：
     - Project venv（推荐）
     - Base conda
     - System interpreter
   - Python版本
3. 点击Create

**打开现有项目：**
1. File → Open
2. 选择项目目录
3. 选择信任项目
4. 配置解释器

### 配置解释器

**添加解释器：**
1. Settings → Project → Python Interpreter
2. 点击"Add Interpreter"
3. 选择类型：
   - Virtualenv Environment
   - Conda Environment
   - System Interpreter
   - Pipenv Environment

**创建虚拟环境：**
1. Add Interpreter → Add Local Interpreter
2. 选择Virtualenv
3. 配置位置和基础解释器
4. 点击OK

### 安装包

**方法一：Settings**
1. Settings → Project → Python Interpreter
2. 点击"+"按钮
3. 搜索包名
4. 点击Install Package

**方法二：终端**
```bash
# 在PyCharm终端中
pip install package_name

# 或使用requirements.txt
pip install -r requirements.txt
```

**方法三：requirements.txt**
1. 右键requirements.txt
2. Install All Packages

### 运行代码

**运行Python文件：**
1. 打开.py文件
2. 右键 → Run 'filename'
3. 或点击行号旁的绿色运行按钮

**运行配置：**
1. Run → Edit Configurations
2. 点击"+"添加配置
3. 配置参数：
   - Script path
   - Parameters
   - Environment variables
   - Working directory

### 调试代码

**设置断点：**
- 点击行号左侧，添加红色断点

**启动调试：**
1. 点击调试图标
2. 或右键 → Debug 'filename'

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
| 全局搜索 | Ctrl+Shift+F | Cmd+Shift+F |
| 最近文件 | Ctrl+E | Cmd+E |
| 项目视图 | Alt+1 | Cmd+1 |
| 终端 | Alt+F12 | Option+F12 |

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
| 查看表达式 | Alt+F8 | Option+F8 |

---

## 五、Django开发（专业版）

### 创建Django项目

1. File → New → Project
2. 选择"Django"
3. 配置项目：
   - 项目名称
   - 解释器
   - More Settings：
     - Application name
     - Templates folder
4. 点击Create

### Django功能

**管理命令：**
- Tools → Run manage.py task
- 输入命令：migrate、createsuperuser等

**运行Django：**
1. 配置运行：
   - Run → Edit Configurations
   - 添加Django server
2. 点击运行

**模板支持：**
- 模板语法高亮
- 模板标签补全
- 模板调试

### 数据库模型

**创建模型：**
```python
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    created_at = models.DateTimeField(auto_now_add=True)
```

**迁移操作：**
1. Tools → Run manage.py task
2. makemigrations
3. migrate

---

## 六、Flask开发（专业版）

### 创建Flask项目

1. File → New → Project
2. 选择"Flask"
3. 配置项目和解释器
4. 点击Create

### Flask功能

**运行Flask：**
```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(debug=True)
```

**调试Flask：**
1. 设置断点
2. 以Debug模式运行
3. 访问路由触发断点

---

## 七、数据库工具（专业版）

### 连接数据库

1. Database面板 → "+" → Data Source
2. 选择数据库类型：
   - MySQL
   - PostgreSQL
   - SQLite
   - MongoDB
3. 输入连接信息
4. 测试连接

### 执行SQL

1. 右键数据库 → New → Query Console
2. 编写SQL
3. 执行查询

### 数据库操作

| 操作 | 方法 |
|------|------|
| 查看表 | 双击表名 |
| 编辑数据 | 双击单元格 |
| 添加行 | 点击"+"按钮 |
| 删除行 | 点击"-"按钮 |

---

## 八、Git集成

### 基本操作

**克隆仓库：**
1. File → New → Project from Version Control
2. 输入仓库URL
3. Clone

**提交更改：**
1. Commit面板（Alt+9 / Cmd+9）
2. 选择文件
3. 输入提交信息
4. Commit

**推送和拉取：**
- Push：Ctrl+Shift+K / Cmd+Shift+K
- Pull：VCS → Update Project

---

## 九、实用技巧

### 代码模板

**Live Templates：**
1. Settings → Editor → Live Templates
2. 选择Python分组
3. 输入缩写触发

**常用模板：**
- `main`：if __name__ == '__main__':
- `iter`：for循环
- `dict`：字典推导式
- `list`：列表推导式

### 代码检查

**查看问题：**
- Problems面板显示警告和错误
- 点击跳转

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
| 内联变量 | Ctrl+Alt+N / Cmd+Option+N |

### 科学模式

**启用科学模式：**
1. View → Scientific Mode
2. 显示科学工具窗口

**功能：**
- 变量查看器
- 图表显示
- 文档查看

---

## 十、常见问题

### Q: 如何解决包安装失败？

1. 检查网络连接
2. 使用国内镜像：
```bash
pip install package_name -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### Q: 如何配置代码风格？

1. Settings → Editor → Code Style → Python
2. 配置缩进、空格等
3. 可导入Google/PEP8风格

### Q: 如何提高PyCharm性能？

1. 增加内存：
   - Help → Edit Custom VM Options
   - 修改 `-Xmx` 参数

2. 排除目录：
   - 右键目录 → Mark Directory as → Excluded

---

## 十一、学习资源

- [PyCharm官网](https://www.jetbrains.com/pycharm/)
- [PyCharm文档](https://www.jetbrains.com/help/pycharm/)
- [PyCharm博客](https://blog.jetbrains.com/pycharm/)
- [Python教程](https://www.jetbrains.com/pycharm/learn/)

---

---

[← 上一篇](02-IntelliJ IDEA.md) | [返回目录](../README.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照PyCharm官网最新发布*
