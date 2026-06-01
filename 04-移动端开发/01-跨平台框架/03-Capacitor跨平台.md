# Capacitor跨平台开发

> **Capacitor跨平台**：Ionic团队跨平台原生运行时

> **文档版本**：v1.0  
> **更新时间**：2026-04-29  
> **官方文档**：[Capacitor官网](https://capacitorjs.com/) | [插件市场](https://capacitorjs.com/docs/plugins)

Capacitor是Ionic团队开发的跨平台原生运行时，让Web应用可以运行在iOS、Android和桌面端。

> ⚠️ **时效性说明**：本文档基于 Capacitor 7.0（2026年3月发布）编写。Capacitor 7.0 要求 Node.js 20+，部分API可能随版本更新变化。

---

## 一、是什么

Capacitor是一个跨平台原生运行时，使Web应用能够作为原生应用运行在移动设备上。

### 核心特点

| 特点 | 说明 |
|------|------|
| Web优先 | 使用标准Web技术构建应用 |
| 原生访问 | 完整访问原生SDK |
| 插件生态 | 丰富的官方和社区插件 |
| 框架无关 | 支持任意前端框架 |
| 热重载 | 开发时实时预览 |

### 应用场景

| 场景 | 说明 |
|------|------|
| Web转原生 | 将现有Web项目转为移动应用 |
| 混合开发 | Web + 原生混合开发 |
| 跨平台应用 | iOS、Android、Web、桌面 |
| PWA增强 | 为PWA添加原生功能 |

### 与其他框架对比

| 框架 | 渲染方式 | 性能 | 学习曲线 |
|------|----------|------|----------|
| Capacitor | WebView | 中等 | 低 |
| React Native | 原生组件 | 高 | 中等 |
| Flutter | 自绘引擎 | 高 | 中等 |

---

## 二、环境搭建

### 2.1 前置要求

| 工具 | 版本要求 | 说明 |
|------|----------|------|
| Node.js | >= 20.x | JavaScript运行环境 |
| npm/yarn/pnpm | 最新版 | 包管理器 |
| Android Studio | 最新版 | Android开发（可选） |
| Xcode | >= 15 | iOS开发（仅macOS，可选） |

### 2.2 安装Capacitor

#### 在现有项目中添加

```bash
# 安装核心依赖
npm install @capacitor/core @capacitor/cli

# 初始化Capacitor
npx cap init

# 交互式初始化
# 会提示输入：
# - App name: 应用名称
# - Web Dir: Web资源目录（如 dist、build、www）
# - App ID: 应用标识（如 com.example.app）
```

#### 创建新项目

```bash
# 使用Ionic CLI创建（推荐）
npm install -g @ionic/cli
ionic start myApp blank --type=react
cd myApp

# 添加Capacitor
ionic integrations enable capacitor

# 或使用Vue
ionic start myApp blank --type=vue

# 或使用Angular
ionic start myApp blank --type=angular
```

### 2.3 添加平台

```bash
# 添加Android平台
npm install @capacitor/android
npx cap add android

# 添加iOS平台（仅macOS）
npm install @capacitor/ios
npx cap add ios

# 添加Web平台
npm install @capacitor/browser
```

### 2.4 项目配置

```json
// capacitor.config.json 或 capacitor.config.ts
{
  "appId": "com.example.app",
  "appName": "My App",
  "webDir": "dist",
  "server": {
    "androidScheme": "https"
  },
  "plugins": {
    "SplashScreen": {
      "launchShowDuration": 2000,
      "backgroundColor": "#ffffff",
      "showSpinner": false
    }
  }
}
```

---

## 三、基本使用

### 3.1 开发流程

```bash
# 1. 构建Web项目
npm run build

# 2. 同步到原生平台
npx cap sync

# 3. 打开IDE进行开发
npx cap open android    # 打开Android Studio
npx cap open ios        # 打开Xcode

# 4. 运行应用
npx cap run android     # 运行Android
npx cap run ios         # 运行iOS
```

### 3.2 实时重载开发

```bash
# 启动开发服务器
ionic capacitor run android -l --external
ionic capacitor run ios -l --external

# 或手动配置
# 修改capacitor.config.ts
{
  "server": {
    "url": "http://192.168.1.100:8100",
    "cleartext": true
  }
}
```

### 3.3 同步命令详解

```bash
# 同步所有平台
npx cap sync

# 同步指定平台
npx cap sync android
npx cap sync ios

# 仅同步Web资源
npx cap copy

# 仅更新原生依赖
npx cap update

# 强制覆盖
npx cap sync --deployment
```

### 3.4 项目结构

```
myApp/
├── android/              # Android原生项目
│   ├── app/
│   │   └── src/main/
│   │       ├── java/
│   │       ├── res/
│   │       └── AndroidManifest.xml
├── ios/                  # iOS原生项目
│   └── App/
│       └── App/
├── src/                  # Web源代码
├── dist/                 # Web构建输出
├── capacitor.config.ts   # Capacitor配置
└── package.json
```

---

## 四、常用插件

### 4.1 相机插件

```bash
# 安装相机插件
npm install @capacitor/camera
npx cap sync
```

```typescript
import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';

// 拍照
async function takePhoto() {
  const photo = await Camera.getPhoto({
    quality: 90,
    allowEditing: true,
    resultType: CameraResultType.Uri,
    source: CameraSource.Camera
  });
  
  return photo.webPath;
}

// 从相册选择
async function selectFromGallery() {
  const photo = await Camera.getPhoto({
    quality: 90,
    resultType: CameraResultType.Uri,
    source: CameraSource.Photos
  });
  
  return photo.webPath;
}

// 选择多张图片
async function selectMultiplePhotos() {
  const photos = await Camera.pickImages({
    quality: 90,
    limit: 5
  });
  
  return photos.photos.map(p => p.webPath);
}

// 检查权限
async function checkPermissions() {
  const permissions = await Camera.checkPermissions();
  console.log(permissions);
  // { camera: 'granted', photos: 'granted' }
}

// 请求权限
async function requestPermissions() {
  const permissions = await Camera.requestPermissions();
  return permissions;
}
```

### 4.2 地理位置

```bash
# 安装地理位置插件
npm install @capacitor/geolocation
npx cap sync
```

```typescript
import { Geolocation } from '@capacitor/geolocation';

// 获取当前位置
async function getCurrentPosition() {
  const coordinates = await Geolocation.getCurrentPosition({
    enableHighAccuracy: true,
    timeout: 10000
  });
  
  return {
    latitude: coordinates.coords.latitude,
    longitude: coordinates.coords.longitude,
    accuracy: coordinates.coords.accuracy
  };
}

// 监听位置变化
async function watchPosition(callback: (position: any) => void) {
  const watchId = await Geolocation.watchPosition(
    {
      enableHighAccuracy: true,
      timeout: 10000,
      maximumAge: 0
    },
    (position, err) => {
      if (err) {
        console.error(err);
        return;
      }
      callback(position);
    }
  );
  
  return watchId;
}

// 停止监听
async function clearWatch(watchId: string) {
  await Geolocation.clearWatch({ id: watchId });
}

// 检查权限
async function checkLocationPermissions() {
  const permissions = await Geolocation.checkPermissions();
  return permissions;
}
```

### 4.3 本地存储

```bash
# 安装存储插件
npm install @capacitor/preferences
npx cap sync
```

```typescript
import { Preferences } from '@capacitor/preferences';

// 存储数据
async function setItem(key: string, value: any) {
  await Preferences.set({
    key: key,
    value: JSON.stringify(value)
  });
}

// 读取数据
async function getItem<T>(key: string): Promise<T | null> {
  const { value } = await Preferences.get({ key });
  return value ? JSON.parse(value) : null;
}

// 删除数据
async function removeItem(key: string) {
  await Preferences.remove({ key });
}

// 清空所有数据
async function clearAll() {
  await Preferences.clear();
}

// 获取所有键
async function getAllKeys() {
  const { keys } = await Preferences.keys();
  return keys;
}

// 使用示例
async function saveUser(user: any) {
  await setItem('user', user);
}

async function getUser() {
  return await getItem<{ name: string; email: string }>('user');
}
```

### 4.4 推送通知

```bash
# 安装推送通知插件
npm install @capacitor/push-notifications
npx cap sync
```

```typescript
import { PushNotifications } from '@capacitor/push-notifications';

// 初始化推送通知
async function initPushNotifications() {
  // 请求权限
  const result = await PushNotifications.requestPermissions();
  
  if (result.receive === 'granted') {
    // 注册推送
    await PushNotifications.register();
  }
}

// 监听通知事件
function setupNotificationListeners() {
  // 注册成功
  PushNotifications.addListener('registration', (token) => {
    console.log('Push registration success, token: ' + token.value);
  });
  
  // 注册失败
  PushNotifications.addListener('registrationError', (error) => {
    console.error('Push registration error: ' + JSON.stringify(error));
  });
  
  // 收到推送通知
  PushNotifications.addListener('pushNotificationReceived', (notification) => {
    console.log('Push received: ' + JSON.stringify(notification));
  });
  
  // 点击通知
  PushNotifications.addListener('pushNotificationActionPerformed', (action) => {
    console.log('Push action performed: ' + JSON.stringify(action));
  });
}

// 获取已通知列表
async function getDeliveredNotifications() {
  const { notifications } = await PushNotifications.getDeliveredNotifications();
  return notifications;
}

// 移除通知
async function removeNotifications(ids: string[]) {
  await PushNotifications.removeDeliveredNotifications({ notifications: ids.map(id => ({ id })) });
}
```

### 4.5 设备信息

```bash
# 安装设备插件
npm install @capacitor/device
npx cap sync
```

```typescript
import { Device } from '@capacitor/device';

// 获取设备信息
async function getDeviceInfo() {
  const info = await Device.getInfo();
  
  console.log('平台:', info.platform);        // 'android' | 'ios' | 'web'
  console.log('型号:', info.model);           // 设备型号
  console.log('系统:', info.operatingSystem); // 操作系统
  console.log('版本:', info.osVersion);       // 系统版本
  console.log('厂商:', info.manufacturer);    // 制造商
  
  return info;
}

// 获取设备ID
async function getDeviceId() {
  const { identifier } = await Device.getId();
  return identifier;
}

// 获取电池信息
async function getBatteryInfo() {
  const info = await Device.getBatteryInfo();
  
  console.log('电量:', info.batteryLevel);     // 0-1
  console.log('充电中:', info.isCharging);     // boolean
  
  return info;
}

// 获取语言设置
async function getLanguageCode() {
  const { value } = await Device.getLanguageCode();
  return value; // 'zh-CN', 'en-US', etc.
}
```

### 4.6 网络状态

```bash
# 安装网络插件
npm install @capacitor/network
npx cap sync
```

```typescript
import { Network } from '@capacitor/network';

// 获取网络状态
async function getNetworkStatus() {
  const status = await Network.getStatus();
  
  console.log('已连接:', status.connected);
  console.log('连接类型:', status.connectionType); // 'wifi' | 'cellular' | 'none'
  
  return status;
}

// 监听网络变化
function watchNetwork(callback: (status: any) => void) {
  Network.addListener('networkStatusChange', (status) => {
    console.log('网络状态变化:', status);
    callback(status);
  });
}
```

---

## 五、原生插件开发

### 5.1 创建自定义插件

```bash
# 使用CLI创建插件
npx cap plugin:generate

# 交互式输入：
# - Plugin name: 插件名称
# - Plugin ID: 插件标识
# - Plugin description: 插件描述
# - Git repository: Git仓库地址
```

### 5.2 插件项目结构

```
my-plugin/
├── src/
│   ├── definitions.ts      # TypeScript类型定义
│   ├── index.ts            # 插件入口
│   └── web.ts              # Web实现
├── android/
│   └── src/main/java/com/example/
│       └── MyPlugin.java   # Android实现
├── ios/
│   └── Plugin/
│       └── MyPlugin.swift  # iOS实现
├── package.json
├── README.md
└── CapacitorMyPlugin.podspec
```

### 5.3 定义插件接口

```typescript
// src/definitions.ts
export interface MyPlugin {
  echo(options: { value: string }): Promise<{ value: string }>;
  getValue(): Promise<{ value: string }>;
}

export interface MyPluginPlugin {
  echo(options: { value: string }): Promise<{ value: string }>;
  getValue(): Promise<{ value: string }>;
}
```

```typescript
// src/index.ts
import { registerPlugin } from '@capacitor/core';
import type { MyPluginPlugin } from './definitions';

const MyPlugin = registerPlugin<MyPluginPlugin>('MyPlugin', {
  web: () => import('./web').then(m => new m.MyPluginWeb()),
});

export * from './definitions';
export { MyPlugin };
```

### 5.4 Web实现

```typescript
// src/web.ts
import { WebPlugin } from '@capacitor/core';
import type { MyPluginPlugin } from './definitions';

export class MyPluginWeb extends WebPlugin implements MyPluginPlugin {
  async echo(options: { value: string }): Promise<{ value: string }> {
    console.log('ECHO', options);
    return options;
  }

  async getValue(): Promise<{ value: string }> {
    return { value: 'Hello from Web!' };
  }
}
```

### 5.5 Android实现

```java
// android/src/main/java/com/example/MyPlugin.java
package com.example;

import com.getcapacitor.JSObject;
import com.getcapacitor.Plugin;
import com.getcapacitor.PluginCall;
import com.getcapacitor.PluginMethod;
import com.getcapacitor.annotation.CapacitorPlugin;

@CapacitorPlugin(name = "MyPlugin")
public class MyPlugin extends Plugin {

    @PluginMethod
    public void echo(PluginCall call) {
        String value = call.getString("value");
        
        JSObject ret = new JSObject();
        ret.put("value", value);
        call.resolve(ret);
    }

    @PluginMethod
    public void getValue(PluginCall call) {
        JSObject ret = new JSObject();
        ret.put("value", "Hello from Android!");
        call.resolve(ret);
    }
}
```

### 5.6 iOS实现

```swift
// ios/Plugin/MyPlugin.swift
import Foundation
import Capacitor

@objc(MyPlugin)
public class MyPlugin: Plugin {

    @objc func echo(_ call: CAPPluginCall) {
        let value = call.getString("value") ?? ""
        
        call.resolve([
            "value": value
        ])
    }

    @objc func getValue(_ call: CAPPluginCall) {
        call.resolve([
            "value": "Hello from iOS!"
        ])
    }
}
```

### 5.7 使用自定义插件

```typescript
import { MyPlugin } from 'my-plugin';

// 调用插件方法
async function usePlugin() {
  const result = await MyPlugin.echo({ value: 'Hello' });
  console.log(result.value); // 'Hello'
  
  const value = await MyPlugin.getValue();
  console.log(value.value); // 'Hello from iOS/Android/Web!'
}
```

---

## 六、打包发布

### 6.1 Android打包

```bash
# 构建Web项目
npm run build

# 同步到Android
npx cap sync android

# 打开Android Studio
npx cap open android
```

在Android Studio中：
1. Build -> Generate Signed Bundle/APK
2. 选择APK或App Bundle
3. 创建或选择签名密钥
4. 选择release构建变体
5. 构建完成后在 `android/app/release/` 找到APK

#### 命令行打包

```bash
# 进入Android目录
cd android

# 构建Release APK
./gradlew assembleRelease

# 输出位置
# android/app/build/outputs/apk/release/app-release.apk
```

### 6.2 iOS打包

```bash
# 构建Web项目
npm run build

# 同步到iOS
npx cap sync ios

# 打开Xcode
npx cap open ios
```

在Xcode中：
1. 选择目标设备为 "Any iOS Device"
2. Product -> Archive
3. 在Organizer中选择Archive并点击Distribute App
4. 选择分发方式（App Store、Ad Hoc等）

### 6.3 配置签名

#### Android签名

```json
// capacitor.config.json
{
  "android": {
    "buildOptions": {
      "release": {
        "signingType": "apksigner",
        "keystorePath": "path/to/keystore.jks",
        "keystorePassword": "password",
        "keystoreAlias": "alias",
        "keystoreAliasPassword": "aliasPassword"
      }
    }
  }
}
```

#### iOS签名

在Xcode中配置：
1. 选择项目 -> Signing & Capabilities
2. 选择Team
3. 配置Bundle Identifier
4. Xcode会自动管理签名

---

## 七、调试技巧

### 7.1 Android调试

```bash
# 查看日志
npx cap run android --livereload --external

# 或使用adb
adb logcat | grep -i capacitor
```

使用Chrome DevTools：
1. 在Chrome中打开 `chrome://inspect`
2. 找到你的WebView
3. 点击inspect打开DevTools

### 7.2 iOS调试

使用Safari Web Inspector：
1. Safari -> 开发 -> 模拟器/设备
2. 选择WebView进行调试

使用Xcode：
1. 打开Xcode
2. 运行应用
3. 查看控制台日志

### 7.3 常见问题排查

```bash
# 清理并重新构建
npx cap sync android --deployment
npx cap sync ios --deployment

# 检查配置
npx cap config

# 更新插件
npm update
npx cap update
```

---

## 八、学习资源

### 官方资源

- [Capacitor官网](https://capacitorjs.com/)
- [Capacitor文档](https://capacitorjs.com/docs)
- [插件市场](https://capacitorjs.com/docs/plugins)
- [Ionic框架](https://ionicframework.com/)

### 学习路径

```
Web基础 → Capacitor入门 → 插件使用 → 原生开发 → 打包发布
```

### 推荐教程

| 教程 | 说明 |
|------|------|
| Ionic Academy | Ionic官方教程 |
| Capacitor官方指南 | 快速入门 |
| YouTube教程 | 视频教程 |

---

## 九、常见问题

### Q1: 同步后原生代码丢失？

```bash
# 不要直接修改android/ios目录下的文件
# 应该使用插件或配置文件

# 如果需要修改原生代码，创建插件
npx cap plugin:generate
```

### Q2: 插件不生效？

```bash
# 确保已同步
npx cap sync

# 检查插件是否正确安装
npm list @capacitor/camera

# 清理并重新安装
rm -rf node_modules
npm install
npx cap sync
```

### Q3: 白屏问题？

```bash
# 检查webDir配置
# capacitor.config.json
{
  "webDir": "dist"  // 确保路径正确
}

# 检查路由配置
# 使用HashRouter或配置服务器重定向
```

### Q4: 权限问题？

```xml
<!-- Android: android/app/src/main/AndroidManifest.xml -->
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

---

## 文档信息

| 项目 | 内容 |
|------|------|
| 文档版本 | v1.0 |
| 更新时间 | 2026-04-29 |
| 维护者 | 互联网开发科技树项目组 |
| Capacitor版本 | 7.0 (2026年3月) |
| Node.js要求 | >= 20.x |

[← 上一篇](02-React Native开发.md) |  | [下一篇 →](04-Tauri桌面开发.md)

> ⚠️ **提示**：本文档会随Capacitor版本更新而调整，请关注官方文档获取最新信息。

[← 上一篇](02-React Native开发.md) | [返回目录](../README.md) | [下一篇 →](04-Tauri桌面开发.md)
