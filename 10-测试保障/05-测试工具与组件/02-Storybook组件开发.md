# Storybook组件开发

> **UI组件隔离开发环境**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Storybook官网](https://storybook.js.org/)

Storybook是一个用于独立开发UI组件的工具，帮助构建、测试和文档化组件。

---

## 一、是什么

Storybook是一个开源工具，用于独立于应用程序开发UI组件，支持多种前端框架。

### 版本信息

| 版本 | 发布日期 | 说明 |
|------|----------|------|
| Storybook 9.0 | 2026-03 | 最新版本，性能优化 |
| Storybook 8.x | 2024-2025 | 稳定版本 |
| Storybook 7.x | 2023 | 架构重构版本 |

> ⚠️ **时效性提示**：Storybook 9.0 于2026年3月发布，带来显著的性能提升和更好的TypeScript支持。详见[Storybook 9.0发布说明](https://storybook.js.org/blog/storybook-9/)。

### 应用场景

| 场景 | 说明 |
|------|------|
| 组件开发 | 独立开发UI组件 |
| 组件文档 | 自动生成组件文档 |
| 视觉测试 | 组件外观验证 |
| 交互测试 | 组件行为测试 |
| 设计系统 | 构建设计系统 |

### 支持框架

| 框架 | 说明 |
|------|------|
| React | 完整支持 |
| Vue | 完整支持 |
| Angular | 完整支持 |
| Svelte | 完整支持 |
| Web Components | 完整支持 |
| Next.js | 集成支持 |
| Nuxt | 集成支持 |

---

## 二、安装与初始化

### 2.1 自动安装

```bash
# 在现有项目中安装
npx storybook@latest init
```

### 2.2 手动安装

```bash
# 安装核心依赖
npm install --save-dev storybook

# 安装框架支持（以React为例）
npm install --save-dev @storybook/react @storybook/react-vite

# 安装addons
npm install --save-dev @storybook/addon-essentials
```

### 2.3 项目结构

```
my-project/
├── .storybook/
│   ├── main.ts          # 主配置文件
│   ├── preview.ts       # 全局配置
│   └── theme.ts         # 主题配置
├── src/
│   └── components/
│       ├── Button/
│       │   ├── Button.tsx
│       │   ├── Button.css
│       │   └── Button.stories.ts
│       └── ...
└── package.json
```

### 2.4 配置文件

**.storybook/main.ts**:
```typescript
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: ['../src/**/*.mdx', '../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  addons: [
    '@storybook/addon-links',
    '@storybook/addon-essentials',
    '@storybook/addon-interactions',
  ],
  framework: {
    name: '@storybook/react-vite',
    options: {},
  },
  docs: {
    autodocs: 'tag',
  },
};

export default config;
```

**.storybook/preview.ts**:
```typescript
import type { Preview } from '@storybook/react';

const preview: Preview = {
  parameters: {
    actions: { argTypesRegex: '^on[A-Z].*' },
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
  },
};

export default preview;
```

---

## 三、Stories编写

### 3.1 Component Story Format (CSF)

CSF是Storybook推荐的stories编写格式。

```typescript
// Button.stories.ts
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'outline'],
    },
    size: {
      control: 'select',
      options: ['small', 'medium', 'large'],
    },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: {
    label: 'Primary Button',
    variant: 'primary',
  },
};

export const Secondary: Story = {
  args: {
    label: 'Secondary Button',
    variant: 'secondary',
  },
};

export const Large: Story = {
  args: {
    label: 'Large Button',
    size: 'large',
  },
};
```

### 3.2 Meta配置

| 属性 | 说明 | 示例 |
|------|------|------|
| title | Story标题 | 'Components/Button' |
| component | 组件引用 | Button |
| tags | 标签 | ['autodocs'] |
| argTypes | 参数类型定义 | { variant: {...} } |
| parameters | 参数配置 | { layout: 'centered' } |
| decorators | 装饰器 | [(Story) => <div><Story/></div>] |
| args | 默认参数 | { variant: 'primary' } |

### 3.3 Story配置

```typescript
export const Primary: Story = {
  args: {
    label: 'Primary Button',
    variant: 'primary',
  },
  parameters: {
    layout: 'centered',
    backgrounds: {
      default: 'dark',
    },
  },
  decorators: [
    (Story) => (
      <div style={{ padding: '20px' }}>
        <Story />
      </div>
    ),
  ],
};
```

### 3.4 参数类型控制

```typescript
argTypes: {
  // 文本输入
  label: {
    control: 'text',
    description: '按钮文本',
  },

  // 选择框
  variant: {
    control: 'select',
    options: ['primary', 'secondary', 'outline'],
    description: '按钮变体',
  },

  // 单选按钮
  size: {
    control: 'radio',
    options: ['small', 'medium', 'large'],
  },

  // 布尔值
  disabled: {
    control: 'boolean',
  },

  // 数字
  count: {
    control: { type: 'number', min: 0, max: 10 },
  },

  // 颜色选择器
  color: {
    control: 'color',
  },

  // 日期选择器
  date: {
    control: 'date',
  },

  // 对象
  config: {
    control: 'object',
  },

  // 内联单选
  align: {
    control: 'inline-radio',
    options: ['left', 'center', 'right'],
  },

  // 多选
  tags: {
    control: 'check',
    options: ['tag1', 'tag2', 'tag3'],
  },

  // 动作
  onClick: {
    action: 'clicked',
  },
}
```

### 3.5 装饰器

```typescript
// 全局装饰器 - preview.ts
export const decorators = [
  (Story) => (
    <ThemeProvider>
      <Story />
    </ThemeProvider>
  ),
];

// Story级别装饰器
export const WithTheme: Story = {
  decorators: [
    (Story) => (
      <div className="dark-theme">
        <Story />
      </div>
    ),
  ],
};

// 参数化装饰器
const withPadding = (padding: string) => (Story: any) => (
  <div style={{ padding }}>
    <Story />
  </div>
);

export const Padded: Story = {
  decorators: [withPadding('20px')],
};
```

---

## 四、常用Addons

### 4.1 Addon安装

```bash
# 安装Essential Addons
npm install --save-dev @storybook/addon-essentials

# 单独安装addons
npm install --save-dev @storybook/addon-actions
npm install --save-dev @storybook/addon-controls
npm install --save-dev @storybook/addon-docs
npm install --save-dev @storybook/addon-viewport
npm install --save-dev @storybook/addon-a11y
```

### 4.2 Actions

用于记录用户交互事件。

```typescript
// Button.stories.ts
import { action } from '@storybook/addon-actions';

export const WithActions: Story = {
  args: {
    onClick: action('button-clicked'),
    onMouseEnter: action('mouse-entered'),
  },
};
```

### 4.3 Controls

自动生成参数控制面板。

```typescript
// 自动从argTypes生成
export const Primary: Story = {
  args: {
    label: 'Button',
    variant: 'primary',
    disabled: false,
  },
};

// 自定义controls
argTypes: {
  variant: {
    control: 'select',
    options: ['primary', 'secondary'],
    table: {
      defaultValue: { summary: 'primary' },
      type: { summary: 'string' },
    },
  },
}
```

### 4.4 Docs

自动生成组件文档。

```typescript
const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  parameters: {
    docs: {
      description: {
        component: '这是一个通用的按钮组件，支持多种变体和尺寸。',
      },
    },
  },
};

// Story描述
export const Primary: Story = {
  parameters: {
    docs: {
      description: {
        story: '主要按钮用于主要操作。',
      },
    },
  },
};
```

### 4.5 Viewport

测试不同设备尺寸。

```typescript
export const Mobile: Story = {
  parameters: {
    viewport: {
      defaultViewport: 'iphone6',
    },
  },
};

// 自定义viewport
parameters: {
  viewport: {
    viewports: {
      custom: {
        name: 'Custom',
        styles: {
          width: '500px',
          height: '800px',
        },
      },
    },
  },
}
```

### 4.6 A11y

可访问性测试。

```typescript
// 安装
npm install --save-dev @storybook/addon-a11y

// 配置 - main.ts
addons: ['@storybook/addon-a11y'],

// 使用
export const A11yTest: Story = {
  parameters: {
    a11y: {
      element: '#root',
      config: {
        rules: [
          {
            id: 'color-contrast',
            enabled: true,
          },
        ],
      },
    },
  },
};
```

### 4.7 常用Addons列表

| Addon | 说明 |
|-------|------|
| @storybook/addon-actions | 记录事件 |
| @storybook/addon-controls | 参数控制 |
| @storybook/addon-docs | 文档生成 |
| @storybook/addon-viewport | 视口切换 |
| @storybook/addon-a11y | 可访问性 |
| @storybook/addon-links | Story链接 |
| @storybook/addon-backgrounds | 背景切换 |
| @storybook/addon-measure | 测量工具 |
| @storybook/addon-outline | 轮廓显示 |
| @storybook/addon-themes | 主题切换 |

---

## 五、测试集成

### 5.1 组件测试

Storybook支持使用Testing Library进行交互测试。

```typescript
// Button.stories.ts
import { within, userEvent, expect } from '@storybook/test';

export const InteractionTest: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    const button = canvas.getByRole('button');

    await userEvent.click(button);

    await expect(button).toHaveTextContent('Clicked!');
  },
};
```

### 5.2 复杂交互测试

```typescript
import { within, userEvent, expect, waitFor } from '@storybook/test';

export const FormInteraction: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // 填写表单
    const nameInput = canvas.getByLabelText('Name');
    await userEvent.type(nameInput, 'John Doe');

    const emailInput = canvas.getByLabelText('Email');
    await userEvent.type(emailInput, 'john@example.com');

    // 提交表单
    const submitButton = canvas.getByRole('button', { name: /submit/i });
    await userEvent.click(submitButton);

    // 验证结果
    await waitFor(() => {
      expect(canvas.getByText('Success!')).toBeInTheDocument();
    });
  },
};
```

### 5.3 视觉测试

使用Chromatic或Storyshots进行视觉回归测试。

```bash
# 安装Chromatic
npm install --save-dev chromatic

# 运行视觉测试
npx chromatic --project-token=<your-token>
```

### 5.4 测试配置

**.storybook/main.ts**:
```typescript
const config: StorybookConfig = {
  // ...其他配置
  addons: [
    '@storybook/addon-essentials',
    '@storybook/addon-interactions',
  ],
  features: {
    interactionsDebugger: true,
  },
};
```

---

## 六、高级功能

### 6.1 Mock数据

```typescript
// 使用MSW模拟API
import { http, HttpResponse } from 'msw';
import { initialize, mswLoader } from 'msw-storybook-addon';

initialize();

const meta: Meta<typeof UserList> = {
  component: UserList,
  loaders: [mswLoader],
};

export const WithMockData: Story = {
  parameters: {
    msw: {
      handlers: [
        http.get('/api/users', () => {
          return HttpResponse.json([
            { id: 1, name: 'John' },
            { id: 2, name: 'Jane' },
          ]);
        }),
      ],
    },
  },
};
```

### 6.2 全局样式

**.storybook/preview.ts**:
```typescript
import '../src/styles/global.css';

export const preview: Preview = {
  parameters: {
    // ...
  },
};
```

### 6.3 主题定制

**.storybook/theme.ts**:
```typescript
import { create } from '@storybook/theming';

export default create({
  base: 'light',
  brandTitle: 'My Design System',
  brandUrl: 'https://example.com',
  brandImage: '/logo.svg',
  brandTarget: '_self',

  colorPrimary: '#1890ff',
  colorSecondary: '#52c41a',

  // UI
  barTextColor: '#333',
  barSelectedColor: '#1890ff',
  barBg: '#fff',

  // 表单
  inputBg: '#fff',
  inputBorder: '#d9d9d9',
  inputTextColor: '#333',
});
```

**.storybook/main.ts**:
```typescript
import theme from './theme';

const config: StorybookConfig = {
  // ...
  themes: theme,
};
```

### 6.4 国际化

```typescript
// i18n装饰器
const withI18n = (locale: string) => (Story: any) => (
  <I18nProvider locale={locale}>
    <Story />
  </I18nProvider>
);

export const English: Story = {
  decorators: [withI18n('en')],
};

export const Chinese: Story = {
  decorators: [withI18n('zh')],
};
```

---

## 七、运行与部署

### 7.1 本地运行

```bash
# 启动开发服务器
npm run storybook

# 指定端口
npm run storybook -- -p 6007

# 静态文件服务
npm run storybook -- --static-dir ./public
```

### 7.2 构建静态站点

```bash
# 构建Storybook
npm run build-storybook

# 输出到指定目录
npm run build-storybook -- -o ./dist-storybook
```

### 7.3 部署选项

| 平台 | 说明 |
|------|------|
| Chromatic | 官方托管服务 |
| Vercel | 静态部署 |
| Netlify | 静态部署 |
| GitHub Pages | 免费托管 |
| AWS S3 | 云存储托管 |

### 7.4 package.json脚本

```json
{
  "scripts": {
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build",
    "test-storybook": "test-storybook"
  }
}
```

---

## 八、学习路径

```
Storybook基础 → Stories编写 → Addons使用 → 测试集成
```

### 8.1 Storybook基础（1周）

**学习内容**：
- 安装与配置
- 项目结构
- 基本概念

**实践项目**：初始化Storybook项目

### 8.2 Stories编写（1周）

**学习内容**：
- CSF格式
- Meta配置
- 参数类型

**实践项目**：为组件编写Stories

### 8.3 Addons使用（1周）

**学习内容**：
- 常用Addons
- 自定义Addons
- 主题定制

**实践项目**：配置Addons和主题

### 8.4 测试集成（1周）

**学习内容**：
- 交互测试
- 视觉测试
- CI/CD集成

**实践项目**：集成测试到开发流程

---

## 九、学习资源

- [Storybook官网](https://storybook.js.org/)
- [Storybook文档](https://storybook.js.org/docs)
- [Storybook教程](https://storybook.js.org/tutorials/)
- [Component Story Format](https://storybook.js.org/docs/csf)
- [Addons库](https://storybook.js.org/addons)
- [Chromatic](https://www.chromatic.com/)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./01-Testing Library.md) | [返回目录](../README.md) | [下一篇 →](./03-MSW模拟服务.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
