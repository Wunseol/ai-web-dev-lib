# TypeScript详解

> **TypeScript详解**：JavaScript超集与静态类型系统

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[TypeScript官网](https://www.typescriptlang.org/)

TypeScript是JavaScript的超集，添加了静态类型系统，提供更好的代码提示和错误检查。

---

## 一、是什么

TypeScript是由微软开发的开源编程语言，是JavaScript的超集，添加了可选的静态类型和基于类的面向对象编程。

### 应用场景

| 场景 | 说明 |
|------|------|
| 大型项目 | 类型安全、代码提示 |
| 团队协作 | 接口定义、代码规范 |
| 前端框架 | React、Vue、Angular |
| Node.js | 后端开发 |
| 工具库 | 类型声明 |

### 重要版本说明

> ⚠️ **注意**：以下内容可能随时间变化
> - **TypeScript 6.0**：最后一个基于JavaScript代码库的版本
> - **TypeScript 7.0**：使用Go语言重写编译器，性能提升约10倍（预计发布时间请关注官方公告）

---

## 二、安装和配置

### 2.1 安装TypeScript

#### 全局安装

```bash
npm install -g typescript
```

安装后可使用以下命令：
- `tsc` - TypeScript编译器
- `tsc --version` - 查看版本号
- `tsc --help` - 查看帮助信息

#### 项目本地安装

```bash
npm install --save-dev typescript
```

#### 使用npx运行

```bash
npx tsc --version
```

### 2.2 验证安装

```bash
tsc --version
```

输出示例：
```
Version 5.x.x
```

### 2.3 第一个TypeScript程序

创建文件 `hello.ts`：

```typescript
function greet(name: string): string {
    return `Hello, ${name}!`;
}

const message: string = greet("TypeScript");
console.log(message);
```

编译为JavaScript：

```bash
tsc hello.ts
```

生成的 `hello.js`：

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}
var message = greet("TypeScript");
console.log(message);
```

运行：

```bash
node hello.js
```

---

## 三、tsconfig.json配置详解

### 3.1 生成配置文件

```bash
tsc --init
```

### 3.2 常用配置选项

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "moduleResolution": "node"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### 3.3 配置选项说明

| 选项 | 说明 | 示例值 |
|------|------|--------|
| target | 编译目标ES版本 | "ES5", "ES2015", "ES2020", "ESNext" |
| module | 模块系统 | "commonjs", "amd", "es2015", "esnext" |
| lib | 编译时包含的库 | ["ES2020", "DOM"] |
| outDir | 输出目录 | "./dist" |
| rootDir | 源码根目录 | "./src" |
| strict | 启用所有严格类型检查 | true/false |
| esModuleInterop | 允许CommonJS模块默认导入 | true/false |
| skipLibCheck | 跳过声明文件类型检查 | true/false |
| forceConsistentCasingInFileNames | 强制文件名大小写一致 | true/false |
| resolveJsonModule | 允许导入JSON模块 | true/false |
| declaration | 生成.d.ts声明文件 | true/false |
| sourceMap | 生成sourceMap文件 | true/false |
| moduleResolution | 模块解析策略 | "node", "classic" |

### 3.4 严格模式配置

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true
  }
}
```

---

## 四、核心内容

### 4.1 基础类型

#### 原始类型

```typescript
let name: string = "张三";
let age: number = 25;
let isStudent: boolean = true;
let empty: null = null;
let notDefined: undefined = undefined;

let u: unknown = "未知类型";
let v: void = undefined;
let n: never;

function error(message: string): never {
    throw new Error(message);
}
```

#### 数组和元组

```typescript
let numbers: number[] = [1, 2, 3];
let strings: Array<string> = ["a", "b", "c"];

let tuple: [string, number] = ["张三", 25];
tuple[0];
tuple[1];
```

#### 枚举

```typescript
enum Direction {
    Up = "UP",
    Down = "DOWN",
    Left = "LEFT",
    Right = "RIGHT"
}

let move: Direction = Direction.Up;

enum Color {
    Red,
    Green,
    Blue
}

let c: Color = Color.Green;
```

