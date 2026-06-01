# Testing Library

> **以用户为中心的DOM测试工具**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Testing Library官网](https://testing-library.com/)

Testing Library是一套以用户为中心的DOM测试工具，帮助编写可维护的测试代码。

---

## 一、是什么

Testing Library是一套轻量级的DOM测试工具，核心理念是"测试应该像用户使用应用那样进行"。

### 核心原则

> ⚠️ **时效性提示**：Testing Library的核心原则自发布以来保持稳定，是前端测试的最佳实践。

1. **以用户为中心**：测试应该模拟用户的真实行为
2. **避免实现细节**：不测试内部状态和props，测试渲染输出
3. **可访问性优先**：优先使用可访问性查询方法

### 版本信息

| 工具 | 版本 | 说明 |
|------|------|------|
| @testing-library/react | 16.x | React 18支持 |
| @testing-library/vue | 8.x | Vue 3支持 |
| @testing-library/dom | 10.x | 核心DOM测试库 |
| @testing-library/jest-dom | 6.x | Jest自定义匹配器 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 组件测试 | 测试React/Vue组件 |
| 用户交互测试 | 模拟用户操作 |
| 异步行为测试 | 测试异步更新 |
| 可访问性测试 | 验证无障碍访问 |

---

## 二、工具安装

### 2.1 React项目安装

```bash
# 安装Testing Library
npm install --save-dev @testing-library/react @testing-library/jest-dom

# 安装用户事件模拟
npm install --save-dev @testing-library/user-event

# 安装DOM测试工具
npm install --save-dev @testing-library/dom
```

### 2.2 Vue项目安装

```bash
# 安装Vue Testing Library
npm install --save-dev @testing-library/vue @testing-library/jest-dom

# 安装用户事件模拟
npm install --save-dev @testing-library/user-event
```

### 2.3 配置Jest

**jest.setup.js**:
```javascript
import '@testing-library/jest-dom';
```

**jest.config.js**:
```javascript
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jsdom',
};
```

### 2.4 配置Vitest

**vitest.setup.ts**:
```typescript
import '@testing-library/jest-dom/vitest';
```

**vitest.config.ts**:
```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    setupFiles: ['./vitest.setup.ts'],
    environment: 'jsdom',
  },
});
```

---

## 三、DOM查询方法

### 3.1 查询类型对比

| 类型 | 查到多个 | 查到一个 | 查不到时 |
|------|----------|----------|----------|
| getBy | getAllBy* | getBy* | 抛出错误 |
| queryBy | queryAllBy* | queryBy* | 返回null |
| findBy | findAllBy* | findBy* | Promise超时 |

### 3.2 查询选择器

| 选择器 | 说明 | 示例 |
|--------|------|------|
| ByRole | 按ARIA角色 | getByRole('button') |
| ByLabelText | 按label文本 | getByLabelText('用户名') |
| ByPlaceholderText | 按占位符 | getByPlaceholderText('请输入') |
| ByText | 按文本内容 | getByText('提交') |
| ByDisplayValue | 按显示值 | getByDisplayValue('选项1') |
| ByAltText | 按alt属性 | getByAltText('图片') |
| ByTitle | 按title属性 | getByTitle('提示') |
| ByTestId | 按data-testid | getByTestId('submit-btn') |

### 3.3 查询优先级

```
ByRole → ByLabelText → ByPlaceholderText → ByText → ByDisplayValue → ByAltText → ByTitle → ByTestId
```

**推荐使用**：
- `ByRole`：最推荐，符合可访问性
- `ByText`：适合文本内容
- `ByTestId`：最后选择，需要添加data-testid属性

### 3.4 查询示例

```javascript
import { render, screen } from '@testing-library/react';

test('查询示例', () => {
  render(<LoginForm />);

  // 推荐的查询方式
  const submitButton = screen.getByRole('button', { name: /登录/i });
  const usernameInput = screen.getByLabelText(/用户名/i);
  const passwordInput = screen.getByPlaceholderText(/请输入密码/i);
  const errorMessage = screen.getByText(/密码错误/i);
  const formElement = screen.getByTestId('login-form');

  // 验证元素存在
  expect(submitButton).toBeInTheDocument();
});
```

### 3.5 正则表达式查询

```javascript
// 完全匹配
screen.getByText('登录');

// 部分匹配（不区分大小写）
screen.getByText(/登录/i);

// 精确匹配
screen.getByText('登录', { exact: true });

// 正则表达式
screen.getByText(/^登录$/);
```

---

## 四、用户交互测试

### 4.1 fireEvent vs userEvent

| 特性 | fireEvent | userEvent |
|------|-----------|-----------|
| 模拟方式 | 触发单个事件 | 模拟完整交互 |
| 真实性 | 较低 | 较高 |
| 推荐度 | 简单场景 | 推荐使用 |

### 4.2 userEvent基本使用

```javascript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('用户交互测试', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  // 输入文本
  const usernameInput = screen.getByLabelText(/用户名/i);
  await user.type(usernameInput, 'testuser');

  // 点击按钮
  const submitButton = screen.getByRole('button', { name: /登录/i });
  await user.click(submitButton);

  // 清除输入
  await user.clear(usernameInput);

  // 选择选项
  const select = screen.getByRole('combobox');
  await user.selectOptions(select, 'option1');
});
```

### 4.3 常用交互方法

```javascript
const user = userEvent.setup();

// 点击
await user.click(element);
await user.dblClick(element);

// 输入
await user.type(input, 'hello');
await user.clear(input);

// 键盘操作
await user.keyboard('{Enter}');
await user.keyboard('{Escape}');
await user.tab();

// 鼠标操作
await user.hover(element);
await user.unhover(element);

// 文件上传
const file = new File(['hello'], 'hello.png', { type: 'image/png' });
await user.upload(fileInput, file);

// 复选框和单选框
await user.click(checkbox);
await user.click(radio);

// 选择下拉选项
await user.selectOptions(select, 'value1');
await user.selectOptions(select, ['value1', 'value2']);
```

### 4.4 fireEvent使用

```javascript
import { render, screen, fireEvent } from '@testing-library/react';

test('fireEvent示例', () => {
  render(<Input />);

  const input = screen.getByRole('textbox');

  // 触发change事件
  fireEvent.change(input, { target: { value: 'test' } });

  // 触发click事件
  fireEvent.click(button);

  // 触发focus事件
  fireEvent.focus(input);

  // 触发blur事件
  fireEvent.blur(input);
});
```

---

## 五、异步测试

### 5.1 waitFor

`waitFor`用于等待异步操作完成。

```javascript
import { render, screen, waitFor } from '@testing-library/react';

test('waitFor示例', async () => {
  render(<AsyncComponent />);

  // 等待元素出现
  await waitFor(() => {
    expect(screen.getByText('加载完成')).toBeInTheDocument();
  });

  // 等待元素消失
  await waitFor(() => {
    expect(screen.queryByText('加载中...')).not.toBeInTheDocument();
  });

  // 等待回调执行
  await waitFor(() => {
    expect(mockCallback).toHaveBeenCalled();
  });
});
```

### 5.2 findBy

`findBy`是`getBy`和`waitFor`的组合，返回Promise。

```javascript
test('findBy示例', async () => {
  render(<AsyncComponent />);

  // 等待元素出现（默认超时1000ms）
  const element = await screen.findByText('加载完成');

  // 自定义超时时间
  const element2 = await screen.findByText('加载完成', {}, { timeout: 3000 });

  expect(element).toBeInTheDocument();
});
```

### 5.3 waitFor配置选项

```javascript
await waitFor(
  () => {
    expect(screen.getByText('内容')).toBeInTheDocument();
  },
  {
    timeout: 3000,      // 超时时间
    interval: 50,       // 轮询间隔
    onTimeout: (error) => {
      console.log('超时了');
    },
  }
);
```

### 5.4 异步测试完整示例

```javascript
import { render, screen, waitFor, within } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('异步表单提交', async () => {
  const user = userEvent.setup();
  const onSubmit = jest.fn();

  render(<LoginForm onSubmit={onSubmit} />);

  // 填写表单
  await user.type(screen.getByLabelText(/用户名/i), 'testuser');
  await user.type(screen.getByLabelText(/密码/i), 'password123');
  await user.click(screen.getByRole('button', { name: /登录/i }));

  // 等待加载状态
  expect(screen.getByText('登录中...')).toBeInTheDocument();

  // 等待成功提示
  await waitFor(() => {
    expect(screen.getByText('登录成功')).toBeInTheDocument();
  });

  // 验证回调被调用
  expect(onSubmit).toHaveBeenCalledWith({
    username: 'testuser',
    password: 'password123',
  });
});
```

---

## 六、框架支持

### 6.1 React Testing Library

```javascript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('React组件测试', async () => {
  const user = userEvent.setup();
  render(<Counter />);

  const count = screen.getByText('0');
  const incrementButton = screen.getByRole('button', { name: /\+/i });

  await user.click(incrementButton);

  expect(count).toHaveTextContent('1');
});
```

### 6.2 Vue Testing Library

```javascript
import { render, screen } from '@testing-library/vue';
import userEvent from '@testing-library/user-event';

test('Vue组件测试', async () => {
  const user = userEvent.setup();
  render(Counter);

  const count = screen.getByText('0');
  const incrementButton = screen.getByRole('button', { name: /\+/i });

  await user.click(incrementButton);

  expect(count).toHaveTextContent('1');
});
```

### 6.3 Angular Testing Library

```javascript
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';

test('Angular组件测试', async () => {
  const user = userEvent.setup();
  await render(CounterComponent);

  const count = screen.getByText('0');
  const incrementButton = screen.getByRole('button', { name: /\+/i });

  await user.click(incrementButton);

  expect(count).toHaveTextContent('1');
});
```

---

## 七、Jest-DOM匹配器

### 7.1 常用匹配器

| 匹配器 | 说明 | 示例 |
|--------|------|------|
| toBeInTheDocument | 在文档中 | expect(el).toBeInTheDocument() |
| toBeVisible | 可见 | expect(el).toBeVisible() |
| toBeEnabled | 可用 | expect(el).toBeEnabled() |
| toBeDisabled | 禁用 | expect(el).toBeDisabled() |
| toBeRequired | 必填 | expect(el).toBeRequired() |
| toHaveValue | 有值 | expect(input).toHaveValue('test') |
| toHaveTextContent | 有文本 | expect(el).toHaveTextContent('hello') |
| toHaveClass | 有类名 | expect(el).toHaveClass('active') |
| toHaveAttribute | 有属性 | expect(el).toHaveAttribute('href') |
| toHaveStyle | 有样式 | expect(el).toHaveStyle({ color: 'red' }) |
| toBeEmptyDOMElement | 空元素 | expect(el).toBeEmptyDOMElement() |
| toContainElement | 包含元素 | expect(parent).toContainElement(child) |
| toHaveFocus | 获得焦点 | expect(el).toHaveFocus() |
| toBeChecked | 被选中 | expect(checkbox).toBeChecked() |

### 7.2 匹配器示例

```javascript
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom';

test('匹配器示例', () => {
  render(<Form />);

  const button = screen.getByRole('button');
  const input = screen.getByRole('textbox');
  const link = screen.getByRole('link');

  // 状态匹配
  expect(button).toBeEnabled();
  expect(button).toBeVisible();
  expect(button).toBeInTheDocument();

  // 属性匹配
  expect(input).toHaveValue('');
  expect(input).toHaveAttribute('type', 'text');
  expect(input).toHaveClass('form-input');

  // 链接匹配
  expect(link).toHaveAttribute('href', '/home');
  expect(link).toHaveTextContent('首页');
});
```

---

## 八、测试最佳实践

### 8.1 查询优先级

1. **优先使用getByRole**：符合可访问性，测试更健壮
2. **使用语义化查询**：getByLabelText、getByText
3. **避免使用getByTestId**：除非没有其他选择

### 8.2 避免实现细节

```javascript
// ❌ 不推荐：测试内部状态
expect(component.state('count')).toBe(1);

// ✅ 推荐：测试渲染输出
expect(screen.getByText('1')).toBeInTheDocument();
```

### 8.3 使用within限定范围

```javascript
import { render, screen, within } from '@testing-library/react';

test('within示例', () => {
  render(<Dashboard />);

  const sidebar = screen.getByRole('navigation');
  const sidebarLink = within(sidebar).getByText('首页');

  expect(sidebarLink).toBeInTheDocument();
});
```

### 8.4 测试用户行为

```javascript
// ❌ 不推荐：直接调用方法
component.handleSubmit();

// ✅ 推荐：模拟用户操作
await user.click(screen.getByRole('button', { name: /提交/i }));
```

---

## 九、学习路径

```
DOM查询方法 → 用户交互测试 → 异步测试 → 最佳实践
```

### 9.1 DOM查询（1周）

**学习内容**：
- 查询类型（getBy、queryBy、findBy）
- 查询选择器
- 查询优先级

**实践项目**：为组件编写基础查询测试

### 9.2 用户交互（1周）

**学习内容**：
- userEvent使用
- fireEvent使用
- 表单测试

**实践项目**：测试表单组件

### 9.3 异步测试（1周）

**学习内容**：
- waitFor使用
- findBy使用
- 异步组件测试

**实践项目**：测试异步数据加载组件

---

## 十、学习资源

- [Testing Library官网](https://testing-library.com/)
- [React Testing Library文档](https://testing-library.com/docs/react-testing-library/intro/)
- [Vue Testing Library文档](https://testing-library.com/docs/vue-testing-library/intro/)
- [Jest-DOM文档](https://github.com/testing-library/jest-dom)
- [User Event文档](https://testing-library.com/docs/user-event/intro/)
- [常见错误指南](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[返回目录](../README.md) | [下一篇 →](./02-Storybook组件开发.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
