# Angular框架

> **Angular框架**：Google 企业级前端框架，Signal 组件范式，完整开发工具链

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Angular](https://angular.dev/)

---

## 一、Angular是什么

### 1.1 定义
Angular 是由 Google 主导开发的企业级前端框架，采用 TypeScript 编写，提供完整的开发工具链和设计规范。Angular 19/20 引入了 Signal API、zoneless 变更检测等现代特性，在保持企业级能力的同时大幅提升了开发体验和运行时性能。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| Signal API | Angular 19+ 引入 Signal 响应式原语，细粒度变更追踪 |
| Zoneless 变更检测 | 无需 Zone.js，基于 Signal 的自动变更检测 |
| 完整工具链 | CLI、路由、表单、HTTP、测试等开箱即用 |
| 依赖注入 | 强大的 DI 系统，服务可测试、可复用 |
| TypeScript 优先 | 框架本身和项目均使用 TypeScript，类型安全 |
| RxJS 集成 | 响应式编程处理异步数据流 |
| 服务端渲染 | 内置 SSR/SSG 支持，提升首屏性能和 SEO |
| 独立组件 | Standalone Components，无需 NgModule |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 企业级应用 | 大型团队协作，需要规范和约束的项目 |
| 管理后台 | 复杂表单、数据表格、权限管理等场景 |
| 金融系统 | 强类型保障、完整测试支持、长期维护 |
| 电商平台 | 模块化架构、懒加载、SSR 支持 |
| 内部工具 | CLI 快速生成、Material 组件库开箱即用 |
| 长期项目 | Google 长期支持，6 个月一个大版本 |

---

## 二、核心概念

### 2.1 组件（Components）
Angular 组件是应用的构建块，使用 `@Component` 装饰器定义，支持 Standalone 模式：

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <h2>计数器: {{ count() }}</h2>
    <button (click)="increment()">+1</button>
    <button (click)="decrement()">-1</button>
    <button (click)="reset()">重置</button>
  `
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update(v => v + 1);
  }

  decrement() {
    this.count.update(v => v - 1);
  }

  reset() {
    this.count.set(0);
  }
}
```

### 2.2 Signal（信号）
Signal 是 Angular 19+ 引入的响应式原语，提供细粒度的变更追踪：

```typescript
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-price',
  standalone: true,
  template: `
    <p>单价: ¥{{ price() }}</p>
    <p>数量: {{ quantity() }}</p>
    <p>总价: ¥{{ total() }}</p>
    <button (click)="add()">增加数量</button>
  `
})
export class PriceComponent {
  price = signal(99.9);
  quantity = signal(1);
  total = computed(() => this.price() * this.quantity());

  constructor() {
    effect(() => {
      console.log(`总价更新: ¥${this.total()}`);
    });
  }

  add() {
    this.quantity.update(v => v + 1);
  }
}
```

| Signal API | 说明 |
|------------|------|
| signal() | 创建可写信号 |
| computed() | 创建计算信号（只读派生值） |
| effect() | 创建副作用，自动追踪依赖 |
| .set() | 直接设置信号值 |
| .update() | 基于当前值更新信号 |
| .mutate() | 就地修改信号值（对象/数组） |

### 2.3 依赖注入（Dependency Injection）
Angular 的 DI 系统是框架核心特性，支持服务注入、层级注入和树摇优化：

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private apiUrl = 'https://api.example.com/users';

  getUsers() {
    return this.http.get(this.apiUrl);
  }

  getUser(id: number) {
    return this.http.get(`${this.apiUrl}/${id}`);
  }

  createUser(data: any) {
    return this.http.post(this.apiUrl, data);
  }
}
```

在组件中使用：
```typescript
import { Component, inject } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-list',
  standalone: true,
  template: `
    @for (user of users(); track user.id) {
      <div>{{ user.name }} - {{ user.email }}</div>
    } @empty {
      <p>暂无用户数据</p>
    }
  `
})
export class UserListComponent {
  private userService = inject(UserService);
  users = signal<any[]>([]);

  ngOnInit() {
    this.userService.getUsers().subscribe({
      next: (data: any) => this.users.set(data),
      error: (err: any) => console.error(err)
    });
  }
}
```

### 2.4 RxJS（响应式编程）
RxJS 是 Angular 处理异步操作的核心库，广泛用于 HTTP 请求、事件处理、状态管理：

```typescript
import { Component, OnInit } from '@angular/core';
import { FormControl } from '@angular/forms';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  standalone: true,
  template: `
    <input [formControl]="searchControl" placeholder="搜索用户..." />
    @for (user of users(); track user.id) {
      <div>{{ user.name }}</div>
    }
  `
})
export class SearchComponent implements OnInit {
  searchControl = new FormControl('');
  users = signal<any[]>([]);

