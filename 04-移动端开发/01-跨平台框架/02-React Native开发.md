# React Native开发

> **React Native开发**：Facebook跨平台原生应用框架

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[React Native官网](https://reactnative.dev/)
> **React Native版本**：0.84（2026-02-11发布）⚠️
> **React Navigation版本**：7.x ⚠️

React Native是Facebook开发的跨平台框架，使用JavaScript/TypeScript开发原生应用。

---

## 一、是什么

React Native允许使用JavaScript和React来开发原生移动应用。

### 应用场景

| 场景 | 说明 |
|------|------|
| 移动应用 | iOS、Android应用 |
| 跨平台 | 一套代码多端运行 |
| 快速开发 | 热更新支持 |
| 原生体验 | 接近原生性能 |

---

## 二、环境搭建

### 2.1 前置要求

⚠️ 以下版本信息可能随时间变化，请以官方文档为准。

| 工具 | 版本要求 | 说明 |
|------|----------|------|
| Node.js | >= 18.x | JavaScript运行环境 |
| JDK | 17 | Android开发必需 |
| Android Studio | 最新版 | Android开发IDE |
| Xcode | >= 15 | iOS开发（仅macOS） |
| Watchman | 最新版 | 文件监控工具（macOS推荐） |

### 2.2 Windows环境搭建（Android开发）

#### 步骤1：安装Node.js

```bash
# 使用nvm-windows管理Node.js版本（推荐）
# 下载地址：https://github.com/coreybutler/nvm-windows/releases

# 安装最新LTS版本
nvm install 20
nvm use 20

# 验证安装
node -v
npm -v
```

#### 步骤2：安装JDK 17

```bash
# 下载地址：https://adoptium.net/
# 安装后配置环境变量 JAVA_HOME

# 验证安装
java -version
javac -version
```

#### 步骤3：安装Android Studio

1. 下载地址：https://developer.android.com/studio
2. 安装Android SDK、Android SDK Platform-Tools、Android SDK Build-Tools
3. 配置环境变量：

```bash
# 设置 ANDROID_HOME 环境变量
# Windows: 系统属性 -> 高级 -> 环境变量
# 变量名：ANDROID_HOME
# 变量值：C:\Users\你的用户名\AppData\Local\Android\Sdk

# 添加到PATH
%ANDROID_HOME%\platform-tools
%ANDROID_HOME%\emulator
%ANDROID_HOME%\tools
%ANDROID_HOME%\tools\bin
```

#### 步骤4：创建Android模拟器

1. 打开Android Studio
2. 点击 More Actions -> Virtual Device Manager
3. 创建虚拟设备（推荐Pixel 6）
4. 选择系统镜像（推荐API 34）

### 2.3 macOS环境搭建（iOS + Android开发）

#### 步骤1：安装Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 步骤2：安装Node.js和Watchman

```bash
# 安装Node.js
brew install node

# 安装Watchman（推荐）
brew install watchman

# 验证安装
node -v
npm -v
watchman -v
```

#### 步骤3：安装JDK 17

```bash
brew install openjdk@17

# 创建符号链接
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk

# 配置环境变量（添加到 ~/.zshrc 或 ~/.bash_profile）
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
```

#### 步骤4：安装Xcode

1. 从App Store安装Xcode
2. 安装Xcode Command Line Tools：

```bash
sudo xcode-select --switch /Applications/Xcode.app
sudo xcode-select --install
```

3. 安装CocoaPods：

```bash
sudo gem install cocoapods
```

#### 步骤5：安装Android Studio

参考Windows环境的Android Studio安装步骤。

---

## 三、项目创建

### 3.1 使用React Native CLI（推荐）

⚠️ React Native 0.84 默认使用 Hermes V1 引擎

```bash
# 创建新项目
npx react-native@latest init MyProject

# 创建TypeScript项目
npx react-native@latest init MyProject --template react-native-template-typescript

# 进入项目目录
cd MyProject

# 安装依赖
npm install
```

### 3.2 使用Expo（快速原型开发）

```bash
# 创建Expo项目
npx create-expo-app MyExpoApp

# 进入项目目录
cd MyExpoApp

# 启动开发服务器
npx expo start
```

### 3.3 项目结构

```
MyProject/
├── android/           # Android原生代码
├── ios/               # iOS原生代码
├── src/               # 源代码目录
│   ├── components/    # 组件
│   ├── screens/       # 页面
│   ├── navigation/    # 导航配置
│   ├── store/         # 状态管理
│   └── utils/         # 工具函数
├── App.tsx            # 入口文件
├── package.json       # 依赖配置
├── tsconfig.json      # TypeScript配置
└── metro.config.js    # Metro打包配置
```

### 3.4 运行项目

```bash
# 启动Metro服务器
npm start

# 运行Android应用
npm run android

# 运行iOS应用（仅macOS）
npm run ios

# 清理缓存
npm start -- --reset-cache
```

---

## 四、基础组件使用

### 4.1 View组件

View是最基础的容器组件，类似于HTML的div。

```tsx
import React from 'react';
import { View, StyleSheet } from 'react-native';

const ViewExample: React.FC = () => {
  return (
    <View style={styles.container}>
      <View style={styles.box1} />
      <View style={styles.box2} />
      <View style={styles.box3} />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: 'row',
    justifyContent: 'space-around',
    alignItems: 'center',
    backgroundColor: '#f5f5f5',
  },
  box1: {
    width: 100,
    height: 100,
    backgroundColor: '#ff6b6b',
    borderRadius: 8,
  },
  box2: {
    width: 100,
    height: 100,
    backgroundColor: '#4ecdc4',
    borderRadius: 8,
  },
  box3: {
    width: 100,
    height: 100,
    backgroundColor: '#45b7d1',
    borderRadius: 8,
  },
});

export default ViewExample;
```

### 4.2 Text组件

Text用于显示文本内容。

```tsx
import React from 'react';
import { Text, View, StyleSheet } from 'react-native';

const TextExample: React.FC = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>标题文本</Text>
      <Text style={styles.paragraph}>
        这是一段普通文本，可以包含
        <Text style={styles.highlight}>高亮文字</Text>
        和其他样式。
      </Text>
      <Text style={styles.customFont} numberOfLines={2}>
        这是一段很长的文本，设置了最多显示两行，超出部分会显示省略号...
      </Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333',
    marginBottom: 10,
  },
  paragraph: {
    fontSize: 16,
    color: '#666',
    lineHeight: 24,
  },
  highlight: {
    color: '#007AFF',
    fontWeight: '600',
  },
  customFont: {
    fontSize: 14,
    color: '#999',
    marginTop: 10,
  },
});

export default TextExample;
```

### 4.3 Image组件

Image用于显示图片资源。

```tsx
import React from 'react';
import { Image, View, StyleSheet, Text } from 'react-native';

const ImageExample: React.FC = () => {
  return (
    <View style={styles.container}>
      {/* 本地图片 */}
      <Image
        source={require('./assets/logo.png')}
        style={styles.localImage}
        resizeMode="contain"
      />
      
      {/* 网络图片 */}
      <Image
        source={{ uri: 'https://picsum.photos/200/200' }}
        style={styles.networkImage}
        resizeMode="cover"
        onLoadStart={() => console.log('开始加载')}
        onLoadEnd={() => console.log('加载完成')}
      />
      
      {/* 带占位图的图片 */}
      <Image
        source={{ uri: 'https://picsum.photos/300/200' }}
        style={styles.placeholderImage}
        defaultSource={require('./assets/placeholder.png')}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    alignItems: 'center',
  },
  localImage: {
    width: 100,
    height: 100,
    marginBottom: 20,
  },
  networkImage: {
    width: 200,
    height: 200,
    borderRadius: 100,
    marginBottom: 20,
  },
  placeholderImage: {
    width: 300,
    height: 200,
    borderRadius: 8,
  },
});

export default ImageExample;
```

### 4.4 FlatList组件

FlatList用于高效渲染长列表数据。

```tsx
import React from 'react';
import {
  FlatList,
  Text,
  View,
  StyleSheet,
  TouchableOpacity,
  RefreshControl,
} from 'react-native';

interface Item {
  id: string;
  title: string;
  description: string;
}

const FlatListExample: React.FC = () => {
  const [refreshing, setRefreshing] = React.useState(false);
  
  const data: Item[] = Array.from({ length: 20 }, (_, index) => ({
    id: index.toString(),
    title: `项目 ${index + 1}`,
    description: `这是第 ${index + 1} 个项目的描述信息`,
  }));

  const renderItem = ({ item }: { item: Item }) => (
    <TouchableOpacity style={styles.item} onPress={() => console.log(item.id)}>
      <Text style={styles.title}>{item.title}</Text>
      <Text style={styles.description}>{item.description}</Text>
    </TouchableOpacity>
  );

  const onRefresh = async () => {
    setRefreshing(true);
    await new Promise(resolve => setTimeout(resolve, 2000));
    setRefreshing(false);
  };

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={item => item.id}
      contentContainerStyle={styles.container}
      ItemSeparatorComponent={() => <View style={styles.separator} />}
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
      ListEmptyComponent={
        <View style={styles.empty}>
          <Text>暂无数据</Text>
        </View>
      }
      ListHeaderComponent={
        <Text style={styles.header}>列表头部</Text>
      }
      ListFooterComponent={
        <Text style={styles.footer}>列表尾部</Text>
      }
      initialNumToRender={10}
      maxToRenderPerBatch={10}
      windowSize={5}
    />
  );
};

const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
  item: {
    backgroundColor: '#fff',
    padding: 16,
    borderRadius: 8,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  title: {
    fontSize: 18,
    fontWeight: '600',
    color: '#333',
  },
  description: {
    fontSize: 14,
    color: '#666',
    marginTop: 4,
  },
  separator: {
    height: 12,
  },
  empty: {
    alignItems: 'center',
    padding: 40,
  },
  header: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 16,
  },
  footer: {
    fontSize: 14,
    color: '#999',
    textAlign: 'center',
    marginTop: 16,
  },
});

export default FlatListExample;
```

### 4.5 TextInput组件

TextInput用于用户输入文本。

```tsx
import React, { useState } from 'react';
import {
  TextInput,
  View,
  Text,
  StyleSheet,
  TouchableOpacity,
  KeyboardAvoidingView,
  Platform,
} from 'react-native';

const TextInputExample: React.FC = () => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [email, setEmail] = useState('');
  const [multilineText, setMultilineText] = useState('');

  const handleSubmit = () => {
    console.log({ username, password, email, multilineText });
  };

  return (
    <KeyboardAvoidingView
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      style={styles.container}
    >
      <View style={styles.form}>
        <Text style={styles.label}>用户名</Text>
        <TextInput
          style={styles.input}
          value={username}
          onChangeText={setUsername}
          placeholder="请输入用户名"
          placeholderTextColor="#999"
          autoCapitalize="none"
          autoCorrect={false}
        />

        <Text style={styles.label}>密码</Text>
        <TextInput
          style={styles.input}
          value={password}
          onChangeText={setPassword}
          placeholder="请输入密码"
          placeholderTextColor="#999"
          secureTextEntry
          autoCapitalize="none"
        />

        <Text style={styles.label}>邮箱</Text>
        <TextInput
          style={styles.input}
          value={email}
          onChangeText={setEmail}
          placeholder="请输入邮箱"
          placeholderTextColor="#999"
          keyboardType="email-address"
          autoCapitalize="none"
        />

        <Text style={styles.label}>个人简介</Text>
        <TextInput
          style={[styles.input, styles.multilineInput]}
          value={multilineText}
          onChangeText={setMultilineText}
          placeholder="请输入个人简介"
          placeholderTextColor="#999"
          multiline
          numberOfLines={4}
          textAlignVertical="top"
        />

        <TouchableOpacity style={styles.button} onPress={handleSubmit}>
          <Text style={styles.buttonText}>提交</Text>
        </TouchableOpacity>
      </View>
    </KeyboardAvoidingView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  form: {
    padding: 20,
  },
  label: {
    fontSize: 16,
    fontWeight: '500',
    color: '#333',
    marginBottom: 8,
    marginTop: 12,
  },
  input: {
    backgroundColor: '#fff',
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 16,
    paddingVertical: 12,
    fontSize: 16,
    color: '#333',
  },
  multilineInput: {
    height: 100,
    textAlignVertical: 'top',
  },
  button: {
    backgroundColor: '#007AFF',
    borderRadius: 8,
    paddingVertical: 14,
    alignItems: 'center',
    marginTop: 24,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});

export default TextInputExample;
```

---

## 五、导航配置

### 5.1 安装React Navigation

⚠️ React Navigation 7.x 版本要求

```bash
# 安装核心包
npm install @react-navigation/native

# 安装依赖
npm install react-native-screens react-native-safe-area-context

# 安装导航器
npm install @react-navigation/native-stack
npm install @react-navigation/bottom-tabs
npm install @react-navigation/drawer

# iOS需要安装pods（仅macOS）
cd ios && pod install && cd ..
```

### 5.2 Stack导航配置

```tsx
// src/navigation/AppNavigator.tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import HomeScreen from '../screens/HomeScreen';
import DetailScreen from '../screens/DetailScreen';
import ProfileScreen from '../screens/ProfileScreen';

export type RootStackParamList = {
  Home: undefined;
  Detail: { id: string; title?: string };
  Profile: { userId: string };
};

const Stack = createNativeStackNavigator<RootStackParamList>();

const AppNavigator: React.FC = () => {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Home"
        screenOptions={{
          headerStyle: {
            backgroundColor: '#007AFF',
          },
          headerTintColor: '#fff',
          headerTitleStyle: {
            fontWeight: 'bold',
          },
          headerBackTitleVisible: false,
        }}
      >
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{
            title: '首页',
          }}
        />
        <Stack.Screen
          name="Detail"
          component={DetailScreen}
          options={({ route }) => ({
            title: route.params?.title || '详情',
          })}
        />
        <Stack.Screen
          name="Profile"
          component={ProfileScreen}
          options={{
            title: '个人中心',
            headerShown: false,
          }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

export default AppNavigator;
```

### 5.3 页面导航使用

```tsx
// src/screens/HomeScreen.tsx
import React from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';
import { NativeStackScreenProps } from '@react-navigation/native-stack';
import { RootStackParamList } from '../navigation/AppNavigator';

type Props = NativeStackScreenProps<RootStackParamList, 'Home'>;

const HomeScreen: React.FC<Props> = ({ navigation }) => {
  const goToDetail = () => {
    navigation.navigate('Detail', {
      id: '123',
      title: '产品详情',
    });
  };

  const goToProfile = () => {
    navigation.navigate('Profile', {
      userId: 'user_001',
    });
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>首页</Text>
      
      <TouchableOpacity style={styles.button} onPress={goToDetail}>
        <Text style={styles.buttonText}>查看详情</Text>
      </TouchableOpacity>
      
      <TouchableOpacity style={styles.button} onPress={goToProfile}>
        <Text style={styles.buttonText}>个人中心</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 30,
  },
  button: {
    backgroundColor: '#007AFF',
    paddingHorizontal: 30,
    paddingVertical: 12,
    borderRadius: 8,
    marginBottom: 15,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});

export default HomeScreen;
```

```tsx
// src/screens/DetailScreen.tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { NativeStackScreenProps } from '@react-navigation/native-stack';
import { RootStackParamList } from '../navigation/AppNavigator';

type Props = NativeStackScreenProps<RootStackParamList, 'Detail'>;

const DetailScreen: React.FC<Props> = ({ route, navigation }) => {
  const { id, title } = route.params;

  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.info}>ID: {id}</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  info: {
    fontSize: 16,
    color: '#666',
  },
});

export default DetailScreen;
```

### 5.4 Tab导航配置

```tsx
// src/navigation/TabNavigator.tsx
import React from 'react';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import Icon from 'react-native-vector-icons/Ionicons';
import HomeScreen from '../screens/HomeScreen';
import SettingsScreen from '../screens/SettingsScreen';
import ProfileScreen from '../screens/ProfileScreen';

export type TabParamList = {
  HomeTab: undefined;
  Settings: undefined;
  Profile: undefined;
};

const Tab = createBottomTabNavigator<TabParamList>();

const TabNavigator: React.FC = () => {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName: string;

          switch (route.name) {
            case 'HomeTab':
              iconName = focused ? 'home' : 'home-outline';
              break;
            case 'Settings':
              iconName = focused ? 'settings' : 'settings-outline';
              break;
            case 'Profile':
              iconName = focused ? 'person' : 'person-outline';
              break;
            default:
              iconName = 'ellipse';
          }

          return <Icon name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#007AFF',
        tabBarInactiveTintColor: '#999',
        headerShown: false,
      })}
    >
      <Tab.Screen
        name="HomeTab"
        component={HomeScreen}
        options={{ tabBarLabel: '首页' }}
      />
      <Tab.Screen
        name="Settings"
        component={SettingsScreen}
        options={{ tabBarLabel: '设置' }}
      />
      <Tab.Screen
        name="Profile"
        component={ProfileScreen}
        options={{ tabBarLabel: '我的' }}
      />
    </Tab.Navigator>
  );
};

export default TabNavigator;
```

---

## 六、状态管理

### 6.1 使用Context

```tsx
// src/store/UserContext.tsx
import React, { createContext, useContext, useState, ReactNode } from 'react';

interface User {
  id: string;
  name: string;
  email: string;
  avatar?: string;
}

interface UserContextType {
  user: User | null;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  updateUser: (userData: Partial<User>) => void;
}

const UserContext = createContext<UserContextType | undefined>(undefined);

interface UserProviderProps {
  children: ReactNode;
}

export const UserProvider: React.FC<UserProviderProps> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  const login = async (email: string, password: string) => {
    setIsLoading(true);
    try {
      await new Promise(resolve => setTimeout(resolve, 1000));
      setUser({
        id: '1',
        name: '测试用户',
        email: email,
        avatar: 'https://picsum.photos/100/100',
      });
    } finally {
      setIsLoading(false);
    }
  };

  const logout = () => {
    setUser(null);
  };

  const updateUser = (userData: Partial<User>) => {
    if (user) {
      setUser({ ...user, ...userData });
    }
  };

  return (
    <UserContext.Provider value={{ user, isLoading, login, logout, updateUser }}>
      {children}
    </UserContext.Provider>
  );
};

export const useUser = (): UserContextType => {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within a UserProvider');
  }
  return context;
};
```

```tsx
// App.tsx
import React from 'react';
import { UserProvider } from './src/store/UserContext';
import AppNavigator from './src/navigation/AppNavigator';

const App: React.FC = () => {
  return (
    <UserProvider>
      <AppNavigator />
    </UserProvider>
  );
};

export default App;
```

```tsx
// src/screens/ProfileScreen.tsx
import React, { useEffect } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, ActivityIndicator } from 'react-native';
import { useUser } from '../store/UserContext';

const ProfileScreen: React.FC = () => {
  const { user, isLoading, login, logout } = useUser();

  if (isLoading) {
    return (
      <View style={styles.container}>
        <ActivityIndicator size="large" color="#007AFF" />
      </View>
    );
  }

  if (!user) {
    return (
      <View style={styles.container}>
        <Text style={styles.title}>请先登录</Text>
        <TouchableOpacity
          style={styles.button}
          onPress={() => login('test@example.com', 'password')}
        >
          <Text style={styles.buttonText}>登录</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>欢迎, {user.name}</Text>
      <Text style={styles.email}>{user.email}</Text>
      <TouchableOpacity style={styles.button} onPress={logout}>
        <Text style={styles.buttonText}>退出登录</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  email: {
    fontSize: 16,
    color: '#666',
    marginBottom: 20,
  },
  button: {
    backgroundColor: '#007AFF',
    paddingHorizontal: 30,
    paddingVertical: 12,
    borderRadius: 8,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});

export default ProfileScreen;
```

### 6.2 使用Zustand

```bash
# 安装Zustand
npm install zustand
```

```tsx
// src/store/useStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

interface StoreState {
  todos: Todo[];
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  removeTodo: (id: string) => void;
  clearCompleted: () => void;
}

export const useStore = create<StoreState>()(
  persist(
    (set) => ({
      todos: [],
      addTodo: (text) =>
        set((state) => ({
          todos: [
            ...state.todos,
            {
              id: Date.now().toString(),
              text,
              completed: false,
            },
          ],
        })),
      toggleTodo: (id) =>
        set((state) => ({
          todos: state.todos.map((todo) =>
            todo.id === id ? { ...todo, completed: !todo.completed } : todo
          ),
        })),
      removeTodo: (id) =>
        set((state) => ({
          todos: state.todos.filter((todo) => todo.id !== id),
        })),
      clearCompleted: () =>
        set((state) => ({
          todos: state.todos.filter((todo) => !todo.completed),
        })),
    }),
    {
      name: 'todo-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

```tsx
// src/screens/TodoScreen.tsx
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  FlatList,
  StyleSheet,
} from 'react-native';
import { useStore } from '../store/useStore';

