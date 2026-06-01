# Svelte框架

> **Svelte框架**：编译时前端框架与高效响应式开发

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Svelte官网](https://svelte.dev/) | [SvelteKit官网](https://kit.svelte.dev/)
> **Svelte版本**：5.34 (2026年4月)

Svelte是一个编译时框架，无虚拟DOM，通过编译将组件转换为高效的命令式代码，Svelte 5引入了全新的Runes响应式系统。

---

## 一、是什么

Svelte是一个前端框架，与传统框架不同，它在构建时编译组件，生成原生JavaScript代码，无需运行时框架开销。

### 核心特点

| 特点 | 说明 |
|------|------|
| 编译时框架 | 构建时编译，无运行时开销 |
| 无虚拟DOM | 直接操作真实DOM，性能更高 |
| Runes响应式 | Svelte 5全新的响应式系统 |
| 简洁语法 | 更少的样板代码 |
| 小包体积 | 编译后代码体积小 |

### 应用场景

| 场景 | 说明 |
|------|------|
| 单页应用 | SPA应用开发 |
| 静态网站 | 配合SvelteKit SSG |
| 嵌入式组件 | 轻量级组件开发 |
| 渐进式增强 | 在现有项目中集成 |
| 全栈应用 | SvelteKit全栈开发 |

### 版本更新

> ⚠️ **注意**：以下版本信息可能随时间变化，请以[官方文档](https://svelte.dev/docs)为准。

| 版本 | 发布时间 | 重要更新 |
|------|----------|----------|
| Svelte 5.34 | 2026年4月 | Runes响应式系统稳定版 |
| Svelte 5.0 | 2024年10月 | 全新Runes响应式系统 |
| Svelte 4.0 | 2023年6月 | 性能优化、TypeScript改进 |

**Svelte 5 Runes响应式系统**：
- **$state**：响应式状态声明
- **$derived**：派生状态
- **$effect**：副作用处理
- **$props**：组件属性
- **$bindable**：双向绑定

---

## 二、安装方法

### 2.1 创建Svelte项目

**方式一：使用SvelteKit（推荐）**

```bash
# 创建新项目
npm create svelte@latest my-app

# 进入项目目录
cd my-app

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

**方式二：使用Vite**

```bash
# 创建Svelte项目
npm create vite@latest my-app -- --template svelte

# 或使用TypeScript模板
npm create vite@latest my-app -- --template svelte-ts

cd my-app
npm install
npm run dev
```

### 2.2 项目结构

```
my-app/
├── src/
│   ├── lib/              # 组件库
│   │   └── components/
│   ├── routes/           # 路由页面（SvelteKit）
│   │   ├── +page.svelte
│   │   └── +layout.svelte
│   ├── app.html          # HTML模板
│   └── app.css           # 全局样式
├── static/               # 静态资源
├── svelte.config.js      # Svelte配置
├── vite.config.ts        # Vite配置
└── package.json
```

### 2.3 开发命令

```bash
# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview

# 类型检查
npm run check
```

---

## 三、基本使用

### 3.1 组件编写

Svelte组件使用`.svelte`文件，包含`<script>`、`<style>`和模板三部分。

```svelte
<script>
  let count = $state(0);

  function increment() {
    count += 1;
  }
</script>

<style>
  .counter {
    padding: 1rem;
    border: 1px solid #ccc;
    border-radius: 8px;
  }
  
  button {
    padding: 0.5rem 1rem;
    background: #4f46e5;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
</style>

<div class="counter">
  <h2>计数器: {count}</h2>
  <button onclick={increment}>+1</button>
</div>
```

### 3.2 Runes响应式系统

> **说明**：Svelte 5引入Runes作为新的响应式原语。

#### $state - 响应式状态

```svelte
<script>
  let count = $state(0);
  let name = $state('Svelte');
  
  let user = $state({
    name: 'John',
    age: 25
  });
</script>

<p>Count: {count}</p>
<p>Name: {name}</p>
<p>User: {user.name}, {user.age}</p>
```

#### $derived - 派生状态

```svelte
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);
  
  let items = $state([1, 2, 3, 4, 5]);
  let total = $derived(items.reduce((a, b) => a + b, 0));
</script>

<p>Count: {count}</p>
<p>Doubled: {doubled}</p>
<p>Total: {total}</p>
```

#### $effect - 副作用

```svelte
<script>
  let count = $state(0);
  
  $effect(() => {
    console.log(`Count changed to: ${count}`);
    document.title = `Count: ${count}`;
    
    return () => {
      console.log('Cleanup');
    };
  });
  
  $effect.pre(() => {
    console.log('Before DOM update');
  });
</script>
```

#### $props - 组件属性

```svelte
<script>
  let { title, count = 0, onIncrement } = $props();
</script>

<div>
  <h2>{title}</h2>
  <p>Count: {count}</p>
  <button onclick={onIncrement}>Increment</button>
</div>
```

### 3.3 事件处理

```svelte
<script>
  let count = $state(0);
  
  function handleClick(event) {
    console.log('Button clicked', event);
    count += 1;
  }
  
  function handleInput(event) {
    console.log('Input value:', event.target.value);
  }
</script>

<button onclick={handleClick}>
  Clicked {count} times
</button>

<input oninput={handleInput} placeholder="Type something..." />

<button onclick={() => count += 1}>
  Inline handler
</button>
```

**事件修饰符**：

```svelte
<form onsubmit|preventDefault={handleSubmit}>
  <button type="submit">Submit</button>
</form>

<button onclick|once={handleClick}>
  Only fires once
</button>

<button onclick|stopPropagation={handleClick}>
  Stop propagation
</button>

<div onclick|capture={handleCapture}>
  Capture phase
</div>
```

### 3.4 条件渲染

```svelte
<script>
  let isLoggedIn = $state(false);
  let user = $state(null);
</script>

{#if isLoggedIn}
  <p>Welcome back!</p>
{:else if user}
  <p>Hello, {user.name}</p>
{:else}
  <p>Please log in</p>
{/if}

{#if count > 10}
  <p>Count is greater than 10</p>
{/if}
```

### 3.5 列表渲染

```svelte
<script>
  let items = $state([
    { id: 1, name: 'Apple', price: 1.5 },
    { id: 2, name: 'Banana', price: 0.8 },
    { id: 3, name: 'Orange', price: 1.2 }
  ]);
</script>

<ul>
  {#each items as item (item.id)}
    <li>
      {item.name}: ${item.price}
    </li>
  {/each}
</ul>

{#each items as item, index (item.id)}
  <p>{index + 1}. {item.name}</p>
{/each}
```

### 3.6 双向绑定

```svelte
<script>
  let name = $state('');
  let email = $state('');
  let checked = $state(false);
  let items = $state(['Apple', 'Banana']);
</script>

<input bind:value={name} placeholder="Name" />
<input bind:value={email} type="email" placeholder="Email" />
<input type="checkbox" bind:checked={checked} />

<p>Name: {name}</p>
<p>Email: {email}</p>
<p>Checked: {checked}</p>

<select bind:value={selected}>
  <option value="a">A</option>
  <option value="b">B</option>
</select>
```

### 3.7 组件通信

**父传子（Props）**：

```svelte
<script>
  let { title, items = [] } = $props();
</script>

<h2>{title}</h2>
<ul>
  {#each items as item}
    <li>{item}</li>
  {/each}
</ul>
```

**子传父（事件）**：

```svelte
<script>
  import { createEventDispatcher } from 'svelte';
  
  const dispatch = createEventDispatcher();
  
  function handleClick() {
    dispatch('message', { text: 'Hello from child' });
  }
</script>

<button onclick={handleClick}>Send Message</button>
```

**父组件**：

```svelte
<script>
  import Child from './Child.svelte';
  
  function handleMessage(event) {
    console.log('Received:', event.detail);
  }
</script>

<Child onmessage={handleMessage} />
```

**双向绑定（$bindable）**：

```svelte
<script>
  let { value = $bindable(''), onChange } = $props();
</script>

<input bind:value oninput={onChange} />
```

---

## 四、SvelteKit使用

### 4.1 文件路由

SvelteKit使用文件系统路由，`routes`目录下的文件自动映射为路由。

```
routes/
├── +page.svelte          # / 路由页面
├── +page.ts              # / 路由数据加载
├── +layout.svelte        # 布局组件
├── +layout.ts            # 布局数据
├── +error.svelte         # 错误页面
├── about/
│   └── +page.svelte      # /about 路由
├── blog/
│   ├── +page.svelte      # /blog 路由
│   └── [slug]/
│       └── +page.svelte  # /blog/:slug 动态路由
└── api/
    └── users/
        └── +server.ts    # API端点
```

### 4.2 页面组件

```svelte
<script>
  let { data } = $props();
</script>

<h1>{data.title}</h1>
<p>{data.content}</p>
```

### 4.3 数据加载

**+page.ts（页面数据）**：

```ts
import type { PageLoad } from './$types';

export const load: PageLoad = async ({ params, fetch }) => {
  const response = await fetch(`/api/posts/${params.slug}`);
  const post = await response.json();
  
  return {
    post
  };
};
```

**+layout.ts（布局数据）**：

```ts
import type { LayoutLoad } from './$types';

export const load: LayoutLoad = async () => {
  return {
    siteName: 'My Blog'
  };
};
```

### 4.4 服务端渲染

**+page.server.ts**：

```ts
import type { PageServerLoad } from './$types';
import { error } from '@sveltejs/kit';

export const load: PageServerLoad = async ({ params, cookies }) => {
  const token = cookies.get('token');
  
  if (!token) {
    throw error(401, 'Unauthorized');
  }
  
  const user = await getUser(token);
  
  return {
    user
  };
};

export const actions = {
  default: async ({ request, cookies }) => {
    const formData = await request.formData();
    const email = formData.get('email');
    const password = formData.get('password');
    
    const user = await login(email, password);
    cookies.set('token', user.token, { path: '/' });
    
    return { success: true };
  }
};
```

### 4.5 API路由

**+server.ts**：

```ts
import { json } from '@sveltejs/kit';
import type { RequestHandler } from './$types';

export const GET: RequestHandler = async ({ url }) => {
  const query = url.searchParams.get('q');
  
  const results = await search(query);
  
  return json(results);
};

export const POST: RequestHandler = async ({ request }) => {
  const body = await request.json();
  
  const result = await createItem(body);
  
  return json(result, { status: 201 });
};
```

### 4.6 部署

**静态站点生成**：

```ts
import adapter from '@sveltejs/adapter-static';
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

const config = {
  preprocess: vitePreprocess(),
  kit: {
    adapter: adapter({
      pages: 'build',
      assets: 'build',
      fallback: 'index.html'
    })
  }
};

export default config;
```

**Node.js服务器**：

```ts
import adapter from '@sveltejs/adapter-node';

const config = {
  kit: {
    adapter: adapter({
      out: 'build'
    })
  }
};

export default config;
```

**Vercel部署**：

```ts
import adapter from '@sveltejs/adapter-vercel';

const config = {
  kit: {
    adapter: adapter()
  }
};

export default config;
```

---

## 五、高级特性

### 5.1 Store（状态管理）

```svelte
<script>
  import { writable, derived, get } from 'svelte/store';
  
  const count = writable(0);
  const name = writable('Svelte');
  
  const doubled = derived(count, $count => $count * 2);
  
  count.subscribe(value => {
    console.log('Count:', value);
  });
  
  function increment() {
    count.update(n => n + 1);
  }
  
  function reset() {
    count.set(0);
  }
</script>

<p>Count: {$count}</p>
<p>Doubled: {$doubled}</p>

<button onclick={increment}>+1</button>
<button onclick={reset}>Reset</button>
```

### 5.2 动画

```svelte
<script>
  import { flip } from 'svelte/animate';
  import { quintOut } from 'svelte/easing';
  
  let items = $state([1, 2, 3, 4, 5]);
  
  function shuffle() {
    items = items.sort(() => Math.random() - 0.5);
  }
</script>

<button onclick={shuffle}>Shuffle</button>

{#each items as item (item)}
  <div animate:flip={{ duration: 300, easing: quintOut }}>
    {item}
  </div>
{/each}
```

### 5.3 过渡效果

```svelte
<script>
  import { fade, slide, fly } from 'svelte/transition';
  
  let visible = $state(true);
</script>

<button onclick={() => visible = !visible}>
  Toggle
</button>

{#if visible}
  <div transition:fade={{ duration: 300 }}>
    Fading in and out
  </div>
  
  <div transition:slide>
    Sliding in and out
  </div>
  
  <div transition:fly={{ y: 50, duration: 300 }}>
    Flying in and out
  </div>
{/if}
```

### 5.4 插槽

```svelte
<script>
  let { title } = $props();
</script>

<div class="card">
  <h2>{title}</h2>
  <div class="content">
    <slot />
  </div>
  <div class="footer">
    <slot name="footer" />
  </div>
</div>
```

**使用插槽**：

```svelte
<Card title="My Card">
  <p>This is the main content</p>
  
  <svelte:fragment slot="footer">
    <button>Save</button>
  </svelte:fragment>
</Card>
```

---

## 六、学习路径

```
Svelte基础 → Runes响应式 → 组件通信 → SvelteKit路由 → 数据加载 → 部署
```

### 6.1 Svelte基础

**学习内容**：
- 组件结构
- 模板语法
- 样式处理

**实践项目**：创建计数器和待办列表

### 6.2 Runes响应式

**学习内容**：
- $state状态管理
- $derived派生状态
- $effect副作用

**实践项目**：实现响应式表单

### 6.3 组件通信

**学习内容**：
- Props传递
- 事件派发
- 双向绑定

**实践项目**：实现组件间通信

### 6.4 SvelteKit

**学习内容**：
- 文件路由
- 数据加载
- API路由

**实践项目**：构建博客应用

---

## 七、常见问题

### 7.1 Svelte 4 vs Svelte 5

| 特性 | Svelte 4 | Svelte 5 |
|------|----------|----------|
| 响应式 | 赋值语句 | Runes |
| Props | export let | $props() |
| 状态 | let变量 | $state() |
| 副作用 | reactive statements | $effect() |
| 学习曲线 | 较平缓 | 需要适应 |

### 7.2 何时使用SvelteKit

| 场景 | 推荐 |
|------|------|
| 静态网站 | SvelteKit SSG |
| SPA应用 | SvelteKit SPA模式 |
| SSR应用 | SvelteKit SSR |
| 嵌入式组件 | 纯Svelte |

---

## 八、学习资源

- [Svelte官网](https://svelte.dev/)
- [SvelteKit官网](https://kit.svelte.dev/)
- [Svelte教程](https://svelte.dev/tutorial)
- [Svelte REPL](https://svelte.dev/repl)
- [Svelte GitHub](https://github.com/sveltejs/svelte)

---

[← 上一篇](05-Nuxt.js框架.md) | [返回目录](../README.md) | [下一篇 →](07-Astro框架.md)
