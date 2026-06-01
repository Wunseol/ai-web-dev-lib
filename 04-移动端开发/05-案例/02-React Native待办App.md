# 案例：React Native 待办 App

> **React Native + Expo + Zustand 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

使用 React Native + Expo 构建一个跨平台待办事项 App，实现待办列表展示、添加、完成、滑动删除及数据持久化功能。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| React Native | 0.83 | 跨平台移动框架 | [官方文档](https://reactnative.dev/docs/getting-started) | 活跃维护 ⚠️ 新架构默认启用 |
| Expo SDK | 55 | React Native 开发平台 | [官方文档](https://docs.expo.dev/) | 活跃维护 ⚠️ SDK 55+ 完全运行在新架构上 |
| Zustand | 5.0.12 | 轻量状态管理库 | [官方文档](https://zustand.docs.pmnd.rs/) | 活跃维护 |
| TypeScript | 6.0 | 类型安全的 JavaScript 超集 | [官方文档](https://www.typescriptlang.org/docs/) | 活跃维护 |
| React | 19.0 | UI 库 | [官方文档](https://react.dev/) | 活跃维护 |

> ⚠️ **React Native 0.83** 默认启用新架构（New Architecture），包含 Fabric 渲染器和 TurboModule。部分旧库可能尚未适配，使用前需确认兼容性。
>
> ⚠️ **Expo SDK 55** 完全运行在新架构上，不再支持旧架构回退。升级前请确保所有依赖库已适配新架构。
>
> ⚠️ **Zustand 5.0** 相较 4.x 有 Breaking Changes，`create` 函数签名和中间件 API 有调整。
>
> ⚠️ **TypeScript 6.0** 相较 5.x 有类型系统变更，部分类型推断行为可能不同。

---

## 二、环境准备

### 2.1 前置条件

| 工具 | 最低版本 | 说明 | 安装验证命令 |
|------|----------|------|-------------|
| Node.js | 20.0+ | JavaScript 运行时 | `node -v` |
| npm / yarn / pnpm | 最新稳定版 | 包管理器 | `npm -v` |
| Git | 2.40+ | 版本控制 | `git --version` |
| Watchman | 最新版 | 文件监视（macOS 推荐） | `watchman version` |

### 2.2 Expo CLI 安装

Expo CLI 已集成在 `expo` 包中，无需全局安装。通过 `npx` 直接使用：

```bash
npx expo --version
```

> ⚠️ **Expo CLI** 自 SDK 50 起不再需要全局安装 `expo-cli`，统一通过 `npx expo` 调用。

### 2.3 模拟器配置

**iOS 模拟器（仅 macOS）：**

1. 从 Mac App Store 安装 [Xcode](https://developer.apple.com/xcode/)（最新版）
2. 打开 Xcode → Preferences → Locations → 选择 Command Line Tools
3. 安装模拟器运行时：Xcode → Preferences → Platforms → 下载 iOS 模拟器

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
xcrun simctl list devices
```

**Android 模拟器：**

1. 安装 [Android Studio](https://developer.android.com/studio)
2. 打开 Android Studio → More Actions → Virtual Device Manager → 创建虚拟设备
3. 选择系统镜像（推荐 API 34+）→ 完成创建

```bash
# 配置环境变量（添加到 ~/.zshrc 或 ~/.bash_profile）
export ANDROID_HOME=$HOME/Library/Android/sdk    # macOS
export ANDROID_HOME=$HOME/Android/Sdk            # Linux
export ANDROID_HOME=%LOCALAPPDATA%\Android\Sdk   # Windows

export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

```bash
# 验证
adb version
emulator -list-avds
```

### 2.4 版本检查

```bash
node -v
npm -v
npx expo --version
```

> ⚠️ **Node.js 版本**需与 Expo SDK 55 兼容，推荐使用 Node.js 20 LTS。可使用 [nvm](https://github.com/nvm-sh/nvm) 或 [fnm](https://github.com/Schniz/fnm) 管理 Node 版本。

---

## 三、从零搭建

### 3.1 创建项目

```bash
npx create-expo-app@latest todo-app --template blank-typescript
cd todo-app
```

**为什么这样做？** `create-expo-app` 是 Expo 官方脚手架工具，`blank-typescript` 模板提供最精简的 TypeScript 项目结构，避免不必要的示例代码。

### 3.2 安装依赖

```bash
npx expo install expo-asset expo-font @react-native-async-storage/async-storage
npm install zustand@5
```

**为什么这样做？**

- `expo-asset` 和 `expo-font`：Expo 推荐的资源加载方式
- `@react-native-async-storage/async-storage`：Zustand persist 中间件持久化所需的存储引擎
- `zustand@5`：指定 5.x 大版本，确保使用最新 API

### 3.3 项目结构

```
todo-app/
├── app/
│   └── _layout.tsx
├── src/
│   ├── components/
│   │   ├── TodoItem.tsx
│   │   └── AddTodo.tsx
│   ├── store/
│   │   └── useTodoStore.ts
│   ├── types/
│   │   └── todo.ts
│   └── constants/
│       └── theme.ts
├── app.json
├── package.json
└── tsconfig.json
```

**为什么这样做？** 将业务代码放在 `src/` 目录下，与 Expo Router 的 `app/` 路由目录分离，保持项目结构清晰。`components/`、`store/`、`types/`、`constants/` 各司其职，便于维护和扩展。

### 3.4 配置 TypeScript

`blank-typescript` 模板已包含 `tsconfig.json`，确认内容如下：

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

**为什么这样做？** `strict: true` 启用所有严格类型检查选项，`paths` 配置路径别名，使导入路径更简洁（如 `@/store/useTodoStore` 代替 `../../store/useTodoStore`）。

### 3.5 配置路径别名

安装 babel 插件以支持路径别名：

```bash
npm install --save-dev babel-plugin-module-resolver
```

创建 `babel.config.js`：

```javascript
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      [
        'module-resolver',
        {
          root: ['./'],
          alias: {
            '@': './src',
          },
        },
      ],
    ],
  };
};
```

**为什么这样做？** TypeScript 的 `paths` 配置仅影响类型检查，运行时需要 Babel 插件将路径别名解析为实际路径。

### 3.6 类型定义

创建 `src/types/todo.ts`：

```typescript
export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number;
}
```

**为什么这样做？** 先定义数据类型，确保后续 store 和组件的类型一致性，TypeScript 可在编译期捕获类型错误。

### 3.7 主题常量

创建 `src/constants/theme.ts`：

```typescript
export const Colors = {
  primary: '#007AFF',
  background: '#F2F2F7',
  card: '#FFFFFF',
  text: '#000000',
  textSecondary: '#8E8E93',
  danger: '#FF3B30',
  success: '#34C759',
  border: '#C6C6C8',
};

export const Spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
};

export const FontSize = {
  sm: 14,
  md: 16,
  lg: 20,
  xl: 24,
};
```

**为什么这样做？** 集中管理颜色、间距、字号等设计常量，确保 UI 一致性，修改主题时只需调整一处。

### 3.8 Zustand Store

创建 `src/store/useTodoStore.ts`：

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Todo } from '@/types/todo';

interface TodoState {
  todos: Todo[];
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  removeTodo: (id: string) => void;
}

export const useTodoStore = create<TodoState>()(
  persist(
    (set) => ({
      todos: [],
      addTodo: (text: string) =>
        set((state) => ({
          todos: [
            {
              id: Date.now().toString(),
              text,
              completed: false,
              createdAt: Date.now(),
            },
            ...state.todos,
          ],
        })),
      toggleTodo: (id: string) =>
        set((state) => ({
          todos: state.todos.map((todo) =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
          ),
        })),
      removeTodo: (id: string) =>
        set((state) => ({
          todos: state.todos.filter((todo) => todo.id !== id),
        })),
    }),
    {
      name: 'todo-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

**为什么这样做？**

- `create<TodoState>()()`：Zustand 5 的 `create` 函数需要两次调用（泛型 + 中间件），这是 5.x 的 Breaking Change
- `persist` 中间件：自动将状态持久化到 AsyncStorage，App 重启后数据不丢失
- `createJSONStorage(() => AsyncStorage)`：Zustand 5 中使用 `createJSONStorage` 包装存储引擎，替代 4.x 的直接传递方式
- `AsyncStorage`：React Native 的键值对存储系统，适合小量数据持久化

### 3.9 待办项组件

创建 `src/components/TodoItem.tsx`：

```typescript
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  GestureResponderEvent,
} from 'react-native';
import { Todo } from '@/types/todo';
import { Colors, Spacing, FontSize } from '@/constants/theme';

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
}

export const TodoItem: React.FC<TodoItemProps> = ({ todo, onToggle, onDelete }) => {
  return (
    <View style={styles.container}>
      <TouchableOpacity
        style={[styles.checkbox, todo.completed && styles.checkboxCompleted]}
        onPress={() => onToggle(todo.id)}
      >
        {todo.completed && <Text style={styles.checkmark}>✓</Text>}
      </TouchableOpacity>
      <Text style={[styles.text, todo.completed && styles.textCompleted]}>
        {todo.text}
      </Text>
      <TouchableOpacity style={styles.deleteButton} onPress={() => onDelete(todo.id)}>
        <Text style={styles.deleteText}>删除</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: Colors.card,
    padding: Spacing.md,
    marginHorizontal: Spacing.md,
    marginVertical: Spacing.xs,
    borderRadius: 12,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 2,
  },
  checkbox: {
    width: 24,
    height: 24,
    borderRadius: 12,
    borderWidth: 2,
    borderColor: Colors.primary,
    alignItems: 'center',
    justifyContent: 'center',
    marginRight: Spacing.md,
  },
  checkboxCompleted: {
    backgroundColor: Colors.success,
    borderColor: Colors.success,
  },
  checkmark: {
    color: Colors.card,
    fontSize: 14,
    fontWeight: 'bold',
  },
  text: {
    flex: 1,
    fontSize: FontSize.md,
    color: Colors.text,
  },
  textCompleted: {
    textDecorationLine: 'line-through',
    color: Colors.textSecondary,
  },
  deleteButton: {
    padding: Spacing.sm,
  },
  deleteText: {
    color: Colors.danger,
    fontSize: FontSize.sm,
  },
});
```

**为什么这样做？**

- 使用 `StyleSheet.create` 创建样式，React Native 会在底层将样式注册为整数 ID，比内联对象性能更好
- `flexDirection: 'row'` 实现水平排列，`flex: 1` 让文本占据剩余空间
- `shadow*` 属性用于 iOS 阴影，`elevation` 用于 Android 阴影，两者需同时设置以实现跨平台一致效果

### 3.10 添加待办组件

创建 `src/components/AddTodo.tsx`：

```typescript
import React, { useState } from 'react';
import {
  View,
  TextInput,
  TouchableOpacity,
  Text,
  StyleSheet,
} from 'react-native';
import { Colors, Spacing, FontSize } from '@/constants/theme';

interface AddTodoProps {
  onAdd: (text: string) => void;
}

export const AddTodo: React.FC<AddTodoProps> = ({ onAdd }) => {
  const [text, setText] = useState('');

  const handleAdd = () => {
    const trimmed = text.trim();
    if (trimmed.length > 0) {
      onAdd(trimmed);
      setText('');
    }
  };

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={text}
        onChangeText={setText}
        placeholder="添加新的待办事项..."
        placeholderTextColor={Colors.textSecondary}
        returnKeyType="done"
        onSubmitEditing={handleAdd}
      />
      <TouchableOpacity style={styles.button} onPress={handleAdd}>
        <Text style={styles.buttonText}>添加</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flexDirection: 'row',
    padding: Spacing.md,
    backgroundColor: Colors.card,
    marginHorizontal: Spacing.md,
    marginVertical: Spacing.sm,
    borderRadius: 12,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 2,
  },
  input: {
    flex: 1,
    fontSize: FontSize.md,
    color: Colors.text,
    paddingVertical: Spacing.sm,
  },
  button: {
    backgroundColor: Colors.primary,
    paddingHorizontal: Spacing.lg,
    paddingVertical: Spacing.sm,
    borderRadius: 8,
    justifyContent: 'center',
  },
  buttonText: {
    color: Colors.card,
    fontSize: FontSize.md,
    fontWeight: '600',
  },
});
```

**为什么这样做？**

- `returnKeyType="done"` 将键盘返回键设为"完成"，`onSubmitEditing` 支持键盘直接提交
- `trim()` 防止用户输入纯空格
- 提交后清空输入框，提升用户体验

### 3.11 主界面

创建 `app/_layout.tsx`：

```typescript
import { Stack } from 'expo-router';

export default function Layout() {
  return (
    <Stack
      screenOptions={{
        headerStyle: {
          backgroundColor: '#F2F2F7',
        },
        headerTintColor: '#000',
      }}
    >
      <Stack.Screen
        name="index"
        options={{
          title: '待办事项',
        }}
      />
    </Stack>
  );
}
```

**为什么这样做？** Expo Router 使用基于文件系统的路由，`_layout.tsx` 定义路由布局。`Stack` 提供类似 React Navigation Stack 的导航体验。

修改 `app/index.tsx`：

```typescript
import React from 'react';
import {
  View,
  FlatList,
  Text,
  StyleSheet,
  StatusBar,
} from 'react-native';
import { useTodoStore } from '@/src/store/useTodoStore';
import { TodoItem } from '@/src/components/TodoItem';
import { AddTodo } from '@/src/components/AddTodo';
import { Colors, Spacing, FontSize } from '@/src/constants/theme';
import { Todo } from '@/src/types/todo';

export default function HomeScreen() {
  const todos = useTodoStore((state) => state.todos);
  const addTodo = useTodoStore((state) => state.addTodo);
  const toggleTodo = useTodoStore((state) => state.toggleTodo);
  const removeTodo = useTodoStore((state) => state.removeTodo);

  const renderItem = ({ item }: { item: Todo }) => (
    <TodoItem
      todo={item}
      onToggle={toggleTodo}
      onDelete={removeTodo}
    />
  );

  return (
    <View style={styles.container}>
      <StatusBar barStyle="dark-content" />
      <AddTodo onAdd={addTodo} />
      {todos.length === 0 ? (
        <View style={styles.emptyContainer}>
          <Text style={styles.emptyText}>暂无待办事项</Text>
          <Text style={styles.emptySubtext}>点击上方添加新的待办</Text>
        </View>
      ) : (
        <FlatList
          data={todos}
          renderItem={renderItem}
          keyExtractor={(item) => item.id}
          contentContainerStyle={styles.listContent}
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: Colors.background,
    paddingTop: Spacing.sm,
  },
  listContent: {
    paddingBottom: Spacing.xl,
  },
  emptyContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  emptyText: {
    fontSize: FontSize.lg,
    color: Colors.textSecondary,
    marginBottom: Spacing.sm,
  },
  emptySubtext: {
    fontSize: FontSize.sm,
    color: Colors.textSecondary,
  },
});
```

**为什么这样做？**

- 使用 `useTodoStore((state) => state.todos)` 而非 `useTodoStore()` 解构，这是 Zustand 的 selector 模式，仅当 `todos` 引用变化时才触发重渲染，避免不必要的渲染开销
- `FlatList` 是 React Native 的高性能列表组件，支持虚拟化滚动，只渲染可见区域的项，适合长列表
- `keyExtractor` 提供唯一 key，确保列表项增删时正确复用组件

### 3.12 完整的滑动删除实现

安装手势库：

```bash
npx expo install react-native-gesture-handler react-native-reanimated
```

修改 `src/components/TodoItem.tsx` 实现滑动删除：

```typescript
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  Animated,
} from 'react-native';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import { Todo } from '@/types/todo';
import { Colors, Spacing, FontSize } from '@/constants/theme';

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
}

export const TodoItem: React.FC<TodoItemProps> = ({ todo, onToggle, onDelete }) => {
  const translateX = React.useRef(new Animated.Value(0)).current;

  const panGesture = Gesture.Pan()
    .activeOffsetX([-20, 20])
    .onUpdate((event) => {
      if (event.translationX < 0) {
        translateX.setValue(event.translationX);
      }
    })
    .onEnd((event) => {
      if (event.translationX < -80) {
        Animated.timing(translateX, {
          toValue: -80,
          duration: 150,
          useNativeDriver: true,
        }).start();
      } else {
        Animated.timing(translateX, {
          toValue: 0,
          duration: 150,
          useNativeDriver: true,
        }).start();
      }
    });

  const handleDelete = () => {
    Animated.timing(translateX, {
      toValue: -500,
      duration: 200,
      useNativeDriver: true,
    }).start(() => {
      onDelete(todo.id);
      translateX.setValue(0);
    });
  };

  return (
    <View style={styles.wrapper}>
      <View style={styles.deleteBackground}>
        <TouchableOpacity style={styles.deleteAction} onPress={handleDelete}>
          <Text style={styles.deleteActionText}>删除</Text>
        </TouchableOpacity>
      </View>
      <GestureDetector gesture={panGesture}>
        <Animated.View
          style={[
            styles.container,
            { transform: [{ translateX }] },
          ]}
        >
          <TouchableOpacity
            style={[styles.checkbox, todo.completed && styles.checkboxCompleted]}
            onPress={() => onToggle(todo.id)}
          >
            {todo.completed && <Text style={styles.checkmark}>✓</Text>}
          </TouchableOpacity>
          <Text style={[styles.text, todo.completed && styles.textCompleted]}>
            {todo.text}
          </Text>
        </Animated.View>
      </GestureDetector>
    </View>
  );
};

const styles = StyleSheet.create({
  wrapper: {
    marginHorizontal: Spacing.md,
    marginVertical: Spacing.xs,
    borderRadius: 12,
    overflow: 'hidden',
  },
  deleteBackground: {
    position: 'absolute',
    top: 0,
    right: 0,
    bottom: 0,
    width: 80,
    backgroundColor: Colors.danger,
    justifyContent: 'center',
    alignItems: 'center',
  },
  deleteAction: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    width: 80,
  },
  deleteActionText: {
    color: Colors.card,
    fontSize: FontSize.md,
    fontWeight: '600',
  },
  container: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: Colors.card,
    padding: Spacing.md,
    borderRadius: 12,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 2,
  },
  checkbox: {
    width: 24,
    height: 24,
    borderRadius: 12,
    borderWidth: 2,
    borderColor: Colors.primary,
    alignItems: 'center',
    justifyContent: 'center',
    marginRight: Spacing.md,
  },
  checkboxCompleted: {
    backgroundColor: Colors.success,
    borderColor: Colors.success,
  },
  checkmark: {
    color: Colors.card,
    fontSize: 14,
    fontWeight: 'bold',
  },
  text: {
    flex: 1,
    fontSize: FontSize.md,
    color: Colors.text,
  },
  textCompleted: {
    textDecorationLine: 'line-through',
    color: Colors.textSecondary,
  },
});
```

**为什么这样做？**

- `react-native-gesture-handler` 提供跨平台一致的手势识别，`Gesture.Pan()` 实现水平滑动
- `Animated.Value` 驱动动画，`useNativeDriver: true` 将动画运行在原生线程，避免 JS 线程阻塞导致卡顿
- 滑动超过 80px 显示删除按钮，点击删除后先播放滑出动画再移除数据
- `activeOffsetX` 设置手势激活阈值，避免与垂直滚动冲突

> ⚠️ **react-native-gesture-handler** 在 Expo SDK 55 中需要确保版本与 SDK 兼容，使用 `npx expo install` 安装可自动匹配版本。

---

## 四、工具使用详解

### 4.1 React Native 核心组件

| 组件 | 用途 | 官方文档 |
|------|------|----------|
| View | 基础容器，类似 Web 的 `div` | [View 文档](https://reactnative.dev/docs/view) |
| Text | 文本显示，类似 Web 的 `span`/`p` | [Text 文档](https://reactnative.dev/docs/text) |
| TextInput | 文本输入，类似 Web 的 `input` | [TextInput 文档](https://reactnative.dev/docs/textinput) |
| FlatList | 高性能虚拟化列表 | [FlatList 文档](https://reactnative.dev/docs/flatlist) |
| TouchableOpacity | 可点击容器，带透明度反馈 | [TouchableOpacity 文档](https://reactnative.dev/docs/touchableopacity) |
| ScrollView | 可滚动容器 | [ScrollView 文档](https://reactnative.dev/docs/scrollview) |

#### View

`View` 是最基础的 UI 组件，支持 Flexbox 布局、触摸事件、无障碍属性：

```typescript
<View style={{ flex: 1, backgroundColor: '#fff', padding: 16 }}>
  <Text>内容</Text>
</View>
```

#### Text

`Text` 用于显示文本，支持嵌套、样式继承：

```typescript
<Text style={{ fontSize: 16, color: '#333' }}>
  <Text style={{ fontWeight: 'bold' }}>加粗</Text>
  普通
</Text>
```

#### TextInput

`TextInput` 处理用户输入，支持多种键盘类型和返回键行为：

```typescript
<TextInput
  value={text}
  onChangeText={setText}
  placeholder="请输入"
  keyboardType="default"
  returnKeyType="done"
  onSubmitEditing={handleSubmit}
/>
```

> ⚠️ **TextInput** 在 Android 和 iOS 上的默认行为有差异，如 `textAlignVertical` 仅 Android 支持。

#### FlatList

`FlatList` 是高性能列表组件，自动虚拟化渲染：

```typescript
<FlatList
  data={items}
  renderItem={({ item }) => <ItemComponent item={item} />}
  keyExtractor={(item) => item.id}
  ItemSeparatorComponent={() => <View style={{ height: 8 }} />}
  ListEmptyComponent={<Text>暂无数据</Text>}
  onEndReached={loadMore}
  onEndReachedThreshold={0.5}
/>
```

> ⚠️ **FlatList** 的 `renderItem` 应使用 `React.memo` 包裹子组件以避免不必要的重渲染。

#### TouchableOpacity

`TouchableOpacity` 提供点击交互，按下时降低透明度：

```typescript
<TouchableOpacity onPress={handlePress} activeOpacity={0.7}>
  <Text>点击</Text>
</TouchableOpacity>
```

### 4.2 样式系统

#### StyleSheet.create

```typescript
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F2F2F7',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#000',
  },
});
```

**为什么使用 `StyleSheet.create`？** 它会将样式对象注册为内部 ID，减少桥通信开销，同时提供样式验证（如拼写错误警告）。

#### Flexbox 布局

React Native 使用 Flexbox 布局，默认 `flexDirection: 'column'`（Web 默认为 `row`）：

```typescript
const styles = StyleSheet.create({
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  flexItem: {
    flex: 1,
  },
});
```

| 属性 | 说明 | 默认值 |
|------|------|--------|
| flexDirection | 主轴方向 | 'column' |
| justifyContent | 主轴对齐 | 'flex-start' |
| alignItems | 交叉轴对齐 | 'stretch' |
| flexWrap | 换行 | 'nowrap' |
| gap | 间距 | 0 |

> ⚠️ **React Native Flexbox** 与 Web CSS Flexbox 的主要差异：默认 `flexDirection` 为 `column`，不支持 `display: grid`，`gap` 属性在较新版本才支持。

### 4.3 与 Web React 的差异

| 特性 | Web React | React Native |
|------|-----------|--------------|
| 渲染目标 | DOM 元素 | 原生组件 |
| 样式方式 | CSS / CSS-in-JS | StyleSheet / 内联样式对象 |
| 布局系统 | CSS Flexbox + Grid | Yoga Flexbox（无 Grid） |
| 导航 | React Router | React Navigation / Expo Router |
| 事件系统 | 合成事件 | 原生手势系统 |
| 动画 | CSS Transition / Framer Motion | Animated API / Reanimated |
| 图片 | `<img>` | `<Image>` |
| 列表 | `<ul>/<li>` | FlatList / SectionList |
| 文本 | 任意标签包裹 | 必须在 `<Text>` 内 |
| 持久化 | localStorage | AsyncStorage |

> ⚠️ **React Native 中所有文本必须包裹在 `<Text>` 组件内**，直接在 `<View>` 中放置字符串会导致运行时错误。

---

## 五、Expo 使用详解

### 5.1 Expo CLI 命令

| 命令 | 用途 | 官方文档 |
|------|------|----------|
| `npx create-expo-app@latest <name>` | 创建新项目 | [创建项目文档](https://docs.expo.dev/more/create-expo/) |
| `npx expo start` | 启动开发服务器 | [开发文档](https://docs.expo.dev/develop/) |
| `npx expo start --clear` | 清除缓存并启动 | - |
| `npx expo start --ios` | 启动并打开 iOS 模拟器 | - |
| `npx expo start --android` | 启动并打开 Android 模拟器 | - |
| `npx expo install <package>` | 安装兼容版本的依赖 | [安装文档](https://docs.expo.dev/bare/installing-libraries/) |
| `npx expo export` | 导出静态包 | [导出文档](https://docs.expo.dev/distribution/exporting-your-app/) |

### 5.2 开发服务器

#### Expo Go

Expo Go 是 Expo 官方的开发客户端 App，可快速在真机上预览：

1. 在手机上安装 [Expo Go](https://expo.dev/go)（iOS App Store / Android Google Play）
2. 运行 `npx expo start`
3. 扫描终端中显示的二维码

**Expo Go 的限制：**
- 不支持自定义原生模块
- 不支持后台任务、推送通知等需要原生配置的功能
- 仅支持 Expo SDK 内置的库

> ⚠️ **Expo Go** 适用于快速原型开发，生产级 App 建议使用 Development Build。

#### Development Build

Development Build 是包含自定义原生代码的开发客户端：

```bash
npx expo install expo-dev-client
eas build --profile development --platform android
eas build --profile development --platform ios
```

**Development Build 的优势：**
- 支持任意原生模块
- 支持推送通知、后台任务等
- 与生产环境一致的原生运行时

### 5.3 热重载

Expo 开发服务器支持以下重载模式：

| 模式 | 快捷键 | 说明 |
|------|--------|------|
| Fast Refresh | 默认启用 | 保留组件状态，仅更新修改的模块 |
| 完全重载 | `r` | 重置所有状态，重新加载整个应用 |
| 打开开发者菜单 | `m` | 显示调试选项 |

> ⚠️ **Fast Refresh** 在修改 Zustand store 定义时可能不会正确更新，需要手动完全重载。

### 5.4 构建和发布

#### EAS Build

EAS (Expo Application Services) Build 是 Expo 的云构建服务：

```bash
npm install --global eas-cli
eas login
eas build:configure
```

在 `eas.json` 中配置构建方案：

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {}
  }
}
```

```bash
eas build --platform android --profile preview
eas build --platform ios --profile production
```

> ⚠️ **EAS Build** 需要 Expo 账号，免费版每月有构建次数限制。iOS 构建需要 Apple Developer 账号。

#### EAS Submit

EAS Submit 用于将构建好的应用提交到应用商店：

```bash
eas submit --platform android
eas submit --platform ios
```

> ⚠️ **EAS Submit** 提交到 App Store 需要 Apple Developer 账号（99 美元/年），提交到 Google Play 需要 Google Play Developer 账号（25 美元一次性）。

官方文档：[EAS Build](https://docs.expo.dev/build/introduction/) | [EAS Submit](https://docs.expo.dev/submit/introduction/)

---

## 六、Zustand 状态管理在 RN 中的使用

### 6.1 create 函数

Zustand 5 的 `create` 函数签名：

```typescript
import { create } from 'zustand';

interface BearState {
  bears: number;
  increase: () => void;
}

const useBearStore = create<BearState>()((set) => ({
  bears: 0,
  increase: () => set((state) => ({ bears: state.bears + 1 })),
}));
```

> ⚠️ **Zustand 5** 的 `create` 使用双调用模式 `create<T>()()`，外层调用指定泛型类型，内层调用传入状态定义。这是与 4.x 的 Breaking Change。

官方文档：[Zustand create](https://zustand.docs.pmnd.rs/apis/create)

### 6.2 persist 中间件（AsyncStorage 持久化）

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface State {
  items: string[];
  addItem: (item: string) => void;
}

const useStore = create<State>()(
  persist(
    (set) => ({
      items: [],
      addItem: (item: string) =>
        set((state) => ({ items: [...state.items, item] })),
    }),
    {
      name: 'my-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

**关键配置说明：**

| 配置项 | 说明 |
|--------|------|
| `name` | AsyncStorage 中的存储键名 |
| `storage` | 存储引擎，使用 `createJSONStorage` 包装 |
| `partialize` | 可选，选择需要持久化的字段 |
| `version` | 可选，数据版本号，用于迁移 |

> ⚠️ **Zustand 5** 中 `createJSONStorage` 替代了 4.x 中直接传递 `AsyncStorage` 的方式。`createJSONStorage` 内部调用 `getItem`/`setItem`/`removeItem`，自动处理 JSON 序列化。

官方文档：[Zustand persist](https://zustand.docs.pmnd.rs/apis/persist)

### 6.3 selector 优化

Zustand 的 selector 模式可精确控制组件重渲染：

```typescript
const todos = useTodoStore((state) => state.todos);
const addTodo = useTodoStore((state) => state.addTodo);
```

**对比：**

```typescript
// ❌ 不好：任何状态变化都会触发重渲染
const { todos, addTodo } = useTodoStore();

// ✅ 好：仅 todos 引用变化时触发重渲染
const todos = useTodoStore((state) => state.todos);
const addTodo = useTodoStore((state) => state.addTodo);
```

**使用 `shallow` 比较对象：**

```typescript
import { shallow } from 'zustand/shallow';

const { addTodo, toggleTodo } = useTodoStore(
  (state) => ({
    addTodo: state.addTodo,
    toggleTodo: state.toggleTodo,
  }),
  shallow
);
```

> ⚠️ **Zustand 5** 中 `shallow` 的导入路径为 `zustand/shallow`，与 4.x 一致但内部实现有优化。

官方文档：[Zustand selector](https://zustand.docs.pmnd.rs/guides/typescript#basic-usage)

---

## 七、运行与验证

### 7.1 启动开发服务器

```bash
cd todo-app
npx expo start
```

启动后终端显示二维码和操作菜单：

```
› Press a │ open Android
› Press i │ open iOS simulator
› Press r │ reload app
› Press m │ toggle menu
```

### 7.2 在模拟器上运行

```bash
# iOS 模拟器（仅 macOS）
npx expo start --ios

# Android 模拟器
npx expo start --android
```

### 7.3 在真机上运行

1. 手机安装 Expo Go App
2. 扫描终端中的二维码
3. 等待构建包加载完成

### 7.4 验证功能清单

| 功能 | 验证方法 |
|------|----------|
| 添加待办 | 输入文本 → 点击"添加"按钮 → 列表出现新项 |
| 键盘提交 | 输入文本 → 按键盘"完成"键 → 列表出现新项 |
| 完成待办 | 点击圆形复选框 → 文本显示删除线，复选框变绿 |
| 取消完成 | 再次点击已完成的复选框 → 恢复原样 |
| 滑动删除 | 向左滑动待办项 → 出现红色删除按钮 → 点击删除 |
| 数据持久化 | 添加待办后关闭 App → 重新打开 → 数据仍在 |
| 空状态 | 删除所有待办 → 显示"暂无待办事项"提示 |

---

## 八、常见问题

### Q1：`npx expo start` 报错 "Unable to resolve module"

**原因**：依赖未安装或缓存损坏。

**解决**：

```bash
# 清除缓存并重新安装
rm -rf node_modules
npm install
npx expo start --clear
```

### Q2：AsyncStorage 持久化数据丢失

**原因**：Android 在低内存时可能清除 AsyncStorage 数据，iOS 不受影响。

**解决**：对于关键数据，考虑使用 SQLite（`expo-sqlite`）替代 AsyncStorage。

> ⚠️ **AsyncStorage** 不适合存储大量数据（推荐 < 6MB），大数据场景请使用 `expo-sqlite` 或 `expo-secure-store`。

### Q3：FlatList 滑动手势与列表滚动冲突

**原因**：水平滑动手势与垂直滚动手势互相干扰。

**解决**：在 `Gesture.Pan()` 中设置 `activeOffsetX` 阈值，或使用 `waitFor` 等待垂直手势失败后再激活水平手势。

### Q4：iOS 模拟器无法启动

**原因**：Xcode Command Line Tools 未正确配置。

**解决**：

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
xcrun simctl boot "iPhone 16"
```

### Q5：Android 模拟器连接失败

**原因**：ADB 服务器未启动或模拟器未识别。

**解决**：

```bash
adb kill-server
adb start-server
adb devices
```

### Q6：Zustand persist 中间件在 RN 中不生效

**原因**：未正确配置 `createJSONStorage`，或 AsyncStorage 未安装。

**解决**：

```bash
npx expo install @react-native-async-storage/async-storage
```

确认 store 中使用 `createJSONStorage(() => AsyncStorage)` 而非直接传递 AsyncStorage。

### Q7：TypeScript 路径别名 @/ 不生效

**原因**：`tsconfig.json` 配置了 `paths` 但缺少 Babel 插件支持。

**解决**：安装 `babel-plugin-module-resolver` 并在 `babel.config.js` 中配置 `alias`，重启开发服务器。

### Q8：新架构下第三方库报错

**原因**：部分库尚未适配 React Native 新架构（Fabric / TurboModule）。

**解决**：检查库的 GitHub Issues 和 [react-native-directory](https://reactnative.directory/) 确认兼容性，或等待库更新。

[← 上一篇](01-跨平台天气App.md) | 

> ⚠️ **React Native 0.83 + Expo SDK 55** 默认运行在新架构上，旧架构库的兼容性问题会随时间减少。

---

## 九、学习要点总结

| 技术点 | 本案例中的使用 | 关键收获 |
|--------|---------------|----------|
| React Native 核心组件 | View、Text、TextInput、FlatList、TouchableOpacity | RN 组件与 Web DOM 的对应关系，所有文本必须在 Text 内 |
| StyleSheet 样式系统 | StyleSheet.create、Flexbox 布局 | 使用 StyleSheet.create 替代内联样式，默认 flexDirection 为 column |
| Expo 开发流程 | create-expo-app、expo start、Expo Go | Expo 简化了原生配置，Expo Go 适合快速开发 |
| Zustand 状态管理 | create、persist、selector | Zustand 5 双调用模式，persist + AsyncStorage 实现持久化，selector 优化渲染 |
| 手势与动画 | react-native-gesture-handler、Animated | Pan 手势实现滑动删除，useNativeDriver 提升动画性能 |
| TypeScript | 接口定义、泛型约束 | 先定义类型再编码，路径别名提升开发体验 |
| 数据持久化 | AsyncStorage + Zustand persist | AsyncStorage 适合小数据，大数据用 expo-sqlite |
| 跨平台差异 | 阴影、TextInput、Flexbox | iOS 用 shadow*，Android 用 elevation，注意平台差异 |

[← 上一篇](01-跨平台天气App.md) | [返回目录](../README.md)