const TodoScreen: React.FC = () => {
  const [inputText, setInputText] = useState('');
  const { todos, addTodo, toggleTodo, removeTodo, clearCompleted } = useStore();

  const handleAddTodo = () => {
    if (inputText.trim()) {
      addTodo(inputText.trim());
      setInputText('');
    }
  };

  const renderItem = ({ item }) => (
    <TouchableOpacity
      style={[styles.todoItem, item.completed && styles.completedItem]}
      onPress={() => toggleTodo(item.id)}
      onLongPress={() => removeTodo(item.id)}
    >
      <Text style={[styles.todoText, item.completed && styles.completedText]}>
        {item.text}
      </Text>
    </TouchableOpacity>
  );

  return (
    <View style={styles.container}>
      <Text style={styles.title}>待办事项</Text>

      <View style={styles.inputContainer}>
        <TextInput
          style={styles.input}
          value={inputText}
          onChangeText={setInputText}
          placeholder="添加新任务..."
          placeholderTextColor="#999"
        />
        <TouchableOpacity style={styles.addButton} onPress={handleAddTodo}>
          <Text style={styles.addButtonText}>+</Text>
        </TouchableOpacity>
      </View>

      <FlatList
        data={todos}
        renderItem={renderItem}
        keyExtractor={(item) => item.id}
        style={styles.list}
        ListEmptyComponent={
          <Text style={styles.emptyText}>暂无待办事项</Text>
        }
      />

      {todos.some((todo) => todo.completed) && (
        <TouchableOpacity style={styles.clearButton} onPress={clearCompleted}>
          <Text style={styles.clearButtonText}>清除已完成</Text>
        </TouchableOpacity>
      )}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    marginBottom: 20,
    color: '#333',
  },
  inputContainer: {
    flexDirection: 'row',
    marginBottom: 20,
  },
  input: {
    flex: 1,
    backgroundColor: '#fff',
    borderRadius: 8,
    paddingHorizontal: 16,
    paddingVertical: 12,
    fontSize: 16,
    marginRight: 10,
  },
  addButton: {
    backgroundColor: '#007AFF',
    width: 50,
    height: 50,
    borderRadius: 25,
    justifyContent: 'center',
    alignItems: 'center',
  },
  addButtonText: {
    color: '#fff',
    fontSize: 24,
    fontWeight: 'bold',
  },
  list: {
    flex: 1,
  },
  todoItem: {
    backgroundColor: '#fff',
    padding: 16,
    borderRadius: 8,
    marginBottom: 10,
  },
  completedItem: {
    backgroundColor: '#e8e8e8',
  },
  todoText: {
    fontSize: 16,
    color: '#333',
  },
  completedText: {
    textDecorationLine: 'line-through',
    color: '#999',
  },
  emptyText: {
    textAlign: 'center',
    color: '#999',
    marginTop: 40,
  },
  clearButton: {
    backgroundColor: '#ff3b30',
    paddingVertical: 12,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 10,
  },
  clearButtonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});

