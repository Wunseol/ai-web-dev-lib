# 案例：React组件测试

> **Jest 30.x + Testing Library 16.x + MSW 2.x 实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

为一个React电商应用编写完整的测试体系，覆盖工具函数单元测试、组件交互测试、异步API调用测试和错误状态测试，使用Jest作为测试运行器、Testing Library进行DOM查询与交互、MSW模拟后端API。

### 1.2 技术栈

| 技术 | 版本 | 官方文档 | 维护状态 |
|------|------|----------|----------|
| Jest | 30.3.0 | [jestjs.io](https://jestjs.io/) | 活跃维护 ⚠️ 从29.x升级到30.x有破坏性变更：ESM支持变化、glob模式变化 |
| @testing-library/react | 16.3.2 | [testing-library.com/docs/react-testing-library](https://testing-library.com/docs/react-testing-library/intro/) | 活跃维护 |
| @testing-library/jest-dom | 6.6.x | [testing-library.com/docs/jest-dom](https://testing-library.com/docs/ecosystem-jest-dom/) | 活跃维护 |
| @testing-library/user-event | 14.5.x | [testing-library.com/docs/user-event](https://testing-library.com/docs/user-event/intro/) | 活跃维护 |
| MSW | 2.13.x | [mswjs.io](https://mswjs.io/) | 活跃维护 ⚠️ 与Jest有ESM兼容性问题 |
| jsdom | 26.x | [github.com/jsdom/jsdom](https://github.com/jsdom/jsdom) | 活跃维护 |
| TypeScript | 5.x | [typescriptlang.org](https://www.typescriptlang.org/) | 活跃维护 |

---

## 二、环境准备

### 2.1 Node.js 安装

要求 Node.js >= 18.0.0（Jest 30.x 最低要求）。

```bash
node -v
```

如果版本不满足，前往 [nodejs.org](https://nodejs.org/) 下载LTS版本。

### 2.2 创建项目

```bash
mkdir react-testing-demo
cd react-testing-demo
npm init -y
```

### 2.3 安装测试框架

```bash
npm install -D jest@30 @types/jest ts-jest typescript jsdom
npm install -D @testing-library/react@16 @testing-library/jest-dom @testing-library/user-event
npm install -D msw@2
npm install react react-dom @types/react @types/react-dom
```

**为什么分开安装？** Jest和Testing Library是测试工具链，MSW是API模拟工具，React是运行时依赖，明确区分有助于理解各工具的职责边界。

### 2.4 版本检查

```bash
npx jest --version
npm ls @testing-library/react
npm ls msw
```

预期输出：

```
30.3.0
@testing-library/react@16.3.2
msw@2.13.x
```

---

## 三、从零搭建

### 3.1 初始化TypeScript配置

```bash
npx tsc --init
```

修改 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "types": ["jest", "@testing-library/jest-dom"]
  },
  "include": ["src"]
}
```

**为什么这样配置？** `jsx: "react-jsx"` 启用React 17+的新JSX转换，无需手动导入React；`types` 字段确保TypeScript识别Jest和jest-dom的类型定义；`moduleResolution: "bundler"` 适配现代打包工具的模块解析策略。

### 3.2 配置Jest

创建 `jest.config.ts`：

```typescript
export default {
  testEnvironment: 'jsdom',
  roots: ['<rootDir>/src'],
  testMatch: ['**/__tests__/**/*.{test,spec}.{ts,tsx}'],
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '\\.(css|less|scss|sass)$': '<rootDir>/src/__mocks__/styleMock.js',
  },
  transform: {
    '^.+\\.tsx?$': ['ts-jest', { tsconfig: 'tsconfig.json' }],
  },
  setupFilesAfterSetup: ['<rootDir>/jest.setup.ts'],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/__tests__/**',
    '!src/**/index.{ts,tsx}',
  ],
  coverageThresholds: {
    global: {
      branches: 70,
      functions: 70,
      lines: 70,
      statements: 70,
    },
  },
  clearMocks: true,
  restoreMocks: true,
}
```

**配置项详解：**

| 配置项 | 含义 |
|--------|------|
| `testEnvironment` | 测试运行环境，`jsdom` 模拟浏览器DOM |
| `roots` | Jest查找测试文件的根目录 |
| `testMatch` | 测试文件的匹配模式 ⚠️ Jest 30.x默认glob模式与29.x不同 |
| `moduleFileExtensions` | 模块文件扩展名，按优先级排列 |
| `moduleNameMapper` | 模块路径映射，`@/` 映射到 `src/`，样式文件映射到空模块 |
| `transform` | 文件转换规则，使用ts-jest处理TypeScript |
| `setupFilesAfterSetup` | 每个测试文件执行前运行的配置文件 |
| `collectCoverageFrom` | 覆盖率收集范围，排除类型声明和测试文件 |
| `coverageThresholds` | 覆盖率阈值，低于此值测试失败 |
| `clearMocks` | 每个测试前自动清除mock状态 |
| `restoreMocks` | 每个测试后自动恢复mock实现 |

### 3.3 创建样式Mock

```javascript
module.exports = {}
```

**为什么需要样式Mock？** Jest运行在Node.js环境中，无法处理CSS/LESS/SCSS文件，需要将其映射为空模块以避免导入错误。

### 3.4 配置Jest Setup

创建 `jest.setup.ts`：

```typescript
import '@testing-library/jest-dom'
import { server } from './src/mocks/server'

beforeAll(() => {
  server.listen({ onUnhandledRequest: 'warn' })
})

afterEach(() => {
  server.resetHandlers()
})

afterAll(() => {
  server.close()
})
```

**为什么这样配置？** `@testing-library/jest-dom` 提供自定义匹配器如 `toBeInTheDocument()`；MSW的server在所有测试开始前启动，每个测试后重置handler（避免测试间污染），所有测试结束后关闭。

### 3.5 配置MSW

创建 `src/mocks/handlers.ts`：

```typescript
import { http, HttpResponse, delay } from 'msw'

export const handlers = [
  http.get('/api/products', async () => {
    await delay(100)
    return HttpResponse.json([
      { id: 1, title: '商品1', price: 99.9 },
      { id: 2, title: '商品2', price: 199.9 },
    ])
  }),

  http.get('/api/products/:id', async ({ params }) => {
    await delay(50)
    return HttpResponse.json({
      id: Number(params.id),
      title: '测试商品',
      price: 99.9,
      description: '商品描述',
    })
  }),

  http.post('/api/cart', async ({ request }) => {
    await delay(80)
    const body = await request.json()
    return HttpResponse.json({ success: true, cartId: 1, ...body })
  }),

  http.put('/api/cart/:id', async ({ params, request }) => {
    await delay(80)
    const body = await request.json()
    return HttpResponse.json({ success: true, id: Number(params.id), ...body })
  }),

  http.delete('/api/cart/:id', async ({ params }) => {
    await delay(50)
    return HttpResponse.json({ success: true, id: Number(params.id) })
  }),
]

export const errorHandlers = [
  http.get('/api/products', () => {
    return HttpResponse.error()
  }),

  http.get('/api/products/:id', () => {
    return new HttpResponse(null, { status: 500 })
  }),
]
```

创建 `src/mocks/server.ts`：

```typescript
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

创建 `src/mocks/browser.ts`（浏览器环境备用）：

```typescript
import { setupWorker } from 'msw/browser'
import { handlers } from './handlers'

export const worker = setupWorker(...handlers)
```

**为什么区分server和browser？** `setupServer` 用于Node.js环境（Jest测试），`setupWorker` 用于浏览器环境（开发调试/Storybook）。两者共享同一套handler定义。

### 3.6 添加npm脚本

在 `package.json` 中添加：

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:verbose": "jest --verbose"
  }
}
```

### 3.7 项目目录结构

```
react-testing-demo/
├── jest.config.ts
├── jest.setup.ts
├── tsconfig.json
├── package.json
└── src/
    ├── __mocks__/
    │   └── styleMock.js
    ├── mocks/
    │   ├── handlers.ts
    │   ├── server.ts
    │   └── browser.ts
    ├── utils/
    │   ├── formatPrice.ts
    │   └── __tests__/
    │       └── formatPrice.test.ts
    └── components/
        ├── ProductCard.tsx
        ├── ProductList.tsx
        ├── CartButton.tsx
        └── __tests__/
            ├── ProductCard.test.tsx
            ├── ProductList.test.tsx
            └── CartButton.test.tsx
```

---

## 四、工具使用详解

### 4.1 Jest 配置详解

#### 4.1.1 jest.config.ts 完整配置

已在 [3.2节](#32-配置jest) 中详细说明，此处补充覆盖率配置要点。

**覆盖率配置：**

```typescript
collectCoverageFrom: [
  'src/**/*.{ts,tsx}',
  '!src/**/*.d.ts',
  '!src/**/__tests__/**',
  '!src/**/index.{ts,tsx}',
],
coverageThresholds: {
  global: {
    branches: 70,
    functions: 70,
    lines: 70,
    statements: 70,
  },
},
```

- `collectCoverageFrom`：精确控制哪些文件纳入覆盖率统计，排除类型声明文件和索引文件
- `coverageThresholds`：设定全局覆盖率门槛，未达标时测试命令返回非零退出码 ⚠️ 阈值过高会拖慢开发节奏，建议从70%起步逐步提升

**Mock配置：**

```typescript
moduleNameMapper: {
  '^@/(.*)$': '<rootDir>/src/$1',
  '\\.(css|less|scss|sass)$': '<rootDir>/src/__mocks__/styleMock.js',
},
transform: {
  '^.+\\.tsx?$': ['ts-jest', { tsconfig: 'tsconfig.json' }],
},
```

- `moduleNameMapper`：路径别名映射和静态资源mock
- `transform`：文件预处理，ts-jest将TypeScript编译为JavaScript ⚠️ Jest 30.x对ESM的transform处理有变化

**测试环境：**

```typescript
testEnvironment: 'jsdom',
```

- `jsdom`：在Node.js中模拟浏览器DOM API，是React组件测试的必要环境
- ⚠️ Jest 30.x默认测试环境已变更，必须显式指定 `jsdom`

#### 4.1.2 常用Jest全局API

| API | 用途 |
|-----|------|
| `describe(name, fn)` | 测试分组 |
| `it(name, fn)` / `test(name, fn)` | 定义测试用例 |
| `expect(value)` | 断言 |
| `beforeAll(fn)` | 所有测试前执行一次 |
| `afterAll(fn)` | 所有测试后执行一次 |
| `beforeEach(fn)` | 每个测试前执行 |
| `afterEach(fn)` | 每个测试后执行 |
| `jest.fn()` | 创建mock函数 |
| `jest.spyOn(obj, method)` | 监听对象方法 |
| `jest.mock(module)` | mock模块 |

### 4.2 Testing Library 详解

#### 4.2.1 查询方法优先级

Testing Library的核心理念是**以用户的方式查找元素**，查询方法优先级从高到低：

| 优先级 | 查询方法 | 适用场景 | 示例 |
|--------|----------|----------|------|
| 1 | `getByRole` | 交互元素，同时验证可访问性 | `getByRole('button', { name: '提交' })` |
| 2 | `getByLabelText` | 表单输入框 | `getByLabelText('用户名')` |
| 3 | `getByPlaceholderText` | 无label时的输入框 | `getByPlaceholderText('请输入用户名')` |
| 4 | `getByText` | 非交互文本内容 | `getByText('商品标题')` |
| 5 | `getByDisplayValue` | 表单当前值 | `getByDisplayValue('已填写的值')` |
| 6 | `getByAltText` | 图片替代文本 | `getByAltText('商品图片')` |
| 7 | `getByTitle` | title属性 | `getByTitle('关闭')` |
| 8 | `getByTestId` | 最后手段，需添加data-testid | `getByTestId('product-card')` |

**查询变体：**

| 变体 | 找不到时 | 找到多个时 | 用途 |
|------|----------|------------|------|
| `getBy*` | 抛出错误 | 抛出错误 | 断言元素存在 |
| `queryBy*` | 返回null | 抛出错误 | 断言元素不存在 |
| `findBy*` | 抛出错误（超时后） | 抛出错误 | 等待异步元素出现 |
| `getAllBy*` | 抛出错误 | 返回数组 | 断言多个元素存在 |
| `queryAllBy*` | 返回空数组 | 返回数组 | 断言多个元素不存在 |
| `findAllBy*` | 抛出错误（超时后） | 返回数组 | 等待多个异步元素 |

#### 4.2.2 userEvent vs fireEvent

| 特性 | userEvent | fireEvent |
|------|-----------|-----------|
| 模拟真实度 | 接近真实用户操作 | 仅触发DOM事件 |
| 事件链 | 点击=focus+mousedown+mouseup+click | 仅触发click |
| 键盘输入 | 完整的按键序列 | 仅触发单个事件 |
| 推荐程度 | ✅ 推荐 | ❌ 仅在特殊场景使用 |

```typescript
import userEvent from '@testing-library/user-event'

const user = userEvent.setup()

await user.click(screen.getByRole('button', { name: '提交' }))
await user.type(screen.getByLabelText('用户名'), 'hello')
await user.keyboard('{Enter}')
await user.selectOptions(screen.getByLabelText('城市'), '北京')
await user.clear(screen.getByLabelText('用户名'))
await user.hover(screen.getByText('菜单'))
await user.unhover(screen.getByText('菜单'))
await user.tab()
await user.upload(screen.getByLabelText('上传'), file)
```

**为什么推荐userEvent？** `fireEvent.click()` 仅触发click事件，而真实浏览器点击会依次触发focus、mousedown、mouseup、click等事件链。`userEvent` 模拟完整事件链，使测试更接近真实用户行为。

#### 4.2.3 waitFor 和 findBy（异步测试）

```typescript
import { render, screen, waitFor } from '@testing-library/react'

it('waitFor用法', async () => {
  render(<ProductList />)

  await waitFor(() => {
    expect(screen.getByText('商品1')).toBeInTheDocument()
  })
})

it('findBy用法', async () => {
  render(<ProductList />)

  expect(await screen.findByText('商品1')).toBeInTheDocument()
})
```

| 特性 | waitFor + getBy | findBy |
|------|-----------------|--------|
| 语义 | 显式等待条件满足 | 简洁的异步查询 |
| 默认超时 | 1000ms | 1000ms |
| 适用场景 | 需要复杂断言 | 简单的元素出现断言 |
| 多次重试 | ✅ | ✅ |

`findBy` 本质上是 `waitFor(() => getBy*())` 的语法糖，对于简单的"等待元素出现"场景更简洁。

#### 4.2.4 screen对象

```typescript
import { screen } from '@testing-library/react'

render(<ProductCard title="测试商品" price={99.9} onAddToCart={() => {}} />)

screen.getByRole('heading', { name: '测试商品' })
screen.getByText('¥99.90')
screen.getByRole('button', { name: '加入购物车' })
screen.debug()
screen.logTestingPlaygroundURL()
```

- `screen` 绑定 `document.body`，无需手动传递container
- `screen.debug()` 打印当前DOM结构，调试利器
- `screen.logTestingPlaygroundURL()` 生成Testing Playground链接，辅助编写查询

#### 4.2.5 render选项

```typescript
import { render } from '@testing-library/react'
import { BrowserRouter } from 'react-router-dom'

render(<App />, {
  wrapper: ({ children }) => <BrowserRouter>{children}</BrowserRouter>,
  baseElement: document.body,
})

const { container, unmount, rerender, asFragment } = render(<ProductCard title="A" price={10} onAddToCart={() => {}} />)

unmount()

rerender(<ProductCard title="B" price={20} onAddToCart={() => {}} />)
```

| 选项 | 含义 |
|------|------|
| `wrapper` | 包裹组件的HOC，用于注入Provider（Router、Redux、Theme等） |
| `baseElement` | render的基础DOM元素，默认 `document.body` |
| `container` | 渲染的容器DOM节点 |
| `unmount` | 卸载组件，测试清理逻辑 |
| `rerender` | 重新渲染，测试props变化 |
| `asFragment` | 返回DocumentFragment，用于快照测试 |

### 4.3 MSW 详解

#### 4.3.1 Handler编写

```typescript
import { http, HttpResponse, delay } from 'msw'

export const handlers = [
  http.get('/api/products', async () => {
    await delay(100)
    return HttpResponse.json({ data: [] })
  }),

  http.post('/api/products', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: 1, ...body }, { status: 201 })
  }),

  http.put('/api/products/:id', async ({ params, request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: Number(params.id), ...body })
  }),

  http.delete('/api/products/:id', async ({ params }) => {
    return new HttpResponse(null, { status: 204 })
  }),
]
```

| Handler方法 | HTTP方法 | 常见用途 |
|-------------|----------|----------|
| `http.get` | GET | 获取资源列表/详情 |
| `http.post` | POST | 创建资源/提交表单 |
| `http.put` | PUT | 全量更新资源 |
| `http.delete` | DELETE | 删除资源 |
| `http.patch` | PATCH | 部分更新资源 |
| `http.options` | OPTIONS | CORS预检 |

**请求参数访问：**

```typescript
http.get('/api/products/:id', ({ params, request }) => {
  const id = params.id
  const url = new URL(request.url)
  const page = url.searchParams.get('page')
  return HttpResponse.json({ id, page })
})