#### any和unknown

```typescript
let anyValue: any = "任意值";
anyValue = 123;
anyValue = true;
anyValue.foo();

let unknownValue: unknown = "未知值";
unknownValue = 123;

if (typeof unknownValue === "string") {
    console.log(unknownValue.toUpperCase());
}
```

#### 类型断言

```typescript
let value: unknown = "Hello";

let length1: number = (value as string).length;
let length2: number = (<string>value).length;

interface User {
    name: string;
    age: number;
}

const user = {} as User;
user.name = "张三";
user.age = 25;
```

### 4.2 接口详解

#### 基本接口

```typescript
interface User {
    id: number;
    name: string;
    age: number;
    email?: string;
    readonly createdAt: Date;
}

const user: User = {
    id: 1,
    name: "张三",
    age: 25,
    createdAt: new Date()
};

user.name = "李四";
```

#### 函数类型接口

```typescript
interface SearchFunc {
    (source: string, subString: string): boolean;
}

const mySearch: SearchFunc = function(src, sub) {
    return src.search(sub) !== -1;
};

console.log(mySearch("Hello World", "World"));
```

#### 可索引类型

```typescript
interface StringArray {
    [index: number]: string;
}

const arr: StringArray = ["a", "b", "c"];
arr[0];

interface StringDictionary {
    [key: string]: string | number;
    length: number;
    name: string;
}

const dict: StringDictionary = {
    length: 3,
    name: "myDict",
    key1: "value1",
    key2: "value2"
};
```

#### 接口继承

```typescript
interface Animal {
    name: string;
}

interface Dog extends Animal {
    breed: string;
    bark(): void;
}

const dog: Dog = {
    name: "旺财",
    breed: "金毛",
    bark() {
        console.log("汪汪汪！");
    }
};

interface Flying {
    fly(): void;
}

interface Swimming {
    swim(): void;
}

interface Duck extends Animal, Flying, Swimming {
    quack(): void;
}

const duck: Duck = {
    name: "小黄鸭",
    fly() { console.log("飞"); },
    swim() { console.log("游"); },
    quack() { console.log("嘎嘎"); }
};
```

#### 接口实现

```typescript
interface ClockInterface {
    currentTime: Date;
    setTime(d: Date): void;
}

class Clock implements ClockInterface {
    currentTime: Date = new Date();
    
    setTime(d: Date): void {
        this.currentTime = d;
    }
    
    constructor(h: number, m: number) {}
}
```

### 4.3 类型别名详解

#### 基本用法

```typescript
type Name = string;
type Age = number;
type ID = string | number;

type User = {
    id: ID;
    name: Name;
    age: Age;
};

const user: User = {
    id: 1,
    name: "张三",
    age: 25
};
```

#### 联合类型

```typescript
type Status = "pending" | "approved" | "rejected";
type Direction = "up" | "down" | "left" | "right";
type ID = string | number;

let status: Status = "pending";
let id: ID = "abc123";
id = 123;
```

#### 交叉类型

```typescript
type Name = {
    name: string;
};

type Age = {
    age: number;
};

type Person = Name & Age & {
    email?: string;
};

const person: Person = {
    name: "张三",
    age: 25,
    email: "zhangsan@example.com"
};
```

#### 字面量类型

```typescript
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE" | "PATCH";
type HttpStatusCode = 200 | 201 | 400 | 401 | 403 | 404 | 500;

function request(method: HttpMethod, url: string): void {
    console.log(`${method} ${url}`);
}

request("GET", "/api/users");
```

#### 类型别名 vs 接口

```typescript
type Point = {
    x: number;
    y: number;
};

interface IPoint {
    x: number;
    y: number;
}

type Tuple = [number, string];

type Union = string | number;

type Primitive = string | number | boolean | null | undefined;
```

### 4.4 泛型详解

#### 泛型函数

```typescript
function identity<T>(arg: T): T {
    return arg;
}

const output1 = identity<string>("Hello");
const output2 = identity(123);

function loggingIdentity<T>(arg: T[]): T[] {
    console.log(arg.length);
    return arg;
}

loggingIdentity([1, 2, 3]);
```