export default TodoScreen;
```

---

## 七、原生模块调用

### 7.1 使用第三方原生模块

```bash
# 安装常用原生模块
npm install @react-native-async-storage/async-storage
npm install react-native-camera
npm install @react-native-community/geolocation
npm install react-native-permissions
npm install react-native-image-picker
npm install react-native-share
```

### 7.2 AsyncStorage使用示例

```tsx
// src/utils/storage.ts
import AsyncStorage from '@react-native-async-storage/async-storage';

export const Storage = {
  async set(key: string, value: any): Promise<void> {
    try {
      const jsonValue = JSON.stringify(value);
      await AsyncStorage.setItem(key, jsonValue);
    } catch (error) {
      console.error('Storage set error:', error);
    }
  },

  async get<T>(key: string): Promise<T | null> {
    try {
      const jsonValue = await AsyncStorage.getItem(key);
      return jsonValue != null ? JSON.parse(jsonValue) : null;
    } catch (error) {
      console.error('Storage get error:', error);
      return null;
    }
  },

  async remove(key: string): Promise<void> {
    try {
      await AsyncStorage.removeItem(key);
    } catch (error) {
      console.error('Storage remove error:', error);
    }
  },

  async clear(): Promise<void> {
    try {
      await AsyncStorage.clear();
    } catch (error) {
      console.error('Storage clear error:', error);
    }
  },

  async getAllKeys(): Promise<readonly string[]> {
    try {
      return await AsyncStorage.getAllKeys();
    } catch (error) {
      console.error('Storage getAllKeys error:', error);
      return [];
    }
  },
};
```

### 7.3 相机和相册使用示例

```tsx
// src/utils/imagePicker.ts
import { launchCamera, launchImageLibrary, ImagePickerResponse } from 'react-native-image-picker';
import { Platform, PermissionsAndroid } from 'react-native';

