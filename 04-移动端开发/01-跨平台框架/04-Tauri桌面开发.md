# Tauri桌面开发

> **Tauri桌面开发**：Rust驱动的桌面应用框架

> **文档版本**：v1.0  
> **更新时间**：2026-04-29  
> **官方文档**：[Tauri官网](https://tauri.app/zh-cn/) | [GitHub](https://github.com/tauri-apps/tauri)

Tauri是一个使用Web技术构建桌面应用的框架，后端使用Rust，前端支持任意框架。

> ⚠️ **时效性说明**：本文档基于 Tauri 2.5（2026年4月发布）编写。Tauri 2.x 相比 1.x 有重大架构变化，部分API可能不同。

---

## 一、是什么

Tauri是一个用于构建小巧、快速二进制程序的框架，支持所有主流桌面和移动平台。

### 核心特点

| 特点 | 说明 |
|------|------|
| 体积小 | 最小应用小于600KB |
| 安全性 | Rust内存安全保证 |
| 性能高 | 原生WebView渲染 |
| 框架无关 | 支持任意前端框架 |
| 跨平台 | Windows、macOS、Linux、移动端 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 桌面应用 | Windows/macOS/Linux应用 |
| 系统工具 | 轻量级系统工具 |
| 开发工具 | IDE插件、CLI工具 |
| 企业应用 | 内部管理系统 |

### 与Electron对比

| 特性 | Tauri | Electron |
|------|-------|----------|
| 打包体积 | < 600KB | ~150MB |
| 内存占用 | 低 | 高 |
| 后端语言 | Rust | Node.js |
| 渲染引擎 | 系统WebView | Chromium |
| 学习曲线 | 中等 | 低 |

---

## 二、环境搭建

### 2.1 前置要求

#### Windows

```powershell
# 安装Microsoft Edge WebView2（Windows 10/11已预装）
# 如需手动安装：https://developer.microsoft.com/en-us/microsoft-edge/webview2/

# 安装Visual Studio Build Tools
# 下载地址：https://visualstudio.microsoft.com/visual-cpp-build-tools/
# 选择"使用C++的桌面开发"工作负载

# 安装Rust
# 方式一：使用rustup-init.exe
# 下载地址：https://rustup.rs/

# 方式二：使用winget
winget install Rustlang.Rustup

# 验证安装
rustc --version
cargo --version
```

#### macOS

```bash
# 安装Xcode Command Line Tools
xcode-select --install

# 安装Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 配置环境变量
source $HOME/.cargo/env

# 验证安装
rustc --version
cargo --version
```

#### Linux

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install libwebkit2gtk-4.1-dev \
    build-essential \
    curl \
    wget \
    libssl-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev

# Fedora
sudo dnf install webkit2gtk4.1-devel \
    openssl-devel \
    curl \
    wget \
    libappindicator-gtk3-devel \
    librsvg2-devel

# Arch
sudo pacman -S webkit2gtk-4.1 \
    base-devel \
    curl \
    wget \
    openssl \
    libayatana-appindicator \
    librsvg

# 安装Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# 验证安装
rustc --version
cargo --version
```

### 2.2 创建项目

#### 使用create-tauri-app（推荐）

```bash
# 使用npm
npm create tauri-app@latest

# 使用yarn
yarn create tauri-app

# 使用pnpm
pnpm create tauri-app

# 使用cargo
cargo install create-tauri-app
cargo tauri-app
```

交互式选择：
1. 输入项目名称
2. 选择包管理器（npm/yarn/pnpm/bun/deno）
3. 选择前端框架（Vue/React/Svelte/Vanilla等）
4. 选择UI模板

#### 手动添加到现有项目

```bash
# 在现有前端项目中
npm install -D @tauri-apps/cli

# 初始化Tauri
npx tauri init

# 这会创建 src-tauri 目录
```

### 2.3 项目结构

```
my-tauri-app/
├── src/                    # 前端源代码
│   ├── main.ts             # 入口文件
│   ├── App.vue             # Vue组件（如使用Vue）
│   └── assets/             # 静态资源
├── src-tauri/              # Tauri后端代码
│   ├── src/
│   │   ├── main.rs         # Rust入口
│   │   └── lib.rs          # Rust库
│   ├── icons/              # 应用图标
│   ├── tauri.conf.json     # Tauri配置
│   ├── Cargo.toml          # Rust依赖
│   └── build.rs            # 构建脚本
├── package.json
├── vite.config.ts          # Vite配置（如使用Vite）
└── tsconfig.json
```

### 2.4 运行项目

```bash
# 开发模式
npm run tauri dev

# 或
npx tauri dev

# 构建生产版本
npm run tauri build
```

---

## 三、基本使用

### 3.1 Tauri配置

```json
// src-tauri/tauri.conf.json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "My App",
  "version": "1.0.0",
  "identifier": "com.example.myapp",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:1420",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "withGlobalTauri": true,
    "windows": [
      {
        "title": "My App",
        "width": 800,
        "height": 600,
        "resizable": true,
        "fullscreen": false,
        "center": true,
        "minWidth": 400,
        "minHeight": 300
      }
    ],
    "security": {
      "csp": null
    }
  },
  "bundle": {
    "active": true,
    "targets": "all",
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ]
  }
}
```

### 3.2 调用Rust后端

#### 定义Rust命令

```rust
// src-tauri/src/lib.rs
use tauri::command;

