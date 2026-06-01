# WebStorm IDE

> **WebStorm IDE**：JetBrains专业前端开发IDE

> **最新版本**：2026.1
> **维护状态**：活跃
> **官方文档**：[WebStorm官网](https://www.jetbrains.com/webstorm/)

---

## 一、工具简介

WebStorm是JetBrains公司开发的专业前端开发IDE，功能强大，开箱即用。它内置了前端开发所需的大部分工具，无需额外配置。

### 核心功能

| 功能 | 说明 |
|------|------|
| 智能代码补全 | 针对JavaScript、TypeScript深度优化 |
| 内置调试器 | 支持浏览器和Node.js调试 |
| 版本控制 | 内置Git、GitHub集成 |
| 构建工具 | 支持Webpack、Vite等 |
| 测试工具 | 内置测试运行器 |
| 数据库工具 | 内置数据库客户端 |

### 版本说明

- **免费试用**：30天免费试用
- **付费许可**：个人版/企业版订阅
- **开源许可**：开源项目可申请免费许可

---

## 二、安装方法

### Windows安装

1. 访问 https://www.jetbrains.com/webstorm/download/
2. 下载Windows安装包
3. 运行安装程序
4. 选择安装路径和选项
5. 完成安装

### macOS安装

**方法一：官网下载**
1. 访问 https://www.jetbrains.com/webstorm/download/
2. 下载macOS版本
3. 打开dmg文件，拖动到Applications

**方法二：Homebrew安装**
```bash
brew install --cask webstorm
```

### Linux安装

**方法一：Snap安装**
```bash
sudo snap install webstorm --classic
```

**方法二：Tar包安装**
```bash
# 下载tar包
wget https://download.jetbrains.com/webstorm/WebStorm-2026.1.tar.gz

# 解压
tar -xzf WebStorm-2026.1.tar.gz

# 运行
cd WebStorm-2026.1/bin
./webstorm.sh
```

### 激活方式

1. **试用激活**：选择"Start Trial"，登录JetBrains账户
2. **许可证激活**：输入购买许可证
3. **开源许可**：申请开源项目免费许可

---

## 三、基本使用

### 创建项目

**新建项目：**
1. File → New → Project
2. 选择项目类型：
   - Empty Project（空项目）
   - React App
   - Vue.js
   - Angular
   - Next.js
3. 设置项目路径
4. 点击Create

**打开现有项目：**
1. File → Open
2. 选择项目目录
3. 点击OK

### 界面布局

| 区域 | 说明 |
|------|------|
| 项目视图 | 左侧文件树 |
| 编辑区 | 代码编辑区域 |
| 工具窗口 | 底部和右侧面板 |
| 导航栏 | 顶部导航 |
| 状态栏 | 底部状态信息 |

### 运行项目

**配置运行：**
1. 点击右上角"Add Configuration"
2. 点击"+"添加配置
3. 选择运行类型（npm、Node.js等）
4. 配置参数
5. 点击运行按钮

**运行React项目：**
```bash
# 在Terminal中运行
npm start

# 或配置npm运行
# Package.json → scripts → start
```

### 调试项目

**设置断点：**
1. 在代码行号左侧点击，添加红色断点
2. 点击调试按钮（虫子图标）
3. 代码会在断点处暂停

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
| 终端 | Alt+F12 | Option+F12 |

### 编辑快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 格式化代码 | Ctrl+Alt+L | Cmd+Option+L |
| 优化导入 | Ctrl+Alt+O | Ctrl+Option+O |
| 重命名 | Shift+F6 | Shift+F6 |
| 提取变量 | Ctrl+Alt+V | Cmd+Option+V |
| 提取函数 | Ctrl+Alt+M | Cmd+Option+M |
| 复制行 | Ctrl+D | Cmd+D |
| 删除行 | Ctrl+Y | Cmd+Delete |
| 移动行上 | Alt+Shift+Up | Option+Shift+Up |
| 移动行下 | Alt+Shift+Down | Option+Shift+Down |

### 导航快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 跳转到定义 | Ctrl+B | Cmd+B |
| 查看定义 | Ctrl+Shift+I | Option+Space |
| 返回 | Ctrl+Alt+Left | Cmd+[ |
| 前进 | Ctrl+Alt+Right | Cmd+] |
| 查看文件结构 | Ctrl+F12 | Cmd+F12 |

---

## 五、前端开发配置

### JavaScript/TypeScript配置

**启用TypeScript：**
1. Settings → Languages & Frameworks → TypeScript
2. 选择TypeScript版本
3. 启用TypeScript Language Service

**ESLint配置：**
1. Settings → Languages & Frameworks → JavaScript → Code Quality Tools → ESLint
2. 启用Automatic ESLint configuration
3. 或手动指定配置文件路径

**Prettier配置：**
1. Settings → Languages & Frameworks → JavaScript → Prettier
2. 启用On save格式化
3. 选择Prettier包路径

### React开发

**创建React项目：**
1. File → New → Project
2. 选择React
3. 配置项目名称和路径
4. 选择模板（JavaScript/TypeScript）
5. 点击Create

**React支持功能：**
- JSX/TSX语法高亮
- 组件导航
- Props自动补全
- Hooks支持

### Vue开发

**安装Vue插件：**
1. Settings → Plugins
2. 搜索"Vue.js"
3. 安装并重启

**Vue支持功能：**
- 单文件组件支持
- 模板语法高亮
- Props和Events补全
- Vuex/Pinia支持

### 代码风格配置

**设置代码风格：**
1. Settings → Editor → Code Style
2. 选择语言（JavaScript/TypeScript）
3. 配置缩进、空格等

**导入代码风格：**
```javascript
// .editorconfig
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

---

## 六、实用技巧

### 代码模板

**使用Live Templates：**
1. Settings → Editor → Live Templates
2. 选择语言分组
3. 输入缩写触发

**React组件模板：**
```javascript
// 输入 rfc 然后按Tab
import React from 'react';

const ComponentName = () => {
  return (
    <div>
      
    </div>
  );
};

export default ComponentName;
```

### 多光标编辑

**创建多光标：**
- Alt+Click (Windows/Linux)
- Option+Click (macOS)

**选择下一个相同：**
- Alt+J (Windows/Linux)
- Ctrl+G (macOS)

### 本地历史

**查看文件历史：**
1. 右键文件 → Local History → Show History
2. 查看修改记录
3. 可恢复到任意版本

### 数据库工具

**连接数据库：**
1. Database面板 → "+" → Data Source
2. 选择数据库类型
3. 输入连接信息
4. 测试连接

---

## 七、常见问题

### Q: 如何提高WebStorm性能？

1. 增加内存：
   - Help → Edit Custom VM Options
   - 修改 `-Xmx` 参数（如 `-Xmx2048m`）

2. 排除目录：
   - 右键node_modules → Mark Directory as → Excluded

3. 禁用不需要的插件：
   - Settings → Plugins

### Q: 如何导入VS Code设置？

WebStorm不支持直接导入VS Code设置，但可以：
1. 导入代码风格配置
2. 手动配置快捷键
3. 安装对应的插件

### Q: 如何配置Git？

1. Settings → Version Control → Git
2. 设置Git可执行文件路径
3. 配置GitHub账户
4. 测试连接

---

## 八、学习资源

- [WebStorm官网](https://www.jetbrains.com/webstorm/)
- [WebStorm文档](https://www.jetbrains.com/help/webstorm/)
- [WebStorm博客](https://blog.jetbrains.com/webstorm/)
- [JetBrains插件市场](https://plugins.jetbrains.com/webstorm)

---

---

[← 上一篇](02-VS Code编辑器.md) | [返回目录](../README.md) | [下一篇 →](04-Figma设计工具.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照WebStorm官网最新发布*
