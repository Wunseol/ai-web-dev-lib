# UniApp跨平台开发

> **UniApp跨平台开发**：一套代码多端覆盖的跨平台框架

> **文档版本**：v1.0
> **更新时间**：2026-04-30
> **官方文档**：[uni-app官网](https://uniapp.dcloud.net.cn/)

---

## 一、项目概述

### 1.1 是什么

UniApp是DCloud公司推出的跨平台开发框架，开发者编写一套代码，可发布到iOS、Android、小程序（微信/支付宝/抖音/QQ等）、H5、鸿蒙等多个平台。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 维护状态 |
|------|------|------|----------|
| uni-app | 4.x | 跨平台框架 | 活跃维护 |
| HBuilderX | 4.x | 官方IDE | 活跃维护 |
| Vue | 3.x | 前端框架 | 活跃维护 |
| Node.js | 20.x LTS | 运行环境 | 活跃维护 |

> ⚠️ **时效性**：UniApp 4.x 引入了Vue 3支持和鸿蒙原生支持，建议关注官方更新日志。

### 1.3 核心优势

| 优势 | 说明 |
|------|------|
| 多端覆盖 | iOS、Android、小程序、H5、鸿蒙 |
| 开发效率 | 一套代码，多端复用 |
| 生态完善 | 丰富的组件库和插件市场 |
| 性能优秀 | 原生渲染，性能接近原生 |

---

## 二、环境准备

### 2.1 Node.js安装

```bash
node --version
npm --version
```

> **为什么这样做**：Node.js是uni-app的运行环境，HBuilderX也需要Node.js进行扩展。

### 2.2 HBuilderX安装

1. 访问 [HBuilderX官网](https://www.dcloud.io/hbuilderx.html)
2. 下载Windows或macOS版本
3. 解压到指定目录
4. 安装插件：工具 → 插件安装 → uni-app相关插件

> **为什么这样做**：HBuilderX是官方IDE，对uni-app提供了最好的支持，包括语法提示、模板创建、运行调试等功能。

### 2.3 Vue CLI方式（可选）

```bash
npm install -g @vue/cli
npm install -g @dcloudio/uni-cli
```

> **为什么这样做**：如果你习惯使用VS Code等外部编辑器，可以使用Vue CLI创建uni-app项目。

### 2.4 微信小程序开发工具

1. 下载 [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)
2. 安装并登录微信开发者账号

---

## 三、项目搭建

### 3.1 使用HBuilderX创建项目

1. 打开HBuilderX
2. 文件 → 新建 → 项目
3. 选择"uni-app"模板
4. 输入项目名称：my-uniapp-project
5. 选择Vue版本：Vue 3
6. 点击创建

> **为什么这样做**：HBuilderX提供了uni-app官方模板，包含完整的项目结构和基础配置。

### 3.2 项目目录结构

```
my-uniapp-project/
├── pages/                    # 页面目录
│   ├── index/
│   │   └── index.vue         # 首页
│   └── list/
│       └── list.vue          # 列表页
├── static/                   # 静态资源
├── App.vue                   # 应用配置
├── main.js                   # 应用入口
├── manifest.json             # 应用配置
├── pages.json                # 页面路由配置
├── uni.scss                  # 全局样式变量
└── vite.config.js            # Vite配置
```

### 3.3 页面路由配置（pages.json）

```json
{
  "pages": [
    {
      "path": "pages/index/index",
      "style": {
        "navigationBarTitleText": "首页"
      }
    },
    {
      "path": "pages/list/list",
      "style": {
        "navigationBarTitleText": "列表"
      }
    }
  ],
  "globalStyle": {
    "navigationBarTextStyle": "black",
    "navigationBarTitleText": "uni-app",
    "navigationBarBackgroundColor": "#F8F8F8",
    "backgroundColor": "#F8F8F8"
  }
}
```

> **为什么这样做**：pages.json定义了应用的页面路由和全局样式，是uni-app的核心配置文件。

### 3.4 应用配置（manifest.json）

```json
{
  "name": "my-uniapp-project",
  "appid": "",
  "description": "我的uni-app项目",
  "versionName": "1.0.0",
  "versionCode": "100",
  "app-plus": {
    "usingComponents": true,
    "nvueStyleCompiler": "uni-app",
    "compilerVersion": 3,
    "splashscreen": {
      "alwaysShowBeforeRender": true,
      "waiting": true,
      "autoclose": true,
      "delay": 0
    }
  },
  "mp-weixin": {
    "appid": "",
    "setting": {
      "urlCheck": false
    },
    "usingComponents": true
  },
  "h5": {
    "router": {
      "mode": "hash"
    }
  }
}
```

> **为什么这样做**：manifest.json配置了各平台的应用信息、权限、启动画面等。

---

## 四、工具使用详解

### 4.1 模板语法

#### 数据绑定

```vue
<template>
  <view>
    <text>{{ message }}</text>
    <text>{{ user.name }}</text>
  </view>
</template>

<script setup>
const message = 'Hello uni-app'
const user = {
  name: '张三',
  age: 25
}
</script>
```

#### 条件渲染

```vue
<template>
  <view>
    <text v-if="show">显示内容</text>
    <text v-else>隐藏内容</text>
  </view>
</template>
```

#### 列表渲染

```vue
<template>
  <view>
    <view v-for="(item, index) in list" :key="index">
      <text>{{ item.title }}</text>
    </view>
  </view>
</template>
```

### 4.2 样式

#### 尺寸单位

| 单位 | 说明 | 适用场景 |
|------|------|----------|
| px | 像素 | 固定尺寸 |
| rpx | 响应式像素 | 页面布局 |
| vw/vh | 视口单位 | 全屏布局 |

```css
.box {
  width: 750rpx;
  height: 200px;
  margin: 20rpx;
  padding: 10rpx;
}
```

#### 全局样式变量（uni.scss）

```scss
$uni-primary: #007aff;
$uni-success: #4cd964;
$uni-warning: #f0ad4e;
$uni-error: #dd524d;
```

### 4.3 生命周期

#### 应用生命周期

| 生命周期 | 说明 |
|----------|------|
| onLaunch | 应用启动 |
| onShow | 应用显示 |
| onHide | 应用隐藏 |
| onError | 错误监听 |

```javascript
onLaunch() {
  console.log('应用启动')
},
onShow() {
  console.log('应用显示')
},
onHide() {
  console.log('应用隐藏')
}
```

#### 页面生命周期

| 生命周期 | 说明 |
|----------|------|
| onLoad | 页面加载 |
| onShow | 页面显示 |
| onReady | 页面渲染完成 |
| onHide | 页面隐藏 |
| onUnload | 页面卸载 |

```javascript
onLoad(options) {
  console.log('页面加载', options)
},
onShow() {
  console.log('页面显示')
},
onReady() {
  console.log('页面渲染完成')
}
```

### 4.4 组件系统

#### 基础组件

| 组件 | 说明 |
|------|------|
| view | 容器组件 |
| text | 文本组件 |
| image | 图片组件 |
| scroll-view | 滚动容器 |
| swiper | 轮播组件 |

#### 表单组件

| 组件 | 说明 |
|------|------|
| button | 按钮 |
| input | 输入框 |
| textarea | 多行文本 |
| checkbox | 复选框 |
| radio | 单选框 |
| picker | 选择器 |

### 4.5 API详解

#### 网络请求

```javascript
uni.request({
  url: 'https://api.example.com/data',
  method: 'GET',
  data: {
    page: 1,
    size: 10
  },
  success: (res) => {
    console.log(res.data)
  },
  fail: (err) => {
    console.error(err)
  }
})
```

#### 本地存储

```javascript
uni.setStorageSync('token', 'abc123')
const token = uni.getStorageSync('token')
uni.removeStorageSync('token')
```

#### 页面跳转

```javascript
uni.navigateTo({
  url: '/pages/list/list?id=1'
})

uni.redirectTo({
  url: '/pages/list/list'
})

uni.switchTab({
  url: '/pages/index/index'
})

uni.reLaunch({
  url: '/pages/index/index'
})
```

### 4.6 条件编译

```javascript
// #ifdef MP-WEIXIN
console.log('只在微信小程序中执行')
// #endif

// #ifdef APP-PLUS
console.log('只在App中执行')
// #endif

// #ifdef H5
console.log('只在H5中执行')
// #endif
```

| 条件编译符 | 平台 |
|------------|------|
| MP-WEIXIN | 微信小程序 |
| MP-ALIPAY | 支付宝小程序 |
| MP-BAIDU | 百度小程序 |
| MP-TOUTIAO | 抖音小程序 |
| APP-PLUS | App |
| H5 | H5 |

---

## 五、运行与验证

### 5.1 运行到H5

1. 在HBuilderX中打开项目
2. 点击运行 → 运行到浏览器 → Chrome
3. 项目自动在浏览器中打开

### 5.2 运行到微信小程序

1. 点击运行 → 运行到小程序模拟器 → 微信开发者工具
2. 首次运行需要配置微信开发者工具路径
3. 微信开发者工具自动打开并加载项目

### 5.3 运行到App

1. 连接手机或模拟器
2. 点击运行 → 运行到手机或模拟器
3. 选择目标设备

### 5.4 验证清单

- [ ] 项目创建成功
- [ ] 页面正常显示
- [ ] 样式正确渲染
- [ ] 数据绑定正常
- [ ] 页面跳转正常
- [ ] API调用正常

---

## 六、常见问题

### Q1: HBuilderX提示"uni-app编译器未安装"

进入工具 → 插件安装 → 找到uni-app相关插件并安装。

### Q2: 微信小程序中样式不生效

检查是否使用了小程序的特殊样式，如rpx单位在小程序中需要使用。

### Q3: API在某些平台不兼容

使用条件编译处理不同平台的差异，或查阅官方文档查看API的平台支持情况。

### Q4: 如何获取设备信息

```javascript
uni.getSystemInfo({
  success: (res) => {
    console.log(res.platform)
    console.log(res.screenWidth)
  }
})
```

### Q5: 原生插件如何使用

在插件市场购买或下载插件，然后在manifest.json中配置原生插件。

### Q6: H5模式下路由跳转404

检查vite.config.js中的base配置，确保与服务器部署路径一致。

---

## 七、学习要点总结

| 技术点 | 掌握程度 | 说明 |
|--------|----------|------|
| 项目结构 | 必学 | 理解各目录和文件的用途 |
| pages.json | 必学 | 页面路由配置核心文件 |
| manifest.json | 必学 | 应用配置 |
| 生命周期 | 必学 | 应用和页面的生命周期 |
| 组件使用 | 必学 | 基础组件和表单组件 |
| API调用 | 必学 | 网络、存储、跳转 |
| 条件编译 | 进阶 | 多平台差异化处理 |
| 原生插件 | 进阶 | 调用原生能力 |

### 官方文档链接

- [uni-app官网](https://uniapp.dcloud.net.cn/)
- [uni-app文档](https://uniapp.dcloud.net.cn/tutorial/)
- [uni-ui组件库](https://uniapp.dcloud.net.cn/component/uniui/)
- [插件市场](https://ext.dcloud.net.cn/)

### 学习路径

1. 基础：环境搭建 → 项目结构 → 生命周期 → 基础组件
2. 进阶：API调用 → 样式处理 → 条件编译
3. 高级：原生插件 → 性能优化 → 自动化测试

---

[← 上一篇](01-小程序开发.md) | [返回目录](../README.md)
