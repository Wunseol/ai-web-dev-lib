# Vue框架

> **Vue框架**：渐进式JavaScript前端框架

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[Vue官网](https://cn.vuejs.org/)

Vue是渐进式JavaScript框架，易于上手，生态完善，是国内最流行的前端框架之一。

---

## 一、是什么

Vue是一个用于构建用户界面的渐进式框架，采用自底向上的增量开发设计。

### 应用场景

| 场景 | 说明 |
|------|------|
| 单页应用 | SPA应用开发 |
| 企业级应用 | 后台管理系统 |
| 移动端应用 | uni-app |
| 静态网站 | Nuxt.js |
| 组件库 | UI组件开发 |

---

## 二、环境搭建与项目创建

> ⚠️ **版本说明**：以下内容基于 Vue 3.5.x（2026年3月最新版本），部分API可能随版本更新而变化。

### 2.1 环境要求

| 工具 | 版本要求 | 说明 |
|------|----------|------|
| Node.js | >= 18.0 | 推荐使用 LTS 版本 |
| npm/pnpm/yarn | 最新版 | 包管理器 |
| VS Code | 最新版 | 推荐IDE |

### 2.2 使用 Vite 创建项目（推荐）

> ⚠️ **重要提示**：Vue CLI 已不再推荐使用，新项目请使用 Vite。

**创建命令**：

```bash
# 使用 npm
npm create vue@latest

# 使用 pnpm（推荐）
pnpm create vue@latest

# 使用 yarn
yarn create vue@latest
```

**交互式配置选项**：

```
✔ Project name: … my-vue-app
✔ Add TypeScript? … No / Yes
✔ Add JSX Support? … No / Yes
✔ Add Vue Router for Single Page Application development? … No / Yes
✔ Add Pinia for state management? … No / Yes
✔ Add Vitest for Unit Testing? … No / Yes
✔ Add an End-to-End Testing Solution? › No
✔ Add ESLint for code quality? … No / Yes
✔ Add Prettier for code formatting? … No / Yes
✔ Add Vue DevTools 7 extension for debugging? … No / Yes
```

**项目结构**：

```
my-vue-app/
├── .vscode/          # VS Code 配置
├── public/           # 静态资源
├── src/
│   ├── assets/       # 资源文件
│   ├── components/   # 组件目录
│   ├── views/        # 页面组件
│   ├── App.vue       # 根组件
│   └── main.js       # 入口文件
├── index.html        # HTML 模板
├── package.json      # 项目配置
└── vite.config.js    # Vite 配置
```

**启动开发服务器**：

```bash
cd my-vue-app
npm install
npm run dev
```

### 2.3 Vue CLI（已弃用）

> ⚠️ **已弃用**：Vue CLI 已进入维护模式，不再推荐用于新项目。现有项目建议迁移至 Vite。

```bash
# 仅作了解，不推荐使用
npm install -g @vue/cli
vue create my-project
```

---

## 三、核心内容

### 3.1 模板语法详解

#### 3.1.1 文本插值

```vue
<template>
  <div>
    <p>消息: {{ message }}</p>
    <p>表达式: {{ number + 1 }}</p>
    <p>三元表达式: {{ ok ? 'YES' : 'NO' }}</p>
    <p>调用方法: {{ message.split('').reverse().join('') }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello Vue!')
const number = ref(10)
const ok = ref(true)
</script>
```

#### 3.1.2 常用指令

**v-bind - 属性绑定**：

```vue
<template>
  <div>
    <img v-bind:src="imageUrl" :alt="imageAlt" />
    <a :href="url" :title="linkTitle">链接</a>
    <button :disabled="isDisabled">按钮</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const imageUrl = ref('/logo.png')
const imageAlt = ref('Vue Logo')
const url = ref('https://vuejs.org')
const linkTitle = ref('Vue官网')
const isDisabled = ref(false)
</script>
```

**v-on - 事件绑定**：

```vue
<template>
  <div>
    <button v-on:click="count++">点击次数: {{ count }}</button>
    <button @click="handleClick">点击事件</button>
    <button @click="handleClickWithArg('参数')">传参事件</button>
    <input @keyup.enter="onEnter" placeholder="按回车触发" />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

function handleClick() {
  console.log('按钮被点击')
}

function handleClickWithArg(arg) {
  console.log('收到参数:', arg)
}

function onEnter() {
  console.log('回车键按下')
}
</script>
```

**v-model - 双向绑定**：

```vue
<template>
  <div>
    <input v-model="text" placeholder="输入文本" />
    <p>输入内容: {{ text }}</p>
    
    <textarea v-model="content" placeholder="多行文本"></textarea>
    
    <select v-model="selected">
      <option value="">请选择</option>
      <option value="a">选项A</option>
      <option value="b">选项B</option>
    </select>
    
    <input type="checkbox" v-model="checked" />
    <label>复选框: {{ checked }}</label>
    
    <input type="radio" v-model="picked" value="one" />
    <input type="radio" v-model="picked" value="two" />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
const content = ref('')
const selected = ref('')
const checked = ref(false)
const picked = ref('one')
</script>
```

**v-model 修饰符**：

```vue
<template>
  <div>
    <input v-model.lazy="text" />
    <p>lazy: 失去焦点后更新</p>
    
    <input v-model.number="age" type="number" />
    <p>number: 自动转为数字类型</p>
    
    <input v-model.trim="name" />
    <p>trim: 自动去除首尾空格</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
const age = ref(0)
const name = ref('')
</script>
```

**v-if / v-else-if / v-else - 条件渲染**：

```vue
<template>
  <div>
    <div v-if="type === 'A'">类型 A</div>
    <div v-else-if="type === 'B'">类型 B</div>
    <div v-else>其他类型</div>
    
    <div v-if="show">
      <h2>标题</h2>
      <p>内容</p>
    </div>
    
    <template v-if="ok">
      <p>使用 template 包裹多个元素</p>
      <p>不会渲染额外的 DOM 元素</p>
    </template>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const type = ref('A')
const show = ref(true)
const ok = ref(true)
</script>
```

**v-show - 显示/隐藏**：

```vue
<template>
  <div>
    <p v-show="isVisible">v-show 通过 CSS 控制显示</p>
    <button @click="isVisible = !isVisible">切换显示</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const isVisible = ref(true)
</script>
```

> **v-if vs v-show**：
> - `v-if`：真正的条件渲染，会销毁和重建 DOM
> - `v-show`：只是 CSS `display` 属性切换
> - 频繁切换用 `v-show`，条件很少改变用 `v-if`

**v-for - 列表渲染**：

```vue
<template>
  <div>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }} - {{ item.price }}
      </li>
    </ul>
    
    <ul>
      <li v-for="(item, index) in items" :key="item.id">
        {{ index + 1 }}. {{ item.name }}
      </li>
    </ul>
    
    <ul>
      <li v-for="(value, key) in object" :key="key">
        {{ key }}: {{ value }}
      </li>
    </ul>
    
    <span v-for="n in 10" :key="n">{{ n }}</span>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const items = ref([
  { id: 1, name: '商品A', price: 100 },
  { id: 2, name: '商品B', price: 200 },
  { id: 3, name: '商品C', price: 300 }
])

const object = ref({
  title: 'Vue教程',
  author: 'Vue团队',
  publishedAt: '2026-01-01'
})
</script>
```

> ⚠️ **重要**：`v-for` 必须绑定 `:key`，且 key 应该是唯一且稳定的值（如 id），不要使用 index 作为 key。

#### 3.1.3 Class 与 Style 绑定

**Class 对象语法**：

```vue
<template>
  <div>
    <div :class="{ active: isActive, 'text-danger': hasError }">
      对象语法
    </div>
    
    <div :class="classObject">响应式对象</div>
    
    <div :class="computedClass">计算属性</div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const isActive = ref(true)
const hasError = ref(false)

const classObject = ref({
  active: true,
  'text-danger': false
})

const computedClass = computed(() => ({
  active: isActive.value && !hasError.value
}))
</script>
```

**Class 数组语法**：

```vue
<template>
  <div>
    <div :class="[activeClass, errorClass]">数组语法</div>
    <div :class="[isActive ? 'active' : '', errorClass]">三元表达式</div>
    <div :class="[{ active: isActive }, errorClass]">数组中嵌套对象</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeClass = ref('active')
const errorClass = ref('text-danger')
const isActive = ref(true)
</script>
```

**Style 对象语法**：

```vue
<template>
  <div>
    <div :style="{ color: activeColor, fontSize: fontSize + 'px' }">
      对象语法
    </div>
    
    <div :style="styleObject">响应式对象</div>
    
    <div :style="[baseStyles, overridingStyles]">数组语法</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeColor = ref('red')
const fontSize = ref(30)

const styleObject = ref({
  color: 'blue',
  fontSize: '20px'
})

const baseStyles = ref({
  color: 'green',
  fontSize: '16px'
})

const overridingStyles = ref({
  color: 'red'
})
</script>
```

---

### 3.2 响应式系统

#### 3.2.1 ref - 基本类型响应式

```vue
<template>
  <div>
    <p>计数: {{ count }}</p>
    <button @click="count++">+1</button>
    <button @click="increment">方法+1</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

console.log(count.value)
</script>
```

> **注意**：在模板中使用 ref 会自动解包，无需 `.value`；在 JS 中需要使用 `.value` 访问。

#### 3.2.2 reactive - 对象类型响应式

```vue
<template>
  <div>
    <p>姓名: {{ state.name }}</p>
    <p>年龄: {{ state.age }}</p>
    <button @click="state.age++">年龄+1</button>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const state = reactive({
  name: '张三',
  age: 25,
  info: {
    address: '北京'
  }
})

state.name = '李四'
state.info.address = '上海'
</script>
```

> **ref vs reactive**：
> - `ref`：适用于基本类型（string、number、boolean），也可以用于对象
> - `reactive`：仅适用于对象类型（object、array、Map、Set）
> - `ref` 需要 `.value`，`reactive` 不需要
> - 推荐统一使用 `ref`，代码风格更一致

#### 3.2.3 computed - 计算属性

```vue
<template>
  <div>
    <input v-model="firstName" placeholder="姓" />
    <input v-model="lastName" placeholder="名" />
    <p>全名: {{ fullName }}</p>
    <p>全名(大写): {{ fullNameUpper }}</p>
    
    <input v-model="newFullName" placeholder="修改全名" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

const fullName = computed(() => {
  return firstName.value + lastName.value
})

const fullNameUpper = computed(() => {
  return fullName.value.toUpperCase()
})

const newFullName = computed({
  get() {
    return firstName.value + lastName.value
  },
  set(value) {
    firstName.value = value[0]
    lastName.value = value.slice(1)
  }
})
</script>
```

#### 3.2.4 watch - 侦听器

```vue
<template>
  <div>
    <input v-model="question" placeholder="输入问题" />
    <p>回答: {{ answer }}</p>
    
    <input v-model="user.name" placeholder="用户名" />
    <input v-model="user.age" placeholder="年龄" />
  </div>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'

const question = ref('')
const answer = ref('等待输入问题...')

watch(question, async (newQuestion, oldQuestion) => {
  if (newQuestion.includes('?')) {
    answer.value = '思考中...'
    answer.value = '这是答案'
  }
})

const user = reactive({
  name: '',
  age: 18
})

watch(
  () => user.name,
  (newName) => {
    console.log('姓名变化:', newName)
  }
)

watch(
  () => ({ ...user }),
  (newUser, oldUser) => {
    console.log('用户信息变化:', newUser)
  },
  { deep: true }
)

watch(
  question,
  (newVal) => {
    console.log('问题变化:', newVal)
  },
  { immediate: true }
)
</script>
```

#### 3.2.5 watchEffect - 自动追踪依赖

```vue
<template>
  <div>
    <input v-model="firstName" placeholder="姓" />
    <input v-model="lastName" placeholder="名" />
    <p>全名: {{ fullName }}</p>
  </div>
</template>

<script setup>
import { ref, watchEffect } from 'vue'

const firstName = ref('张')
const lastName = ref('三')
const fullName = ref('')

watchEffect(() => {
  fullName.value = firstName.value + lastName.value
})

const stop = watchEffect((onCleanup) => {
  const timer = setInterval(() => {
    console.log('定时器运行中')
  }, 1000)
  
  onCleanup(() => {
    clearInterval(timer)
  })
})

stop()
</script>
```

> **watch vs watchEffect**：
> - `watch`：明确指定侦听源，可获取新旧值
> - `watchEffect`：自动追踪回调中的响应式依赖，无法获取旧值

---

### 3.3 Composition API 详解

#### 3.3.1 setup 函数

**基本用法**：

```vue
<template>
  <div>
    <p>计数: {{ count }}</p>
    <button @click="increment">+1</button>
  </div>
</template>

<script>
import { ref } from 'vue'

export default {
  setup(props, context) {
    const count = ref(0)
    
    function increment() {
      count.value++
    }
    
    console.log('props:', props)
    console.log('context.attrs:', context.attrs)
    console.log('context.slots:', context.slots)
    console.log('context.emit:', context.emit)
    console.log('context.expose:', context.expose)
    
    return {
      count,
      increment
    }
  }
}
</script>
```

**setup 语法糖（推荐）**：

```vue
<template>
  <div>
    <p>计数: {{ count }}</p>
    <button @click="increment">+1</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}
</script>
```

#### 3.3.2 生命周期钩子

```vue
<template>
  <div>
    <p v-if="show">显示内容</p>
    <button @click="show = !show">切换</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUpdated, onUnmounted, onBeforeMount, onBeforeUpdate, onBeforeUnmount } from 'vue'

const show = ref(true)

onBeforeMount(() => {
  console.log('组件挂载前')
})

onMounted(() => {
  console.log('组件已挂载，DOM可访问')
  
  const timer = setInterval(() => {
    console.log('定时器运行')
  }, 1000)
  
  onUnmounted(() => {
    clearInterval(timer)
    console.log('定时器已清除')
  })
})

onBeforeUpdate(() => {
  console.log('组件更新前')
})

onUpdated(() => {
  console.log('组件已更新')
})

onBeforeUnmount(() => {
  console.log('组件卸载前')
})

onUnmounted(() => {
  console.log('组件已卸载')
})
</script>
```

**生命周期对照表**：

| Options API | Composition API |
|-------------|-----------------|
| beforeCreate | setup() |
| created | setup() |
| beforeMount | onBeforeMount |
| mounted | onMounted |
| beforeUpdate | onBeforeUpdate |
| updated | onUpdated |
| beforeUnmount | onBeforeUnmount |
| unmounted | onUnmounted |

#### 3.3.3 自定义组合函数

```javascript
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  
  function update(event) {
    x.value = event.pageX
    y.value = event.pageY
  }
  
  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))
  
  return { x, y }
}

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  
  function increment() {
    count.value++
  }
  
  function decrement() {
    count.value--
  }
  
  function reset() {
    count.value = initialValue
  }
  
  return {
    count,
    increment,
    decrement,
    reset
  }
}

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)
  
  async function fetchData() {
    loading.value = true
    error.value = null
    
    try {
      const response = await fetch(url)
      data.value = await response.json()
    } catch (e) {
      error.value = e
    } finally {
      loading.value = false
    }
  }
  
  fetchData()
  
  return { data, error, loading, refetch: fetchData }
}
```

**使用自定义组合函数**：

```vue
<template>
  <div>
    <p>鼠标位置: {{ x }}, {{ y }}</p>
    <p>计数: {{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="decrement">-1</button>
    <button @click="reset">重置</button>
    
    <div v-if="loading">加载中...</div>
    <div v-else-if="error">错误: {{ error.message }}</div>
    <div v-else>{{ data }}</div>
  </div>
</template>

<script setup>
import { useMouse, useCounter, useFetch } from './composables'

const { x, y } = useMouse()
const { count, increment, decrement, reset } = useCounter(10)
const { data, error, loading } = useFetch('https://api.example.com/data')
</script>
```

---

### 3.4 组件通信

#### 3.4.1 Props - 父传子

**父组件**：

```vue
<template>
  <div>
    <ChildComponent 
      title="标题"
      :count="10"
      :user="{ name: '张三', age: 25 }"
      @update="handleUpdate"
    />
  </div>
</template>

<script setup>
import ChildComponent from './ChildComponent.vue'

function handleUpdate(newValue) {
  console.log('收到更新:', newValue)
}
</script>
```

**子组件**：

```vue
<template>
  <div>
    <h2>{{ title }}</h2>
    <p>计数: {{ count }}</p>
    <p>用户: {{ user.name }}</p>
    <button @click="$emit('update', count + 1)">更新</button>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  count: {
    type: Number,
    default: 0
  },
  user: {
    type: Object,
    default: () => ({ name: '', age: 0 })
  }
})

defineEmits(['update'])
</script>
```

#### 3.4.2 Emit - 子传父

```vue
<template>
  <div>
    <button @click="handleClick">点击</button>
    <button @click="handleEmit">发送事件</button>
  </div>
</template>

<script setup>
const emit = defineEmits(['click', 'submit', 'update:modelValue'])

function handleClick() {
  emit('click')
}

function handleEmit() {
  emit('submit', { id: 1, name: '数据' })
  emit('update:modelValue', '新值')
}
</script>
```

#### 3.4.3 v-model 双向绑定

**父组件**：

```vue
<template>
  <div>
    <CustomInput v-model="inputValue" />
    <p>输入值: {{ inputValue }}</p>
    
    <CustomInput 
      v-model:title="title"
      v-model:content="content"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CustomInput from './CustomInput.vue'

const inputValue = ref('')
const title = ref('')
const content = ref('')
</script>
```

**子组件**：

```vue
<template>
  <input 
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
  />
  
  <input 
    :value="title"
    @input="$emit('update:title', $event.target.value)"
  />
</template>

<script setup>
defineProps(['modelValue', 'title'])
defineEmits(['update:modelValue', 'update:title'])
</script>
```

#### 3.4.4 provide/inject - 依赖注入

**祖先组件**：

```vue
<template>
  <div>
    <ChildComponent />
  </div>
</template>

<script setup>
import { provide, ref, readonly } from 'vue'
import ChildComponent from './ChildComponent.vue'

const theme = ref('dark')
const user = ref({ name: '张三' })

function updateTheme(newTheme) {
  theme.value = newTheme
}

provide('theme', readonly(theme))
provide('user', user)
provide('updateTheme', updateTheme)
</script>
```

**后代组件**：

```vue
<template>
  <div>
    <p>主题: {{ theme }}</p>
    <p>用户: {{ user.name }}</p>
    <button @click="updateTheme('light')">切换主题</button>
  </div>
</template>

<script setup>
import { inject } from 'vue'

const theme = inject('theme', 'light')
const user = inject('user')
const updateTheme = inject('updateTheme')
</script>
```

---

## 四、Pinia 状态管理

> ⚠️ **重要更新**：Vuex 已不再推荐使用，新项目请使用 Pinia 作为状态管理方案。

### 4.1 安装与配置

**安装**：

```bash
npm install pinia
```

**main.js 配置**：

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
const pinia = createPinia()

app.use(pinia)
app.mount('#app')
```

### 4.2 定义 Store

**Options Store 写法**：

```javascript
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
    name: '计数器'
  }),
  
  getters: {
    doubleCount: (state) => state.count * 2,
    
    doubleCountPlusOne() {
      return this.doubleCount + 1
    }
  },
  
  actions: {
    increment() {
      this.count++
    },
    
    async fetchCount() {
      const response = await fetch('/api/count')
      this.count = await response.json()
    }
  }
})
```

**Setup Store 写法（推荐）**：

```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const name = ref('计数器')
  
  const doubleCount = computed(() => count.value * 2)
  
  function increment() {
    count.value++
  }
  
  async function fetchCount() {
    const response = await fetch('/api/count')
    count.value = await response.json()
  }
  
  return {
    count,
    name,
    doubleCount,
    increment,
    fetchCount
  }
})
```

### 4.3 使用 Store

```vue
<template>
  <div>
    <p>计数: {{ counter.count }}</p>
    <p>双倍: {{ counter.doubleCount }}</p>
    <button @click="counter.increment">+1</button>
    
    <p>解构后: {{ count }}</p>
    <button @click="increment">解构方法+1</button>
    
    <button @click="resetStore">重置</button>
    <button @click="patchStore">批量更新</button>
  </div>
