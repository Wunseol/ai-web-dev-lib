# Xcode

> **Xcode**：Apple官方iOS与macOS开发IDE

> **最新版本**：17
> **维护状态**：活跃
> **官方文档**：[Xcode官网](https://developer.apple.com/xcode/)

---

## 一、工具简介

Xcode是Apple官方的iOS/macOS开发IDE，仅支持macOS系统。它是开发Apple平台应用的标准工具。

### 核心功能

| 功能 | 说明 |
|------|------|
| 代码编辑 | Swift/Objective-C支持 |
| Interface Builder | 可视化UI设计 |
| 模拟器 | iOS/macOS设备模拟 |
| 调试器 | LLDB调试工具 |
| 性能分析 | Instruments工具 |
| 打包发布 | App Store上传 |

---

## 二、安装方法

### Mac App Store安装

1. 打开Mac App Store
2. 搜索"Xcode"
3. 点击"获取"下载
4. 等待下载完成（约10GB+）

### 命令行工具

**安装命令行工具：**
```bash
xcode-select --install
```

### 首次配置

**接受许可：**
```bash
sudo xcodebuild -license accept
```

**设置开发者目录：**
```bash
sudo xcode-select --switch /Applications/Xcode.app
```

---

## 三、基本使用

### 创建项目

**新建iOS项目：**
1. File → New → Project
2. 选择平台：iOS
3. 选择模板：
   - App（推荐）
   - Document App
   - Game
4. 配置项目：
   - Product Name：项目名称
   - Team：开发者账号
   - Organization Identifier：组织标识
   - Interface：SwiftUI / Storyboard
   - Language：Swift / Objective-C
5. 选择保存位置
6. 点击Create

### 界面布局

| 区域 | 说明 |
|------|------|
| 导航区 | 左侧文件树 |
| 编辑区 | 代码/界面编辑 |
| 实用区 | 右侧属性面板 |
| 调试区 | 底部调试面板 |
| 工具栏 | 顶部操作按钮 |

### 运行项目

**使用模拟器：**
1. 选择目标设备（顶部工具栏）
2. 点击运行按钮（播放图标）
3. 或按 `Cmd+R`

**使用真机：**
1. 连接iPhone/iPad
2. 信任此电脑
3. 选择设备
4. 点击运行

### 模拟器配置

**打开模拟器：**
- Xcode → Open Developer Tool → Simulator

**创建模拟器：**
1. File → Open Simulator
2. 选择iOS版本
3. 选择设备型号

**模拟器操作：**
- 旋转：`Cmd+Left` / `Cmd+Right`
- Home：`Cmd+Shift+H`
- 截图：`Cmd+S`
- 锁屏：`Cmd+L`

---

## 四、常用快捷键

### 通用快捷键

| 功能 | 快捷键 |
|------|--------|
| 运行 | Cmd+R |
| 停止 | Cmd+. |
| 编译 | Cmd+B |
| 清理 | Cmd+Shift+K |
| 查找文件 | Cmd+Shift+O |
| 全局搜索 | Cmd+Shift+F |
| 项目导航 | Cmd+1 |
| 显示/隐藏导航 | Cmd+0 |

### 编辑快捷键

| 功能 | 快捷键 |
|------|--------|
| 格式化代码 | Ctrl+I |
| 注释切换 | Cmd+/ |
| 删除行 | Cmd+Delete |
| 复制行 | Cmd+Option+E |
| 移动行上 | Cmd+Option+[ |
| 移动行下 | Cmd+Option+] |

### 导航快捷键

| 功能 | 快捷键 |
|------|--------|
| 跳转到定义 | Cmd+Click / Cmd+J |
| 返回 | Cmd+Ctrl+Left |
| 前进 | Cmd+Ctrl+Right |
| 查看文档 | Option+Click |

### 调试快捷键

| 功能 | 快捷键 |
|------|--------|
| 调试运行 | Cmd+Option+R |
| 单步跳过 | F6 |
| 单步进入 | F7 |
| 单步跳出 | F8 |
| 继续 | Ctrl+Cmd+Y |

---

## 五、SwiftUI开发

### 创建SwiftUI视图

```swift
import SwiftUI

struct ContentView: View {
    @State private var text = ""
    
    var body: some View {
        VStack {
            Text("Hello, World!")
                .font(.largeTitle)
                .padding()
            
            TextField("输入文字", text: $text)
                .textFieldStyle(RoundedBorderTextFieldStyle())
                .padding()
            
            Button("点击") {
                print("Button tapped: \(text)")
            }
            .buttonStyle(.borderedProminent)
        }
    }
}

#Preview {
    ContentView()
}
```

### 预览功能

**实时预览：**
- 右侧Canvas显示预览
- 自动刷新
- 支持多设备预览

**添加预览：**
```swift
#Preview {
    ContentView()
}

#Preview("Dark Mode") {
    ContentView()
        .preferredColorScheme(.dark)
}
```

### 常用组件

| 组件 | 说明 |
|------|------|
| Text | 文本显示 |
| Image | 图片显示 |
| Button | 按钮 |
| TextField | 文本输入 |
| List | 列表 |
| VStack | 垂直布局 |
| HStack | 水平布局 |
| ZStack | 层叠布局 |
| NavigationStack | 导航 |

---

## 六、调试技巧

### 断点调试

**设置断点：**
- 点击代码行号左侧

**调试控制：**
- Continue：Ctrl+Cmd+Y
- Step Over：F6
- Step Into：F7
- Step Out：F8

**条件断点：**
1. 右键断点
2. Edit Breakpoint
3. 添加条件表达式

### 控制台输出

```swift
// 基本输出
print("Debug message")

// 调试输出
debugPrint("Debug print")

// 使用OSLog
import os.log
os_log("Info message", log: .default, type: .info)
```

### 视图调试

**启用视图调试：**
1. 运行应用
2. 点击调试工具栏的视图调试按钮
3. 查看视图层级

**功能：**
- 3D视图层级
- 查看约束
- 检查视图属性

---

## 七、Interface Builder

### 使用Storyboard

**打开Storyboard：**
- 双击Main.storyboard文件

**添加控件：**
1. 打开Library（Cmd+Shift+L）
2. 搜索控件
3. 拖动到视图

**设置约束：**
1. 选中控件
2. 点击约束按钮
3. 设置约束值
4. Add Constraints

### Auto Layout

**常用约束：**
| 约束 | 说明 |
|------|------|
| Leading | 左边距 |
| Trailing | 右边距 |
| Top | 上边距 |
| Bottom | 下边距 |
| Width | 宽度 |
| Height | 高度 |
| CenterX | 水平居中 |
| CenterY | 垂直居中 |

---

## 八、打包发布

### 配置签名

**自动签名：**
1. 选择项目 → Signing & Capabilities
2. 勾选"Automatically manage signing"
3. 选择Team

**手动签名：**
1. 创建证书和描述文件
2. 在Xcode中配置

### 打包Archive

**创建Archive：**
1. Product → Archive
2. 等待编译完成
3. 在Organizer中查看

**导出IPA：**
1. 选择Archive
2. 点击"Distribute App"
3. 选择导出方式：
   - App Store Connect
   - Ad Hoc
   - Development
   - Enterprise
4. 按向导完成导出

### 上传App Store

1. 打开Transporter应用
2. 添加IPA文件
3. 点击交付
4. 在App Store Connect配置

---

## 九、性能分析

### Instruments

**打开Instruments：**
- Xcode → Open Developer Tool → Instruments

**常用工具：**
| 工具 | 说明 |
|------|------|
| Time Profiler | CPU分析 |
| Allocations | 内存分配 |
| Leaks | 内存泄漏 |
| Network | 网络分析 |
| Energy Log | 能耗分析 |

### 使用方法

1. 选择分析工具
2. 选择目标应用
3. 点击录制
4. 操作应用
5. 停止录制
6. 分析结果

---

## 十、常见问题

### Q: 模拟器运行慢怎么办？

1. 使用Metal模拟器
2. 关闭不需要的动画
3. 使用真机测试

### Q: 证书问题怎么解决？

1. 检查证书是否过期
2. 更新描述文件
3. 重新登录Apple ID

### Q: 如何解决编译错误？

1. Clean Build Folder（Cmd+Shift+K）
2. 删除DerivedData
3. 重启Xcode

---

## 十一、学习资源

- [Xcode官网](https://developer.apple.com/xcode/)
- [Apple开发者文档](https://developer.apple.com/documentation/)
- [SwiftUI教程](https://developer.apple.com/tutorials/swiftui)
- [Swift官方文档](https://swift.org/documentation/)

---

---

[返回目录](../README.md) | [下一篇 →](02-Android Studio.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照Xcode官网最新发布*