  ngOnInit() {
    this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => this.userService.search(term))
    ).subscribe(results => this.users.set(results));
  }
}
```

### 2.5 模块与路由
Angular 19+ 推荐 Standalone 组件，但路由配置仍是核心：

```typescript
import { provideRouter } from '@angular/router';
import { Routes } from '@angular/router';

const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', loadComponent: () => import('./user-list.component') },
  { path: 'users/:id', loadComponent: () => import('./user-detail.component') },
  { path: 'admin', loadChildren: () => import('./admin/routes') },
  { path: '**', component: NotFoundComponent }
];

bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)]
});
```

---

## 三、快速开始

### 3.1 安装 Angular CLI
```bash
npm install -g @angular/cli
ng version
```

### 3.2 创建项目
```bash
ng new my-app --standalone --style=scss --routing --ssr
cd my-app
```

### 3.3 开发与构建
```bash
ng serve
ng build
ng test
ng generate component user-list
ng generate service user
ng generate guard auth
ng generate interceptor http
```

### 3.4 完整示例
```typescript
import { Component, signal, computed } from '@angular/core';
import { FormsModule } from '@angular/forms';

interface Todo {
  id: number;
  text: string;
  done: boolean;
}

@Component({
  selector: 'app-todo',
  standalone: true,
  imports: [FormsModule],
  template: `
    <h1>待办事项 ({{ remaining() }} 项未完成)</h1>

    <input [(ngModel)]="newTodo" (keyup.enter)="addTodo()" placeholder="添加待办..." />

    @for (todo of todos(); track todo.id) {
      <div [style.opacity]="todo.done ? 0.5 : 1">
        <input type="checkbox" [checked]="todo.done" (change)="toggle(todo.id)" />
        <span>{{ todo.text }}</span>
        <button (click)="remove(todo.id)">删除</button>
      </div>
    } @empty {
      <p>暂无待办事项</p>
    }
  `
})
export class TodoComponent {
  newTodo = '';
  todos = signal<Todo[]>([]);
  remaining = computed(() => this.todos().filter(t => !t.done).length);

  addTodo() {
    const text = this.newTodo.trim();
    if (!text) return;
    this.todos.update(todos => [
      ...todos,
      { id: Date.now(), text, done: false }
    ]);
    this.newTodo = '';
  }

  toggle(id: number) {
    this.todos.update(todos =>
      todos.map(t => t.id === id ? { ...t, done: !t.done } : t)
    );
  }

  remove(id: number) {
    this.todos.update(todos => todos.filter(t => t.id !== id));
  }
}
```

---

## 四、与React/Vue对比

| 特性 | Angular | React | Vue |
|------|---------|-------|-----|
| 类型 | 完整框架 | UI 库 | 渐进式框架 |
| 语言 | TypeScript 优先 | JavaScript + TS | JavaScript + TS |
| 响应式 | Signal + Zone.js | Hooks + setState | Proxy 响应式 |
| 模板 | HTML 模板 + 语法 | JSX | HTML 模板 |
| 变更检测 | Signal/Zone.js | 虚拟 DOM diff | 虚拟 DOM diff |
| 依赖注入 | 内置 DI 系统 | 无（需第三方） | 无（需第三方） |
| 表单处理 | 内置响应式表单 | 需第三方（React Hook Form） | 需第三方（VeeValidate） |
| 路由 | @angular/router | React Router | Vue Router |
| 状态管理 | RxJS/Signal | Redux/Zustand | Pinia |
| CLI | Angular CLI（官方） | Vite/Create React App | Vite/Create Vue |
| 学习曲线 | 较陡峭 | 中等 | 较平缓 |
| 适合团队 | 大型企业团队 | 灵活团队 | 中小团队 |
| 背后支持 | Google | Meta | 尤雨溪/社区 |

---

## 五、适用场景

### 5.1 企业级中后台
Angular 的完整工具链、强类型约束和 DI 系统使其成为企业级中后台应用的首选：

- 复杂表单：响应式表单 + 表单验证
- 权限管理：路由守卫 + 拦截器
- 数据表格：Material Table / CDK
- 国际化：@angular/localize

### 5.2 大型团队协作
- 强约束的架构规范
- 统一的代码风格（CLI 生成）
- 完善的测试支持（Jasmine/Jest + Karma）
- 长期维护保障（Google LTS）

### 5.3 不适合场景
- 轻量级静态页面（推荐 Astro/Vite）
- 快速原型验证（推荐 Vue/React）
- 小型团队项目（Angular 学习成本较高）

---

## 六、学习资源

- [Angular 官方文档](https://angular.dev/)
- [Angular 教程](https://angular.dev/tutorials)
- [Angular Material](https://material.angular.io/)
- [Angular GitHub](https://github.com/angular/angular)
- [Angular University](https://angular-university.io/)
- [RxJS 官方文档](https://rxjs.dev/)

---

[← 上一篇](09-HTMX超媒体框架.md) | [下一篇 →](11-Remix框架.md) | [返回目录](../README.md)
