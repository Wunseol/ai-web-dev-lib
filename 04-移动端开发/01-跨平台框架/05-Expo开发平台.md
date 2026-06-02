# Expo开发平台

> **Expo开发平台**：React Native开发首选方案，Expo Router + SDK 50+ 提供接近原生体验

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Expo](https://docs.expo.dev/)

---

## 一、Expo是什么

### 1.1 定义
Expo是一个基于React Native的移动应用开发平台，提供完整的工具链（SDK、CLI、构建服务、更新服务），让开发者无需配置原生工程即可构建、部署和迭代iOS与Android应用。Expo Router基于文件系统的路由方案已成为React Native开发的事实标准。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Expo Router | 基于文件系统的路由，支持布局、深链接、服务端渲染 |
| Expo SDK | 50+原生模块，覆盖相机、推送、支付等常用功能 |
| EAS Build | 云端构建服务，无需本地Xcode/Android Studio |
| EAS Update | OTA热更新，绕过应用商店审核快速推送修复 |
| EAS Submit | 一键提交到App Store和Google Play |
| 开发者体验 | 即时热重载、快速刷新、Expo Go快速预览 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 快速原型 | 使用Expo Go在真机上即时预览，无需构建 |
| 生产级应用 | EAS Build + 原生代码自定义，满足企业需求 |
| 跨平台统一 | 一套代码同时运行在iOS和Android |
| OTA更新 | 紧急修复无需等待商店审核，即时推送给用户 |
| 深链接与SEO | Expo Router支持服务端渲染与URL驱动的导航 |

---

## 二、核心概念

### 2.1 Expo Router
Expo Router是基于React Navigation和文件系统的路由方案，`app/`目录下的文件结构即路由结构：

```
app/
├── _layout.tsx          # 根布局
├── index.tsx            # 首页 /
├── about.tsx            # /about
├── user/
│   ├── _layout.tsx      # 用户模块布局
│   ├── [id].tsx         # /user/:id 动态路由
│   └── settings.tsx     # /user/settings
└── (tabs)/
    ├── _layout.tsx      # Tab导航布局
    ├── home.tsx         # Tab首页
    └── profile.tsx      # Tab个人页
```

### 2.2 Expo SDK模块
Expo SDK提供丰富的原生模块，无需link原生依赖：

| 模块 | 功能 | 模块 | 功能 |
|------|------|------|------|
| expo-camera | 相机与扫码 | expo-notifications | 推送通知 |
| expo-location | 定位服务 | expo-image-picker | 图片选择 |
| expo-secure-store | 加密存储 | expo-font | 自定义字体 |
| expo-splash-screen | 启动屏 | expo-status-bar | 状态栏控制 |
| expo-updates | OTA更新 | expo-dev-client | 自定义开发客户端 |

### 2.3 EAS（Expo Application Services）
EAS是Expo的云服务平台，提供三大核心能力：

| 服务 | 功能 |
|------|------|
| EAS Build | 云端构建iOS/Android，支持自定义原生代码 |
| EAS Update | 推送JavaScript更新，用户无需更新APP |
| EAS Submit | 自动化提交到App Store和Google Play |

---

## 三、技术对比

| 特性 | Expo | React Native CLI | Flutter |
|------|------|------------------|---------|
| 开发效率 | 极高（零配置） | 中（需配置原生工程） | 高 |
| 原生模块 | SDK 50+开箱即用 | 需手动link | 需写Plugin |
| OTA更新 | EAS Update原生支持 | CodePush（第三方） | 有限支持 |
| 路由方案 | Expo Router（文件系统） | React Navigation | GoRouter |
| 原生代码访问 | Config Plugin / Dev Client | 完全访问 | 完全访问 |
| 构建方式 | EAS Build云端 | 本地Xcode/Gradle | 本地构建 |
| 语言 | TypeScript/JavaScript | TypeScript/JavaScript | Dart |

---

## 四、快速上手

### 4.1 安装
```bash
npx create-expo-app@latest my-app --template tabs
cd my-app
```

### 4.2 路由配置
```tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
    return (
        <Stack screenOptions={{ headerStyle: { backgroundColor: '#007AFF' } }}>
            <Stack.Screen name="index" options={{ title: '首页' }} />
            <Stack.Screen name="about" options={{ title: '关于' }} />
            <Stack.Screen name="user/[id]" options={{ title: '用户详情' }} />
        </Stack>
    );
}
```

### 4.3 页面开发
```tsx
import { View, Text, Pressable } from 'react-native';
import { useRouter, useLocalSearchParams } from 'expo-router';

export default function UserProfile() {
    const { id } = useLocalSearchParams();
    const router = useRouter();

    return (
        <View style={{ flex: 1, padding: 16 }}>
            <Text>用户ID: {id}</Text>
            <Pressable onPress={() => router.back()}>
                <Text>返回</Text>
            </Pressable>
        </View>
    );
}
```

### 4.4 部署发布
```bash
eas build --platform ios --profile production
eas submit --platform ios
eas update --branch production --message "修复登录问题"
```

---

## 五、最佳实践

1. **使用Expo Router**：采用文件系统路由，自动获得深链接、类型安全导航和布局嵌套
2. **Config Plugin扩展**：需要原生功能时优先使用Config Plugin，避免eject整个原生工程
3. **EAS Update策略**：将关键修复通过OTA推送，重大功能变更走商店审核
4. **性能优化**：使用`React.memo`和`useCallback`减少不必要渲染，图片使用expo-image缓存
5. **环境管理**：使用`app.config.ts`配合环境变量管理多环境配置
6. **测试策略**：使用Maestro进行E2E测试，Jest进行单元测试

---

## 六、学习资源

- [Expo官方文档](https://docs.expo.dev/)
- [Expo Router文档](https://docs.expo.dev/router/introduction/)
- [EAS服务文档](https://docs.expo.dev/eas/)
- [Expo GitHub](https://github.com/expo/expo)
- [React Native Directory](https://reactnative.directory/)

---

[← 上一篇](04-Tauri桌面开发.md) | [下一篇](06-Kotlin Multiplatform.md) | [返回目录](../README.md)