#[command]
fn greet(name: &str) -> String {
    format!("Hello, {}! Welcome to Tauri.", name)
}

#[command]
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[command]
async fn fetch_data() -> Result<String, String> {
    // 异步操作
    Ok("Data fetched successfully".to_string())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![greet, add, fetch_data])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

#### 前端调用

```typescript
// src/main.ts
import { invoke } from '@tauri-apps/api/core';

// 同步调用
async function callGreet() {
  const result = await invoke<string>('greet', { name: 'World' });
  console.log(result); // "Hello, World! Welcome to Tauri."
}

// 带参数调用
async function callAdd() {
  const sum = await invoke<number>('add', { a: 10, b: 20 });
  console.log(sum); // 30
}

// 异步调用
async function callFetchData() {
  try {
    const data = await invoke<string>('fetch_data');
    console.log(data);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

### 3.3 窗口管理

```typescript
import { getCurrentWindow, Window } from '@tauri-apps/api/window';

// 获取当前窗口
const window = getCurrentWindow();

// 窗口操作
async function windowOperations() {
  // 最小化
  await window.minimize();
  
  // 最大化
  await window.maximize();
  
  // 取消最大化
  await window.unmaximize();
  
  // 切换最大化
  await window.toggleMaximize();
  
  // 关闭窗口
  await window.close();
  
  // 显示窗口
  await window.show();
  
  // 隐藏窗口
  await window.hide();
  
  // 设置标题
  await window.setTitle('New Title');
  
  // 设置大小
  await window.setSize({ width: 1024, height: 768 });
  
  // 设置位置
  await window.setPosition({ x: 100, y: 100 });
  
  // 居中
  await window.center();
}

// 创建新窗口
async function createNewWindow() {
  const webview = new Window('my-label', {
    url: '/new-page',
    title: 'New Window',
    width: 800,
    height: 600
  });
}

// 监听窗口事件
async function listenWindowEvents() {
  await window.onCloseRequested(({ payload }) => {
    console.log('Window closing');
  });
  
  await window.onResized(({ payload }) => {
    console.log('Window resized:', payload);
  });
  
  await window.onMoved(({ payload }) => {
    console.log('Window moved:', payload);
  });
}
```

### 3.4 文件系统操作

```typescript
import { readTextFile, writeTextFile, readDir, createDir, removeDir, removeFile } from '@tauri-apps/plugin-fs';

// 读取文本文件
async function readFile(path: string) {
  const contents = await readTextFile(path);
  return contents;
}

// 写入文本文件
async function writeFile(path: string, contents: string) {
  await writeTextFile(path, contents);
}

// 读取目录
async function listDirectory(path: string) {
  const entries = await readDir(path);
  return entries;
}

// 创建目录
async function createDirectory(path: string) {
  await createDir(path, { recursive: true });
}

// 删除目录
async function deleteDirectory(path: string) {
  await removeDir(path, { recursive: true });
}

// 删除文件
async function deleteFile(path: string) {
  await removeFile(path);
}
```

### 3.5 对话框

```typescript
import { open, save, message, ask, confirm } from '@tauri-apps/plugin-dialog';

// 打开文件对话框
async function openFile() {
  const selected = await open({
    multiple: false,
    filters: [
      { name: 'Images', extensions: ['png', 'jpg', 'jpeg'] },
      { name: 'All Files', extensions: ['*'] }
    ]
  });
  
  if (selected) {
    console.log('Selected file:', selected);
  }
}

// 打开多文件
async function openMultipleFiles() {
  const selected = await open({
    multiple: true,
    directory: false
  });
  
  if (Array.isArray(selected)) {
    console.log('Selected files:', selected);
  }
}

// 选择目录
async function selectDirectory() {
  const selected = await open({
    directory: true
  });
  
  if (selected) {
    console.log('Selected directory:', selected);
  }
}

// 保存对话框
async function saveFile() {
  const path = await save({
    defaultPath: 'untitled.txt',
    filters: [
      { name: 'Text', extensions: ['txt'] }
    ]
  });
  
  if (path) {
    console.log('Save to:', path);
  }
}

