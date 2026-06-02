# Rspack与Rsbuild

> **Rspack与Rsbuild**：Rust实现的高性能打包工具，Webpack兼容，构建速度10x提升

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Rspack](https://rspack.dev/) · [Rsbuild](https://rsbuild.dev/)

---

## 一、Rspack与Rsbuild是什么

### 1.1 定义
**Rspack** 是由字节跳动开源的 Rust 实现的高性能 JavaScript 打包工具，旨在作为 Webpack 的 Rust 替代品，提供与 Webpack 高度兼容的 API 和 Loader 生态，同时将构建速度提升 10 倍以上。

**Rsbuild** 是基于 Rspack 的更高层构建工具，提供开箱即用的开发体验，内置 TypeScript、React/Vue/Svelte 支持、CSS 方案、静态资源处理等，类似于 Vite 之于 Rollup 的关系。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Rust 高性能 | 核心用 Rust 编写，利用多线程并行编译，构建速度极快 |
| Webpack 兼容 | 兼容 Webpack 配置格式和大部分 Loader/Plugin |
| Loader 兼容 | 支持 babel-loader、css-loader、style-loader 等主流 Loader |
| 增量编译 | HMR 速度极快，毫秒级热更新响应 |
| Rsbuild 封装 | Rsbuild 提供更高层抽象，零配置开箱即用 |
| 插件生态 | Rsbuild 插件系统简洁，覆盖主流框架和工具链 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| Webpack 迁移 | 大型 Webpack 项目希望提升构建速度但不想重写配置 |
| 新项目构建 | 新项目使用 Rsbuild 零配置快速启动 |
| Monorepo | 大型仓库需要快速增量构建 |
| CI/CD 优化 | 缩短持续集成中的构建耗时 |
| 企业级应用 | 需要稳定性和兼容性的生产环境 |

---

## 二、核心概念

### 2.1 Rspack 架构
Rspack 在架构上与 Webpack 保持一致：Entry → Module Graph → Chunk Graph → Assets，但用 Rust 重写了整个编译管线，关键阶段均支持并行处理。

### 2.2 Rsbuild 架构
Rsbuild 在 Rspack 之上封装了以下能力：

| 层级 | 职责 |
|------|------|
| Rsbuild 配置 | 简化的用户配置（source/resolve/output/tools 等） |
| 插件系统 | 框架集成（React/Vue/Svelte）、CSS 方案、静态资源 |
| Rspack 核心 | 底层打包引擎，模块解析与代码生成 |
| Rust 运行时 | 原生性能的编译与优化 |

### 2.3 与 Webpack 的兼容性
Rspack 兼容 Webpack 的核心概念：Entry、Output、Module、Chunk、Loader、Plugin。大部分 Webpack 配置可直接迁移使用，部分不兼容项可通过 `rspackExperiments` 配置适配。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Rspack | Rust实现、Webpack兼容、极速构建 | Webpack迁移、大型项目 |
| Webpack | 生态最全、Loader/Plugin丰富 | 遗留项目、复杂定制需求 |
| Vite | ESM开发、Rollup生产构建 | 新项目、中小型应用 |
| Turbopack | Rust实现、Next.js内置 | Next.js项目 |
| esbuild | Go实现、超快编译 | 库构建、简单打包 |

---

## 四、快速上手

### 4.1 安装
```bash
npm create rsbuild@latest my-app
cd my-app
npm install
npm run dev
```

### 4.2 Rsbuild 配置
```javascript
import { defineConfig } from '@rsbuild/core';
import { pluginReact } from '@rsbuild/plugin-react';

export default defineConfig({
  plugins: [pluginReact()],
  source: {
    entry: { index: './src/index.tsx' },
  },
  output: {
    distPath: { root: 'dist' },
    assetPrefix: '/',
  },
  html: {
    title: 'My App',
    template: './public/index.html',
  },
  performance: {
    chunkSplit: { strategy: 'split-by-experience' },
  },
});
```

### 4.3 Rspack 配置
```javascript
const path = require('path');

module.exports = {
  entry: './src/index.tsx',
  output: { path: path.resolve(__dirname, 'dist'), filename: '[name].[contenthash].js' },
  module: {
    rules: [
      { test: /\.tsx?$/, use: 'builtin:swc-loader', exclude: /node_modules/ },
      { test: /\.css$/, use: ['style-loader', 'css-loader', 'postcss-loader'] },
      { test: /\.(png|jpg|svg)$/, type: 'asset/resource' },
    ],
  },
  resolve: { extensions: ['.tsx', '.ts', '.js'] },
};
```

---

## 五、Webpack 迁移指南

### 5.1 迁移步骤
1. 将 `webpack.config.js` 重命名为 `rspack.config.js`
2. 替换 `webpack` 导入为 `@rspack/core`
3. 将 `babel-loader` 替换为 `builtin:swc-loader`
4. 将 `ts-loader` 替换为 `builtin:swc-loader`
5. 检查不兼容的 Plugin，查找 Rspack 替代方案
6. 运行 `rspack build` 验证构建结果

### 5.2 常见替换
| Webpack | Rspack | 说明 |
|---------|--------|------|
| babel-loader | builtin:swc-loader | SWC 编译，性能更优 |
| ts-loader | builtin:swc-loader | SWC 支持 TypeScript |
| css-loader | builtin:lightningcss-loader | LightningCSS 编译 |
| mini-css-extract-plugin | builtin:css-extract | 内置 CSS 提取 |
| terser-webpack-plugin | builtin:swc-minifier | SWC 压缩 |

---

## 六、最佳实践

1. **新项目用 Rsbuild**：Rsbuild 零配置开箱即用，减少配置负担
2. **迁移用 Rspack**：Webpack 项目逐步替换为 Rspack，最小化改动
3. **使用 builtin Loader**：优先使用 Rspack 内置 Loader，性能远超 JS Loader
4. **合理拆包**：利用 `split-by-experience` 策略自动优化分包
5. **持久化缓存**：开启 `cache: { type: 'filesystem' }` 加速二次构建
6. **SWC 替代 Babel**：SWC 编译速度比 Babel 快 20 倍以上

---

## 七、学习资源

- [Rspack 官方文档](https://rspack.dev/docs/start/quick-start)
- [Rsbuild 官方文档](https://rsbuild.dev/guide/start/quick-start)
- [Rspack GitHub](https://github.com/web-infra-dev/rspack)
- [Webpack 迁移指南](https://rspack.dev/guide/migration/webpack)
- [Rsbuild 插件列表](https://rsbuild.dev/plugins/list/)

---

[← 上一篇](05-Tailwind CSS.md) | [下一篇 →](07-shadcn-ui组件库.md) | [返回目录](../README.md)
