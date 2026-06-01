# Biome代码工具

> **Biome代码工具**：高性能代码格式化与检查工具

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Biome官网](https://biomejs.dev/zh-cn/)
> **Biome版本**：2.0

Biome是一个用Rust编写的高性能代码格式化和检查工具，旨在替代Prettier和ESLint，提供更快的执行速度。

---

## 一、是什么

Biome是一个统一的开发者工具，提供代码格式化、Lint检查、编译等功能，用Rust编写，性能极高。

### 核心特点

| 特点 | 说明 |
|------|------|
| 高性能 | Rust编写，速度极快 |
| 统一工具 | 格式化+Lint一体化 |
| 零配置 | 开箱即用 |
| 兼容性好 | 支持JS/TS/JSX/TSX/JSON |
| IDE集成 | 支持主流编辑器 |
| 增量处理 | 只处理修改的文件 |

### 与Prettier/ESLint对比

| 特性 | Biome | Prettier + ESLint |
|------|-------|-------------------|
| 语言 | Rust | JavaScript |
| 速度 | 极快 | 较慢 |
| 功能 | 格式化+Lint | 分离的工具 |
| 配置 | 零配置 | 需要配置 |
| 兼容性 | Prettier兼容 | 基准 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 代码格式化 | 统一代码风格 |
| 代码检查 | 发现潜在问题 |
| CI/CD | 自动化代码质量检查 |
| Git Hooks | 提交前检查 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://biomejs.dev/zh-cn/)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| Biome 2.0 | 2026年1月 | 新规则、性能优化 |
| Biome 1.9 | 2025年8月 | 新格式化特性 |
| Biome 1.8 | 2025年5月 | GritQL支持 |
| Biome 1.0 | 2023年11月 | 正式发布 |

**Biome 2.0 重要特性**：
- **更多Lint规则**：覆盖更多场景
- **性能优化**：更快的处理速度
- **更好的兼容性**：Prettier兼容性提升
- **新格式化选项**：更多自定义选项

---

## 二、安装方法

### 2.1 项目安装

```bash
# 使用npm
npm install --save-dev @biomejs/biome

# 使用pnpm
pnpm add -D @biomejs/biome

# 使用yarn
yarn add -D @biomejs/biome
```

### 2.2 全局安装

```bash
# 使用npm
npm install -g @biomejs/biome

# 使用pnpm
pnpm add -g @biomejs/biome

# 使用Homebrew (macOS)
brew install biome

# 使用winget (Windows)
winget install Biome
```

### 2.3 使用npx

```bash
# 无需安装，直接使用
npx @biomejs/biome format --write .
npx @biomejs/biome check --apply .
```

### 2.4 VS Code扩展

1. 打开VS Code扩展市场
2. 搜索 "Biome"
3. 安装官方扩展

**settings.json配置**：

```json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "quickfix.biome": "explicit"
  }
}
```

---

## 三、格式化使用

### 3.1 基本命令

```bash
# 格式化并输出结果
biome format <file>

# 格式化并写入文件
biome format --write <file>

# 格式化整个项目
biome format --write .

# 格式化特定目录
biome format --write src/

# 检查格式（不修改）
biome format --check .
```

### 3.2 格式化配置

**biome.json**：

```json
{
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80,
    "lineEnding": "lf"
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double",
      "jsxQuoteStyle": "double",
      "quoteProperties": "asNeeded",
      "trailingCommas": "all",
      "semicolons": "always",
      "arrowParentheses": "always",
      "bracketSpacing": true,
      "bracketSameLine": false,
      "attributePosition": "auto"
    }
  },
  "json": {
    "formatter": {
      "enabled": true,
      "indentStyle": "space",
      "indentWidth": 2,
      "lineWidth": 80
    }
  }
}
```

### 3.3 格式化选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `indentStyle` | 缩进风格（tab/space） | tab |
| `indentWidth` | 缩进宽度 | 2 |
| `lineWidth` | 行宽 | 80 |
| `quoteStyle` | 引号风格（single/double） | double |
| `semicolons` | 分号（always/asNeeded） | always |
| `trailingCommas` | 尾随逗号（all/none/es5） | all |

### 3.4 忽略文件

**biome.json**：

```json
{
  "files": {
    "ignore": [
      "node_modules",
      "dist",
      "build",
      "*.min.js",
      "**/generated/**"
    ]
  }
}
```

**.gitignore风格**：

```
# .biomeignore
node_modules
dist
build
*.min.js
```

---

## 四、Lint使用

### 4.1 基本命令

```bash
# 检查代码
biome lint .

# 检查并自动修复
biome lint --apply .

# 检查并安全修复
biome lint --apply-unsafe .

# 检查特定文件
biome lint src/index.ts
```

### 4.2 Lint配置

**biome.json**：

```json
{
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "error",
        "noUndeclaredVariables": "error"
      },
      "suspicious": {
        "noExplicitAny": "warn",
        "noConsoleLog": "off"
      },
      "style": {
        "useConst": "error",
        "noVar": "error"
      },
      "complexity": {
        "noExtraBooleanCast": "warn"
      },
      "performance": {
        "noDelete": "warn"
      },
      "security": {
        "noDangerouslySetInnerHtml": "warn"
      }
    }
  }
}
```

### 4.3 规则级别

| 级别 | 说明 |
|------|------|
| `off` | 禁用规则 |
| `warn` | 警告 |
| `error` | 错误 |
| `recommended` | 推荐规则集 |

### 4.4 规则分类

| 分类 | 说明 |
|------|------|
| `correctness` | 代码正确性 |
| `suspicious` | 可疑代码 |
| `style` | 代码风格 |
| `complexity` | 代码复杂度 |
| `performance` | 性能问题 |
| `security` | 安全问题 |
| `a11y` | 可访问性 |
| `nursery` | 实验性规则 |

### 4.5 常用规则

```json
{
  "linter": {
    "rules": {
      "correctness": {
        "noUnusedVariables": "error",
        "noUndeclaredVariables": "error",
        "useHookAtTopLevel": "error"
      },
      "suspicious": {
        "noExplicitAny": "warn",
        "noDoubleEquals": "error",
        "noEmptyBlockStatements": "warn"
      },
      "style": {
        "useConst": "error",
        "noVar": "error",
        "useTemplate": "warn",
        "noNegationElse": "warn"
      },
      "complexity": {
        "noExtraBooleanCast": "warn",
        "noUselessSwitchCase": "warn"
      },
      "a11y": {
        "useButtonType": "error",
        "useAltText": "error"
      }
    }
  }
}
```

---

## 五、综合命令

### 5.1 check命令

`check`命令同时执行格式化和Lint检查。

```bash
# 检查代码
biome check .

# 检查并自动修复
biome check --apply .

# 检查并安全修复
biome check --apply-unsafe .

# 检查特定文件
biome check src/index.ts
```

### 5.2 ci命令

`ci`命令用于CI环境，检查失败会返回非零退出码。

```bash
# CI检查
biome ci .

# 检查特定文件
biome ci src/
```

### 5.3 package.json脚本

```json
{
  "scripts": {
    "format": "biome format --write .",
    "format:check": "biome format --check .",
    "lint": "biome lint --apply .",
    "lint:check": "biome lint .",
    "check": "biome check --apply .",
    "ci": "biome ci ."
  }
}
```

---

## 六、配置详解

### 6.1 完整配置示例

```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.0/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "ignoreUnknown": false,
    "ignore": [
      "node_modules",
      "dist",
      "build",
      "*.min.js"
    ]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "asNeeded",
      "trailingCommas": "es5"
    }
  },
  "json": {
    "formatter": {
      "enabled": true
    }
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "error"
      },
      "style": {
        "useConst": "error"
      }
    }
  },
  "organizeImports": {
    "enabled": true
  }
}
```

### 6.2 针对特定文件配置

```json
{
  "overrides": [
    {
      "include": ["*.test.ts", "*.spec.ts"],
      "linter": {
        "rules": {
          "suspicious": {
            "noExplicitAny": "off"
          }
        }
      }
    },
    {
      "include": ["scripts/**"],
      "linter": {
        "rules": {
          "suspicious": {
            "noConsoleLog": "off"
          }
        }
      }
    }
  ]
}
```

---

## 七、迁移指南

### 7.1 从Prettier迁移

```bash
# 初始化配置
npx @biomejs/biome init

# 卸载Prettier
npm uninstall prettier

# 安装Biome
npm install -D @biomejs/biome
```

**兼容性配置**：

```json
{
  "formatter": {
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double",
      "semicolons": true,
      "trailingCommas": "all"
    }
  }
}
```

### 7.2 从ESLint迁移

```bash
# 查看ESLint规则对应
npx @biomejs/biome migrate --write

# 卸载ESLint
npm uninstall eslint
```

### 7.3 配置迁移工具

```bash
# 从Prettier配置迁移
npx @biomejs/biome migrate --from-prettier --write

# 从ESLint配置迁移
npx @biomejs/biome migrate --from-eslint --write
```

---

## 八、CI/CD集成

### 8.1 GitHub Actions

```yaml
name: CI

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          
      - run: npm ci
      
      - run: npx @biomejs/biome ci .
```

### 8.2 Git Hooks

**使用husky**：

```bash
# 安装husky
npm install -D husky lint-staged

# 初始化husky
npx husky init
```

**pre-commit**：

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
```

**lint-staged.config.js**：

```js
export default {
  '*.{js,ts,jsx,tsx,json}': ['biome check --apply'],
};
```

---

## 九、常见问题

### 9.1 与Prettier冲突

**问题**：同时使用Biome和Prettier导致格式化冲突

**解决**：

```json
// VS Code settings.json
{
  "editor.defaultFormatter": "biomejs.biome",
  "[javascript]": {
    "editor.defaultFormatter": "biomejs.biome"
  }
}
```

### 9.2 规则禁用

**行内禁用**：

```js
// biome-ignore format: reason
const x = { a: 1, b: 2 };

// biome-ignore lint/suspicious/noExplicitAny: reason
const data: any = getData();
```

**文件禁用**：

```js
// biome-ignore format: file is generated
```

### 9.3 性能对比

| 工具 | 格式化速度 | Lint速度 |
|------|------------|----------|
| Biome | ~35x Prettier | ~10x ESLint |
| Prettier | 基准 | - |
| ESLint | - | 基准 |

---

## 十、学习资源

- [Biome官网](https://biomejs.dev/zh-cn/)
- [Biome文档](https://biomejs.dev/zh-cn/guides/)
- [Biome规则列表](https://biomejs.dev/zh-cn/linter/rules/)
- [Biome GitHub](https://github.com/biomejs/biome)
- [VS Code扩展](https://marketplace.visualstudio.com/items?itemName=biomejs.biome)

---

[← 上一篇](03-pnpm包管理器.md) | [返回目录](../README.md) | [下一篇 →](05-Tailwind CSS.md)
