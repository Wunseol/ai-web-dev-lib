# MSW模拟服务

> **API模拟工具，网络层拦截**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[MSW官网](https://mswjs.io/)

MSW (Mock Service Worker) 是一个API模拟工具，通过Service Worker在网络层拦截请求。

---

## 一、是什么

MSW是一个API模拟库，使用Service Worker拦截网络请求，无需修改应用代码即可模拟API响应。

### 核心特点

| 特点 | 说明 |
|------|------|
| 网络层拦截 | 在Service Worker层拦截请求 |
| 无侵入性 | 不需要修改应用代码 |
| 环境一致 | 开发和测试使用相同的模拟 |
| 标准API | 支持REST和GraphQL |

### 版本信息

| 版本 | 说明 |
|------|------|
| MSW 2.x | 最新版本，API优化 |
| MSW 1.x | 稳定版本 |

> ⚠️ **时效性提示**：MSW 2.x 相比1.x有重大API变更，建议新项目直接使用2.x。详见[MSW 2.0迁移指南](https://mswjs.io/docs/migrations/1.x-to-2.x)。

### 应用场景

| 场景 | 说明 |
|------|------|
| 开发环境 | 模拟后端API |
| 单元测试 | 隔离API依赖 |
| 集成测试 | 端到端测试 |
| 原型开发 | 快速原型验证 |
| 演示环境 | 离线演示 |

---

## 二、安装

### 2.1 基本安装

```bash
# 安装MSW
npm install msw --save-dev

# 或使用yarn
yarn add msw --dev

# 或使用pnpm
pnpm add msw --save-dev
```

### 2.2 初始化Service Worker

```bash
# 在public目录初始化
npx msw init ./public --save

# 或指定其他目录
npx msw init ./static --save
```

这会在指定目录创建 `mockServiceWorker.js` 文件。

---

## 三、Handler定义

### 3.1 REST API Handler

```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  // GET请求
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: 1, name: 'John' },
      { id: 2, name: 'Jane' },
    ]);
  }),

  // 带参数的GET请求
  http.get('/api/users/:id', ({ params }) => {
    const { id } = params;
    return HttpResponse.json({
      id: Number(id),
      name: 'John Doe',
    });
  }),

  // POST请求
  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json(
      { id: 3, ...body },
      { status: 201 }
    );
  }),

  // PUT请求
  http.put('/api/users/:id', async ({ params, request }) => {
    const body = await request.json();
    return HttpResponse.json({
      id: Number(params.id),
      ...body,
    });
  }),

  // DELETE请求
  http.delete('/api/users/:id', ({ params }) => {
    return new HttpResponse(null, { status: 204 });
  }),
];
```

### 3.2 请求信息获取

```typescript
http.get('/api/users', ({ request, params, cookies }) => {
  // 请求URL
  const url = new URL(request.url);
  const query = url.searchParams.get('query');

  // 请求头
  const authHeader = request.headers.get('Authorization');

  // 路径参数
  // 对于 /api/users/:id
  // params.id

  // Cookies
  const sessionId = cookies.get('sessionId');

  return HttpResponse.json({ query, authHeader });
});
```

### 3.3 响应选项

```typescript
// JSON响应
return HttpResponse.json({ data: 'value' });

// 带状态的响应
return HttpResponse.json(
  { error: 'Not found' },
  { status: 404 }
);

// 带头的响应
return HttpResponse.json(
  { data: 'value' },
  {
    status: 200,
    headers: {
      'X-Custom-Header': 'value',
    },
  }
);

// 文本响应
return new HttpResponse('Plain text', {
  headers: { 'Content-Type': 'text/plain' },
});

// 空响应
return new HttpResponse(null, { status: 204 });

// 延迟响应
return new Promise((resolve) => {
  setTimeout(() => {
    resolve(HttpResponse.json({ data: 'delayed' }));
  }, 1000);
});
```

### 3.4 GraphQL Handler

```typescript
import { graphql, HttpResponse } from 'msw';

export const handlers = [
  // Query
  graphql.query('GetUser', ({ variables }) => {
    const { id } = variables;
    return HttpResponse.json({
      data: {
        user: {
          id,
          name: 'John Doe',
        },
      },
    });
  }),

  // Mutation
  graphql.mutation('CreateUser', ({ variables }) => {
    const { name, email } = variables;
    return HttpResponse.json({
      data: {
        createUser: {
          id: 1,
          name,
          email,
        },
      },
    });
  }),
];
```

### 3.5 条件响应

```typescript
http.get('/api/users', ({ request }) => {
  const url = new URL(request.url);
  const role = url.searchParams.get('role');

  if (role === 'admin') {
    return HttpResponse.json([
      { id: 1, name: 'Admin User', role: 'admin' },
    ]);
  }

  return HttpResponse.json([
    { id: 2, name: 'Regular User', role: 'user' },
  ]);
});
```

### 3.6 错误模拟

```typescript
// 网络错误
http.get('/api/error', () => {
  return HttpResponse.error();
});

// 超时模拟
http.get('/api/timeout', () => {
  return new Promise(() => {
    // 永不resolve，模拟超时
  });
});

// 服务器错误
http.get('/api/server-error', () => {
  return HttpResponse.json(
    { message: 'Internal Server Error' },
    { status: 500 }
  );
});
```

---

## 四、浏览器集成

### 4.1 设置Worker

```typescript
// src/mocks/browser.ts
import { setupWorker } from 'msw/browser';
import { handlers } from './handlers';

export const worker = setupWorker(...handlers);
```

### 4.2 启动Worker

```typescript
// src/main.tsx (React示例)
async function enableMocking() {
  if (import.meta.env.DEV) {
    const { worker } = await import('./mocks/browser');
    return worker.start({
      onUnhandledRequest: 'bypass', // 或 'warn' | 'error'
    });
  }
}

enableMocking().then(() => {
  // 启动应用
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <App />
  );
});
```

### 4.3 Worker配置选项

```typescript
worker.start({
  // 未处理请求的行为
  onUnhandledRequest: 'bypass', // 'bypass' | 'warn' | 'error'

  // Service Worker脚本路径
  serviceWorker: {
    url: '/mockServiceWorker.js',
  },

  // 等待请求超时时间
  waitUntilReady: true,

  // 日志输出
  quiet: false,
});
```

### 4.4 运行时控制

```typescript
import { worker } from './mocks/browser';

// 启动
await worker.start();

// 停止
await worker.stop();

// 重置handlers
worker.resetHandlers();

// 使用特定handlers
worker.use(
  http.get('/api/users', () => {
    return HttpResponse.json([{ id: 1, name: 'Override' }]);
  })
);

// 恢复原始handlers
worker.restoreHandlers();
```

---

## 五、Node.js集成

### 5.1 设置Server

```typescript
// src/mocks/node.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

### 5.2 测试环境配置

```typescript
// src/setupTests.ts
import { server } from './mocks/node';

beforeAll(() => {
  server.listen({
    onUnhandledRequest: 'error',
  });
});

afterEach(() => {
  server.resetHandlers();
});

afterAll(() => {
  server.close();
});
```

### 5.3 Vitest配置

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    setupFiles: ['./src/setupTests.ts'],
  },
});
```

### 5.4 Jest配置

```javascript
// jest.config.js
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts'],
  testEnvironment: 'jsdom',
};
```

### 5.5 运行时控制

```typescript
import { server } from './mocks/node';
import { http, HttpResponse } from 'msw';

describe('API测试', () => {
  afterEach(() => {
    server.resetHandlers();
  });

  test('自定义响应', async () => {
    // 临时覆盖handler
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json([{ id: 1, name: 'Test User' }]);
      })
    );

    const users = await fetchUsers();
    expect(users).toEqual([{ id: 1, name: 'Test User' }]);
  });

  test('错误响应', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json(
          { message: 'Server Error' },
          { status: 500 }
        );
      })
    );

    await expect(fetchUsers()).rejects.toThrow('Server Error');
  });
});
```

---

## 六、测试集成

### 6.1 与Testing Library配合

```typescript
// src/components/UserList.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { server } from '../mocks/node';
import { http, HttpResponse } from 'msw';
import { UserList } from './UserList';

describe('UserList', () => {
  beforeAll(() => server.listen());
  afterEach(() => server.resetHandlers());
  afterAll(() => server.close());

  test('显示用户列表', async () => {
    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText('John')).toBeInTheDocument();
    });

    expect(screen.getByText('Jane')).toBeInTheDocument();
  });

  test('处理加载状态', async () => {
    // 模拟延迟
    server.use(
      http.get('/api/users', async () => {
        await new Promise((resolve) => setTimeout(resolve, 500));
        return HttpResponse.json([]);
      })
    );

    render(<UserList />);

    expect(screen.getByText('加载中...')).toBeInTheDocument();
  });

  test('处理错误', async () => {
    server.use(
      http.get('/api/users', () => {
        return HttpResponse.json(
          { message: 'Network Error' },
          { status: 500 }
        );
      })
    );

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText('加载失败')).toBeInTheDocument();
    });
  });
});
```

### 6.2 测试异步操作

```typescript
test('创建用户', async () => {
  const user = userEvent.setup();

  server.use(
    http.post('/api/users', async ({ request }) => {
      const body = await request.json();
      return HttpResponse.json(
        { id: 1, ...body },
        { status: 201 }
      );
    })
  );

  render(<CreateUserForm />);

  await user.type(screen.getByLabelText('姓名'), 'New User');
  await user.type(screen.getByLabelText('邮箱'), 'new@example.com');
  await user.click(screen.getByRole('button', { name: /创建/i }));

  await waitFor(() => {
    expect(screen.getByText('创建成功')).toBeInTheDocument();
  });
});
```

### 6.3 测试分页

```typescript
test('分页加载', async () => {
  const user = userEvent.setup();

  server.use(
    http.get('/api/users', ({ request }) => {
      const url = new URL(request.url);
      const page = url.searchParams.get('page') || '1';

      const users = page === '1'
        ? [{ id: 1, name: 'User 1' }]
        : [{ id: 2, name: 'User 2' }];

      return HttpResponse.json({
        data: users,
        page: Number(page),
        totalPages: 2,
      });
    })
  );

  render(<UserList />);

  await waitFor(() => {
    expect(screen.getByText('User 1')).toBeInTheDocument();
  });

  await user.click(screen.getByRole('button', { name: /下一页/i }));

  await waitFor(() => {
    expect(screen.getByText('User 2')).toBeInTheDocument();
  });
});
```

---

## 七、高级功能

### 7.1 请求录制

```typescript
// 从真实API录制响应
import { http, HttpResponse, delay } from 'msw';

http.get('/api/users', async () => {
  // 添加网络延迟模拟真实环境
  await delay(200);

  return HttpResponse.json([
    { id: 1, name: 'John' },
  ]);
});
```

### 7.2 状态管理

```typescript
// 模拟有状态的API
let users = [
  { id: 1, name: 'John' },
  { id: 2, name: 'Jane' },
];

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json(users);
  }),

  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    const newUser = { id: users.length + 1, ...body };
    users.push(newUser);
    return HttpResponse.json(newUser, { status: 201 });
  }),

  http.delete('/api/users/:id', ({ params }) => {
    users = users.filter((u) => u.id !== Number(params.id));
    return new HttpResponse(null, { status: 204 });
  }),
];
```

### 7.3 环境变量控制

```typescript
// 仅在开发环境启用MSW
async function enableMocking() {
  if (import.meta.env.PROD) {
    return;
  }

  if (import.meta.env.VITE_ENABLE_MOCKING === 'true') {
    const { worker } = await import('./mocks/browser');
    return worker.start();
  }
}
```

### 7.4 自定义请求匹配

```typescript
import { http, HttpResponse, bypass } from 'msw';

// 条件匹配
http.get('/api/users', async ({ request }) => {
  const authHeader = request.headers.get('Authorization');

  if (!authHeader) {
    return HttpResponse.json(
      { message: 'Unauthorized' },
      { status: 401 }
    );
  }

  return HttpResponse.json([{ id: 1, name: 'John' }]);
});

// 代理到真实服务器
http.get('/api/external/*', async ({ request }) => {
  const realResponse = await fetch(bypass(request));
  return realResponse;
});
```

### 7.5 Cookie处理

```typescript
http.post('/api/login', () => {
  return new HttpResponse(null, {
    status: 200,
    headers: {
      'Set-Cookie': 'session=abc123; Path=/; HttpOnly',
    },
  });
});

http.get('/api/profile', ({ cookies }) => {
  const session = cookies.session;

  if (!session) {
    return HttpResponse.json(
      { message: 'Unauthorized' },
      { status: 401 }
    );
  }

  return HttpResponse.json({ name: 'John' });
});
```

---

## 八、最佳实践

### 8.1 目录结构

```
src/
├── mocks/
│   ├── handlers/
│   │   ├── user.ts
│   │   ├── product.ts
│   │   └── index.ts
│   ├── browser.ts
│   └── node.ts
└── main.tsx
```

### 8.2 模块化Handlers

```typescript
// src/mocks/handlers/user.ts
import { http, HttpResponse } from 'msw';

export const userHandlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([]);
  }),
  http.get('/api/users/:id', () => {
    return HttpResponse.json({});
  }),
];

// src/mocks/handlers/index.ts
import { userHandlers } from './user';
import { productHandlers } from './product';

export const handlers = [
  ...userHandlers,
  ...productHandlers,
];
```

### 8.3 数据工厂

```typescript
// src/mocks/factories/user.ts
import { faker } from '@faker-js/faker';

export function createUser(overrides = {}) {
  return {
    id: faker.number.int({ min: 1, max: 1000 }),
    name: faker.person.fullName(),
    email: faker.internet.email(),
    ...overrides,
  };
}

export function createUserList(count = 10) {
  return Array.from({ length: count }, () => createUser());
}

// 使用
http.get('/api/users', () => {
  return HttpResponse.json(createUserList(5));
});
```

### 8.4 响应延迟

```typescript
import { http, HttpResponse, delay } from 'msw';

// 随机延迟
http.get('/api/users', async () => {
  await delay(100, 500); // 100-500ms随机延迟
  return HttpResponse.json([]);
});

// 固定延迟
http.get('/api/slow', async () => {
  await delay(2000); // 2秒延迟
  return HttpResponse.json([]);
});
```

---

## 九、学习路径

```
MSW基础 → Handler编写 → 浏览器集成 → 测试集成
```

### 9.1 MSW基础（1周）

**学习内容**：
- Service Worker原理
- 安装与初始化
- 基本概念

**实践项目**：初始化MSW项目

### 9.2 Handler编写（1周）

**学习内容**：
- REST API Handler
- GraphQL Handler
- 响应定制

**实践项目**：编写API模拟

### 9.3 浏览器集成（1周）

**学习内容**：
- Worker配置
- 开发环境集成
- 运行时控制

**实践项目**：集成到React项目

### 9.4 测试集成（1周）

**学习内容**：
- Server配置
- Testing Library配合
- 测试最佳实践

**实践项目**：编写API测试

---

## 十、学习资源

- [MSW官网](https://mswjs.io/)
- [MSW文档](https://mswjs.io/docs/)
- [MSW 2.0迁移指南](https://mswjs.io/docs/migrations/1.x-to-2.x)
- [MSW示例](https://github.com/mswjs/examples)
- [Testing Library集成](https://testing-library.com/docs/react-testing-library/example-intro/)


---

*文档更新时间：2026-04-29*
*维护者：技术团队*


---

[← 上一篇](./02-Storybook组件开发.md) | [返回目录](../README.md) | [下一篇 →](./04-Postman.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
