# Element Plus组件库

> **Element Plus组件库**：Vue 3 企业级 UI 组件库，饿了么团队开发，Composition API 重写

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Element Plus](https://element-plus.org/)

---

## 一、Element Plus是什么

### 1.1 定义
Element Plus 是由饿了么前端团队开发的 Vue 3 企业级 UI 组件库，是 Element UI 的 Vue 3 版本。Element Plus 使用 Composition API 全面重写，支持 TypeScript，提供 60+ 高质量组件，是 Vue 生态中最流行的 UI 组件库之一。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Vue 3 原生 | 基于 Composition API 开发，完全拥抱 Vue 3 |
| TypeScript | 完整类型定义，类型安全开发 |
| 按需引入 | 支持 Tree-shaking 和自动导入，减少包体积 |
| 主题定制 | CSS 变量 + SCSS 变量双重定制方案 |
| 国际化 | 内置多语言支持，可扩展 |
| 暗色模式 | 内置暗色主题，CSS 变量一键切换 |
| 无障碍 | 遵循 WAI-ARIA 标准 |
| SSR 支持 | 支持 Nuxt 3 等服务端渲染框架 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| Vue 3 中后台 | 管理后台、数据面板、运营平台 |
| 企业应用 | ERP、CRM、OA 等企业级应用 |
| 表单密集 | 复杂表单验证、动态表单 |
| 数据展示 | 表格、树形控件、描述列表 |
| 快速开发 | 开箱即用组件，快速搭建页面 |
| Vue 2 迁移 | Element UI → Element Plus 迁移路径清晰 |

---

## 二、核心概念

### 2.1 组件体系
Element Plus 提供完整的企业级组件体系：

| 分类 | 组件 | 说明 |
|------|------|------|
| 基础 | Button、Link、Icon、Scrollbar | 基础交互元素 |
| 布局 | Layout、Container、Row、Col、Space | 页面布局 |
| 导航 | Menu、Tabs、Breadcrumb、Steps、Dropdown | 导航引导 |
| 数据录入 | Form、Input、Select、DatePicker、Upload | 表单输入 |
| 数据展示 | Table、Tree、Tag、Badge、Avatar | 数据展示 |
| 反馈 | Dialog、Message、Notification、Drawer | 操作反馈 |
| 其他 | ConfigProvider、Locale | 全局配置 |

### 2.2 主题定制
Element Plus 支持两种主题定制方式：

**CSS 变量方式（推荐）：**
```css
:root {
  --el-color-primary: #409eff;
  --el-color-success: #67c23a;
  --el-color-warning: #e6a23c;
  --el-color-danger: #f56c6c;
  --el-color-info: #909399;
  --el-border-radius-base: 4px;
  --el-font-size-base: 14px;
}
```

运行时切换主题：
```typescript
import { useCssVar } from '@vueuse/core';

const el = document.documentElement;
const primaryVar = useCssVar('--el-color-primary', el);
primaryVar.value = '#722ed1';
```

**SCSS 变量方式：**
```scss
$--color-primary: #722ed1;
$--color-success: #52c41a;
$--border-radius-base: 6px;

@use "element-plus/theme-chalk/src/index" as *;
```

暗色模式：
```html
<html class="dark">
```

```typescript
import { useDark, useToggle } from '@vueuse/core';

const isDark = useDark();
const toggleDark = useToggle(isDark);
```

### 2.3 按需引入
Element Plus 支持多种按需引入方式：

**自动导入（推荐）：**
```bash
npm install -D unplugin-vue-components unplugin-auto-import
```

```typescript
import { defineConfig } from 'vite';
import AutoImport from 'unplugin-auto-import/vite';
import Components from 'unplugin-vue-components/vite';
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers';

export default defineConfig({
  plugins: [
    AutoImport({
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
});
```

**手动按需引入：**
```typescript
import { ElButton, ElTable, ElForm } from 'element-plus';
import 'element-plus/es/components/button/style/css';
import 'element-plus/es/components/table/style/css';
```

### 2.4 国际化
Element Plus 默认中文，可切换为其他语言：

```typescript
import { createApp } from 'vue';
import ElementPlus from 'element-plus';
import zhCn from 'element-plus/es/locale/lang/zh-cn';
import en from 'element-plus/es/locale/lang/en';

const app = createApp(App);
app.use(ElementPlus, { locale: zhCn });
```

局部切换：
```vue
<template>
  <el-config-provider :locale="locale">
    <App />
  </el-config-provider>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import zhCn from 'element-plus/es/locale/lang/zh-cn';
import en from 'element-plus/es/locale/lang/en';

const locale = ref(zhCn);
</script>
```

---

## 三、安装与使用

### 3.1 安装
```bash
npm install element-plus @element-plus/icons-vue
```

### 3.2 完整引入
```typescript
import { createApp } from 'vue';
import ElementPlus from 'element-plus';
import 'element-plus/dist/index.css';
import * as ElementPlusIconsVue from '@element-plus/icons-vue';
import App from './App.vue';

const app = createApp(App);
app.use(ElementPlus);

for (const [key, component] of Object.entries(ElementPlusIconsVue)) {
  app.component(key, component);
}

app.mount('#app');
```

### 3.3 表格组件
```vue
<template>
  <el-table :data="tableData" stripe border style="width: 100%">
    <el-table-column prop="name" label="姓名" width="120" />
    <el-table-column prop="email" label="邮箱" />
    <el-table-column prop="role" label="角色" width="120">
      <template #default="{ row }">
        <el-tag :type="row.role === 'admin' ? 'danger' : 'info'">
          {{ row.role === 'admin' ? '管理员' : '用户' }}
        </el-tag>
      </template>
    </el-table-column>
    <el-table-column prop="status" label="状态" width="100">
      <template #default="{ row }">
        <el-switch v-model="row.status" />
      </template>
    </el-table-column>
    <el-table-column label="操作" width="180">
      <template #default="{ row }">
        <el-button size="small" @click="handleEdit(row)">编辑</el-button>
        <el-button size="small" type="danger" @click="handleDelete(row)">删除</el-button>
      </template>
    </el-table-column>
  </el-table>
</template>

<script setup lang="ts">
import { ref } from 'vue';

interface User {
  name: string;
  email: string;
  role: string;
  status: boolean;
}

const tableData = ref<User[]>([
  { name: '张三', email: 'zhangsan@example.com', role: 'admin', status: true },
  { name: '李四', email: 'lisi@example.com', role: 'user', status: false },
]);

const handleEdit = (row: User) => {
  console.log('编辑', row);
};

const handleDelete = (row: User) => {
  console.log('删除', row);
};
</script>
```

### 3.4 表单组件
```vue
<template>
  <el-form :model="form" :rules="rules" ref="formRef" label-width="80px">
    <el-form-item label="姓名" prop="name">
      <el-input v-model="form.name" placeholder="请输入姓名" />
    </el-form-item>
    <el-form-item label="邮箱" prop="email">
      <el-input v-model="form.email" placeholder="请输入邮箱" />
    </el-form-item>
    <el-form-item label="角色" prop="role">
      <el-select v-model="form.role" placeholder="请选择角色">
        <el-option label="管理员" value="admin" />
        <el-option label="编辑" value="editor" />
        <el-option label="用户" value="user" />
      </el-select>
    </el-form-item>
    <el-form-item label="生日" prop="birthday">
      <el-date-picker v-model="form.birthday" type="date" placeholder="选择日期" />
    </el-form-item>
    <el-form-item>
      <el-button type="primary" @click="submitForm">提交</el-button>
      <el-button @click="resetForm">重置</el-button>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue';
import type { FormInstance, FormRules } from 'element-plus';
import { ElMessage } from 'element-plus';

const formRef = ref<FormInstance>();

const form = reactive({
  name: '',
  email: '',
  role: '',
  birthday: '',
});

const rules: FormRules = {
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入有效邮箱', trigger: 'blur' },
  ],
  role: [{ required: true, message: '请选择角色', trigger: 'change' }],
};

const submitForm = async () => {
  const valid = await formRef.value?.validate();
  if (valid) {
    ElMessage.success('提交成功');
  }
};

const resetForm = () => {
  formRef.value?.resetFields();
};
</script>
```

---

## 四、与Ant Design Vue对比

| 特性 | Element Plus | Ant Design Vue |
|------|-------------|----------------|
| Vue 版本 | Vue 3 专属 | Vue 3 专属 |
| 样式方案 | CSS 变量 + SCSS | CSS-in-JS |
| 主题定制 | CSS 变量 / SCSS 变量 | Design Token |
| 组件数量 | 60+ | 60+ |
| 设计风格 | Element 设计规范 | Ant Design 规范 |
| 暗色模式 | CSS 变量切换 | 内置暗色算法 |
| 按需引入 | unplugin 自动导入 | unplugin 自动导入 |
| TypeScript | 完整类型 | 完整类型 |
| 国际化 | 内置多语言 | 内置多语言 |
| 表单方案 | el-form + rules | a-form + rules |
| 表格方案 | el-table | a-table |
| 学习曲线 | 较低 | 中等 |
| 社区规模 | Vue 生态最大 | Vue 生态第二 |
| 背后团队 | 饿了么/社区 | 蚂蚁/社区 |
| Pro 组件 | 无官方 Pro | 无官方 Pro |

---

## 五、适用场景

### 5.1 最佳场景
- **Vue 3 中后台**：最成熟的 Vue 3 UI 方案
- **快速开发**：开箱即用，配置驱动
- **Element UI 迁移**：从 Vue 2 + Element UI 平滑升级
- **表单密集**：完善的表单验证和布局

### 5.2 常见搭配
- **Vue Router**：路由管理
- **Pinia**：状态管理
- **VueUse**：组合式工具函数
- **Vite**：构建工具
- **unplugin**：自动导入

### 5.3 不适合场景
- React 项目（推荐 Ant Design）
- 轻量级项目（推荐 Naive UI 或 Headless UI）
- 需要极致定制外观（推荐 Headless 方案）

---

## 六、学习资源

- [Element Plus 官方文档](https://element-plus.org/zh-CN/)
- [Element Plus 组件列表](https://element-plus.org/zh-CN/component/overview.html)
- [Element Plus GitHub](https://github.com/element-plus/element-plus)
- [Element Plus Playground](https://element-plus.run/)
- [Element Plus Icons](https://element-plus.org/zh-CN/component/icon.html)
- [Element Plus 最佳实践](https://element-plus.org/zh-CN/guide/quickstart.html)

---

[← 上一篇](09-Ant Design组件库.md) | [下一篇 →](11-ECharts数据可视化.md) | [返回目录](../README.md)