#### 泛型接口

```typescript
interface GenericIdentityFn<T> {
    (arg: T): T;
}

function identity<T>(arg: T): T {
    return arg;
}

const myIdentity: GenericIdentityFn<number> = identity;
```

#### 泛型类

```typescript
class GenericNumber<T> {
    zeroValue: T;
    add: (x: T, y: T) => T;
}

const myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function(x, y) {
    return x + y;
};

const stringNumeric = new GenericNumber<string>();
stringNumeric.zeroValue = "";
stringNumeric.add = function(x, y) {
    return x + y;
};
```

#### 泛型约束

```typescript
interface Lengthwise {
    length: number;
}

function loggingIdentity<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);
    return arg;
}

loggingIdentity("Hello");
loggingIdentity([1, 2, 3]);
loggingIdentity({ length: 10, value: "hi" });
```

#### 在泛型约束中使用类型参数

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const obj = { a: 1, b: 2, c: 3 };

getProperty(obj, "a");
getProperty(obj, "b");
```

#### 泛型默认类型

```typescript
interface Container<T = string> {
    value: T;
}

const stringContainer: Container = { value: "Hello" };
const numberContainer: Container<number> = { value: 123 };
```

#### 常用泛型工具类型

```typescript
interface User {
    id: number;
    name: string;
    age: number;
    email: string;
}

type PartialUser = Partial<User>;

type RequiredUser = Required<User>;

type ReadonlyUser = Readonly<User>;

type UserPreview = Pick<User, "id" | "name">;

type UserWithoutEmail = Omit<User, "email">;

type UserKeys = keyof User;

type UserValues = User[keyof User];

type StringNumber = Record<string, number>;

const scores: Record<string, number> = {
    math: 90,
    english: 85
};
```

### 4.5 高级类型

#### 条件类型

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;
type B = IsString<number>;

type NonNullable<T> = T extends null | undefined ? never : T;

type C = NonNullable<string | null | undefined>;
```

#### 映射类型

```typescript
type Readonly<T> = {
    readonly [P in keyof T]: T[P];
};

type Partial<T> = {
    [P in keyof T]?: T[P];
};

interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
type PartialUser = Partial<User>;

type Mutable<T> = {
    -readonly [P in keyof T]: T[P];
};

type Optional<T> = {
    [P in keyof T]-?: T[P];
};
```

#### 索引访问类型

```typescript
interface User {
    id: number;
    name: string;
    age: number;
}

type UserId = User["id"];
type UserName = User["name"];
type UserProperty = User["id" | "name" | "age"];
type UserKeys = keyof User;
type UserValues = User[keyof User];
```

#### infer关键字

```typescript
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : any;

function greet(): string {
    return "Hello";
}

type GreetReturn = ReturnType<typeof greet>;

type Parameters<T> = T extends (...args: infer P) => any ? P : never;

function add(a: number, b: number): number {
    return a + b;
}

type AddParams = Parameters<typeof add>;
```

### 4.6 装饰器

> ⚠️ **注意**：装饰器是实验性功能，需要在tsconfig.json中启用 `"experimentalDecorators": true`

#### 类装饰器

```typescript
function sealed(constructor: Function) {
    Object.seal(constructor);
    Object.seal(constructor.prototype);
}

@sealed
class Greeter {
    greeting: string;
    
    constructor(message: string) {
        this.greeting = message;
    }
    
    greet() {
        return "Hello, " + this.greeting;
    }
}
```

#### 方法装饰器

```typescript
function enumerable(value: boolean) {
    return function(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        descriptor.enumerable = value;
    };
}

class Greeter {
    greeting: string;
    
    constructor(message: string) {
        this.greeting = message;
    }
    
    @enumerable(false)
    greet() {
        return "Hello, " + this.greeting;
    }
}
```

#### 属性装饰器

```typescript
function readonly(target: any, propertyKey: string | symbol) {
    Object.defineProperty(target, propertyKey, {
        writable: false
    });
}

class Person {
    @readonly
    name: string = "张三";
}
```

