# VS Code编辑器

> **VS Code编辑器**：微软开源代码编辑器

> **最新版本**：1.99 (2026年4月)
> **维护状态**：活跃
> **官方文档**：[VS Code官网](https://code.visualstudio.com/)

---

## 一、工具简介

Visual Studio Code（简称VS Code）是微软开发的免费、开源代码编辑器，支持Windows、macOS和Linux平台。它是目前最流行的前端开发编辑器，拥有丰富的扩展生态系统。

### 核心功能

| 功能 | 说明 |
|------|------|
| 智能代码补全 | IntelliSense智能提示 |
| 代码调试 | 内置调试器，支持断点调试 |
| Git集成 | 内置Git版本控制 |
| 扩展系统 | 丰富的插件市场 |
| 终端集成 | 内置终端，无需切换窗口 |
| 多语言支持 | 支持JavaScript、TypeScript、Python等 |

---

## 二、安装方法

### Windows安装

1. 访问官网下载页面：https://code.visualstudio.com/
2. 点击"Download for Windows"
3. 运行下载的安装程序
4. 安装选项建议：
   - 勾选"添加到PATH"
   - 勾选"添加'通过Code打开'到右键菜单"
   - 勾选"在此处打开Code"选项
5. 完成安装

### macOS安装

**方法一：官网下载**
1. 访问 https://code.visualstudio.com/
2. 下载macOS版本
3. 打开dmg文件，拖动到Applications文件夹

**方法二：Homebrew安装**
```bash
brew install --cask visual-studio-code
```

### Linux安装

**Ubuntu/Debian：**
```bash
# 方法一：Snap安装
sudo snap install code --classic

# 方法二：apt安装
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code
```

**CentOS/RHEL/Fedora：**
```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code
```

---

## 三、基本使用

### 启动与界面

**命令行启动：**
```bash
# 打开当前目录
code .

# 打开指定文件
code filename.js

# 打开指定目录
code /path/to/project

# 新窗口打开
code -n .
```

**界面布局：**

| 区域 | 说明 |
|------|------|
| 活动栏 | 左侧图标栏，切换不同面板 |
| 侧边栏 | 文件浏览器、搜索、Git等 |
| 编辑区 | 代码编辑区域 |
| 面板区 | 终端、输出、问题、调试控制台 |
| 状态栏 | 底部状态信息 |

### 文件操作

**新建文件：**
- 快捷键：`Ctrl+N` (Windows/Linux) / `Cmd+N` (macOS)
- 菜单：File → New File

**打开文件：**
- 快捷键：`Ctrl+O` / `Cmd+O`
- 菜单：File → Open File

**保存文件：**
- 快捷键：`Ctrl+S` / `Cmd+S`
- 另存为：`Ctrl+Shift+S` / `Cmd+Shift+S`

**打开文件夹：**
- 快捷键：`Ctrl+K Ctrl+O` / `Cmd+K Cmd+O`
- 菜单：File → Open Folder

### 编辑操作

**多光标编辑：**
```bash
# 添加光标
Alt+Click (Windows/Linux)
Option+Click (macOS)

# 在上方添加光标
Ctrl+Alt+Up / Cmd+Option+Up

# 在下方添加光标
Ctrl+Alt+Down / Cmd+Option+Down

# 选中所有相同词
Ctrl+Shift+L / Cmd+Shift+L

# 选中下一个相同词
Ctrl+D / Cmd+D
```

**代码格式化：**
```bash
# 格式化文档
Shift+Alt+F / Shift+Option+F

# 格式化选中内容
Ctrl+K Ctrl+F / Cmd+K Cmd+F
```

### 搜索与替换

**文件内搜索：**
- 快捷键：`Ctrl+F` / `Cmd+F`
- 支持正则表达式
- 支持大小写敏感

**全局搜索：**
- 快捷键：`Ctrl+Shift+F` / `Cmd+Shift+F`
- 在整个项目中搜索

**文件搜索：**
- 快捷键：`Ctrl+P` / `Cmd+P`
- 快速打开文件

---

## 四、常用快捷键

### 通用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 命令面板 | Ctrl+Shift+P | Cmd+Shift+P |
| 文件搜索 | Ctrl+P | Cmd+P |
| 全局搜索 | Ctrl+Shift+F | Cmd+Shift+F |
| 打开终端 | Ctrl+` | Cmd+` |
| 切换侧边栏 | Ctrl+B | Cmd+B |
| 分屏 | Ctrl+\ | Cmd+\ |
| 关闭文件 | Ctrl+W | Cmd+W |
| 关闭窗口 | Ctrl+Shift+W | Cmd+Shift+W |

### 编辑快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 复制行 | Ctrl+C（无选中） | Cmd+C（无选中） |
| 剪切行 | Ctrl+X（无选中） | Cmd+X（无选中） |
| 删除行 | Ctrl+Shift+K | Cmd+Shift+K |
| 移动行上 | Alt+Up | Option+Up |
| 移动行下 | Alt+Down | Option+Down |
| 复制行上 | Shift+Alt+Up | Shift+Option+Up |
| 复制行下 | Shift+Alt+Down | Shift+Option+Down |
| 注释切换 | Ctrl+/ | Cmd+/ |
| 块注释 | Shift+Alt+A | Shift+Option+A |

### 导航快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 跳转到定义 | F12 | F12 |
| 查看定义 | Alt+F12 | Option+F12 |
| 跳转到行 | Ctrl+G | Ctrl+G |
| 返回上一位置 | Alt+Left | Ctrl+- |
| 前进下一位置 | Alt+Right | Ctrl+Shift+- |

---

## 五、前端开发配置

### 必备插件

**ESLint - 代码检查**
```bash
# 安装
code --install-extension dbaeumer.vscode-eslint

# 配置 .eslintrc.js
module.exports = {
  env: {
    browser: true,
    es2021: true,
    node: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
  ],
  rules: {
    // 自定义规则
  },
};
```

**Prettier - 代码格式化**
```bash
# 安装
code --install-extension esbenp.prettier-vscode

# 配置 .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

**其他推荐插件：**

| 插件 | 说明 |
|------|------|
| Auto Rename Tag | 自动重命名HTML/JSX标签 |
| Path Intellisense | 路径自动补全 |
| GitLens | Git增强工具 |
| Live Server | 本地开发服务器 |
| Tailwind CSS IntelliSense | Tailwind智能提示 |
| Material Icon Theme | 文件图标主题 |
| Chinese Language Pack | 中文语言包 |

### settings.json配置

```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.wordWrap": "on",
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "terminal.integrated.fontSize": 14,
  "workbench.colorTheme": "Default Dark+",
  "workbench.iconTheme": "material-icon-theme",
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  }
}
```

### 调试配置

**launch.json配置：**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}"
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Node.js",
      "program": "${workspaceFolder}/index.js"
    }
  ]
}
```

