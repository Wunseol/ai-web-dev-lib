# 案例：Vue管理后台

> **Vue 3.5 + TypeScript 6.0 + Vite 8.0 + Pinia 3.0 + Element Plus 2.13 实战**

> **文档版本**：v1.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

构建一个完整的管理后台系统，包含用户管理、角色权限、数据看板等核心功能模块，串联 Vue 3 组合式API、Pinia 状态管理、Element Plus 组件库、Vue Router 路由管理等技术的实际使用。

### 1.2 技术栈

| 技术 | 版本 | 说明 | 官方文档 | 维护状态 |
|------|------|------|----------|----------|
| Vue | 3.5.31 | 渐进式UI框架 | [vuejs.org](https://vuejs.org/) | 活跃维护 ⚠️ 3.6在beta中，含Vapor Mode |
| TypeScript | 6.0 | 类型安全 | [typescriptlang.org](https://www.typescriptlang.org/) | 活跃维护 |
| Vite | 8.0 | 构建工具 | [vite.dev](https://vite.dev/) | 活跃维护 |
| Pinia | 3.0.4 | 状态管理 | [pinia.vuejs.org](https://pinia.vuejs.org/) | 活跃维护 ⚠️ 从2.x升级到3.x有破坏性变更 |
| Element Plus | 2.13.7 | UI组件库 | [element-plus.org](https://element-plus.org/) | 活跃维护 |
| Vue Router | 4.x | 路由管理 | [router.vuejs.org](https://router.vuejs.org/) | 活跃维护 |
| pinia-plugin-persistedstate | 4.x | Pinia持久化插件 | [prazdevs.github.io/pinia-plugin-persistedstate](https://prazdevs.github.io/pinia-plugin-persistedstate/) | 活跃维护 |

> ⚠️ **时效性**：Vue 3.6 引入 Vapor Mode（编译优化策略），API 可能有调整。Pinia 3.x 相比 2.x 存在破坏性变更，升级需参考[迁移指南](https://pinia.vuejs.org/)。

---

## 二、环境准备

### 2.1 Node.js 安装验证

管理后台项目要求 Node.js 18+ 版本。

```bash
node -v
```

预期输出（示例）：

```
v22.14.0
```

### 2.2 包管理器验证

```bash
npm -v
```

预期输出（示例）：

```
10.9.2
```

### 2.3 版本检查命令汇总

```bash
node -v
npm -v
npx tsc -v
```

> 如果 `tsc` 未安装，后续项目安装依赖后会在 `node_modules/.bin/tsc` 中可用。

---

## 三、从零搭建

### 3.1 创建项目

```bash
npm create vite@latest vue-admin -- --template vue-ts
cd vue-admin
npm install
```

**为什么这样做**：`npm create vite@latest` 使用 Vite 官方脚手架创建项目，`--template vue-ts` 指定 Vue + TypeScript 模板，生成预配置好的 `tsconfig.json`、`vite.config.ts` 等文件，免去手动配置。

### 3.2 安装核心依赖

```bash
npm install vue-router@4 pinia@3 pinia-plugin-persistedstate element-plus @element-plus/icons-vue
```

**为什么这样做**：
- `vue-router@4`：Vue 3 对应的路由库，4.x 是稳定版本
- `pinia@3`：Vue 3 官方推荐的状态管理库，3.x 是最新主版本
- `pinia-plugin-persistedstate`：Pinia 持久化插件，将状态存储到 localStorage
- `element-plus`：Vue 3 的桌面端组件库
- `@element-plus/icons-vue`：Element Plus 图标库

### 3.3 配置 Vite

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
  server: {
    port: 5173,
    open: true,
  },
})
```

**为什么这样做**：
- `@` 路径别名避免 `../../` 式的相对路径引用，提升可维护性
- `server.open: true` 启动时自动打开浏览器
- `server.port` 指定开发服务器端口

### 3.4 配置 TypeScript 路径映射

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "noEmit": true,
    "paths": {
      "@/*": ["./src/*"]
    },
    "baseUrl": "."
  },
  "include": ["src/**/*.ts", "src/**/*.d.ts", "src/**/*.tsx", "src/**/*.vue"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

**为什么这样做**：`paths` 配置必须与 Vite 的 `resolve.alias` 保持一致，否则 TypeScript 编译器无法识别 `@/` 路径别名，会报模块找不到错误。

### 3.5 配置 Element Plus 自动导入

```bash
npm install -D unplugin-vue-components unplugin-auto-import
```

更新 `vite.config.ts`：

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { resolve } from 'path'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src'),
    },
  },
  server: {
    port: 5173,
    open: true,
  },
})
```

**为什么这样做**：Element Plus 全量导入会导致打包体积过大。`unplugin-vue-components` 和 `unplugin-auto-import` 实现按需自动导入，只在用到组件时才引入对应代码，显著减小产物体积。

> ⚠️ **自动导入插件**版本更新可能改变 resolver 的导入路径，如遇问题参考 [unplugin-vue-components 文档](https://github.com/unplugin/unplugin-vue-components)。

### 3.6 项目目录结构

```
src/
├── api/
│   └── user.ts
├── assets/
│   └── styles/
│       └── index.css
├── components/
│   └── AppHeader.vue
├── layouts/
│   └── AdminLayout.vue
├── router/
│   └── index.ts
├── stores/
│   ├── user.ts
│   └── app.ts
├── types/
│   └── index.ts
├── views/
│   ├── Dashboard.vue
│   ├── UserManage.vue
│   └── Login.vue
├── App.vue
└── main.ts
```

**为什么这样做**：按功能模块划分目录，`api/` 管理接口请求，`stores/` 管理状态，`views/` 管理页面组件，`layouts/` 管理布局组件，`router/` 管理路由，职责清晰、便于维护。

---

## 四、工具使用详解

### 4.1 Vue 3 组合式API

#### 4.1.1 setup 语法糖（`<script setup>`）

`<script setup>` 是 Vue 3 的编译期语法糖，在单文件组件（SFC）中使用，无需手动返回变量和函数，模板可直接访问。

```vue
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}
</script>

<template>
  <button @click="increment">{{ count }}</button>
</template>
```

**为什么这样做**：相比传统的 `setup()` 函数写法，`<script setup>` 更简洁，声明的变量自动暴露给模板，减少样板代码，是 Vue 3 推荐的编写方式。

#### 4.1.2 ref / reactive 响应式

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue'

const username = ref('')
const form = reactive({
  email: '',
  age: 0,
  role: 'user',
})

function updateUsername() {
  username.value = 'admin'
}

function updateForm() {
  form.email = 'admin@example.com'
  form.age = 25
}
</script>
```

**为什么这样做**：
- `ref` 用于基本类型值（string、number、boolean），通过 `.value` 访问和修改
- `reactive` 用于对象类型，直接访问属性即可，不需要 `.value`
- 在模板中 `ref` 会自动解包，不需要写 `.value`

> ⚠️ **注意**：`reactive` 不能替换整个对象（会丢失响应性），如需替换应使用 `ref` 或 `Object.assign()`。

#### 4.1.3 computed / watch

```vue
<script setup lang="ts">
import { ref, computed, watch } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

const fullName = computed(() => `${firstName.value}${lastName.value}`)

const keyword = ref('')

watch(keyword, (newVal, oldVal) => {
  console.log(`搜索关键词从 "${oldVal}" 变为 "${newVal}"`)
})

watch(
  () => form.role,
  (newRole) => {
    console.log(`角色变更为: ${newRole}`)
  }
)
</script>
```

**为什么这样做**：
- `computed` 创建依赖响应式数据的计算属性，自动缓存结果，依赖不变不重新计算
- `watch` 监听响应式数据变化执行副作用，如发送请求、打印日志等
- `watch` 监听 `reactive` 对象的某个属性时，需要用 getter 函数 `() => obj.prop`

#### 4.1.4 生命周期钩子

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, onBeforeMount } from 'vue'

onBeforeMount(() => {
  console.log('组件即将挂载')
})

onMounted(() => {
  console.log('组件已挂载，可访问DOM')
})

onUnmounted(() => {
  console.log('组件已卸载，清理定时器等资源')
})
</script>
```

**为什么这样做**：组合式API中生命周期钩子以 `on` 前缀函数形式使用，必须在 `setup` 中同步调用。与选项式API的对应关系：`mounted` → `onMounted`，`unmounted` → `onUnmounted` 等。

---

### 4.2 Pinia 状态管理

#### 4.2.1 defineStore（setup 语法和 options 语法）

**Options 语法**：

```typescript
import { defineStore } from 'pinia'

export const useAppStore = defineStore('app', {
  state: () => ({
    sidebarCollapsed: false,
    theme: 'light' as 'light' | 'dark',
  }),
  actions: {
    toggleSidebar() {
      this.sidebarCollapsed = !this.sidebarCollapsed
    },
    setTheme(theme: 'light' | 'dark') {
      this.theme = theme
    },
  },
  getters: {
    isDark: (state) => state.theme === 'dark',
  },
})
```

**Setup 语法**：

```typescript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  const token = ref('')
  const userInfo = ref({
    id: 0,
    username: '',
    avatar: '',
    roles: [] as string[],
  })

  const isLoggedIn = computed(() => !!token.value)
  const isAdmin = computed(() => userInfo.value.roles.includes('admin'))

  function setToken(newToken: string) {
    token.value = newToken
  }

  function setUserInfo(info: typeof userInfo.value) {
    userInfo.value = info
  }

  function logout() {
    token.value = ''
    userInfo.value = { id: 0, username: '', avatar: '', roles: [] }
  }

  return {
    token,
    userInfo,
    isLoggedIn,
    isAdmin,
    setToken,
    setUserInfo,
    logout,
  }
})
```

**为什么这样做**：
- Options 语法类似 Vue 选项式API，结构清晰，适合简单 Store
- Setup 语法更灵活，可以使用任意组合式函数，适合复杂 Store
- Setup 语法中 `ref` 对应 `state`，`computed` 对应 `getters`，函数对应 `actions`

> ⚠️ **Pinia 3.x 破坏性变更**：3.x 移除了部分 2.x 的废弃API，`createPinia()` 用法不变，但插件注册方式可能有调整，升级前务必查阅[迁移指南](https://pinia.vuejs.org/)。

#### 4.2.2 actions / getters

```typescript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  const userList = ref([
    { id: 1, name: '张三', email: 'zhangsan@example.com', role: 'admin', status: 'active' },
    { id: 2, name: '李四', email: 'lisi@example.com', role: 'user', status: 'active' },
    { id: 3, name: '王五', email: 'wangwu@example.com', role: 'user', status: 'inactive' },
  ])

  const activeUsers = computed(() =>
    userList.value.filter((u) => u.status === 'active')
  )

  const userCount = computed(() => userList.value.length)

  function addUser(user: typeof userList.value[0]) {
    userList.value.push(user)
  }

  function removeUser(id: number) {
    userList.value = userList.value.filter((u) => u.id !== id)
  }

  function updateUser(id: number, data: Partial<typeof userList.value[0]>) {
    const index = userList.value.findIndex((u) => u.id === id)
    if (index !== -1) {
      userList.value[index] = { ...userList.value[index], ...data }
    }
  }

  return { userList, activeUsers, userCount, addUser, removeUser, updateUser }
})
```

**为什么这样做**：
- `getters`（`computed`）用于派生状态，如过滤、统计，自动缓存
- `actions`（函数）用于修改状态和异步操作，是修改 state 的唯一推荐方式
- 组件中通过 Store 实例调用 actions，保持数据流的可追踪性

#### 4.2.3 持久化（pinia-plugin-persistedstate）

```typescript
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', () => {
  const token = ref('')
  const userInfo = ref({
    id: 0,
    username: '',
    avatar: '',
    roles: [] as string[],
  })

  function setToken(newToken: string) {
    token.value = newToken
  }

  function logout() {
    token.value = ''
    userInfo.value = { id: 0, username: '', avatar: '', roles: [] }
  }

  return { token, userInfo, setToken, logout }
}, {
  persist: {
    key: 'vue-admin-user',
    pick: ['token'],
  },
})
```

在 `main.ts` 中注册插件：

```typescript
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
```

**为什么这样做**：
- `persist` 配置启用持久化，默认存储到 `localStorage`
- `pick` 指定需要持久化的字段，避免敏感数据（如完整用户信息）存入本地存储
- `key` 自定义存储键名，避免多应用冲突

> ⚠️ **pinia-plugin-persistedstate 4.x** 配置项与 3.x 有差异，`pick` 替代了旧版的 `paths`，升级时注意查阅[官方文档](https://prazdevs.github.io/pinia-plugin-persistedstate/)。

---

### 4.3 Element Plus 组件使用详解

#### 4.3.1 ElContainer 布局

```vue
<script setup lang="ts">
import { useAppStore } from '@/stores/app'

const appStore = useAppStore()
</script>

<template>
  <el-container class="layout-container">
    <el-aside :width="appStore.sidebarCollapsed ? '64px' : '220px'">
      <el-menu
        :default-active="$route.path"
        :collapse="appStore.sidebarCollapsed"
        router
        background-color="#304156"
        text-color="#bfcbd9"
        active-text-color="#409eff"
      >
        <el-menu-item index="/dashboard">
          <el-icon><Odometer /></el-icon>
          <template #title>数据看板</template>
        </el-menu-item>
        <el-menu-item index="/users">
          <el-icon><User /></el-icon>
          <template #title>用户管理</template>
        </el-menu-item>
      </el-menu>
    </el-aside>
    <el-container>
      <el-header class="layout-header">
        <el-icon
          class="collapse-btn"
          @click="appStore.toggleSidebar"
        >
          <Fold v-if="!appStore.sidebarCollapsed" />
          <Expand v-else />
        </el-icon>
      </el-header>
      <el-main>
        <router-view />
      </el-main>
    </el-container>
  </el-container>
</template>

<style scoped>
.layout-container {
  height: 100vh;
}
.layout-header {
  display: flex;
  align-items: center;
  border-bottom: 1px solid #e6e6e6;
}
.collapse-btn {
  cursor: pointer;
  font-size: 20px;
}
</style>
```

**为什么这样做**：
- `ElContainer` + `ElAside` + `ElHeader` + `ElMain` 构成经典管理后台布局
- `ElMenu` 的 `router` 属性启用 vue-router 模式，点击菜单项自动跳转
- `collapse` 属性控制侧边栏折叠，折叠后宽度变窄只显示图标

#### 4.3.2 ElMenu 导航菜单

```vue
<script setup lang="ts">
import { useRoute } from 'vue-router'
import { Odometer, User, Setting, Document } from '@element-plus/icons-vue'

const route = useRoute()
</script>

<template>
  <el-menu
    :default-active="route.path"
    :collapse="false"
    router
    background-color="#304156"
    text-color="#bfcbd9"
    active-text-color="#409eff"
  >
    <el-menu-item index="/dashboard">
      <el-icon><Odometer /></el-icon>
      <template #title>数据看板</template>
    </el-menu-item>

    <el-sub-menu index="/system">
      <template #title>
        <el-icon><Setting /></el-icon>
        <span>系统管理</span>
      </template>
      <el-menu-item index="/users">
        <el-icon><User /></el-icon>
        <template #title>用户管理</template>
      </el-menu-item>
      <el-menu-item index="/roles">
        <el-icon><Document /></el-icon>
        <template #title>角色管理</template>
      </el-menu-item>
    </el-sub-menu>
  </el-menu>
</template>
```

**为什么这样做**：
- `el-sub-menu` 创建可展开的子菜单，适合多层级导航
- `router` 模式下 `index` 值对应路由路径，实现菜单与路由联动
- `default-active` 绑定当前路由路径，自动高亮当前菜单项

#### 4.3.3 ElTable 表格

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import type { FormInstance } from 'element-plus'

interface UserRecord {
  id: number
  name: string
  email: string
  role: string
  status: 'active' | 'inactive'
  createdAt: string
}

const tableData = ref<UserRecord[]>([
  { id: 1, name: '张三', email: 'zhangsan@example.com', role: 'admin', status: 'active', createdAt: '2026-01-15' },
  { id: 2, name: '李四', email: 'lisi@example.com', role: 'editor', status: 'active', createdAt: '2026-02-20' },
  { id: 3, name: '王五', email: 'wangwu@example.com', role: 'user', status: 'inactive', createdAt: '2026-03-10' },
  { id: 4, name: '赵六', email: 'zhaoliu@example.com', role: 'user', status: 'active', createdAt: '2026-04-05' },
])

const currentPage = ref(1)
const pageSize = ref(10)
const sortProp = ref('')
const sortOrder = ref('')

const pagedData = computed(() => {
  let data = [...tableData.value]
  if (sortProp.value) {
    data.sort((a, b) => {
      const aVal = a[sortProp.value as keyof UserRecord]
      const bVal = b[sortProp.value as keyof UserRecord]
      if (sortOrder.value === 'ascending') return aVal > bVal ? 1 : -1
      if (sortOrder.value === 'descending') return aVal < bVal ? 1 : -1
      return 0
    })
  }
  const start = (currentPage.value - 1) * pageSize.value
  return data.slice(start, start + pageSize.value)
})

function handleSortChange({ prop, order }: { prop: string; order: string }) {
  sortProp.value = prop
  sortOrder.value = order
}

function handlePageChange(page: number) {
  currentPage.value = page
}

function handleSizeChange(size: number) {
  pageSize.value = size
  currentPage.value = 1
}
</script>

<template>
  <el-table
    :data="pagedData"
    border
    stripe
    @sort-change="handleSortChange"
  >
    <el-table-column prop="id" label="ID" width="80" sortable />
    <el-table-column prop="name" label="姓名" width="120" />
    <el-table-column prop="email" label="邮箱" min-width="200" />
    <el-table-column prop="role" label="角色" width="120">
      <template #default="{ row }">
        <el-tag :type="row.role === 'admin' ? 'danger' : row.role === 'editor' ? 'warning' : 'info'">
          {{ row.role }}
        </el-tag>
      </template>
    </el-table-column>
    <el-table-column prop="status" label="状态" width="100">
      <template #default="{ row }">
        <el-tag :type="row.status === 'active' ? 'success' : 'info'">
          {{ row.status === 'active' ? '启用' : '禁用' }}
        </el-tag>
      </template>
    </el-table-column>
    <el-table-column prop="createdAt" label="创建时间" width="140" sortable />
    <el-table-column label="操作" width="180" fixed="right">
      <template #default="{ row }">
        <el-button type="primary" link @click="handleEdit(row)">编辑</el-button>
        <el-button type="danger" link @click="handleDelete(row.id)">删除</el-button>
      </template>
    </el-table-column>
  </el-table>
  <el-pagination
    v-model:current-page="currentPage"
    v-model:page-size="pageSize"
    :total="tableData.length"
    :page-sizes="[10, 20, 50]"
    layout="total, sizes, prev, pager, next, jumper"
    @current-change="handlePageChange"
    @size-change="handleSizeChange"
    style="margin-top: 16px; justify-content: flex-end"
  />
</template>
```

**为什么这样做**：
- `stripe` 斑马纹增强可读性，`border` 显示边框
- `sortable` 启用列排序，`@sort-change` 处理排序逻辑
- `#default` 插槽自定义列内容，如用 `ElTag` 显示状态标签
- `ElPagination` 配合表格实现分页，`v-model` 双向绑定当前页和每页条数
- `fixed="right"` 固定操作列，横向滚动时始终可见

#### 4.3.4 ElForm 表单

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue'
import type { FormInstance, FormRules } from 'element-plus'

interface UserForm {
  name: string
  email: string
  role: string
  status: 'active' | 'inactive'
}

const formRef = ref<FormInstance>()

const form = reactive<UserForm>({
  name: '',
  email: '',
  role: 'user',
  status: 'active',
})

const rules = reactive<FormRules<UserForm>>({
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 2, max: 20, message: '姓名长度2-20个字符', trigger: 'blur' },
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' },
  ],
  role: [
    { required: true, message: '请选择角色', trigger: 'change' },
  ],
})

async function handleSubmit() {
  const valid = await formRef.value?.validate()
  if (valid) {
    console.log('表单数据:', { ...form })
  }
}

function handleReset() {
  formRef.value?.resetFields()
}
</script>

<template>
  <el-form
    ref="formRef"
    :model="form"
    :rules="rules"
    label-width="80px"
  >
    <el-form-item label="姓名" prop="name">
      <el-input v-model="form.name" placeholder="请输入姓名" />
    </el-form-item>
    <el-form-item label="邮箱" prop="email">
      <el-input v-model="form.email" placeholder="请输入邮箱" />
    </el-form-item>
    <el-form-item label="角色" prop="role">
      <el-select v-model="form.role" placeholder="请选择角色">
        <el-option label="管理员" value="admin" />
        <el-option label="编辑者" value="editor" />
        <el-option label="普通用户" value="user" />
      </el-select>
    </el-form-item>
    <el-form-item label="状态" prop="status">
      <el-radio-group v-model="form.status">
        <el-radio value="active">启用</el-radio>
        <el-radio value="inactive">禁用</el-radio>
      </el-radio-group>
    </el-form-item>
    <el-form-item>
      <el-button type="primary" @click="handleSubmit">提交</el-button>
      <el-button @click="handleReset">重置</el-button>
    </el-form-item>
  </el-form>
</template>
```

**为什么这样做**：
- `:model` 绑定表单数据对象，`:rules` 绑定验证规则
- `prop` 属性将表单项与规则对应，`trigger` 指定触发验证的时机
- `validate()` 方法执行全表单验证，返回 Promise
- `resetFields()` 重置表单到初始值并清除验证状态

> ⚠️ **Element Plus 2.x** 中 `el-radio` 的 `label` 属性在较新版本中改为 `value` 属性，`label` 仅用于显示文本。使用时注意版本差异。

#### 4.3.5 ElDialog 对话框

```vue
<script setup lang="ts">
import { ref } from 'vue'

const dialogVisible = ref(false)
const dialogTitle = ref('新增用户')

function openDialog(mode: 'add' | 'edit') {
  dialogTitle.value = mode === 'add' ? '新增用户' : '编辑用户'
  dialogVisible.value = true
}

function handleClose() {
  dialogVisible.value = false
}

function handleConfirm() {
  dialogVisible.value = false
}

defineExpose({ openDialog })
</script>

<template>
  <el-dialog
    v-model="dialogVisible"
    :title="dialogTitle"
    width="500px"
    :before-close="handleClose"
    destroy-on-close
  >
    <el-form label-width="80px">
      <el-form-item label="姓名">
        <el-input placeholder="请输入姓名" />
      </el-form-item>
      <el-form-item label="邮箱">
        <el-input placeholder="请输入邮箱" />
      </el-form-item>
    </el-form>
    <template #footer>
      <el-button @click="handleClose">取消</el-button>
      <el-button type="primary" @click="handleConfirm">确定</el-button>
    </template>
  </el-dialog>
</template>
```

**为什么这样做**：
- `v-model` 控制对话框显示/隐藏
- `destroy-on-close` 关闭时销毁内部组件，避免残留数据
- `before-close` 处理关闭前的逻辑（如确认提示）
- `defineExpose` 暴露方法给父组件调用，实现父组件控制对话框打开

---

### 4.4 Vue Router 路由配置

#### 4.4.1 路由定义

```typescript
import { createRouter, createWebHistory } from 'vue-router'
import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/Login.vue'),
    meta: { title: '登录', requiresAuth: false },
  },
  {
    path: '/',
    component: () => import('@/layouts/AdminLayout.vue'),
    redirect: '/dashboard',
    meta: { requiresAuth: true },
    children: [
      {
        path: 'dashboard',
        name: 'Dashboard',
        component: () => import('@/views/Dashboard.vue'),
        meta: { title: '数据看板', icon: 'Odometer' },
      },
      {
        path: 'users',
        name: 'UserManage',
        component: () => import('@/views/UserManage.vue'),
        meta: { title: '用户管理', icon: 'User' },
      },
    ],
  },
]

const router = createRouter({
  history: createWebHistory(),
  routes,
})

export default router
```

**为什么这样做**：
- `createWebHistory` 使用 HTML5 History 模式，URL 无 `#` 号，更美观
- 嵌套 `children` 路由实现布局复用，子路由在父组件的 `<router-view />` 中渲染
- `redirect` 设置默认跳转
- 动态 `import()` 实现路由懒加载，按需加载页面组件

> ⚠️ **History 模式**需要服务器配置回退到 `index.html`，否则刷新页面会 404。开发时 Vite 自动处理，生产部署需配置 Nginx 等。

#### 4.4.2 路由守卫

```typescript
import { useUserStore } from '@/stores/user'

router.beforeEach((to, _from, next) => {
  const userStore = useUserStore()

  document.title = `${to.meta.title || '管理后台'} - Vue Admin`

  if (to.meta.requiresAuth && !userStore.isLoggedIn) {
    next({ name: 'Login', query: { redirect: to.fullPath } })
  } else if (to.name === 'Login' && userStore.isLoggedIn) {
    next({ name: 'Dashboard' })
  } else {
    next()
  }
})
```

**为什么这样做**：
- `beforeEach` 全局前置守卫，每次路由跳转前执行
- 未登录用户访问需认证页面时，重定向到登录页并携带原始路径
- 已登录用户访问登录页时，重定向到首页
- `meta.requiresAuth` 标记需要认证的路由

---

## 五、完整页面实现

### 5.1 入口文件

```typescript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'
import ElementPlus from 'element-plus'
import zhCn from 'element-plus/es/locale/lang/zh-cn'
import 'element-plus/dist/index.css'
import * as ElementPlusIconsVue from '@element-plus/icons-vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)

app.use(pinia)
app.use(router)
app.use(ElementPlus, { locale: zhCn })

for (const [key, component] of Object.entries(ElementPlusIconsVue)) {
  app.component(key, component)
}

app.mount('#app')
```

**为什么这样做**：
- `locale: zhCn` 设置 Element Plus 为中文语言包
- 全局注册 Element Plus 图标组件，方便在模板中直接使用
- Pinia 持久化插件在 `createPinia()` 后注册

### 5.2 根组件

```vue
<script setup lang="ts">
</script>

<template>
  <router-view />
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>
```

### 5.3 登录页

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useUserStore } from '@/stores/user'
import type { FormInstance, FormRules } from 'element-plus'
import { ElMessage } from 'element-plus'

const router = useRouter()
const route = useRoute()
const userStore = useUserStore()

const formRef = ref<FormInstance>()
const loading = ref(false)

const form = reactive({
  username: '',
  password: '',
})

const rules = reactive<FormRules>({
  username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
  password: [{ required: true, message: '请输入密码', trigger: 'blur' }],
})

async function handleLogin() {
  const valid = await formRef.value?.validate()
  if (!valid) return

  loading.value = true
  try {
    if (form.username === 'admin' && form.password === 'admin123') {
      userStore.setToken('mock-jwt-token-2026')
      userStore.setUserInfo({
        id: 1,
        username: 'admin',
        avatar: '',
        roles: ['admin'],
      })
      ElMessage.success('登录成功')
      const redirect = (route.query.redirect as string) || '/dashboard'
      router.push(redirect)
    } else {
      ElMessage.error('用户名或密码错误')
    }
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="login-container">
    <el-card class="login-card" shadow="hover">
      <template #header>
        <h2 class="login-title">Vue Admin 管理后台</h2>
      </template>
      <el-form ref="formRef" :model="form" :rules="rules" label-width="0">
        <el-form-item prop="username">
          <el-input
            v-model="form.username"
            placeholder="用户名: admin"
            prefix-icon="User"
            size="large"
          />
        </el-form-item>
        <el-form-item prop="password">
          <el-input
            v-model="form.password"
            type="password"
            placeholder="密码: admin123"
            prefix-icon="Lock"
            size="large"
            show-password
            @keyup.enter="handleLogin"
          />
        </el-form-item>
        <el-form-item>
          <el-button
            type="primary"
            size="large"
            :loading="loading"
            style="width: 100%"
            @click="handleLogin"
          >
            登 录
          </el-button>
        </el-form-item>
      </el-form>
    </el-card>
  </div>
</template>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
.login-card {
  width: 420px;
}
.login-title {
  text-align: center;
  margin: 0;
  color: #303133;
}
</style>
```

### 5.4 数据看板

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue'

const stats = ref([
  { title: '用户总数', value: 12846, icon: 'User', color: '#409eff' },
  { title: '今日活跃', value: 3256, icon: 'TrendCharts', color: '#67c23a' },
  { title: '订单数量', value: 8642, icon: 'ShoppingCart', color: '#e6a23c' },
  { title: '收入总额', value: 256800, icon: 'Money', color: '#f56c6c' },
])

const recentActivities = ref([
  { user: '张三', action: '创建了新用户', time: '5分钟前' },
  { user: '李四', action: '修改了角色权限', time: '15分钟前' },
  { user: '王五', action: '导出了数据报表', time: '1小时前' },
  { user: '赵六', action: '更新了系统配置', time: '2小时前' },
])

onMounted(() => {
  console.log('Dashboard mounted')
})
</script>

<template>
  <div class="dashboard">
    <h2 class="page-title">数据看板</h2>
    <el-row :gutter="20">
      <el-col :span="6" v-for="stat in stats" :key="stat.title">
        <el-card shadow="hover" class="stat-card">
          <div class="stat-content">
            <div class="stat-info">
              <p class="stat-title">{{ stat.title }}</p>
              <p class="stat-value" :style="{ color: stat.color }">
                {{ stat.value.toLocaleString() }}
              </p>
            </div>
            <el-icon :size="48" :style="{ color: stat.color }">
              <component :is="stat.icon" />
            </el-icon>
          </div>
        </el-card>
      </el-col>
    </el-row>
    <el-card shadow="hover" style="margin-top: 20px">
      <template #header>
        <span>最近活动</span>
      </template>
      <el-table :data="recentActivities" stripe>
        <el-table-column prop="user" label="用户" width="120" />
        <el-table-column prop="action" label="操作" />
        <el-table-column prop="time" label="时间" width="160" />
      </el-table>
    </el-card>
  </div>
</template>

<style scoped>
.page-title {
  margin-bottom: 20px;
  color: #303133;
}
.stat-card {
  margin-bottom: 20px;
}
.stat-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.stat-title {
  font-size: 14px;
  color: #909399;
  margin-bottom: 8px;
}
.stat-value {
  font-size: 28px;
  font-weight: bold;
}
</style>
```

### 5.5 用户管理页

```vue
<script setup lang="ts">
import { ref, reactive } from 'vue'
import type { FormInstance, FormRules } from 'element-plus'
import { ElMessage, ElMessageBox } from 'element-plus'

interface UserRecord {
  id: number
  name: string
  email: string
  role: string
  status: 'active' | 'inactive'
  createdAt: string
}

const tableData = ref<UserRecord[]>([
  { id: 1, name: '张三', email: 'zhangsan@example.com', role: 'admin', status: 'active', createdAt: '2026-01-15' },
  { id: 2, name: '李四', email: 'lisi@example.com', role: 'editor', status: 'active', createdAt: '2026-02-20' },
  { id: 3, name: '王五', email: 'wangwu@example.com', role: 'user', status: 'inactive', createdAt: '2026-03-10' },
  { id: 4, name: '赵六', email: 'zhaoliu@example.com', role: 'user', status: 'active', createdAt: '2026-04-05' },
  { id: 5, name: '孙七', email: 'sunqi@example.com', role: 'editor', status: 'active', createdAt: '2026-04-12' },
])

const dialogVisible = ref(false)
const dialogTitle = ref('新增用户')
const formRef = ref<FormInstance>()
const searchKeyword = ref('')

const form = reactive({
  id: 0,
  name: '',
  email: '',
  role: 'user',
  status: 'active' as 'active' | 'inactive',
})

const rules = reactive<FormRules>({
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' },
  ],
  role: [{ required: true, message: '请选择角色', trigger: 'change' }],
})

const filteredData = ref(tableData.value)

function handleSearch() {
  const keyword = searchKeyword.value.toLowerCase()
  filteredData.value = tableData.value.filter(
    (u) =>
      u.name.toLowerCase().includes(keyword) ||
      u.email.toLowerCase().includes(keyword)
  )
}

function handleAdd() {
  dialogTitle.value = '新增用户'
  Object.assign(form, { id: 0, name: '', email: '', role: 'user', status: 'active' })
  dialogVisible.value = true
}

function handleEdit(row: UserRecord) {
  dialogTitle.value = '编辑用户'
  Object.assign(form, { ...row })
  dialogVisible.value = true
}

async function handleDelete(id: number) {
  await ElMessageBox.confirm('确定删除该用户吗？', '提示', {
    type: 'warning',
  })
  tableData.value = tableData.value.filter((u) => u.id !== id)
  filteredData.value = filteredData.value.filter((u) => u.id !== id)
  ElMessage.success('删除成功')
}

async function handleSubmit() {
  const valid = await formRef.value?.validate()
  if (!valid) return

  if (form.id) {
    const index = tableData.value.findIndex((u) => u.id === form.id)
    if (index !== -1) {
      tableData.value[index] = { ...form } as UserRecord
    }
    ElMessage.success('更新成功')
  } else {
    const newId = Math.max(...tableData.value.map((u) => u.id)) + 1
    tableData.value.push({
      ...form,
      id: newId,
      createdAt: new Date().toISOString().split('T')[0],
    } as UserRecord)
    ElMessage.success('新增成功')
  }
  filteredData.value = [...tableData.value]
  dialogVisible.value = false
}
</script>

<template>
  <div class="user-manage">
    <h2 class="page-title">用户管理</h2>
    <el-card shadow="hover">
      <div class="toolbar">
        <el-input
          v-model="searchKeyword"
          placeholder="搜索用户名/邮箱"
          style="width: 300px"
          clearable
          prefix-icon="Search"
          @keyup.enter="handleSearch"
          @clear="handleSearch"
        />
        <el-button type="primary" icon="Plus" @click="handleAdd">新增用户</el-button>
      </div>
      <el-table :data="filteredData" border stripe>
        <el-table-column prop="id" label="ID" width="80" />
        <el-table-column prop="name" label="姓名" width="120" />
        <el-table-column prop="email" label="邮箱" min-width="200" />
        <el-table-column prop="role" label="角色" width="120">
          <template #default="{ row }">
            <el-tag :type="row.role === 'admin' ? 'danger' : row.role === 'editor' ? 'warning' : 'info'">
              {{ row.role === 'admin' ? '管理员' : row.role === 'editor' ? '编辑者' : '用户' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="status" label="状态" width="100">
          <template #default="{ row }">
            <el-tag :type="row.status === 'active' ? 'success' : 'info'">
              {{ row.status === 'active' ? '启用' : '禁用' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="createdAt" label="创建时间" width="140" />
        <el-table-column label="操作" width="180" fixed="right">
          <template #default="{ row }">
            <el-button type="primary" link @click="handleEdit(row)">编辑</el-button>
            <el-button type="danger" link @click="handleDelete(row.id)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="500px"
      destroy-on-close
    >
      <el-form ref="formRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="姓名" prop="name">
          <el-input v-model="form.name" placeholder="请输入姓名" />
        </el-form-item>
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="form.email" placeholder="请输入邮箱" />
        </el-form-item>
        <el-form-item label="角色" prop="role">
          <el-select v-model="form.role" placeholder="请选择角色">
            <el-option label="管理员" value="admin" />
            <el-option label="编辑者" value="editor" />
            <el-option label="用户" value="user" />
          </el-select>
        </el-form-item>
        <el-form-item label="状态" prop="status">
          <el-radio-group v-model="form.status">
            <el-radio value="active">启用</el-radio>
            <el-radio value="inactive">禁用</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<style scoped>
.page-title {
  margin-bottom: 20px;
  color: #303133;
}
.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}
</style>
```

---

## 六、运行与验证

### 6.1 启动开发服务器

```bash
npm run dev
```

预期输出：

```
  VITE v8.0.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: http://192.168.x.x:5173/
```

### 6.2 验证步骤

1. 浏览器自动打开 http://localhost:5173
2. 进入登录页，输入用户名 `admin`，密码 `admin123`，点击登录
3. 登录成功后跳转到数据看板页面，查看统计卡片和活动列表
4. 点击左侧菜单「用户管理」，查看用户列表
5. 点击「新增用户」按钮，填写表单并提交，验证新增功能
6. 点击「编辑」按钮，修改用户信息并提交，验证编辑功能
7. 点击「删除」按钮，确认删除，验证删除功能
8. 在搜索框输入关键词，验证搜索过滤功能
9. 刷新页面，验证 Pinia 持久化（token 未丢失，无需重新登录）
10. 点击侧边栏折叠按钮，验证布局自适应

### 6.3 构建生产版本

```bash
npm run build
npm run preview
```

`npm run build` 生成 `dist/` 目录，`npm run preview` 在本地预览生产构建。

---

## 七、常见问题

### 7.1 `@` 路径别名报错

**问题**：导入 `@/stores/user` 时 TypeScript 报错"找不到模块"。

**解决**：确保 `tsconfig.json` 中 `paths` 和 `vite.config.ts` 中 `resolve.alias` 配置一致，且 IDE 已重启 TypeScript 服务。

### 7.2 Element Plus 样式未生效

**问题**：组件渲染但无样式。

**解决**：确认 `main.ts` 中导入了 `element-plus/dist/index.css`，或确认自动导入插件配置正确。

### 7.3 Pinia 持久化数据未更新

**问题**：修改 Store 数据后 localStorage 中数据未同步。

**解决**：检查 `persist.pick` 是否包含了需要持久化的字段，确保字段名与 Store 中定义一致。

### 7.4 Vue Router 刷新 404

**问题**：开发环境正常，部署后刷新页面 404。

**解决**：服务器需配置所有路由回退到 `index.html`。Nginx 配置示例：

```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

### 7.5 `el-radio` 的 `value` vs `label` 属性

**问题**：`el-radio` 绑定值不生效。

**解决**：Element Plus 2.7+ 中 `el-radio` 使用 `value` 属性绑定值，`label` 仅用于显示文本。旧版本使用 `label` 绑定值。

> ⚠️ 此为版本差异问题，升级 Element Plus 时需注意。

### 7.6 Pinia 3.x 从 2.x 升级问题

**问题**：从 Pinia 2.x 升级到 3.x 后项目报错。

**解决**：Pinia 3.x 移除了部分废弃API，`mapState`、`mapActions` 等选项式辅助函数可能不再支持。推荐使用组合式写法（`useXxxStore()`）替代。详细变更参考 [Pinia 迁移指南](https://pinia.vuejs.org/)。

---

## 八、学习要点总结

| 技术点 | 本案例中的使用 | 官方文档 |
|--------|---------------|----------|
| Vue 3 组合式API | `<script setup>`、ref/reactive、computed/watch、生命周期钩子 | [vuejs.org/api](https://vuejs.org/api/) |
| TypeScript | 接口定义、泛型、类型守卫、FormRules 类型 | [typescriptlang.org](https://www.typescriptlang.org/) |
| Vite | 项目创建、路径别名、自动导入插件、开发服务器 | [vite.dev](https://vite.dev/) |
| Pinia | defineStore（setup/options语法）、actions/getters、持久化 | [pinia.vuejs.org](https://pinia.vuejs.org/) |
| Element Plus | ElContainer布局、ElMenu菜单、ElTable表格、ElForm表单、ElDialog对话框、ElPagination分页 | [element-plus.org](https://element-plus.org/) |
| Vue Router | 路由配置、嵌套路由、懒加载、导航守卫、路由元信息 | [router.vuejs.org](https://router.vuejs.org/) |

### 核心知识图谱

```
Vue 3 组合式API
├── 响应式基础：ref / reactive
├── 计算属性：computed
├── 侦听器：watch / watchEffect
├── 生命周期：onMounted / onUnmounted
└── 语法糖：<script setup>

Pinia 状态管理
├── 定义 Store：defineStore (setup / options)
├── 状态：state / ref
├── 计算属性：getters / computed
├── 操作：actions / 函数
└── 持久化：pinia-plugin-persistedstate

Element Plus 组件
├── 布局：ElContainer / ElAside / ElHeader / ElMain
├── 导航：ElMenu / ElSubMenu / ElMenuItem
├── 数据：ElTable / ElPagination / ElTag
├── 表单：ElForm / ElFormItem / ElInput / ElSelect / ElRadio
└── 反馈：ElDialog / ElMessage / ElMessageBox

Vue Router 路由
├── 配置：createRouter / createWebHistory
├── 嵌套：children / <router-view>
├── 懒加载：动态 import()
├── 守卫：beforeEach / meta
└── 编程式导航：router.push / router.replace
```

---

[← 上一篇](01-电商产品展示页.md) | [返回目录](../README.md)

> 文档更新时间：2026-04-30
> 维护者：镜星人工智能科技团队