http.post('/api/products', async ({ request }) => {
  const body = await request.json()
  return HttpResponse.json(body)
})
```

#### 4.3.2 Server模式（Node.js环境）

```typescript
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

用于Jest等Node.js测试环境，拦截 `fetch`/`XMLHttpRequest` 请求。

#### 4.3.3 Worker模式（浏览器环境）

```typescript
import { setupWorker } from 'msw/browser'
import { handlers } from './handlers'

export const worker = setupWorker(...handlers)
```

用于浏览器开发环境，基于Service Worker拦截请求。

| 模式 | 导入路径 | 运行环境 | 用途 |
|------|----------|----------|------|
| Server | `msw/node` | Node.js | Jest测试 |
| Worker | `msw/browser` | 浏览器 | 开发调试 |

#### 4.3.4 生命周期管理

```typescript
import { server } from './src/mocks/server'

beforeAll(() => {
  server.listen({ onUnhandledRequest: 'warn' })
})

afterEach(() => {
  server.resetHandlers()
})

afterAll(() => {
  server.close()
})
```

| 生命周期 | 方法 | 作用 |
|----------|------|------|
| beforeAll | `server.listen()` | 启动请求拦截 |
| afterEach | `server.resetHandlers()` | 重置为初始handler，移除测试中动态添加的handler |
| afterAll | `server.close()` | 关闭请求拦截 |