export const requestCameraPermission = async (): Promise<boolean> => {
  if (Platform.OS === 'android') {
    const granted = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.CAMERA,
      {
        title: '相机权限',
        message: '需要相机权限才能拍照',
        buttonNeutral: '稍后询问',
        buttonNegative: '取消',
        buttonPositive: '确定',
      }
    );
    return granted === PermissionsAndroid.RESULTS.GRANTED;
  }
  return true;
};

export const openCamera = async (): Promise<string | null> => {
  const hasPermission = await requestCameraPermission();
  if (!hasPermission) {
    console.log('Camera permission denied');
    return null;
  }

  return new Promise((resolve) => {
    launchCamera(
      {
        mediaType: 'photo',
        quality: 0.8,
        saveToPhotos: true,
      },
      (response: ImagePickerResponse) => {
        if (response.didCancel) {
          resolve(null);
        } else if (response.errorCode) {
          console.error('Camera error:', response.errorMessage);
          resolve(null);
        } else if (response.assets && response.assets.length > 0) {
          resolve(response.assets[0].uri || null);
        }
      }
    );
  });
};

export const openGallery = async (): Promise<string | null> => {
  return new Promise((resolve) => {
    launchImageLibrary(
      {
        mediaType: 'photo',
        quality: 0.8,
        selectionLimit: 1,
      },
      (response: ImagePickerResponse) => {
        if (response.didCancel) {
          resolve(null);
        } else if (response.errorCode) {
          console.error('Gallery error:', response.errorMessage);
          resolve(null);
        } else if (response.assets && response.assets.length > 0) {
          resolve(response.assets[0].uri || null);
        }
      }
    );
  });
};
```

### 7.4 定位服务使用示例

```tsx
// src/utils/location.ts
import Geolocation from '@react-native-community/geolocation';
import { Platform, PermissionsAndroid } from 'react-native';

