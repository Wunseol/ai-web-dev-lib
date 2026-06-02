# UnoCSS原子化CSS

> **UnoCSS原子化CSS**：即时按需原子化 CSS 引擎，Tailwind CSS 替代方案，Anthony Fu 开发

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[UnoCSS](https://unocss.dev/)

---

## 一、UnoCSS是什么

### 1.1 定义
UnoCSS 是由 Anthony Fu（Vue/Vite 核心团队成员）开发的即时按需原子化 CSS 引擎，定位为 Tailwind CSS 的高性能替代方案。UnoCSS 不解析 CSS 文件，而是在构建时扫描源码中的工具类使用情况，按需生成对应的 CSS，实现零冗余的极致产物体积。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 即时按需 | 构建时扫描源码，仅生成使用到的 CSS |
| 极致性能 | 不解析 CSS，纯字符串匹配，速度远超 Tailwind |
| 预设系统 | 内置 Tailwind/Wind4/Icons 等预设，也可自定义 |
| 快捷方式 | 可定义工具类别名，减少重复书写 |
| 图标支持 | 任意图标集作为 CSS 类使用，按需加载 |
| 自定义规则 | 支持正则匹配的自定义规则，灵活扩展 |
| 变体系统 | 支持前缀变体（hover:、dark:、md: 等） |
| 多框架支持 | Vite/Webpack/Nuxt/Astro/SvelteKit 等 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| Vite 项目 | 与 Vite 深度集成，HMR 极速 |
| Tailwind 迁移 | 兼容 Tailwind 语法，平滑迁移 |
| 图标方案 | 替代图标组件，CSS 类直接使用图标 |
| 组件库 | 为组件库提供原子化样式方案 |
| 性能敏感 | 对 CSS 产物体积和构建速度有极致要求 |
| 自定义设计系统 | 需要高度自定义的工具类系统 |

---

## 二、核心概念

### 2.1 原子化 CSS
原子化 CSS 将每个 CSS 属性拆分为独立的工具类，组合使用而非编写自定义样式：

```html
<div class="flex items-center justify-between p-4 bg-white rounded-lg shadow-md">
  <h2 class="text-xl font-bold text-gray-900">标题</h2>
  <span class="text-sm text-gray-500">副标题</span>
</div>
```

对比传统 CSS：
```css
.card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  background-color: white;
  border-radius: 0.5rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}
.card-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: #111827;
}
.card-subtitle {
  font-size: 0.875rem;
  color: #6b7280;
}
```

### 2.2 预设系统
UnoCSS 通过预设提供工具类定义，可按需组合：

| 预设 | 说明 |
|------|------|
| presetUno | 默认预设，等效于 Tailwind CSS + Windi CSS |
| presetWind4 | Tailwind CSS v4 兼容预设 |
| presetMini | 最小化预设，仅包含基础工具类 |
| presetIcons | 图标预设，支持 Iconify 图标集 |
| presetAttributify | 属性化模式，将类名写为属性 |
| presetTagify | 标签化模式，工具类作为自定义标签 |
| presetTypography | 排版预设，类似 Tailwind Typography |
| presetWebFonts | 自动加载 Web 字体 |

```typescript
import { defineConfig, presetUno, presetAttributify, presetIcons } from 'unocss';

export default defineConfig({
  presets: [
    presetUno(),
    presetAttributify(),
    presetIcons({
      scale: 1.2,
      cdn: 'https://esm.sh/'
    }),
  ],
});
```

### 2.3 快捷方式
快捷方式用于组合常用工具类，减少重复书写：

```typescript
import { defineConfig, presetUno } from 'unocss';

export default defineConfig({
  presets: [presetUno()],
  shortcuts: {
    'btn': 'px-4 py-2 rounded inline-block cursor-pointer font-medium disabled:cursor-not-allowed disabled:opacity-50',
    'btn-primary': 'btn bg-blue-500 text-white hover:bg-blue-600',
    'btn-secondary': 'btn bg-gray-200 text-gray-800 hover:bg-gray-300',
    'btn-danger': 'btn bg-red-500 text-white hover:bg-red-600',
    'card': 'p-4 bg-white rounded-lg shadow-md border border-gray-200',
    'input': 'px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500',
  },
});
```

使用：
```html
<button class="btn-primary">主要按钮</button>
<button class="btn-secondary">次要按钮</button>
<button class="btn-danger">危险按钮</button>
<div class="card">卡片内容</div>
<input class="input" placeholder="请输入..." />
```

### 2.4 图标支持
通过 presetIcons 将任意 Iconify 图标作为 CSS 类使用：

```typescript
import { defineConfig, presetUno, presetIcons } from 'unocss';

export default defineConfig({
  presets: [
    presetUno(),
    presetIcons({
      collections: {
        carbon: () => import('@iconify-json/carbon/icons.json').then(m => m.default),
        mdi: () => import('@iconify-json/mdi/icons.json').then(m => m.default),
      }
    }),
  ],
});
```

使用：
```html
<div class="i-carbon-home text-2xl"></div>
<div class="i-mdi-account text-blue-500"></div>
<button class="i-carbon-add flex items-center gap-2">
  添加
</button>
```

---

## 三、安装与配置

### 3.1 Vite 项目安装
```bash
npm install -D unocss
```

配置 `vite.config.ts`：
```typescript
import { defineConfig } from 'vite';
import UnoCSS from 'unocss/vite';
import { presetUno, presetAttributify, presetIcons } from 'unocss';

export default defineConfig({
  plugins: [
    UnoCSS({
      presets: [
        presetUno(),
        presetAttributify(),
        presetIcons(),
      ],
      shortcuts: {
        'btn': 'px-4 py-2 rounded cursor-pointer font-medium',
        'btn-primary': 'btn bg-blue-500 text-white hover:bg-blue-600',
      },
    }),
  ],
});
```

入口文件引入虚拟模块：
```typescript
import 'virtual:uno.css';
```

### 3.2 Nuxt 项目安装
```bash
npx nuxi module add unocss
```

`nuxt.config.ts`：
```typescript
export default defineNuxtConfig({
  modules: ['@unocss/nuxt'],
  unocss: {
    presets: [presetUno(), presetAttributify()],
  },
});
```

### 3.3 完整配置示例
```typescript
import {
  defineConfig,
  presetUno,
  presetAttributify,
  presetIcons,
  presetTypography,
  transformerDirectives,
  transformerVariantGroup,
} from 'unocss';

export default defineConfig({
  presets: [
    presetUno(),
    presetAttributify(),
    presetIcons({
      scale: 1.2,
      warn: true,
    }),
    presetTypography(),
  ],
  shortcuts: {
    'btn': 'px-4 py-2 rounded cursor-pointer font-medium transition-colors duration-200',
    'btn-primary': 'btn bg-blue-500 text-white hover:bg-blue-600',
    'btn-secondary': 'btn bg-gray-200 text-gray-800 hover:bg-gray-300',
    'card': 'p-6 bg-white rounded-lg shadow-md',
    'container': 'max-w-7xl mx-auto px-4 sm:px-6 lg:px-8',
  },
  theme: {
    colors: {
      primary: '#3b82f6',
      secondary: '#64748b',
    },
    breakpoints: {
      xs: '480px',
    },
  },
  transformers: [
    transformerDirectives(),
    transformerVariantGroup(),
  ],
  safelist: [
    'btn-primary',
    'btn-secondary',
  ],
});
```

---

## 四、与Tailwind CSS对比

| 特性 | UnoCSS | Tailwind CSS |
|------|--------|--------------|
| 构建方式 | 即时按需，扫描源码生成 | 扫描源码 + PurgeCSS |
| 性能 | 极快（纯字符串匹配） | 较快（PostCSS 解析） |
| 产物体积 | 零冗余 | 需 PurgeCSS 清理 |
| 预设 | 可组合预设系统 | 固定工具类集 |
| 自定义规则 | 正则匹配，灵活扩展 | 配置文件扩展 |
| 快捷方式 | 内置支持 | 需 @apply 或插件 |
| 图标支持 | 内置 presetIcons | 需第三方插件 |
| 属性化模式 | 内置 presetAttributify | 不支持 |
| 变体组 | 内置 transformerVariantGroup | 不支持 |
| HMR 速度 | 极快（Vite 深度集成） | 较快 |
| 生态规模 | 较小但增长快 | 非常庞大 |
| 学习曲线 | 低（兼容 Tailwind 语法） | 低 |
| 设计理念 | 引擎（可定制一切） | 框架（约定优于配置） |

---

## 五、适用场景

### 5.1 最佳场景
- **Vite 项目**：与 Vite 深度集成，HMR 和构建性能最优
- **Tailwind 迁移**：兼容 Tailwind 语法，迁移成本低
- **图标方案**：presetIcons 替代图标组件，减少 JS 体积
- **组件库开发**：自定义规则 + 快捷方式，构建设计系统

### 5.2 属性化模式
将工具类写为 HTML 属性，提升模板可读性：

```html
<template>
  <div flex="~ items-center justify-between" p="4" bg="white" rounded="lg" shadow="md">
    <h2 text="xl gray-900" font="bold">标题</h2>
    <span text="sm gray-500">副标题</span>
  </div>
</template>
```

### 5.3 变体组
将相同变体下的工具类合并书写：

```html
<div class="hover:(bg-blue-500 text-white scale-105) focus:(ring-2 ring-blue-300)">
  悬停效果
</div>

<div class="md:(text-lg font-bold px-8) lg:(text-xl px-12)">
  响应式组合
</div>
```

---

## 六、学习资源

- [UnoCSS 官方文档](https://unocss.dev/)
- [UnoCSS GitHub](https://github.com/unocss/unocss)
- [Anthony Fu 博客](https://antfu.me/)
- [UnoCSS Playground](https://unocss.dev/play/)
- [Iconify 图标搜索](https://icon-sets.iconify.design/)
- [原子化 CSS 讨论](https://antfu.me/posts/reimagine-atomic-css)

---

[← 上一篇](07-shadcn-ui组件库.md) | [下一篇 →](09-Ant Design组件库.md) | [返回目录](../README.md)