**动态覆盖handler：**

```typescript
it('服务器错误时显示错误提示', async () => {
  server.use(
    http.get('/api/products', () => {
      return new HttpResponse(null, { status: 500 })
    })
  )

  render(<ProductList />)
  expect(await screen.findByText('加载失败，请重试')).toBeInTheDocument()
})
```

#### 4.3.5 响应延迟模拟

```typescript
import { delay, http, HttpResponse } from 'msw'

http.get('/api/products', async () => {
  await delay(100)
  return HttpResponse.json([])
})

http.get('/api/slow', async () => {
  await delay('infinite')
  return HttpResponse.json([])
})

http.get('/api/realistic', async () => {
  await delay(200)
  return HttpResponse.json([])
})
```

| delay参数 | 效果 |
|-----------|------|
| 数字（ms） | 固定延迟 |
| `'real'` | 模拟真实网络延迟（随机） |
| `'infinite'` | 永不响应，测试超时/取消 |

**为什么模拟延迟？** 真实应用中API请求需要时间，测试应验证加载状态的正确显示，而非仅验证最终结果。

---

## 五、测试类型覆盖

### 5.1 单元测试（工具函数）

```typescript
export function formatPrice(price: number): string {
  if (price < 0) return '-¥' + Math.abs(price).toFixed(2)
  return '¥' + price.toFixed(2)
}

export function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

export function truncateText(text: string, maxLength: number): string {
  if (text.length <= maxLength) return text
  return text.slice(0, maxLength) + '...'
}
```