interface Location {
  latitude: number;
  longitude: number;
  accuracy?: number;
}

export const requestLocationPermission = async (): Promise<boolean> => {
  if (Platform.OS === 'android') {
    const granted = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION,
      {
        title: '定位权限',
        message: '需要定位权限才能获取您的位置',
        buttonNeutral: '稍后询问',
        buttonNegative: '取消',
        buttonPositive: '确定',
      }
    );
    return granted === PermissionsAndroid.RESULTS.GRANTED;
  }
  return true;
};

export const getCurrentLocation = (): Promise<Location> => {
  return new Promise((resolve, reject) => {
    Geolocation.getCurrentPosition(
      (position) => {
        resolve({
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
          accuracy: position.coords.accuracy,
        });
      },
      (error) => {
        console.error('Location error:', error);
        reject(error);
      },
      {
        enableHighAccuracy: true,
        timeout: 15000,
        maximumAge: 10000,
      }
    );
  });
};
```

### 7.5 自定义原生模块（Android）

```java
// android/app/src/main/java/com/yourapp/ToastModule.java
package com.yourapp;

import android.widget.Toast;
import com.facebook.react.bridge.ReactApplicationContext;
import com.facebook.react.bridge.ReactContextBaseJavaModule;
import com.facebook.react.bridge.ReactMethod;
import javax.annotation.Nonnull;

