# Cypress E2E测试

> **Cypress E2E测试**：现代端到端测试框架，浏览器内运行

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Cypress](https://www.cypress.io/)

---

## 一、Cypress是什么

### 1.1 定义

Cypress是一款现代端到端（E2E）测试框架，与被测应用运行在同一浏览器中，无需WebDriver中间层。最新版本Cypress 14.x提供时间旅行调试、自动等待、截图录屏、网络请求拦截等特性，是前端E2E测试领域最受欢迎的框架之一。

### 1.2 核心特点

| 特点 | 说明 |
|------|------|
| 浏览器内运行 | 与应用同进程，无WebDriver |
| 时间旅行 | 回放每一步测试操作 |
| 自动等待 | 智能等待元素出现和可操作 |
| 命令队列 | 链式调用，串行执行 |
| 截图录屏 | 自动截图和视频录制 |
| 网络控制 | 拦截和Mock网络请求 |
| 实时重载 | 代码修改自动重跑测试 |
| 跨浏览器 | Chrome/Firefox/Edge/WebKit |
| 调试友好 | Chrome DevTools集成 |

### 1.3 适用场景

| 场景 | 说明 |
|------|------|
| 用户流程测试 | 登录、购物、表单提交等完整流程 |
| 页面功能验证 | 按钮点击、表单输入、导航跳转 |
| API集成测试 | 拦截请求验证前后端交互 |
| 视觉回归 | 截图对比检测UI变化 |
| 跨浏览器测试 | 多浏览器兼容性验证 |
| CI/CD集成 | 自动化测试流水线 |

---

## 二、核心概念

### 2.1 浏览器内运行

Cypress与被测应用运行在同一浏览器的不同iframe中，直接访问DOM、Window、Network等浏览器原生API。无需WebDriver的进程间通信，避免了传统Selenium方案的延迟和不稳定性，测试执行更快速、更可靠。

### 2.2 时间旅行

Cypress的Test Runner提供时间旅行功能，左侧面板展示每个命令的快照。点击任意命令，右侧面板恢复到该命令执行时的DOM状态，可以精确查看每一步操作前后的页面变化，极大简化了测试调试。

### 2.3 自动等待

Cypress内置智能等待机制，命令执行前自动等待元素满足条件（存在、可见、可操作等），无需手动添加sleep或显式等待。默认超时4秒（可配置），避免因页面加载慢导致的测试不稳定。

| 等待类型 | 说明 |
|----------|------|
| 元素存在 | 等待元素出现在DOM中 |
| 元素可见 | 等待元素可见且未被遮挡 |
| 元素可操作 | 等待元素可点击/输入 |
| 网络请求 | 等待请求完成 |
| 断言通过 | 等待断言条件满足 |

### 2.4 命令队列

Cypress采用命令队列模式，每个命令（cy.get、cy.click等）不是立即执行，而是加入队列串行执行。这确保了命令的执行顺序和时序正确，避免了异步竞态条件。

### 2.5 插件系统

Cypress提供完善的插件生态，支持自定义命令、任务、预处理器等扩展。

| 插件类型 | 说明 | 示例 |
|----------|------|------|
| 自定义命令 | 扩展cy对象 | cy.login() |
| 任务 | Node.js环境执行 | 文件操作、数据库 |
| 预处理器 | 修改测试文件 | TypeScript编译 |
| 报告器 | 自定义测试报告 | mochawesome |
| 代码覆盖率 | Istanbul集成 | @cypress/code-coverage |

---

## 三、安装与使用

### 3.1 安装

```bash
npm install -D cypress
```

### 3.2 首次启动

```bash
npx cypress open
```

### 3.3 添加脚本（package.json）

```json
{
    "scripts": {
        "cypress:open": "cypress open",
        "cypress:run": "cypress run",
        "cypress:run:headed": "cypress run --headed"
    }
}
```

### 3.4 基本E2E测试

```javascript
describe("登录流程", () => {
    beforeEach(() => {
        cy.visit("/login");
    });

    it("应显示登录表单", () => {
        cy.get('[data-cy="email-input"]').should("be.visible");
        cy.get('[data-cy="password-input"]').should("be.visible");
        cy.get('[data-cy="login-button"]').should("be.visible");
    });

    it("应成功登录", () => {
        cy.get('[data-cy="email-input"]').type("user@example.com");
        cy.get('[data-cy="password-input"]').type("password123");
        cy.get('[data-cy="login-button"]').click();

        cy.url().should("include", "/dashboard");
        cy.get('[data-cy="welcome-message"]').should(
            "contain",
            "Welcome"
        );
    });

    it("应显示错误提示", () => {
        cy.get('[data-cy="email-input"]').type("wrong@example.com");
        cy.get('[data-cy="password-input"]').type("wrong");
        cy.get('[data-cy="login-button"]').click();

        cy.get('[data-cy="error-message"]').should("be.visible");
    });
});
```

### 3.5 网络请求拦截

```javascript
describe("API集成测试", () => {
    beforeEach(() => {
        cy.intercept("GET", "/api/users", {
            statusCode: 200,
            body: [
                { id: 1, name: "Alice" },
                { id: 2, name: "Bob" },
            ],
        }).as("getUsers");

        cy.visit("/users");
    });

    it("应显示用户列表", () => {
        cy.wait("@getUsers");

        cy.get('[data-cy="user-list"]').children().should("have.length", 2);
        cy.get('[data-cy="user-list"]').should("contain", "Alice");
        cy.get('[data-cy="user-list"]').should("contain", "Bob");
    });

    it("应正确发送创建请求", () => {
        cy.intercept("POST", "/api/users", {
            statusCode: 201,
            body: { id: 3, name: "Charlie" },
        }).as("createUser");

        cy.get('[data-cy="name-input"]').type("Charlie");
        cy.get('[data-cy="create-button"]').click();

        cy.wait("@createUser").its("request.body").should("deep.equal", {
            name: "Charlie",
        });
    });
});
```

### 3.6 自定义命令

```javascript
Cypress.Commands.add("login", (email, password) => {
    cy.request({
        method: "POST",
        url: "/api/auth/login",
        body: { email, password },
    }).then((response) => {
        window.localStorage.setItem("token", response.body.token);
    });
});

Cypress.Commands.add("logout", () => {
    window.localStorage.removeItem("token");
    cy.visit("/login");
});

describe("使用自定义命令", () => {
    beforeEach(() => {
        cy.login("user@example.com", "password123");
    });

    it("登录后应跳转到仪表盘", () => {
        cy.visit("/dashboard");
        cy.url().should("include", "/dashboard");
    });

    afterEach(() => {
        cy.logout();
    });
});
```

### 3.7 页面对象模式

```javascript
class LoginPage {
    visit() {
        cy.visit("/login");
        return this;
    }

    fillEmail(email) {
        cy.get('[data-cy="email-input"]').clear().type(email);
        return this;
    }

    fillPassword(password) {
        cy.get('[data-cy="password-input"]').clear().type(password);
        return this;
    }

    submit() {
        cy.get('[data-cy="login-button"]').click();
        return this;
    }

    getErrorMessage() {
        return cy.get('[data-cy="error-message"]');
    }
}

describe("页面对象模式", () => {
    const loginPage = new LoginPage();

    it("应成功登录", () => {
        loginPage
            .visit()
            .fillEmail("user@example.com")
            .fillPassword("password123")
            .submit();

        cy.url().should("include", "/dashboard");
    });
});
```

### 3.8 截图与录屏

```bash
npx cypress run --screenshot --video
```

```javascript
describe("视觉测试", () => {
    it("首页应匹配截图", () => {
        cy.visit("/");
        cy.screenshot("homepage");
    });

    it("特定元素截图", () => {
        cy.visit("/profile");
        cy.get('[data-cy="user-card"]').screenshot("user-card");
    });
});
```

### 3.9 CI/CD配置

```yaml
name: E2E Tests
on: [push]
jobs:
    cypress:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: cypress-io/github-action@v6
              with:
                  start: npm start
                  wait-on: "http://localhost:3000"
                  wait-on-timeout: 120
```

---

## 四、与Playwright对比

| 维度 | Cypress | Playwright |
|------|---------|------------|
| 开发方 | Cypress.io | Microsoft |
| 架构 | 浏览器内运行 | CDP协议通信 |
| 浏览器支持 | Chrome/Firefox/Edge | Chrome/Firefox/WebKit |
| 语言 | JavaScript/TypeScript | JS/TS/Python/Java/.NET |
| 自动等待 | ✅ 内置智能等待 | ✅ Auto-waiting |
| 时间旅行 | ✅ 内置 | ❌ 需Trace Viewer |
| 网络拦截 | ✅ cy.intercept | ✅ route.fulfill |
| 并行执行 | ✅ 需Dashboard付费 | ✅ 内置免费 |
| 移动端测试 | ❌ 有限 | ✅ 设备模拟 |
| 多标签页 | ❌ | ✅ |
| iframe测试 | ⚠️ 有限 | ✅ |
| 执行速度 | 快 | 快 |
| 调试体验 | 优秀（Test Runner） | 良好（Trace Viewer） |
| 代码生成 | ❌ | ✅ Codegen |
| 学习曲线 | 低 | 中 |
| 开源 | 核心开源 | 完全开源 |

---

## 五、适用场景

| 场景 | 推荐方案 | 说明 |
|------|----------|------|
| 纯前端E2E | Cypress | 调试体验最佳 |
| 多浏览器测试 | Playwright | 支持WebKit |
| 多语言团队 | Playwright | Python/Java/.NET |
| 快速上手 | Cypress | 学习曲线低 |
| 复杂交互 | Playwright | 多标签/iframe |
| CI并行 | Playwright | 内置免费并行 |
| 视觉调试 | Cypress | 时间旅行 |
| 移动端模拟 | Playwright | 设备模拟完善 |

---

## 六、学习资源

- [Cypress官方文档](https://docs.cypress.io/)
- [Cypress GitHub](https://github.com/cypress-io/cypress)
- [Cypress最佳实践](https://docs.cypress.io/guides/references/best-practices)
- [Cypress示例菜谱](https://github.com/cypress-io/cypress-example-recipes)
- [Cypress Real World App](https://github.com/cypress-io/cypress-realworld-app)
- [Testing Library + Cypress](https://testing-library.com/docs/cypress-testing-library/intro/)

---

[← 上一篇](08-Vitest单元测试.md) | [返回目录](../README.md)