// 消息对话框
async function showMessage() {
  await message('Operation completed!', { title: 'Success', type: 'info' });
}

// 询问对话框
async function showAsk() {
  const answer = await ask('Are you sure?', { title: 'Confirm' });
  console.log(answer); // true or false
}

// 确认对话框
async function showConfirm() {
  const answer = await confirm('Delete this file?', { 
    title: 'Confirm Delete',
    type: 'warning'
  });
  console.log(answer);
}
```

### 3.6 系统托盘

```typescript
import { TrayIcon, TrayIconId } from '@tauri-apps/api/tray';
import { Menu } from '@tauri-apps/api/menu';

async function setupTray() {
  const menu = await Menu.new({
    items: [
      { id: 'show', text: 'Show Window' },
      { id: 'hide', text: 'Hide Window' },
      { id: 'quit', text: 'Quit' }
    ]
  });
  
  const tray = await TrayIcon.new({
    menu,
    menuOnLeftClick: true,
    icon: 'icons/icon.png',
    tooltip: 'My App',
    action: (event) => {
      if (event.type === 'click') {
        console.log('Tray clicked');
      }
    }
  });
}
```

---

## 四、打包发布

### 4.1 Windows打包

```bash
# 构建Windows安装包
npm run tauri build

# 输出位置
# src-tauri/target/release/bundle/
```

#### NSIS安装程序配置

```json
// src-tauri/tauri.conf.json
{
  "bundle": {
    "windows": {
      "nsis": {
        "installerIcon": "icons/icon.ico",
        "headerImage": "icons/header.bmp",
        "sidebarImage": "icons/sidebar.bmp",
        "license": "LICENSE",
        "installMode": "currentUser",
        "languages": ["SimpChinese", "English"]
      }
    }
  }
}
```

#### MSI安装程序

```json
// src-tauri/tauri.conf.json
{
  "bundle": {
    "windows": {
      "wix": {
        "language": "zh-CN"
      }
    }
  }
}
```

### 4.2 macOS打包

```bash
# 构建macOS应用
npm run tauri build

# 输出位置
# src-tauri/target/release/bundle/macos/
```

#### DMG配置

```json
// src-tauri/tauri.conf.json
{
  "bundle": {
    "macOS": {
      "frameworks": [],
      "minimumSystemVersion": "10.13",
      "exceptionDomain": "",
      "signingIdentity": null,
      "entitlements": null
    }
  }
}
```

#### 代码签名

```bash
# 需要Apple Developer账号
# 配置签名身份
export APPLE_SIGNING_IDENTITY="Developer ID Application: Your Name (XXXXXXXXXX)"

# 构建并签名
npm run tauri build
```

### 4.3 Linux打包

```bash
# 构建Linux包
npm run tauri build

# 输出多种格式
# - .deb (Debian/Ubuntu)
# - .AppImage (通用)
# - .rpm (Fedora/RHEL)
```

#### 配置

```json
// src-tauri/tauri.conf.json
{
  "bundle": {
    "linux": {
      "deb": {
        "depends": ["libwebkit2gtk-4.1-0"]
      },
      "appimage": {
        "bundleMediaFramework": false
      }
    }
  }
}
```

### 4.4 自动更新

```bash
# 安装更新插件
npm install @tauri-apps/plugin-updater
```

```rust
// src-tauri/src/lib.rs
fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_updater::Builder::new().build())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```typescript
// 前端检查更新
import { check } from '@tauri-apps/plugin-updater';

async function checkForUpdates() {
  const update = await check();
  
  if (update) {
    console.log('New version available:', update.version);
    
    let downloaded = 0;
    let contentLength = 0;
    
    await update.downloadAndInstall((event) => {
      switch (event.event) {
        case 'Started':
          contentLength = event.data.contentLength;
          console.log('Download started');
          break;
        case 'Progress':
          downloaded += event.data.chunkLength;
          console.log(`Downloaded ${downloaded} of ${contentLength}`);
          break;
        case 'Finished':
          console.log('Download finished');
          break;
      }
    });
  }
}
```

---

## 五、插件系统

### 5.1 官方插件

```bash
# 文件系统插件
npm install @tauri-apps/plugin-fs

# 对话框插件
npm install @tauri-apps/plugin-dialog

# 剪贴板插件
npm install @tauri-apps/plugin-clipboard-manager

# Shell插件
npm install @tauri-apps/plugin-shell

# HTTP客户端插件
npm install @tauri-apps/plugin-http

# 通知插件
npm install @tauri-apps/plugin-notification

# 进程插件
npm install @tauri-apps/plugin-process

# 自动更新插件
npm install @tauri-apps/plugin-updater
```