public class ToastModule extends ReactContextBaseJavaModule {
    public ToastModule(@Nonnull ReactApplicationContext reactContext) {
        super(reactContext);
    }

    @Nonnull
    @Override
    public String getName() {
        return "ToastModule";
    }

    @ReactMethod
    public void show(String message, int duration) {
        Toast.makeText(
            getReactApplicationContext(),
            message,
            duration == 1 ? Toast.LENGTH_LONG : Toast.LENGTH_SHORT
        ).show();
    }
}
```

```java
// android/app/src/main/java/com/yourapp/ToastPackage.java
package com.yourapp;

import com.facebook.react.ReactPackage;
import com.facebook.react.bridge.NativeModule;
import com.facebook.react.uimanager.ViewManager;
import com.facebook.react.bridge.ReactApplicationContext;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import javax.annotation.Nonnull;

public class ToastPackage implements ReactPackage {
    @Nonnull
    @Override
    public List<NativeModule> createNativeModules(@Nonnull ReactApplicationContext reactContext) {
        List<NativeModule> modules = new ArrayList<>();
        modules.add(new ToastModule(reactContext));
        return modules;
    }

    @Nonnull
    @Override
    public List<ViewManager> createViewManagers(@Nonnull ReactApplicationContext reactContext) {
        return Collections.emptyList();
    }
}
```

```tsx
// src/native/Toast.ts
import { NativeModules } from 'react-native';