```typescript
import { formatPrice, validateEmail, truncateText } from '../utils'

describe('formatPrice', () => {
  it('格式化整数价格', () => {
    expect(formatPrice(100)).toBe('¥100.00')
  })

  it('格式化小数价格', () => {
    expect(formatPrice(99.9)).toBe('¥99.90')
  })

  it('格式化零价格', () => {
    expect(formatPrice(0)).toBe('¥0.00')
  })

  it('格式化负数价格', () => {
    expect(formatPrice(-50)).toBe('-¥50.00')
  })
})

describe('validateEmail', () => {
  it('有效邮箱返回true', () => {
    expect(validateEmail('test@example.com')).toBe(true)
  })

  it('无效邮箱返回false', () => {
    expect(validateEmail('invalid')).toBe(false)
  })

  it('空字符串返回false', () => {
    expect(validateEmail('')).toBe(false)
  })
})

describe('truncateText', () => {
  it('短文本不截断', () => {
    expect(truncateText('hello', 10)).toBe('hello')
  })

  it('长文本截断并添加省略号', () => {
    expect(truncateText('hello world', 5)).toBe('hello...')
  })
})
```

### 5.2 组件测试（渲染、交互、状态变化）

```tsx
function ProductCard({ title, price, onAddToCart }: {
  title: string
  price: number
  onAddToCart: () => void
}) {
  const [added, setAdded] = useState(false)

  const handleClick = () => {
    setAdded(true)
    onAddToCart()
  }

  return (
    <div data-testid="product-card">
      <h3>{title}</h3>
      <span>{formatPrice(price)}</span>
      <button onClick={handleClick} disabled={added}>
        {added ? '已加入' : '加入购物车'}
      </button>
    </div>
  )
}
```

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import ProductCard from '../ProductCard'

