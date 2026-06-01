# Android Studio

> **Android Studio**：Google官方Android开发IDE

> **最新版本**：2026.1 (Ladybug)
> **维护状态**：活跃
> **官方文档**：[Android Studio官网](https://developer.android.com/studio)

---

## 一、工具简介

Android Studio是Google官方的Android开发IDE，基于IntelliJ IDEA，是Android应用开发的标准工具。

### 核心功能

| 功能 | 说明 |
|------|------|
| 代码编辑 | Java/Kotlin智能补全 |
| 布局编辑器 | 可视化UI设计 |
| 模拟器 | Android设备模拟 |
| 调试器 | 应用调试工具 |
| 性能分析 | CPU、内存、网络分析 |
| Gradle构建 | 灵活的构建系统 |

---

## 二、安装方法

### Windows安装

1. 访问 https://developer.android.com/studio
2. 下载安装包
3. 运行安装程序
4. 选择组件：
   - Android Studio
   - Android Virtual Device
5. 选择安装位置
6. 完成安装

### macOS安装

1. 访问 https://developer.android.com/studio
2. 下载dmg文件
3. 打开dmg，拖动到Applications
4. 首次启动时下载SDK

### Linux安装

**方法一：Snap安装**
```bash
sudo snap install android-studio --classic
```

**方法二：Tar包安装**
```bash
# 解压
tar -xzf android-studio-*.tar.gz

# 运行
cd android-studio/bin
./studio.sh
```

### SDK配置

**首次启动：**
1. 启动Android Studio
2. 进入Setup Wizard
3. 选择Standard安装类型
4. 下载SDK和模拟器

**手动配置SDK：**
1. Settings → Appearance & Behavior → System Settings → Android SDK
2. 选择SDK位置
3. 选择SDK版本下载

---

## 三、基本使用

### 创建项目

**新建项目：**
1. File → New → New Project
2. 选择项目模板：
   - Empty Activity（推荐）
   - Empty Views Activity
   - Bottom Navigation Activity
3. 配置项目：
   - Name：项目名称
   - Package name：包名
   - Save location：保存位置
   - Language：Java/Kotlin
   - Minimum SDK：最低SDK版本
4. 点击Finish

### 界面布局

| 区域 | 说明 |
|------|------|
| 项目视图 | 左侧文件树 |
| 编辑区 | 代码/布局编辑 |
| 工具窗口 | 底部和右侧面板 |
| 工具栏 | 顶部操作按钮 |
| 状态栏 | 底部状态信息 |

### 运行项目

**使用模拟器：**
1. 点击设备下拉框
2. 选择"Device Manager"
3. 创建或选择模拟器
4. 点击运行按钮

**使用真机：**
1. 手机开启开发者选项和USB调试
2. 连接电脑
3. 在设备下拉框中选择设备
4. 点击运行

### 模拟器配置

**创建模拟器：**
1. Tools → Device Manager
2. 点击"Create Device"
3. 选择设备型号：
   - Phone：手机
   - Tablet：平板
   - TV：电视
   - Wear：手表
4. 选择系统镜像：
   - 下载需要的版本
   - x86-64镜像更快
5. 配置AVD：
   - 名称
   - 启动方向
   - 网络配置
6. 点击Finish

**模拟器操作：**
- 旋转：Ctrl+F11 / Ctrl+F12
- 截图：Ctrl+S
- 返回：Esc
- Home：Home键
- 最近：Ctrl+Shift+P

---

## 四、常用快捷键

### 通用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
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
| 查看定义 | Ctrl+B | Cmd+B |
| 快速修复 | Alt+Enter | Option+Enter |

### 运行调试

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 运行 | Shift+F10 | Ctrl+R |
| 调试 | Shift+F9 | Ctrl+D |
| 单步跳过 | F8 | F8 |
| 单步进入 | F7 | F7 |
| 继续 | F9 | F9 |

---

## 五、布局编辑器

### 使用设计视图

**打开布局：**
1. 双击res/layout/*.xml文件
2. 切换到Design标签

**添加组件：**
1. 从Palette拖动组件
2. 放置到布局中
3. 调整属性

**常用布局：**

| 布局 | 说明 |
|------|------|
| ConstraintLayout | 约束布局（推荐） |
| LinearLayout | 线性布局 |
| FrameLayout | 帧布局 |
| RelativeLayout | 相对布局 |

### 约束布局

**添加约束：**
1. 选中组件
2. 拖动约束手柄
3. 连接到父布局或其他组件

**常用属性：**
```xml
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## 六、调试技巧

### 断点调试

**设置断点：**
- 点击代码行号左侧

**启动调试：**
1. 点击调试图标
2. 或右键 → Debug 'app'

**调试控制：**
- Step Over (F8)：单步跳过
- Step Into (F7)：单步进入
- Step Out (Shift+F8)：跳出

### Logcat日志

**查看日志：**
1. 底部Logcat面板
2. 选择设备和应用
3. 选择日志级别

**过滤日志：**
```bash
# 按标签过滤
tag:MyTag

# 按级别过滤
level:ERROR

# 按关键词过滤
keyword

# 组合过滤
tag:MyTag level:ERROR
```

**代码中输出日志：**
```java
// Java
Log.d("TAG", "Debug message");
Log.e("TAG", "Error message");
```

```kotlin
// Kotlin
Log.d("TAG", "Debug message")
Log.e("TAG", "Error message")
```

### 布局检查器

**查看布局：**
1. Tools → Layout Inspector
2. 选择进程
3. 查看视图层级

---

## 七、Gradle构建

### 项目结构

```
project/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   └── build.gradle
├── gradle/
├── build.gradle
└── settings.gradle
```

### build.gradle配置

**项目级build.gradle：**
```groovy
plugins {
    id 'com.android.application' version '8.7.0' apply false
    id 'com.android.library' version '8.7.0' apply false
    id 'org.jetbrains.kotlin.android' version '2.0.0' apply false
}
```

**应用级build.gradle：**
```groovy
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.example.myapp'
    compileSdk 35

    defaultConfig {
        applicationId "com.example.myapp"
        minSdk 24
        targetSdk 35
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.15.0'
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'com.google.android.material:material:1.12.0'
}
```

### 常用Gradle命令

```bash
# 编译项目
./gradlew assembleDebug

# 编译Release
./gradlew assembleRelease

# 清理项目
./gradlew clean

# 运行测试
./gradlew test

# 安装到设备
./gradlew installDebug
```

---

## 八、性能分析

### CPU Profiler

**打开CPU Profiler：**
1. View → Tool Windows → Profiler
2. 选择进程
3. 点击CPU时间线

**功能：**
- 记录方法调用
- 分析CPU使用
- 查看调用栈

### Memory Profiler

**打开Memory Profiler：**
1. Profiler面板 → Memory
2. 记录内存分配

**功能：**
- 查看内存使用
- 检测内存泄漏
- 分析对象分配

### Network Profiler

**打开Network Profiler：**
1. Profiler面板 → Network
2. 记录网络请求

**功能：**
- 查看请求时间线
- 分析请求详情
- 查看响应内容

---

## 九、常见问题

### Q: 模拟器启动慢怎么办？

1. 使用x86-64镜像
2. 启用硬件加速（HAXM/Hyper-V）
3. 分配更多内存

### Q: Gradle同步失败怎么办？

1. 检查网络连接
2. 配置国内镜像：
```groovy
// settings.gradle
pluginManagement {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
```

### Q: 如何解决SDK下载慢？

1. 配置代理
2. 使用国内镜像
3. 手动下载SDK

---

## 十、学习资源

- [Android Studio官网](https://developer.android.com/studio)
- [Android开发者文档](https://developer.android.com/docs)
- [Android Studio教程](https://developer.android.com/studio/intro)
- [Kotlin官方文档](https://kotlinlang.org/docs/)

---

---

[← 上一篇](01-Xcode.md) | [返回目录](../README.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照Android Studio官网最新发布*
