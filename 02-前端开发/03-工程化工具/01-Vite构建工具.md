# Vite构建工具学习文档

> **Vite构建工具**：下一代前端构建工具

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 一、技术概述

### 1.1 什么是Vite

Vite是下一代前端构建工具，利用浏览器原生ES Module实现极速开发体验，使用Rollup进行生产构建。

### 1.2 核心优势

| 优势 | 说明 |
|------|------|
| 极速启动 | 利用原生ES Module，无需打包即可启动 |
| 即时热更新 | HMR速度与项目规模无关 |
| 开箱即用 | TypeScript、CSS Modules、PostCSS等内置支持 |
| 丰富插件 | 兼容Rollup插件生态 |

### 1.3 版本信息

| 版本 | 状态 | 说明 |
|------|------|------|
| Vite 7.0 | Stable | 最新稳定版 |
| Vite 8.0 | Beta | 使用Rolldown驱动 |

> ⚠️ **时效性提示**：Vite 8.0 使用 Rolldown 驱动，构建速度大幅提升。详见[Vite官网](https://cn.vitejs.dev/)。

---

## 二、安装与创建项目

### 2.1 创建新项目

```bash
npm create vite@latest my-project

cd my-project
npm install
npm run dev
```

### 2.2 选择模板

```bash
npm create vite@latest my-project -- --template react-ts
```

| 模板 | 说明 |
|------|------|
| vanilla | 原生JavaScript |
| vanilla-ts | 原生TypeScript |
| vue | Vue 3 |
| vue-ts | Vue 3 + TypeScript |
| react | React |
| react-ts | React + TypeScript |
| react-swc | React + SWC |
| react-swc-ts | React + SWC + TypeScript |
| svelte | Svelte |
| svelte-ts | Svelte + TypeScript |

---

## 三、基本使用

### 3.1 常用命令

```bash
npm run dev       # 启动开发服务器
npm run build     # 构建生产版本
npm run preview   # 预览生产构建
npm run optimize  # 预构建依赖
```

### 3.2 项目结构

```
my-project/
├── public/            # 静态资源
│   └── favicon.ico
├── src/
│   ├── assets/        # 项目资源
│   ├── components/    # 组件
│   ├── App.tsx        # 根组件
│   └── main.tsx       # 入口文件
├── index.html         # HTML入口
├── vite.config.ts     # Vite配置
├── tsconfig.json      # TypeScript配置
└── package.json
```

---

## 四、配置文件详解

### 4.1 基础配置

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  root: '.',
  base: '/',
  publicDir: 'public',
  build: {
    outDir: 'dist',
    sourcemap: true,
  },
  server: {
    port: 3000,
    open: true,
  },
})
```

### 4.2 路径别名

```typescript
import { defineConfig } from 'vite'
import path from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@utils': path.resolve(__dirname, './src/utils'),
    },
  },
})
```

对应 `tsconfig.json`：
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@utils/*": ["./src/utils/*"]
    }
  }
}
```

### 4.3 开发服务器代理

```typescript
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
})
```

### 4.4 构建优化

```typescript
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router'],
        },
      },
    },
    chunkSizeWarningLimit: 1000,
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
      },
    },
  },
})
```

---

## 五、环境变量

### 5.1 环境变量文件

```
.env                # 所有环境加载
.env.local          # 所有环境加载，被git忽略
.env.development    # 开发环境加载
.env.production     # 生产环境加载
```

### 5.2 定义环境变量

```bash
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=My App
```

> ⚠️ **注意**：只有以 `VITE_` 前缀的变量才会暴露给客户端代码。

### 5.3 使用环境变量

```typescript
const apiUrl = import.meta.env.VITE_API_URL
const appTitle = import.meta.env.VITE_APP_TITLE
const isDev = import.meta.env.DEV
const isProd = import.meta.env.PROD
const mode = import.meta.env.MODE
```

---

## 六、插件系统

### 6.1 常用插件

| 插件 | 说明 |
|------|------|
| @vitejs/plugin-react | React支持 |
| @vitejs/plugin-vue | Vue 3支持 |
| @vitejs/plugin-vue-jsx | Vue JSX支持 |
| vite-plugin-svgr | SVG转React组件 |
| vite-plugin-compression | Gzip压缩 |
| vite-plugin-pwa | PWA支持 |

### 6.2 使用插件

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import svgr from 'vite-plugin-svgr'

export default defineConfig({
  plugins: [
    react(),
    svgr(),
  ],
})
```

---

## 七、CSS支持

### 7.1 CSS Modules

```css
/* styles.module.css */
.container {
  display: flex;
}
.title {
  font-size: 24px;
}
```

```tsx
import styles from './styles.module.css'

function App() {
  return (
    <div className={styles.container}>
      <h1 className={styles.title}>Hello</h1>
    </div>
  )
}
```

### 7.2 CSS预处理器

```bash
npm install -D sass
npm install -D less
npm install -D stylus
```

### 7.3 PostCSS

创建 `postcss.config.js`：
```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

---

## 八、与Webpack对比

| 特性 | Vite | Webpack |
|------|------|---------|
| 开发启动 | 毫秒级 | 随项目增大变慢 |
| HMR速度 | 即时 | 随项目增大变慢 |
| 构建工具 | Rollup | Webpack |
| 配置复杂度 | 简单 | 复杂 |
| 生态成熟度 | 快速增长 | 非常成熟 |
| 原生ESM | 支持 | 不支持 |

---

## 九、学习路径

```
1. 创建项目 → 2. 学习配置文件 → 3. 使用环境变量
→ 4. 配置代理 → 5. 学习插件系统 → 6. 构建优化
```

---

## 十、学习资源

| 资源 | 链接 |
|------|------|
| Vite官网 | https://cn.vitejs.dev/ |
| Vite GitHub | https://github.com/vitejs/vite |
| Vite插件 | https://vitejs.dev/plugins/ |
| Rollup文档 | https://rollupjs.org/ |

---

---

[返回目录](../README.md) | [下一篇 →](02-前端工程化.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
