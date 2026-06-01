# VS Code后端开发

> **VS Code后端开发**：多语言后端开发编辑器配置

> **最新版本**：1.99 (2026年4月)
> **维护状态**：活跃
> **官方文档**：[VS Code官网](https://code.visualstudio.com/)

---

## 一、工具简介

VS Code支持多种后端开发语言，通过扩展可以配置Node.js、Python、Go、Java等开发环境。本文档介绍后端开发的配置和使用方法。

### 支持的后端语言

| 语言 | 扩展 | 说明 |
|------|------|------|
| Node.js | 内置 | JavaScript/TypeScript运行时 |
| Python | Python扩展 | Python开发 |
| Go | Go扩展 | Go语言开发 |
| Java | Java扩展包 | Java开发 |
| .NET | C#扩展 | C#/.NET开发 |

---

## 二、Node.js开发配置

### 安装扩展

```bash
# 安装Node.js扩展
code --install-extension ms-vscode.vscode-typescript-next
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

### 配置调试

**launch.json配置：**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Program",
      "skipFiles": ["<node_internals>/**"],
      "program": "${workspaceFolder}/index.js"
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Launch via npm",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "console": "integratedTerminal"
    }
  ]
}
```

### 常用配置

**settings.json：**
```json
{
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

---

## 三、Python开发配置

### 安装扩展

```bash
# 安装Python扩展
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-python.debugpy
```

### 配置Python解释器

**方法一：命令面板**
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. 输入"Python: Select Interpreter"
3. 选择Python解释器

**方法二：状态栏**
- 点击底部状态栏的Python版本
- 选择解释器

### 配置调试

**launch.json配置：**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: Current File",
      "type": "debugpy",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    },
    {
      "name": "Python: FastAPI",
      "type": "debugpy",
      "request": "launch",
      "module": "uvicorn",
      "args": ["main:app", "--reload"],
      "console": "integratedTerminal"
    },
    {
      "name": "Python: Django",
      "type": "debugpy",
      "request": "launch",
      "program": "${workspaceFolder}/manage.py",
      "args": ["runserver"],
      "console": "integratedTerminal"
    }
  ]
}
```

### 虚拟环境

**创建虚拟环境：**
```bash
# venv
python -m venv .venv

# 激活虚拟环境
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

**选择虚拟环境：**
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. "Python: Select Interpreter"
3. 选择.venv中的解释器

---

## 四、Go开发配置

### 安装扩展

```bash
# 安装Go扩展
code --install-extension golang.go
```

### 安装Go工具

```bash
# 安装Go开发工具
go install golang.org/x/tools/gopls@latest
go install github.com/go-delve/delve/cmd/dlv@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
```

### 配置调试

**launch.json配置：**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch Package",
      "type": "go",
      "request": "launch",
      "mode": "auto",
      "program": "${workspaceFolder}"
    },
    {
      "name": "Launch File",
      "type": "go",
      "request": "launch",
      "mode": "auto",
      "program": "${file}"
    }
  ]
}
```

### 常用配置

**settings.json：**
```json
{
  "go.useLanguageServer": true,
  "gopls": {
    "ui.diagnostic.staticcheck": true
  },
  "go.lintTool": "staticcheck",
  "go.formatTool": "gofmt"
}
```

---

## 五、Java开发配置

### 安装扩展

```bash
# 安装Java扩展包
code --install-extension vscjava.vscode-java-pack
```

### 扩展包包含

| 扩展 | 说明 |
|------|------|
| Language Support for Java | Java语言支持 |
| Debugger for Java | Java调试器 |
| Maven for Java | Maven支持 |
| Test Runner for Java | 测试运行器 |
| Project Manager for Java | 项目管理 |

### 配置JDK

**settings.json：**
```json
{
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-21",
      "path": "/path/to/jdk-21",
      "default": true
    },
    {
      "name": "JavaSE-17",
      "path": "/path/to/jdk-17"
    }
  ]
}
```

### 配置调试

**launch.json配置：**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Launch Main",
      "request": "launch",
      "mainClass": "com.example.Main"
    },
    {
      "type": "java",
      "name": "Launch Spring Boot",
      "request": "launch",
      "mainClass": "com.example.Application",
      "projectName": "myproject"
    }
  ]
}
```

### Spring Boot开发

**安装Spring扩展：**
```bash
code --install-extension vmware.vscode-spring-boot
code --install-extension vscjava.vscode-spring-initializr
code --install-extension vscjava.vscode-spring-boot-dashboard
```

**创建Spring Boot项目：**
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. "Spring Initializr: Create a Maven Project"
3. 选择Spring Boot版本
4. 选择依赖
5. 生成项目

---

## 六、数据库连接

### 安装扩展

```bash
# 安装SQL工具
code --install-extension mtxr.sqltools
code --install-extension mtxr.sqltools-driver-mysql
code --install-extension mtxr.sqltools-driver-pg
```

### 连接数据库

**配置连接：**
1. 点击左侧SQLTools图标
2. 点击"Add New Connection"
3. 选择数据库类型
4. 输入连接信息
5. 测试连接

**连接配置示例：**
```json
{
  "sqltools.connections": [
    {
      "previewLimit": 50,
      "driver": "MySQL",
      "name": "Local MySQL",
      "server": "localhost",
      "port": 3306,
      "database": "mydb",
      "username": "root",
      "password": "password"
    }
  ]
}
```

---

## 七、Docker集成

### 安装扩展

```bash
# 安装Docker扩展
code --install-extension ms-azuretools.vscode-docker
```

### Docker操作

**常用操作：**
- 查看容器：左侧Docker面板
- 启动/停止容器：右键容器
- 查看日志：右键 → View Logs
- 进入容器：右键 → Attach Shell

**Docker Compose：**
- 右键docker-compose.yml → Compose Up
- 右键docker-compose.yml → Compose Down

---

## 八、常用快捷键

### 调试快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 开始调试 | F5 | F5 |
| 单步跳过 | F10 | F10 |
| 单步进入 | F11 | F11 |
| 单步跳出 | Shift+F11 | Shift+F11 |
| 继续 | F5 | F5 |
| 停止 | Shift+F5 | Shift+F5 |
| 切换断点 | F9 | F9 |

### 终端快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 打开终端 | Ctrl+` | Cmd+` |
| 新建终端 | Ctrl+Shift+` | Cmd+Shift+` |
| 分割终端 | Ctrl+Shift+5 | Cmd+Shift+5 |

---

## 九、学习资源

- [VS Code Node.js](https://code.visualstudio.com/docs/nodejs/nodejs-tutorial)
- [VS Code Python](https://code.visualstudio.com/docs/python/python-tutorial)
- [VS Code Go](https://code.visualstudio.com/docs/languages/go)
- [VS Code Java](https://code.visualstudio.com/docs/java/java-tutorial)

---

---

[返回目录](../README.md) | [下一篇 →](02-IntelliJ IDEA.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照VS Code官网最新发布*
