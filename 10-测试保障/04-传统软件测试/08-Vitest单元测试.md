# Vitest单元测试

> **Vitest单元测试**：Vite原生测试框架，极速单元测试

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Vitest](https://vitest.dev/)

---

## 一、Vitest是什么

### 1.1 定义

Vitest是由Vite团队驱动的下一代单元测试框架，与Vite共享配置和插件生态，提供极速的测试体验。最新版本Vitest 3.x原生支持ESM、TypeScript、JSX，内置UI模式、覆盖率报告、快照测试等功能，是Vite项目的首选测试方案。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| Vite集成 | 共享vite.config，零配置开箱即用 |
| 极速执行 | 基于Vite转换管线，HMR热更新测试 |
| 原生ESM | 原生ESM支持，无需编译 |
| Jest兼容 | 兼容Jest大部分API，迁移成本低 |
| UI模式 | 可视化测试运行界面 |
| 覆盖率 | 内置c8/istanbul覆盖率 |
| 快照测试 | 支持快照匹配 |
| 组件测试 | 支持Vue/React/Svelte组件测试 |
| 工作空间 | monorepo多项目测试 |
| 监听模式 | 文件变更自动重跑测试 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| Vite项目测试 | 与Vite无缝集成，零配置 |
| 单元测试 | 函数/模块/工具类测试 |
| 组件测试 | Vue/React组件交互测试 |
| 快照测试 | UI输出和配置快照 |
| ESM项目 | 原生ESM，无需编译步骤 |
| Monorepo | 工作空间多项目测试 |
| CI/CD | 命令行模式，CI友好 |

---

## 二、核心概念

### 2.1 Vite集成

Vitest与Vite共享同一套配置（vite.config.ts），无需维护两套配置文件。测试文件使用Vite的解析管线处理，支持Vite的所有插件和别名。这意味着在Vite项目中添加Vitest几乎零配置，且测试环境与开发/生产环境一致。

### 2.2 原生ESM

Vitest原生支持ESM模块系统，测试文件可以直接使用import/export语法，无需Babel或TypeScript编译步骤。配合Vite的即时编译，测试启动和执行速度远超基于Jest的传统方案。

### 2.3 UI模式

Vitest提供可视化UI界面，以浏览器方式展示测试结果。支持实时查看测试状态、代码覆盖率、测试输出，点击测试用例可直接跳转到源码。通过`vitest --ui`命令启动。

### 2.4 覆盖率

Vitest内置覆盖率报告，支持c8（V8原生）和Istanbul两种覆盖率提供者。支持行覆盖率、分支覆盖率、函数覆盖率等多种指标，输出HTML/JSON/LCOV格式报告。

| 提供者 | 说明 | 适用场景 |
|--------|------|----------|
| v8 | V8引擎原生覆盖率 | 速度快，推荐默认 |
| istanbul | 代码插桩覆盖率 | 兼容性好，支持更多场景 |

### 2.5 快照测试

快照测试将组件输出或数据结构序列化为快照文件，后续运行时与快照对比，检测意外变更。适用于UI组件渲染输出、配置对象、API响应等场景。

---

## 三、安装与使用

### 3.1 安装

```bash
npm install -D vitest
```

### 3.2 配置（vite.config.ts）

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
    test: {
        globals: true,
        environment: "node",
        coverage: {
            provider: "v8",
            reporter: ["text", "json", "html"],
        },
    },
});
```

### 3.3 添加脚本（package.json）

```json
{
    "scripts": {
        "test": "vitest",
        "test:run": "vitest run",
        "test:ui": "vitest --ui",
        "test:coverage": "vitest run --coverage"
    }
}
```

### 3.4 基本测试

```typescript
import { describe, it, expect } from "vitest";

function add(a: number, b: number): number {
    return a + b;
}

function capitalize(str: string): string {
    return str.charAt(0).toUpperCase() + str.slice(1);
}

describe("工具函数", () => {
    it("add函数应正确相加", () => {
        expect(add(1, 2)).toBe(3);
        expect(add(-1, 1)).toBe(0);
        expect(add(0.1, 0.2)).toBeCloseTo(0.3);
    });

    it("capitalize函数应首字母大写", () => {
        expect(capitalize("hello")).toBe("Hello");
        expect(capitalize("world")).toBe("World");
    });
});
```

### 3.5 异步测试

```typescript
import { describe, it, expect } from "vitest";

async function fetchUser(id: number) {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
}