const { ToastModule } = NativeModules;

export const showToast = (message: string, duration: 'short' | 'long' = 'short') => {
  ToastModule.show(message, duration === 'long' ? 1 : 0);
};
```

---

## 八、样式系统

### 8.1 Flexbox布局

```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

const FlexboxExample: React.FC = () => {
  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.headerText}>Header</Text>
      </View>
      
      <View style={styles.content}>
        <View style={styles.sidebar}>
          <Text>Sidebar</Text>
        </View>
        <View style={styles.main}>
          <Text>Main Content</Text>
        </View>
      </View>
      
      <View style={styles.footer}>
        <Text style={styles.footerText}>Footer</Text>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: 'column',
  },
  header: {
    height: 60,
    backgroundColor: '#007AFF',
    justifyContent: 'center',
    alignItems: 'center',
  },
  headerText: {
    color: '#fff',
    fontSize: 18,
    fontWeight: 'bold',
  },
  content: {
    flex: 1,
    flexDirection: 'row',
  },
  sidebar: {
    width: 80,
    backgroundColor: '#f5f5f5',
    justifyContent: 'center',
    alignItems: 'center',
  },
  main: {
    flex: 1,
    backgroundColor: '#fff',
    justifyContent: 'center',
    alignItems: 'center',
  },
  footer: {
    height: 50,
    backgroundColor: '#333',
    justifyContent: 'center',
    alignItems: 'center',
  },
  footerText: {
    color: '#fff',
  },
});

