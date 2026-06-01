# React Router与状态管理学习文档

> **React Router与状态管理**：React路由管理与Zustand状态管理方案

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **维护者**：技术团队

---

## 第一部分：React Router

## 一、技术概述

### 1.1 什么是React Router

React Router是React官方推荐的路由库，用于在React应用中实现页面导航和路由管理。

### 1.2 版本信息

> ⚠️ **时效性标注**：React Router 7.x，与Remix框架合并，API有重大变化。

---

## 二、安装

```bash
npm install react-router
```

---

## 三、基本使用

### 3.1 路由配置

```tsx
import { BrowserRouter, Routes, Route } from 'react-router'
import Home from './pages/Home'
import About from './pages/About'
import User from './pages/User'
import NotFound from './pages/NotFound'

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<User />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  )
}
```

### 3.2 导航组件

```tsx
import { Link, NavLink } from 'react-router'

function Navbar() {
  return (
    <nav>
      <Link to="/">首页</Link>
      <Link to="/about">关于</Link>
      <NavLink to="/" end>首页</NavLink>
      <NavLink to="/about" className={({ isActive }) => isActive ? 'active' : ''}>关于</NavLink>
    </nav>
  )
}
```

### 3.3 路由参数

```tsx
import { useParams } from 'react-router'

function User() {
  const { id } = useParams()
  return <div>用户ID: {id}</div>
}
```

### 3.4 编程式导航

```tsx
import { useNavigate } from 'react-router'

function LoginButton() {
  const navigate = useNavigate()
  
  const handleLogin = () => {
    navigate('/dashboard')
    navigate(-1)
    navigate('/dashboard', { replace: true })
  }
  
  return <button onClick={handleLogin}>登录</button>
}
```

### 3.5 嵌套路由

```tsx
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="about" element={<About />} />
          <Route path="users" element={<Users />}>
            <Route path=":id" element={<UserDetail />} />
          </Route>
        </Route>
      </Routes>
    </BrowserRouter>
  )
}

function Layout() {
  return (
    <div>
      <nav>导航栏</nav>
      <Outlet />
    </div>
  )
}
```

### 3.6 获取位置信息

```tsx
import { useLocation, useSearchParams } from 'react-router'

function SearchPage() {
  const location = useLocation()
  const [searchParams, setSearchParams] = useSearchParams()
  
  const query = searchParams.get('q')
  const page = searchParams.get('page') || '1'
  
  return <div>搜索: {query}, 页码: {page}</div>
}
```

---

## 第二部分：Zustand状态管理

## 四、技术概述

### 4.1 什么是Zustand

Zustand是React轻量级状态管理库，API简洁，无需Provider包裹，性能优秀。

### 4.2 与Redux对比

| 特性 | Zustand | Redux |
|------|---------|-------|
| 代码量 | 极少 | 较多 |
| Provider | 不需要 | 需要 |
| Boilerplate | 极少 | 较多 |
| 学习曲线 | 平缓 | 陡峭 |
| 性能 | 优秀 | 良好 |
| 中间件 | 内置 | 丰富 |

### 4.3 版本信息

> ⚠️ **时效性标注**：Zustand 5.x，API稳定。

---

## 五、安装

```bash
npm install zustand
```

---

## 六、基本使用

### 6.1 创建Store

```typescript
import { create } from 'zustand'

interface CounterState {
  count: number
  increment: () => void
  decrement: () => void
  reset: () => void
}

const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}))
```

### 6.2 在组件中使用

```tsx
function Counter() {
  const { count, increment, decrement, reset } = useCounterStore()
  
  return (
    <div>
      <p>计数: {count}</p>
      <button onClick={increment}>+1</button>
      <button onClick={decrement}>-1</button>
      <button onClick={reset}>重置</button>
    </div>
  )
}
```

### 6.3 选择器优化

```tsx
function CounterDisplay() {
  const count = useCounterStore((state) => state.count)
  return <p>计数: {count}</p>
}
```

### 6.4 异步操作

```typescript
interface TodoState {
  todos: Todo[]
  loading: boolean
  fetchTodos: () => Promise<void>
}

const useTodoStore = create<TodoState>((set) => ({
  todos: [],
  loading: false,
  fetchTodos: async () => {
    set({ loading: true })
    const res = await fetch('/api/todos')
    const todos = await res.json()
    set({ todos, loading: false })
  },
}))
```

### 6.5 Persist中间件

```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

const useUserStore = create(
  persist<UserState>(
    (set) => ({
      user: null,
      setUser: (user) => set({ user }),
      logout: () => set({ user: null }),
    }),
    {
      name: 'user-storage',
    }
  )
)
```

### 6.6 Immer中间件

```typescript
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

const useCartStore = create(
  immer<CartState>((set) => ({
    items: [],
    addItem: (item) =>
      set((state) => {
        state.items.push(item)
      }),
    removeItem: (id) =>
      set((state) => {
        const index = state.items.findIndex((i) => i.id === id)
        if (index > -1) state.items.splice(index, 1)
      }),
  }))
)
```

---

## 七、学习路径

```
1. React Router基本路由 → 2. 路由参数和导航 → 3. 嵌套路由
→ 4. Zustand创建Store → 5. 异步操作和中间件 → 6. 实战项目
```

---

## 八、学习资源

| 资源 | 链接 |
|------|------|
| React Router官网 | https://reactrouter.com/ |
| Zustand GitHub | https://github.com/pmndrs/zustand |
| Zustand文档 | https://zustand-demo.pmnd.rs/ |

---

## 相关文档

> 🔗 **跨方向参考**：React在AI应用中的使用请参考 [06-AI应用开发技术栈清单](../../06-AI应用开发/00-技术栈清单.md)

---

*文档更新时间：2026-04-29*
*维护者：技术团队*

[← 上一篇](01-React框架.md) | [返回目录](../README.md) | [下一篇 →](03-Next.js框架.md)