describe('ProductCard', () => {
  it('渲染商品标题和价格', () => {
    render(<ProductCard title="测试商品" price={99.9} onAddToCart={() => {}} />)

    expect(screen.getByRole('heading', { name: '测试商品' })).toBeInTheDocument()
    expect(screen.getByText('¥99.90')).toBeInTheDocument()
  })

  it('点击加入购物车按钮后状态变化', async () => {
    const onAddToCart = jest.fn()
    render(<ProductCard title="测试商品" price={99.9} onAddToCart={onAddToCart} />)

    const user = userEvent.setup()
    const button = screen.getByRole('button', { name: '加入购物车' })

    await user.click(button)

    expect(onAddToCart).toHaveBeenCalledTimes(1)
    expect(screen.getByRole('button', { name: '已加入' })).toBeDisabled()
  })

  it('已加入状态下按钮不可点击', async () => {
    const onAddToCart = jest.fn()
    render(<ProductCard title="测试商品" price={99.9} onAddToCart={onAddToCart} />)

    const user = userEvent.setup()
    await user.click(screen.getByRole('button', { name: '加入购物车' }))
    await user.click(screen.getByRole('button', { name: '已加入' }))

    expect(onAddToCart).toHaveBeenCalledTimes(1)
  })
})
```

### 5.3 异步测试（API调用、加载状态）

```tsx
function ProductList() {
  const [products, setProducts] = useState<Array<{ id: number; title: string; price: number }>>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetch('/api/products')
      .then((res) => {
        if (!res.ok) throw new Error('加载失败')
        return res.json()
      })
      .then(setProducts)
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false))
  }, [])

  if (loading) return <div aria-label="加载中">加载中...</div>
  if (error) return <div role="alert">{error}，请重试</div>

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          {p.title} - {formatPrice(p.price)}
        </li>
      ))}
    </ul>
  )
}
```

```tsx
import { render, screen } from '@testing-library/react'
import ProductList from '../ProductList'

