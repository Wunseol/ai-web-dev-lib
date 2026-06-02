# Taro跨端框架

> **Taro跨端框架**：京东多端统一开发框架，支持微信/支付宝/百度/字节等小程序 + H5 + React Native

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Taro](https://taro.zone/)

---

## 一、Taro是什么

### 1.1 定义
Taro 是由京东凹凸实验室开发的多端统一开发框架，使用 React/Vue 语法编写一套代码，可编译到微信小程序、支付宝小程序、百度小程序、字节跳动小程序、QQ 小程序、H5、React Native 等多个平台。Taro 4.x 新增鸿蒙 C-API 支持，进一步拓展了跨端能力。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 多端覆盖 | 微信/支付宝/百度/字节/QQ 小程序 + H5 + RN + 鸿蒙 |
| React/Vue 双语法 | 支持 React 和 Vue 3 两种开发语法 |
| 编译时转换 | 将 JSX/模板编译为各平台原生代码 |
| 鸿蒙支持 | Taro 4.x 支持鸿蒙 C-API，覆盖鸿蒙生态 |
| 组件规范 | 统一组件 API，抹平各平台差异 |
| CLI 工具 | 完善的 CLI 工具链，支持创建/构建/预览 |
| TypeScript | 完整类型定义，类型安全开发 |
| 状态管理 | 支持 Redux/MobX/Pinia 等状态管理方案 |
| 社区生态 | 京东长期维护，社区活跃 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 多小程序覆盖 | 需要同时发布到微信、支付宝等多个小程序平台 |
| 小程序 + H5 | 一套代码同时生成小程序和 H5 版本 |
| 跨端应用 | 小程序 + H5 + App 多端统一 |
| 鸿蒙适配 | 需要覆盖鸿蒙生态的跨端需求 |
| React 团队 | 已有 React 技术栈，希望进入小程序领域 |
| 企业级项目 | 京东及众多企业在生产环境使用 |

---

## 二、核心概念

### 2.1 多端适配
Taro 通过编译时转换实现一套代码多端运行：

| 目标平台 | 编译产物 | 运行环境 |
|----------|----------|----------|
| 微信小程序 | wxml/wxss/js/json | 微信客户端 |
| 支付宝小程序 | axml/acss/js/json | 支付宝客户端 |
| 百度小程序 | swan/css/js/json | 百度客户端 |
| 字节跳动小程序 | ttml/ttss/js/json | 抖音/头条 |
| H5 | html/css/js | 浏览器 |
| React Native | React Native 组件 | iOS/Android |
| 鸿蒙 | ArkTS/C-API | 鸿蒙系统 |

编译命令：
```bash
taro build --type weapp
taro build --type alipay
taro build --type h5
taro build --type rn
taro build --type harmony
```

### 2.2 编译时转换
Taro 在编译阶段将 JSX/Vue 模板转换为各平台的原生模板语法：

**React 语法源码：**
```tsx
import { View, Text } from '@tarojs/components';
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View className="counter">
      <Text>计数: {count}</Text>
      <View className="btn" onClick={() => setCount(count + 1)}>+1</View>
    </View>
  );
}
```

**编译为微信小程序：**
```xml
<view class="counter">
  <text>计数: {{count}}</text>
  <view class="btn" bindtap="handleClick">+1</view>
</view>
```

**编译为 H5：**
```html
<div class="counter">
  <span>计数: 0</span>
  <div class="btn" onclick="handleClick">+1</div>
</div>
```

### 2.3 组件规范
Taro 提供统一的组件 API，抹平各平台差异：

| 分类 | 组件 | 说明 |
|------|------|------|
| 视图容器 | View、ScrollView、Swiper | 基础容器 |
| 基础内容 | Text、Image、Icon | 文本、图片、图标 |
| 表单组件 | Input、Button、Checkbox、Radio、Picker | 表单输入 |
| 导航 | Navigator | 页面导航 |
| 媒体 | Camera、Video、Audio | 多媒体 |
| 地图 | Map | 地图展示 |
| 画布 | Canvas | 画布绘制 |

### 2.4 API兼容
Taro 封装了各平台 API 差异，提供统一的 `Taro.xxx` 调用方式：

```typescript
import Taro from '@tarojs/taro';

Taro.request({
  url: 'https://api.example.com/data',
  method: 'GET',
  success: (res) => {
    console.log(res.data);
  },
});

Taro.setStorageSync('token', 'abc123');
const token = Taro.getStorageSync('token');

Taro.navigateTo({ url: '/pages/detail/index?id=1' });

Taro.showToast({ title: '操作成功', icon: 'success' });

Taro.getSystemInfo({
  success: (res) => {
    console.log(res.platform, res.windowWidth);
  },
});
```

| API 分类 | 示例 | 说明 |
|----------|------|------|
| 网络 | Taro.request | HTTP 请求 |
| 存储 | Taro.setStorageSync | 本地存储 |
| 路由 | Taro.navigateTo | 页面跳转 |
| 界面 | Taro.showToast | 提示框 |
| 设备 | Taro.getSystemInfo | 系统信息 |
| 位置 | Taro.getLocation | 获取位置 |
| 媒体 | Taro.chooseImage | 选择图片 |
| 文件 | Taro.uploadFile | 文件上传 |

---

## 三、安装与使用

### 3.1 安装 CLI
```bash
npm install -g @tarojs/cli
taro --version
```

### 3.2 创建项目
```bash
taro init my-taro-app
```

选择配置：
- 框架：React / Vue 3
- TypeScript：Yes
- CSS 预处理：Sass / Less / Stylus
- 编译工具：Webpack 5 / Vite
- 模板：默认模板

### 3.3 项目结构
```
my-taro-app/
├── src/
│   ├── pages/
│   │   ├── index/
│   │   │   └── index.tsx       ← 首页
│   │   └── list/
│   │       └── list.tsx        ← 列表页
│   ├── components/             ← 公共组件
│   ├── services/               ← API 服务
│   ├── store/                  ← 状态管理
│   ├── app.config.ts           ← 应用配置
│   ├── app.tsx                 ← 应用入口
│   └── app.scss                ← 全局样式
├── config/
│   ├── index.ts                ← 构建配置
│   ├── dev.ts                  ← 开发环境配置
│   └── prod.ts                 ← 生产环境配置
└── package.json
```

### 3.4 应用配置
```typescript
export default defineAppConfig({
  pages: [
    'pages/index/index',
    'pages/list/index',
    'pages/detail/index',
  ],
  window: {
    backgroundTextStyle: 'light',
    navigationBarBackgroundColor: '#fff',
    navigationBarTitleText: 'Taro App',
    navigationBarTextStyle: 'black',
  },
  tabBar: {
    color: '#999',
    selectedColor: '#333',
    list: [
      {
        pagePath: 'pages/index/index',
        text: '首页',
      },
      {
        pagePath: 'pages/list/index',
        text: '列表',
      },
    ],
  },
});
```

### 3.5 完整页面示例
```tsx
import { View, Text, Input, Button } from '@tarojs/components';
import { useState } from 'react';
import Taro from '@tarojs/taro';
import './index.scss';

interface Todo {
  id: number;
  text: string;
  done: boolean;
}

export default function Index() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [input, setInput] = useState('');

  const addTodo = () => {
    const text = input.trim();
    if (!text) {
      Taro.showToast({ title: '请输入内容', icon: 'none' });
      return;
    }
    setTodos([...todos, { id: Date.now(), text, done: false }]);
    setInput('');
  };

  const toggleTodo = (id: number) => {
    setTodos(todos.map(t =>
      t.id === id ? { ...t, done: !t.done } : t
    ));
  };

  const removeTodo = (id: number) => {
    setTodos(todos.filter(t => t.id !== id));
  };

  return (
    <View className="index">
      <Text className="title">待办事项</Text>
      <View className="input-row">
        <Input
          value={input}
          onInput={(e) => setInput(e.detail.value)}
          placeholder="添加待办..."
          className="todo-input"
        />
        <Button onClick={addTodo} size="mini" type="primary">添加</Button>
      </View>
      <View className="todo-list">
        {todos.map((todo) => (
          <View key={todo.id} className="todo-item">
            <Text
              className={`todo-text ${todo.done ? 'done' : ''}`}
              onClick={() => toggleTodo(todo.id)}
            >
              {todo.text}
            </Text>
            <Text className="remove-btn" onClick={() => removeTodo(todo.id)}>删除</Text>
          </View>
        ))}
      </View>
    </View>
  );
}
```

---

## 四、与UniApp对比

| 特性 | Taro | UniApp |
|------|------|--------|
| 开发语法 | React / Vue 3 | Vue 3 为主 |
| 背后团队 | 京东凹凸实验室 | DCloud |
| 小程序支持 | 微信/支付宝/百度/字节/QQ | 微信/支付宝/百度/字节/QQ |
| H5 支持 | 支持 | 支持 |
| App 支持 | React Native | 原生渲染 |
| 鸿蒙支持 | C-API（4.x） | 原生支持 |
| 编译方式 | 编译时 JSX/模板转换 | 编译时 Vue 模板转换 |
| 状态管理 | Redux/MobX/Pinia | Pinia/Vuex |
| CSS 方案 | Sass/Less/Stylus | rpx/Sass/Less |
| 条件编译 | process.env.TARO_ENV | #ifdef |
| CLI 工具 | @tarojs/cli | HBuilderX / CLI |
| 包体积 | 按需引入 | 按需引入 |
| 社区规模 | 较大 | 国内最大 |
| 学习曲线 | React 开发者低 | Vue 开发者低 |
| 设计理念 | React-like 跨端 | Vue-like 跨端 |

### 条件编译对比

**Taro：**
```typescript
if (process.env.TARO_ENV === 'weapp') {
  console.log('微信小程序');
}

if (process.env.TARO_ENV === 'h5') {
  console.log('H5');
}
```

**UniApp：**
```javascript
// #ifdef MP-WEIXIN
console.log('微信小程序');
// #endif
```

---

## 五、适用场景

### 5.1 最佳场景
- **多小程序覆盖**：需要同时发布微信、支付宝等多个小程序
- **React 技术栈**：团队熟悉 React，希望进入小程序领域
- **鸿蒙适配**：需要覆盖鸿蒙生态
- **H5 + 小程序**：一套代码同时生成 H5 和小程序

### 5.2 状态管理
Taro 支持多种状态管理方案：

**Redux：**
```bash
npm install @tarojs/redux @tarojs/redux-h5 redux
```

**Pinia（Vue 3）：**
```bash
npm install pinia
```

**Zustand（React）：**
```typescript
import { create } from 'zustand';

const useStore = create((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  logout: () => set({ user: null }),
}));
```

### 5.3 不适合场景
- 单一平台小程序（推荐原生开发或平台专属框架）
- 纯 H5 项目（推荐 Vite + React/Vue）
- 复杂动画和自定义渲染（受限于小程序能力）
- Vue 2 项目（推荐 UniApp）

---

## 六、学习资源

- [Taro 官方文档](https://docs.taro.zone/docs/)
- [Taro GitHub](https://github.com/NervJS/taro)
- [Taro 示例项目](https://github.com/NervJS/taro-ui)
- [Taro UI 组件库](https://taro-ui.jd.com/)
- [Taro 物料市场](https://taro.zone/materials)
- [京东凹凸实验室](https://aotu.io/)

---

[← 上一篇](02-UniApp跨平台开发.md) | [返回目录](../README.md)