---

## 六、实用技巧

### 代码片段

**创建自定义代码片段：**
1. File → Preferences → User Snippets
2. 选择语言（如javascript.json）
3. 添加代码片段

**React组件片段示例：**
```json
{
  "React Functional Component": {
    "prefix": "rfc",
    "body": [
      "import React from 'react';",
      "",
      "const ${1:ComponentName} = () => {",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  );",
      "};",
      "",
      "export default ${1:ComponentName};"
    ],
    "description": "Create a React functional component"
  }
}
```

### 工作区

**创建工作区：**
1. File → Save Workspace As
2. 保存为 .code-workspace 文件

**多根工作区：**
```json
{
  "folders": [
    { "path": "./frontend" },
    { "path": "./backend" }
  ],
  "settings": {
    "editor.formatOnSave": true
  }
}
```

### 终端使用

**内置终端快捷键：**
- 打开终端：`Ctrl+` ` / `Cmd+` `
- 新建终端：`Ctrl+Shift+` ` / `Cmd+Shift+` `
- 切换终端：`Ctrl+PageDown/PageUp`

**终端配置：**
```json
{
  "terminal.integrated.defaultProfile.windows": "PowerShell",
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.defaultProfile.linux": "bash"
}
```

---

## 七、常见问题

### Q: 如何重置VS Code设置？

**方法一：删除用户设置文件**
- Windows: `%APPDATA%\Code\User\settings.json`
- macOS: `~/Library/Application Support/Code/User/settings.json`
- Linux: `~/.config/Code/User/settings.json`

**方法二：命令面板**
1. 按 `Ctrl+Shift+P` / `Cmd+Shift+P`
2. 输入 "Open Settings (JSON)"
3. 删除所有内容，保存

### Q: 如何禁用自动更新？

在 settings.json 中添加：
```json
{
  "update.mode": "none"
}
```

### Q: 如何提高VS Code启动速度？

1. 禁用不必要的插件
2. 排除大型文件夹：
```json
{
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/dist/**": true,
    "**/.git/**": true
  }
}
```

---

## 八、学习资源

- [VS Code官网](https://code.visualstudio.com/)
- [VS Code文档](https://code.visualstudio.com/docs)
- [VS Code键盘快捷键](https://code.visualstudio.com/docs/getstarted/keybindings)
- [VS Code插件市场](https://marketplace.visualstudio.com/vscode)

---

---

[← 上一篇](01-Chrome DevTools.md) | [返回目录](../README.md) | [下一篇 →](03-WebStorm IDE.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照VS Code官网最新发布*