export default FlexboxExample;
```

### 8.2 常用样式属性

| 属性 | 说明 | 示例值 |
|------|------|--------|
| flex | 弹性比例 | 1, 2, 0.5 |
| flexDirection | 主轴方向 | 'row', 'column' |
| justifyContent | 主轴对齐 | 'center', 'space-between' |
| alignItems | 交叉轴对齐 | 'center', 'flex-start' |
| padding | 内边距 | 10, { top: 10, bottom: 20 } |
| margin | 外边距 | 10, { horizontal: 10 } |
| width/height | 尺寸 | 100, '50%', 'auto' |
| borderRadius | 圆角 | 8 |
| shadow* | 阴影(iOS) | shadowOpacity, shadowRadius |
| elevation | 阴影(Android) | 5 |

---

## 九、网络请求

### 9.1 使用Fetch

```tsx
// src/api/client.ts
const BASE_URL = 'https://api.example.com';

interface RequestOptions {
  method?: 'GET' | 'POST' | 'PUT' | 'DELETE';
  headers?: Record<string, string>;
  body?: any;
}

export const request = async <T>(
  endpoint: string,
  options: RequestOptions = {}
): Promise<T> => {
  const { method = 'GET', headers = {}, body } = options;

  const config: RequestInit = {
    method,
    headers: {
      'Content-Type': 'application/json',
      ...headers,
    },
  };

  if (body) {
    config.body = JSON.stringify(body);
  }

  const response = await fetch(`${BASE_URL}${endpoint}`, config);

  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }

  return response.json();
};

export const api = {
  get: <T>(endpoint: string) => request<T>(endpoint),
  post: <T>(endpoint: string, body: any) =>
    request<T>(endpoint, { method: 'POST', body }),
  put: <T>(endpoint: string, body: any) =>
    request<T>(endpoint, { method: 'PUT', body }),
  delete: <T>(endpoint: string) =>
    request<T>(endpoint, { method: 'DELETE' }),
};
```

### 9.2 使用Axios

```bash
npm install axios
```

```tsx
// src/api/axiosClient.ts
import axios, { AxiosInstance, AxiosRequestConfig } from 'axios';

const instance: AxiosInstance = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

instance.interceptors.request.use(
  (config) => {
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

instance.interceptors.response.use(
  (response) => {
    return response.data;
  },
  (error) => {
    console.error('API Error:', error.response?.data || error.message);
    return Promise.reject(error);
  }
);

export default instance;
```

---

## 十、学习路径

```
React基础 → React Native组件 → 导航 → 状态管理 → 原生模块 → 实战项目
```

### 10.1 React基础

**学习内容**：
- React组件
- Hooks
- 状态管理
- 生命周期

**实践项目**：复习React知识

### 10.2 React Native组件

**学习内容**：
- 基础组件
- 样式系统
- 布局
- 事件处理

**实践项目**：实现简单UI界面

### 10.3 导航

**学习内容**：
- React Navigation 7.x
- 多种导航器
- 路由传参

**实践项目**：实现多页面应用

### 10.4 状态管理

**学习内容**：
- Context
- Zustand
- 数据持久化

**实践项目**：实现数据管理

### 10.5 原生模块

**学习内容**：
- 原生模块调用
- 权限管理
- 第三方库集成

**实践项目**：调用设备功能

---

## 十一、学习资源

- [React Native官网](https://reactnative.dev/)
- [React Navigation](https://reactnavigation.org/)
- [React Native中文网](https://reactnative.cn/)
- [React Native Directory](https://reactnative.directory/)

---

## 十二、常见问题

### Q1: Metro打包速度慢？

```bash
# 清理缓存
npm start -- --reset-cache

# 或删除缓存目录
rm -rf node_modules/.cache
```

### Q2: Android构建失败？

```bash
# 清理Android构建
cd android && ./gradlew clean && cd ..

# 删除build目录
rm -rf android/app/build
```

### Q3: iOS Pod安装失败？

```bash
# 更新CocoaPods
cd ios
pod repo update
pod install --repo-update
cd ..
```

### Q4: 如何调试？

```bash
# 打开开发者菜单
# iOS: Cmd + D
# Android: Cmd + M (Mac) 或 Ctrl + M (Windows)

# 使用Flipper调试（推荐）
# 下载地址：https://fbflipper.com/
```

---

[← 上一篇](01-Flutter跨平台开发.md) | [返回目录](../README.md) | [下一篇 →](03-Capacitor跨平台.md)

**文档维护者**：互联网开发科技树项目组
**最后更新**：2026-04-29
**参考文档**：[React Native官方文档](https://reactnative.dev/)、[React Navigation官方文档](https://reactnavigation.org/)