### 5.2 使用插件

```rust
// src-tauri/src/lib.rs
fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_clipboard_manager::init())
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_http::init())
        .plugin(tauri_plugin_notification::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### 5.3 创建自定义插件

```bash
# 使用CLI创建插件
cargo tauri plugin init my-plugin
```

```rust
// src-tauri/plugins/my-plugin/src/lib.rs
use tauri::plugin::{Builder, Tauri};
use tauri::Runtime;

pub struct MyPlugin<R: Runtime> {
    // 插件状态
}

impl<R: Runtime> MyPlugin<R> {
    pub fn init() -> Self {
        Self {}
    }
}

pub fn init<R: Runtime>() -> impl Fn(Tauri<R>) -> Tauri<R> {
    |app| {
        // 初始化逻辑
        app
    }
}
```

---

## 六、安全配置

### 6.1 内容安全策略

```json
// src-tauri/tauri.conf.json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; img-src 'self' https: data:; style-src 'self' 'unsafe-inline'"
    }
  }
}
```

### 6.2 权限配置

```json
// src-tauri/capabilities/default.json
{
  "$schema": "https://schema.tauri.app/capability/2",
  "identifier": "default",
  "description": "Default capabilities for the app",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:default",
    "dialog:default",
    "shell:allow-open"
  ]
}
```

### 6.3 命令权限

```rust
// src-tauri/src/lib.rs
use tauri::command;

#[command]
#[tauri::command(permission = "allow-greet")]
fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}
```

---

## 七、调试技巧

### 7.1 开发者工具

```typescript
// 打开开发者工具
import { getCurrentWindow } from '@tauri-apps/api/window';

async function openDevTools() {
  const window = getCurrentWindow();
  await window.openDevTools();
}
```

### 7.2 日志调试

```rust
// src-tauri/src/lib.rs
use log::{info, error, debug};

#[command]
fn debug_example() {
    debug!("Debug message");
    info!("Info message");
    error!("Error message");
}
```

```bash
# 运行时查看日志
RUST_LOG=debug npm run tauri dev
```

### 7.3 常见问题排查

```bash
# 清理构建缓存
cargo clean
rm -rf node_modules
npm install

# 检查Rust版本
rustc --version
cargo --version

# 更新Tauri CLI
npm update @tauri-apps/cli

# 查看详细错误
RUST_BACKTRACE=1 npm run tauri dev
```

---

## 八、学习资源

### 官方资源

- [Tauri官网](https://tauri.app/zh-cn/)
- [Tauri文档](https://tauri.app/zh-cn/start/)
- [Tauri GitHub](https://github.com/tauri-apps/tauri)
- [Awesome Tauri](https://github.com/tauri-apps/awesome-tauri)

### 学习路径

```
Rust基础 → Tauri入门 → 前端集成 → 插件开发 → 打包发布
```

### 推荐教程

| 教程 | 说明 |
|------|------|
| Tauri官方指南 | 快速入门 |
| Rust官方教程 | Rust语言基础 |
| Tauri Examples | 示例项目 |

---

## 九、常见问题

### Q1: 编译速度慢？

```toml
# 使用更快的链接器
# src-tauri/.cargo/config.toml
[target.x86-64-pc-windows-msvc]
linker = "rust-lld.exe"

[target.x86-64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=lld"]
```

### Q2: WebView版本问题？

```bash
# Windows: 确保已安装Edge WebView2
# 下载地址：https://developer.microsoft.com/en-us/microsoft-edge/webview2/

# Linux: 确保已安装webkit2gtk
sudo apt install libwebkit2gtk-4.1-dev
```

### Q3: 图标不显示？

```bash
# 生成图标
npm run tauri icon /path/to/icon.png

# 或手动放置图标到 src-tauri/icons/
```

### Q4: 签名问题？

```bash
# Windows: 配置代码签名证书
# macOS: 配置Apple Developer证书

# 临时禁用签名（仅开发测试）
# tauri.conf.json
{
  "bundle": {
    "windows": {
      "signCommand": null
    }
  }
}
```

---

## 文档信息

| 项目 | 内容 |
|------|------|
| 文档版本 | v1.0 |
| 更新时间 | 2026-04-29 |
| 维护者 | 互联网开发科技树项目组 |
| Tauri版本 | 2.5 (2026年4月) |
| Rust要求 | >= 1.70 |

[← 上一篇](03-Capacitor跨平台.md) | 

> ⚠️ **提示**：本文档会随Tauri版本更新而调整，请关注官方文档获取最新信息。

[← 上一篇](03-Capacitor跨平台.md) | [返回目录](../README.md)
