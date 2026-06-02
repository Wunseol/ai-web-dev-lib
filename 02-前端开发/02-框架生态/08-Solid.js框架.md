# Solid.js框架

> **Solid.js框架**：细粒度响应式UI框架，Signals范式先行者，无虚拟DOM极致性能

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Solid.js](https://www.solidjs.com/)

---

## 一、Solid.js是什么

### 1.1 定义
Solid.js 是一个用于构建用户界面的 JavaScript 框架，以细粒度响应式（Fine-grained Reactivity）和真实 DOM 操作为核心设计理念。它使用 JSX 语法但不引入虚拟 DOM，通过编译时优化实现极致的运行时性能。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Signals 响应式 | 基于信号的原语级响应式系统，自动追踪依赖、精确更新 |
| 无虚拟 DOM | 编译时确定依赖关系，直接操作真实 DOM，零运行时开销 |
| JSX 语法 | 与 React 相似的 JSX 开发体验，降低学习成本 |
| 细粒度更新 | 仅更新变化的最小 DOM 节点，不触发组件级重渲染 |
| 极小体积 | 核心运行时约 7KB gzipped，对包体积友好 |
| 服务端渲染 | 内置 SSR 支持，支持流式渲染与同构应用 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 高性能 Web 应用 | 对渲染性能有极致要求的交互密集型应用 |
| 实时数据面板 | 频繁数据更新的仪表盘、监控系统 |
| 嵌入式组件 | 需要极小体积的嵌入式微前端组件 |
| 游戏界面 | 游戏内 UI 层，要求低延迟高帧率 |
| 从 React 迁移 | JSX 语法相似，迁移成本较低 |

---

## 二、核心概念

### 2.1 Signals（信号）
Signals 是 Solid 响应式系统的基础原语，类似于可观察的值容器。当信号值变化时，所有依赖该信号的副作用自动执行。

```javascript
import { createSignal } from 'solid-js';

const [count, setCount] = createSignal(0);
console.log(count());
setCount(count() + 1);
```

### 2.2 Effects（副作用）
Effects 用于响应信号变化执行副作用操作，自动追踪内部读取的所有信号依赖。

```javascript
import { createEffect } from 'solid-js';

createEffect(() => {
  console.log('当前计数:', count());
});
```

### 2.3 Memos（记忆派生）
Memos 创建缓存派生值，仅在依赖变化时重新计算，避免不必要的重复运算。

```javascript
import { createMemo } from 'solid-js';

const double = createMemo(() => count() * 2);
```

### 2.4 组件
Solid 组件是返回 DOM 节点的函数，只执行一次（不会重渲染），响应式通过 Signals 驱动。

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);
  return (
    <button onClick={() => setCount(c => c + 1)}>
      点击次数: {count()}
    </button>
  );
}
```

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| Solid.js | Signals、无虚拟DOM、细粒度更新 | 高性能应用、实时交互 |
| React | 虚拟DOM、Hooks、组件重渲染 | 大型应用、生态丰富场景 |
| Vue | 响应式代理、虚拟DOM、模板语法 | 渐进式应用、快速开发 |
| Svelte | 编译时框架、无运行时 | 轻量应用、静态站点 |
| Angular | 完整框架、Zone.js、依赖注入 | 企业级应用、大型团队 |

---

## 四、快速上手

### 4.1 安装
```bash
npx degit solidjs/templates/js my-solid-app
cd my-solid-app
npm install
npm run dev
```

### 4.2 基础使用
```jsx
import { render } from 'solid-js/web';
import { createSignal, createEffect, createMemo, For } from 'solid-js';

function TodoApp() {
  const [todos, setTodos] = createSignal([]);
  const [input, setInput] = createSignal('');

  const addTodo = () => {
    const text = input().trim();
    if (!text) return;
    setTodos(prev => [...prev, { id: Date.now(), text, done: false }]);
    setInput('');
  };

  const toggle = (id) => {
    setTodos(prev => prev.map(t =>
      t.id === id ? { ...t, done: !t.done } : t
    ));
  };

  const remaining = createMemo(() =>
    todos().filter(t => !t.done).length
  );

  createEffect(() => {
    document.title = `待办: ${remaining()} 项`;
  });

  return (
    <div>
      <h1>待办事项 ({remaining()} 项未完成)</h1>
      <input
        value={input()}
        onInput={(e) => setInput(e.currentTarget.value)}
        onKeyDown={(e) => e.key === 'Enter' && addTodo()}
      />
      <button onClick={addTodo}>添加</button>
      <For each={todos()}>
        {(todo) => (
          <div style={{ opacity: todo.done ? 0.5 : 1 }}>
            <input type="checkbox" checked={todo.done} onChange={() => toggle(todo.id)} />
            <span>{todo.text}</span>
          </div>
        )}
      </For>
    </div>
  );
}

render(() => <TodoApp />, document.getElementById('app'));
```

---

## 五、路由与状态管理

### 5.1 Solid Router
```jsx
import { Router, Route } from '@solidjs/router';

const App = () => (
  <Router>
    <Route path="/" component={Home} />
    <Route path="/about" component={About} />
    <Route path="/users/:id" component={UserDetail} />
  </Router>
);
```

### 5.2 状态管理
Solid 推荐使用 Signals 自身进行状态管理，无需额外状态库。复杂场景可使用 `@solidjs/store`：

```javascript
import { createStore } from 'solid-js/store';

const [state, setState] = createStore({
  user: { name: '张三', age: 25 },
  settings: { theme: 'dark' }
});

setState('user', 'name', '李四');
```

---

## 六、最佳实践

1. **Signals 驱动**：将状态放在 Signals 中而非组件变量，确保响应式追踪生效
2. **避免解构 Signals**：使用 `count()` 而非解构取值，保持响应式连接
3. **合理使用 Memos**：对昂贵计算使用 `createMemo` 缓存，简单派生直接内联
4. **控制流组件**：使用 `<Show>`、`<For>`、`<Switch>` 替代三元表达式和 map
5. **组件只执行一次**：不要期望组件函数体重新执行，所有动态内容通过 Signals 驱动

---

## 七、学习资源

- [Solid.js 官方文档](https://www.solidjs.com/docs/latest)
- [Solid.js 教程](https://www.solidjs.com/tutorial)
- [Solid Playground](https://playground.solidjs.com/)
- [Solid.js GitHub](https://github.com/solidjs/solid)
- [Fine-grained Reactivity 深度解析](https://dev.to/ryansolid/a-hands-on-introduction-to-fine-grained-reactivity-3ndf)

---

[← 上一篇](07-Astro框架.md) | [下一篇 →](09-HTMX超媒体框架.md) | [返回目录](../README.md)
