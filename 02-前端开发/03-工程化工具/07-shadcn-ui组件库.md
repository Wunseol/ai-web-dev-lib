# shadcn/ui组件库

> **shadcn/ui组件库**：2025年最流行的React UI方案，可复制粘贴的组件集合，Radix+Tailwind组合

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[shadcn/ui](https://ui.shadcn.com/)

---

## 一、shadcn/ui是什么

### 1.1 定义
shadcn/ui 不是一个 npm 包，而是一组可复制粘贴的高质量 React 组件集合。它基于 Radix UI 原语和 Tailwind CSS 构建，组件代码直接添加到你的项目中，你拥有完全的控制权和修改权。这种"反库"理念使其成为 2025 年最受欢迎的 React UI 方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 非 npm 包 | 组件代码复制到项目中，不属于外部依赖 |
| Radix UI 基础 | 基于 Radix UI 无障碍原语，确保可访问性 |
| Tailwind CSS 样式 | 使用 Tailwind CSS 编写样式，高度可定制 |
| 完全可控 | 代码在你的项目中，可随意修改和扩展 |
| 主题定制 | 基于 CSS 变量的主题系统，支持暗色模式 |
| CLI 工具 | 通过 CLI 一键添加组件，自动处理依赖 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| React 项目 | Next.js/Vite/Remix 等 React 项目快速搭建 UI |
| 设计系统 | 作为团队设计系统的基础，在其上定制扩展 |
| 全栈应用 | 需要快速交付且 UI 质量有保障的项目 |
| SaaS 产品 | 需要专业外观且高度可定制的商业产品 |
| 暗色模式 | 需要开箱即用的暗色/亮色主题切换 |

---

## 二、核心概念

### 2.1 反库理念
传统 UI 库通过 npm 安装，组件代码在 node_modules 中，定制需要覆盖样式或 fork 仓库。shadcn/ui 将组件源码直接放入你的项目，你就是代码的主人——可以修改、删除、扩展，不受上游约束。

### 2.2 Radix UI 原语
shadcn/ui 的交互逻辑基于 Radix UI 无样式组件：
- **无障碍性**：内置 ARIA 属性、键盘导航、焦点管理
- **无样式**：Radix 只提供行为逻辑，样式完全由 Tailwind 控制
- **组合性**：Radix 原语可自由组合，构建复杂交互组件

### 2.3 主题系统
基于 CSS 变量的主题架构，通过修改 `:root` 和 `.dark` 中的变量实现主题切换：

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 222.2 47.4% 11.2%;
  --primary-foreground: 210 40% 98%;
  --radius: 0.5rem;
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  --primary: 210 40% 98%;
  --primary-foreground: 222.2 47.4% 11.2%;
}
```

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| shadcn/ui | 可复制粘贴、Radix+Tailwind、完全可控 | React 项目、高度定制需求 |
| Ant Design | 企业级组件、设计规范完善、开箱即用 | 中后台系统、企业应用 |
| MUI | Material Design、组件丰富、主题系统 | Material 风格项目 |
| Chakra UI | 简洁API、样式属性、可访问性 | 快速原型、小型项目 |
| Headless UI | 无样式组件、Tailwind 官方 | 需要完全自定义样式 |

---

## 四、快速上手

### 4.1 安装
```bash
npx shadcn@latest init
```

初始化时选择：
- TypeScript：Yes
- Style：Default / New York
- Base color：Slate / Gray / Zinc / Neutral / Stone
- CSS variables：Yes
- React Server Components：Yes（Next.js 项目）

### 4.2 添加组件
```bash
npx shadcn@latest add button
npx shadcn@latest add card dialog input table
npx shadcn@latest add --all
```

### 4.3 组件使用
```tsx
import { Button } from '@/components/ui/button';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import { Input } from '@/components/ui/input';
import { Dialog, DialogTrigger, DialogContent, DialogTitle } from '@/components/ui/dialog';

function App() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>用户登录</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <Input placeholder="请输入用户名" />
        <Input type="password" placeholder="请输入密码" />
        <Dialog>
          <DialogTrigger asChild>
            <Button variant="outline">忘记密码？</Button>
          </DialogTrigger>
          <DialogContent>
            <DialogTitle>重置密码</DialogTitle>
            <Input placeholder="输入邮箱地址" />
            <Button>发送重置链接</Button>
          </DialogContent>
        </Dialog>
        <Button className="w-full">登录</Button>
      </CardContent>
    </Card>
  );
}
```

---

## 五、主题定制

### 5.1 修改主题变量
编辑 `globals.css` 中的 CSS 变量即可全局修改主题：

```css
:root {
  --primary: 262.1 83.3% 57.8%;
  --primary-foreground: 210 40% 98%;
  --radius: 0.75rem;
}
```

### 5.2 使用主题生成器
访问 [shadcn/ui 主题生成器](https://ui.shadcn.com/themes) 可视化调整颜色方案，一键复制 CSS 变量配置。

### 5.3 组件变体
使用 `class-variance-authority` 定义组件变体：

```tsx
const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md text-sm font-medium',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input hover:bg-accent',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
);
```

---

## 六、最佳实践

1. **不要修改组件源文件**：通过 `className` 覆盖样式，保持组件可更新
2. **使用 CLI 更新**：通过 `npx shadcn@latest add --overwrite` 更新组件到最新版
3. **创建项目组件**：在 shadcn/ui 组件基础上封装业务组件，保持原始组件纯净
4. **利用 CSS 变量**：通过修改 CSS 变量实现品牌定制，而非逐个修改组件
5. **组合优于继承**：利用 Radix 原语的组合性构建复杂交互，而非扩展组件
6. **暗色模式**：使用 `next-themes` 或类似库实现主题切换

---

## 七、学习资源

- [shadcn/ui 官方文档](https://ui.shadcn.com/docs)
- [shadcn/ui 组件列表](https://ui.shadcn.com/docs/components/accordion)
- [shadcn/ui GitHub](https://github.com/shadcn-ui/ui)
- [Radix UI 文档](https://www.radix-ui.com/primitives)
- [Tailwind CSS 文档](https://tailwindcss.com/docs)

---

[← 上一篇](06-Rspack与Rsbuild.md) | [返回目录](../README.md)