---

## 五、与JavaScript项目集成

### 5.1 允许JS文件

在 `tsconfig.json` 中配置：

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": false,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

### 5.2 渐进式迁移策略

#### 步骤1：添加JSDoc注释

```javascript
/**
 * @param {string} name
 * @param {number} age
 * @returns {string}
 */
function greet(name, age) {
    return `Hello, ${name}! You are ${age} years old.`;
}
```

#### 步骤2：启用checkJs

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true
  }
}
```

#### 步骤3：逐个文件迁移

将 `.js` 文件重命名为 `.ts`，逐步添加类型注解：

```typescript
function greet(name: string, age: number): string {
    return `Hello, ${name}! You are ${age} years old.`;
}
```

### 5.3 使用声明文件

#### 安装第三方声明文件

```bash
npm install --save-dev @types/node
npm install --save-dev @types/lodash
npm install --save-dev @types/express
```

#### 编写自定义声明文件

创建 `types/my-module.d.ts`：

```typescript
declare module "my-module" {
    export function doSomething(value: string): number;
    export interface Options {
        timeout?: number;
        retries?: number;
    }
    export const version: string;
}
```

#### 全局声明

创建 `types/global.d.ts`：

```typescript
declare global {
    interface Window {
        myCustomProperty: string;
    }
    
    namespace NodeJS {
        interface ProcessEnv {
            NODE_ENV: "development" | "production";
            API_URL: string;
        }
    }
}

export {};
```

### 5.4 项目结构示例

```
my-project/
├── src/
│   ├── index.ts
│   ├── utils/
│   │   └── helpers.ts
│   └── types/
│       └── index.d.ts
├── dist/
├── tsconfig.json
├── package.json
└── node_modules/
```

### 5.5 package.json脚本配置

```json
{
  "scripts": {
    "build": "tsc",
    "build:watch": "tsc --watch",
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "lint": "eslint src/**/*.ts",
    "test": "jest"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "@types/node": "^20.0.0",
    "ts-node": "^10.0.0"
  }
}
```

---

## 六、学习路径

```
基础类型 → 接口 → 类型别名 → 函数类型 → 泛型 → 高级类型 → 装饰器 → 实战项目
```

### 6.1 基础类型

**学习内容**：
- 原始类型
- 数组和元组
- 枚举
- any和unknown
- 类型断言

**实践项目**：为JavaScript项目添加类型

### 6.2 接口和类型别名

**学习内容**：
- 接口定义
- 可选和只读属性
- 类型别名
- 联合和交叉类型

**实践项目**：定义数据模型接口

### 6.3 函数类型

**学习内容**：
- 函数类型定义
- 参数类型
- 返回值类型
- 函数重载

**实践项目**：实现类型安全的工具函数

### 6.4 泛型

**学习内容**：
- 泛型函数
- 泛型接口
- 泛型类
- 泛型约束

**实践项目**：实现泛型数据结构

### 6.5 高级类型

**学习内容**：
- 条件类型
- 映射类型
- 工具类型（Partial、Required、Readonly等）
- 类型推断

**实践项目**：实现类型工具库

---

## 七、常见问题

### 7.1 类型检查错误

```typescript
let value: string | number;

if (typeof value === "string") {
    console.log(value.toUpperCase());
}

if (typeof value === "number") {
    console.log(value.toFixed(2));
}
```

### 7.2 模块导入问题

```typescript
import { something } from "module";
import * as module from "module";
import module = require("module");

export { something };
export default something;
export = something;
```

### 7.3 类型兼容性

```typescript
interface Animal {
    name: string;
}

interface Dog {
    name: string;
    breed: string;
}

let animal: Animal;
let dog: Dog = { name: "旺财", breed: "金毛" };

animal = dog;

let x: { a: string; b: number };
let y: { a: string } = { a: "hello" };
x = y;
```

---

## 八、学习资源

- [TypeScript官网](https://www.typescriptlang.org/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [TypeScript入门教程](https://ts.xcatliu.com/)

---

[← 上一篇](02-JavaScript基础.md) | [返回目录](../README.md)