</template>

<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from './stores/counter'

const counter = useCounterStore()

const { count, doubleCount } = storeToRefs(counter)
const { increment } = counter

function resetStore() {
  counter.$reset()
}

function patchStore() {
  counter.$patch({
    count: 100,
    name: '新名称'
  })
  
  counter.$patch((state) => {
    state.count++
    state.name = '批量更新'
  })
}
</script>
```

### 4.4 持久化存储

**安装插件**：

```bash
npm install pinia-plugin-persistedstate
```

**配置**：

```javascript
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
```

**Store 中使用**：

```javascript
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', {
  state: () => ({
    token: '',
    userInfo: null
  }),
  
  persist: true
})

export const useSettingsStore = defineStore('settings', {
  state: () => ({
    theme: 'light',
    language: 'zh-CN'
  }),
  
  persist: {
    key: 'my-settings',
    storage: localStorage,
    paths: ['theme']
  }
})
```

### 4.5 组合式 Store

```javascript
import { defineStore } from 'pinia'
import { useUserStore } from './user'

export const useCartStore = defineStore('cart', () => {
  const userStore = useUserStore()
  
  const items = ref([])
  
  const total = computed(() => {
    return items.value.reduce((sum, item) => sum + item.price, 0)
  })
  
  const isOwner = computed(() => {
    return userStore.userInfo?.id === items.value[0]?.ownerId
  })
  
  function addItem(item) {
    if (!userStore.token) {
      throw new Error('请先登录')
    }
    items.value.push(item)
  }
  
  return { items, total, isOwner, addItem }
})
```

---

## 五、Vue Router 路由

### 5.1 安装与配置

**安装**：

```bash
npm install vue-router@4
```

**router/index.js**：

```javascript
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'about',
    component: () => import('../views/AboutView.vue')
  },
  {
    path: '/user/:id',
    name: 'user',
    component: () => import('../views/UserView.vue'),
    props: true
  },
  {
    path: '/admin',
    component: () => import('../views/AdminView.vue'),
    meta: { requiresAuth: true },
    children: [
      {
        path: '',
        name: 'admin-dashboard',
        component: () => import('../views/admin/Dashboard.vue')
      },
      {
        path: 'users',
        name: 'admin-users',
        component: () => import('../views/admin/Users.vue')
      }
    ]
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('../views/NotFound.vue')
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```

**main.js**：

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(router)
app.mount('#app')
```

### 5.2 路由组件

**App.vue**：

```vue
<template>
  <div>
    <nav>
      <RouterLink to="/">首页</RouterLink>
      <RouterLink to="/about">关于</RouterLink>
      <RouterLink :to="{ name: 'user', params: { id: 1 } }">用户1</RouterLink>
      <RouterLink :to="{ path: '/about', query: { name: 'vue' } }">
        关于(带参数)
      </RouterLink>
    </nav>
    
    <RouterView />
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>
```

### 5.3 编程式导航

```vue
<template>
  <div>
    <button @click="goToHome">跳转首页</button>
    <button @click="goToUser">跳转用户页</button>
    <button @click="goBack">返回</button>
  </div>
</template>

<script setup>
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

function goToHome() {
  router.push('/')
  router.push({ name: 'home' })
  router.push({ path: '/', query: { page: 1 } })
}

function goToUser() {
  router.push({ name: 'user', params: { id: 123 } })
}

function goBack() {
  router.go(-1)
  router.forward()
  router.back()
}

console.log('当前路由:', route.path)
console.log('路由参数:', route.params)
console.log('查询参数:', route.query)
console.log('路由元信息:', route.meta)
</script>
```

### 5.4 路由守卫

**全局守卫**：

```javascript
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  // ...路由配置
})

router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !isAuthenticated()) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})

router.beforeResolve((to) => {
  
})

router.afterEach((to, from, failure) => {
  if (!failure) {
    document.title = to.meta.title || '默认标题'
  }
})

export default router
```

**组件内守卫**：

```vue
<template>
  <div>用户详情</div>
</template>

<script setup>
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'

onBeforeRouteLeave((to, from) => {
  const answer = window.confirm('确定要离开吗？')
  if (!answer) return false
})

onBeforeRouteUpdate((to, from) => {
  console.log('路由参数更新:', to.params.id)
})
</script>
```

### 5.5 动态路由与懒加载

**动态添加路由**：

```javascript
const router = createRouter({/* ... */})

router.addRoute({
  path: '/dynamic',
  name: 'dynamic',
  component: () => import('./views/Dynamic.vue')
})

router.addRoute('admin', {
  path: 'settings',
  name: 'admin-settings',
  component: () => import('./views/admin/Settings.vue')
})

router.removeRoute('dynamic')

const hasRoute = router.hasRoute('home')
const routes = router.getRoutes()
```

**路由懒加载**：

```javascript
const routes = [
  {
    path: '/about',
    component: () => import('./views/AboutView.vue')
  },
  {
    path: '/admin',
    component: () => import(/* webpackChunkName: "admin" */ './views/Admin.vue'),
    children: [
      {
        path: 'users',
        component: () => import(/* webpackChunkName: "admin" */ './views/admin/Users.vue')
      }
    ]
  }
]
```

---

## 六、Vue DevTools 调试工具

### 6.1 安装

> ⚠️ **版本说明**：Vue DevTools 7.x 支持 Vue 3，需要浏览器扩展支持。

**安装方式**：

1. **Chrome 扩展**：[Chrome Web Store](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
2. **Firefox 扩展**：[Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
3. **Edge 扩展**：[Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/vuejs-devtools/olofadcdnkkjdfgjcmjaadnkhnnhhnbl)

**独立应用安装**：

```bash
npm install -g @vue/devtools
vue-devtools
```

### 6.2 主要功能

| 功能 | 说明 |
|------|------|
| 组件树 | 查看组件层级结构 |
| 组件状态 | 查看/修改组件数据 |
| Pinia 状态 | 查看和修改 Store 状态 |
| 路由信息 | 查看路由跳转历史 |
| 时间线 | 记录事件和性能 |
| 性能分析 | 组件渲染性能 |

### 6.3 使用技巧

**1. 查看组件状态**：

- 在组件树中选择组件
- 右侧面板显示 `data`、`props`、`computed` 等
- 可以直接编辑值进行调试

**2. 追踪事件**：

- 切换到 Timeline 标签
- 触发用户交互
- 查看事件触发顺序

**3. 调试 Pinia**：

- 选择 Pinia 标签
- 查看所有 Store
- 可以修改状态值

**4. 在代码中调试**：

```javascript
import { devtools } from 'vue'

devtools.log('调试信息')
devtools.inspect('对象', { a: 1, b: 2 })
```

### 6.4 常见问题

**DevTools 不显示**：

```javascript
if (import.meta.env.DEV) {
  const app = createApp(App)
  app.config.devtools = true
}
```

**生产环境启用（不推荐）**：

```javascript
app.config.devtools = true
app.config.productionTip = false
```

---

## 七、学习路径

```
模板语法 → 响应式系统 → 组件基础 → Composition API → 状态管理 → 路由 → 实战项目
```

### 7.1 模板语法和响应式

**学习内容**：
- 模板语法和指令
- ref和reactive
- computed和watch
- 条件和列表渲染

**实践项目**：实现简单的计数器和待办列表

### 7.2 组件开发

**学习内容**：
- 单文件组件
- Props和Emit
- 插槽
- 组件通信

**实践项目**：实现组件库

### 7.3 Composition API

**学习内容**：
- setup函数
- 组合式函数
- 生命周期钩子
- 自定义组合函数

**实践项目**：重构组件逻辑

### 7.4 状态管理

**学习内容**：
- Pinia基础
- Store定义
- Actions和Getters
- 持久化

**实践项目**：实现购物车功能

### 7.5 路由

**学习内容**：
- Vue Router基础
- 路由配置
- 导航守卫
- 路由元信息

**实践项目**：实现多页面应用

---

## 八、学习资源

- [Vue官网](https://cn.vuejs.org/)
- [Vue Router](https://router.vuejs.org/zh/)
- [Pinia](https://pinia.vuejs.org/zh/)
- [Vite](https://cn.vitejs.dev/)
- [Vue Mastery](https://www.vuemastery.com/)
- [Vue School](https://vueschool.io/)

---

## 九、版本更新说明

[← 上一篇](03-Next.js框架.md) |  | [下一篇 →](05-Nuxt.js框架.md)

> ⚠️ 以下内容可能随时间变化，请以官方文档为准。

| 版本 | 发布时间 | 主要更新 |
|------|----------|----------|
| Vue 3.5.x | 2026年3月 | 性能优化、响应式系统改进 |
| Vue 3.4.x | 2024年 | 模板解析优化 |
| Vue 3.3.x | 2023年 | 响应式解包改进 |

**弃用说明**：

| 工具 | 状态 | 替代方案 |
|------|------|----------|
| Vue CLI | 已弃用 | 使用 Vite |
| Vuex | 不再推荐 | 使用 Pinia |
| Options API | 仍支持 | 推荐使用 Composition API |

[← 上一篇](03-Next.js框架.md) | [返回目录](../README.md) | [下一篇 →](05-Nuxt.js框架.md)