describe('ProductList', () => {
  it('加载中显示loading状态', () => {
    render(<ProductList />)

    expect(screen.getByLabelText('加载中')).toBeInTheDocument()
  })

  it('加载完成后显示商品列表', async () => {
    render(<ProductList />)

    expect(await screen.findByText('商品1')).toBeInTheDocument()
    expect(screen.getByText('商品2')).toBeInTheDocument()
    expect(screen.getByText('¥199.90')).toBeInTheDocument()
    expect(screen.queryByLabelText('加载中')).not.toBeInTheDocument()
  })

  it('加载完成后loading消失', async () => {
    render(<ProductList />)

    await screen.findByText('商品1')

    expect(screen.queryByText('加载中...')).not.toBeInTheDocument()
  })
})
```

### 5.4 错误状态测试

```tsx
import { render, screen } from '@testing-library/react'
import { http, HttpResponse } from 'msw'
import { server } from '../../mocks/server'
import ProductList from '../ProductList'

describe('ProductList 错误状态', () => {
  it('API返回500时显示错误提示', async () => {
    server.use(
      http.get('/api/products', () => {
        return new HttpResponse(null, { status: 500 })
      })
    )

    render(<ProductList />)

    expect(await screen.findByRole('alert')).toHaveTextContent('加载失败')
  })

  it('网络错误时显示错误提示', async () => {
    server.use(
      http.get('/api/products', () => {
        return HttpResponse.error()
      })
    )

    render(<ProductList />)

    expect(await screen.findByRole('alert')).toBeInTheDocument()
  })

  it('错误提示包含重试建议', async () => {
    server.use(
      http.get('/api/products', () => {
        return new HttpResponse(null, { status: 500 })
      })
    )

    render(<ProductList />)

    expect(await screen.findByRole('alert')).toHaveTextContent('请重试')
  })
})
```

---

## 六、运行与验证

### 6.1 运行全部测试

```bash
npm test
```

### 6.2 运行特定测试文件

```bash
npx jest src/utils/__tests__/formatPrice.test.ts
npx jest --testPathPattern="ProductCard"
```

### 6.3 监听模式

```bash
npm run test:watch
```

监听模式下，文件变更时自动重新运行相关测试。

### 6.4 生成覆盖率报告

```bash
npm run test:coverage
```

覆盖率报告输出到 `coverage/` 目录，打开 `coverage/lcov-report/index.html` 查看HTML报告。

### 6.5 详细输出模式

```bash
npm run test:verbose
```

显示每个测试用例的详细结果。

### 6.6 更新快照

```bash
npx jest --updateSnapshot
```

⚠️ 仅在确认快照变更合理时使用。

### 6.7 验证清单

| 检查项 | 命令 | 预期结果 |
|--------|------|----------|
| Jest版本 | `npx jest --version` | 30.3.0 |
| 全部测试通过 | `npm test` | 所有测试绿色 |
| 覆盖率达标 | `npm run test:coverage` | 各项≥70% |
| 无未处理请求 | 查看测试输出 | 无MSW警告 |

---

## 七、常见问题

### 7.1 Jest 30.x 与 29.x 的破坏性变更

**问题**：从Jest 29.x升级到30.x后配置报错。

**原因**：Jest 30.x有以下破坏性变更：
- 默认测试环境不再是jsdom，必须显式指定 `testEnvironment: 'jsdom'`
- ESM支持方式变化，`--experimental-vm-modules` 行为调整
- glob模式变化，`testMatch` 默认匹配规则不同 ⚠️
- 部分配置项重命名

**解决**：参考 [Jest 30 迁移指南](https://jestjs.io/docs/upgrading-to-jest30) 逐项检查配置。

### 7.2 MSW 与 Jest 的 ESM 兼容性问题

**问题**：使用MSW 2.x时出现 `Must use import() to use ESM` 错误。

**原因**：MSW 2.x内部使用ESM，而Jest默认以CommonJS模式运行 ⚠️

**解决方案一**：使用 `ts-jest` 的ESM支持：

```json
{
  "transform": {
    "^.+\\.tsx?$": ["ts-jest", { "useESM": true }]
  }
}
```

**解决方案二**：在 `moduleNameMapper` 中映射MSW的ESM入口：

```typescript
moduleNameMapper: {
  '^msw/node$': '<rootDir>/node_modules/msw/lib/node/index.js',
  '^msw/browser$': '<rootDir>/node_modules/msw/lib/browser/index.js',
}
```

**解决方案三**：运行时启用ESM实验特性：

```bash
node --experimental-vm-modules node_modules/.bin/jest
```

### 7.3 `act()` 警告

**问题**：测试中出现 `Warning: An update to Component inside a test was not wrapped in act(...)`。

**原因**：组件状态更新发生在测试断言之后，Jest无法捕获。

**解决**：
- 使用 `findBy` 替代 `getBy`，自动等待异步更新
- 使用 `waitFor` 包裹断言
- 确保所有异步操作（定时器、Promise）在断言前完成

### 7.4 样式文件导入报错

**问题**：`SyntaxError: Unexpected token` 在导入CSS/SCSS文件时。

**解决**：在 `jest.config.ts` 的 `moduleNameMapper` 中添加样式文件映射：

```typescript
moduleNameMapper: {
  '\\.(css|less|scss|sass)$': '<rootDir>/src/__mocks__/styleMock.js',
}
```

### 7.5 覆盖率不达标

**问题**：`Jest: Coverage check failed` 错误。

**解决**：
- 检查 `collectCoverageFrom` 配置是否正确排除不需要覆盖的文件
- 适当降低 `coverageThresholds` 中的阈值
- 使用 `npm run test:coverage` 查看HTML报告，定位未覆盖的分支

### 7.6 MSW未拦截请求

**问题**：测试中发出真实网络请求而非被MSW拦截。

**解决**：
- 确认 `server.listen()` 在 `beforeAll` 中调用
- 确认handler的URL路径与实际请求匹配
- 检查 `onUnhandledRequest` 配置，设为 `'warn'` 或 `'error'` 以发现未匹配请求
- 确认请求方法（GET/POST）与handler一致

---

## 八、学习要点总结

### 8.1 核心知识点

| 技术点 | 本案例中的使用 | 关键要点 |
|--------|---------------|----------|
| Jest配置 | jest.config.ts | testEnvironment、transform、moduleNameMapper |
| Jest API | describe/it/expect/beforeAll/afterEach | 测试组织和生命周期管理 |
| Testing Library查询 | getByRole/getByText/findBy | 查询优先级：角色 > 标签 > 文本 > testId |
| userEvent | click/type/keyboard | 模拟真实用户操作，优于fireEvent |
| 异步测试 | waitFor/findBy | 等待异步状态更新和API响应 |
| MSW Handler | http.get/http.post/http.put/http.delete | 声明式API模拟，支持路径参数和请求体 |
| MSW生命周期 | listen/resetHandlers/close | 避免测试间污染 |
| 覆盖率 | collectCoverageFrom/coverageThresholds | 量化测试质量 |

### 8.2 测试最佳实践

1. **测试行为而非实现**：验证用户看到什么和能做什么，而非组件内部状态和方法
2. **避免测试实现细节**：不直接断言state值，不测试私有方法，不依赖组件内部结构
3. **使用data-testid作为最后手段**：优先使用 `getByRole`、`getByLabelText`、`getByText`，`getByTestId` 仅在其他方法不可行时使用
4. **测试可访问性**：使用 `getByRole` 天然验证了元素的可访问性语义，确保辅助技术能识别
5. **每个测试独立**：不依赖测试执行顺序，使用 `afterEach` 清理状态
6. **异步操作必须等待**：使用 `findBy` 或 `waitFor`，不要依赖 `setTimeout`
7. **模拟外部依赖**：API请求用MSW，浏览器API用jest.spyOn，避免测试受外部因素影响
8. **覆盖率是手段不是目的**：追求有意义的测试而非数字达标

### 8.3 官方文档索引

| 工具 | 文档链接 |
|------|----------|
| Jest | [jestjs.io/docs/getting-started](https://jestjs.io/docs/getting-started) |
| Testing Library (React) | [testing-library.com/docs/react-testing-library/intro](https://testing-library.com/docs/react-testing-library/intro/) |
| Testing Library (jest-dom) | [testing-library.com/docs/ecosystem-jest-dom](https://testing-library.com/docs/ecosystem-jest-dom/) |
| user-event | [testing-library.com/docs/user-event/intro](https://testing-library.com/docs/user-event/intro/) |
| MSW | [mswjs.io/docs](https://mswjs.io/docs/) |
| ts-jest | [kulshekhar.github.io/ts-jest](https://kulshekhar.github.io/ts-jest/) |


---

[返回目录](../README.md) | [下一篇 →](./02-API集成测试.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