describe("异步函数", () => {
    it("应正确获取用户数据", async () => {
        const user = await fetchUser(1);
        expect(user).toHaveProperty("id", 1);
        expect(user).toHaveProperty("name");
    });

    it("应正确处理Promise拒绝", async () => {
        await expect(fetchUser(-1)).rejects.toThrow("User not found");
    });
});
```

### 3.6 Mock测试

```typescript
import { describe, it, expect, vi } from "vitest";

const database = {
    getUser: vi.fn().mockResolvedValue({ id: 1, name: "Alice" }),
    saveUser: vi.fn().mockResolvedValue(true),
};

describe("数据库Mock", () => {
    it("应返回Mock用户数据", async () => {
        const user = await database.getUser(1);
        expect(user).toEqual({ id: 1, name: "Alice" });
        expect(database.getUser).toHaveBeenCalledWith(1);
    });

    it("应正确调用saveUser", async () => {
        const result = await database.saveUser({ name: "Bob" });
        expect(result).toBe(true);
        expect(database.saveUser).toHaveBeenCalledTimes(1);
    });
});
```

### 3.7 快照测试

```typescript
import { describe, it, expect } from "vitest";

function generateConfig(env: string) {
    return {
        env,
        api: `https://api.${env}.example.com`,
        features: {
            darkMode: true,
            notifications: env === "production",
        },
    };
}

describe("配置快照", () => {
    it("生产环境配置应匹配快照", () => {
        expect(generateConfig("production")).toMatchSnapshot();
    });

    it("开发环境配置应匹配快照", () => {
        expect(generateConfig("development")).toMatchSnapshot();
    });
});
```

### 3.8 Vue组件测试

```bash
npm install -D @vue/test-utils @vitest/browser
```

```typescript
import { describe, it, expect } from "vitest";
import { mount } from "@vue/test-utils";
import Counter from "./Counter.vue";

describe("Counter组件", () => {
    it("初始计数应为0", () => {
        const wrapper = mount(Counter);
        expect(wrapper.text()).toContain("0");
    });

    it("点击按钮应增加计数", async () => {
        const wrapper = mount(Counter);
        await wrapper.find("button").trigger("click");
        expect(wrapper.text()).toContain("1");
    });
});
```

### 3.9 UI模式运行

```bash
npx vitest --ui
```

### 3.10 覆盖率报告

```bash
npx vitest run --coverage
```

---

## 四、与Jest对比

| 维度 | Vitest | Jest |
|------|--------|------|
| Vite集成 | ✅ 原生共享配置 | ❌ 需额外配置 |
| ESM支持 | ✅ 原生 | ⚠️ 需配置transform |
| 启动速度 | 极快（Vite管线） | 较慢（Babel转换） |
| HMR热更新 | ✅ 测试热更新 | ❌ |
| UI模式 | ✅ 内置 | ❌ 需jest-html-reporter |
| 覆盖率 | ✅ 内置v8/istanbul | ✅ 内置istanbul |
| 快照测试 | ✅ | ✅ |
| TypeScript | ✅ 原生 | ⚠️ 需ts-jest/babel |
| 社区生态 | 快速增长 | 成熟庞大 |
| API兼容 | 兼容Jest大部分API | Jest原生 |
| 监听模式 | ✅ 智能过滤 | ✅ |
| 工作空间 | ✅ monorepo支持 | ⚠️ 需配置 |
| 适合项目 | Vite/ESM项目 | CRA/传统项目 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| Vite项目 | Vitest | 零配置，最佳体验 |
| 纯ESM项目 | Vitest | 原生ESM支持 |
| Vue组件测试 | Vitest + @vue/test-utils | 官方推荐组合 |
| React组件测试 | Vitest + Testing Library | 完美支持 |
| 快照测试 | Vitest | 内置支持 |
| Monorepo | Vitest Workspace | 多项目统一测试 |
| CI/CD | vitest run | 单次运行模式 |
| 传统CRA项目 | Jest | 保持现有配置 |

---

## 六、学习资源

- [Vitest官方文档](https://vitest.dev/)
- [Vitest GitHub](https://github.com/vitest-dev/vitest)
- [Vitest UI模式](https://vitest.dev/guide/ui.html)
- [Vue测试指南](https://test-utils.vuejs.org/)
- [Testing Library](https://testing-library.com/)
- [Vitest示例项目](https://github.com/vitest-dev/vitest/tree/main/examples)

---

[← 上一篇](07-Maestro移动端测试.md) | [返回目录](../README.md)
