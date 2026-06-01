# JavaScript基础

> **JavaScript基础**：Web交互与动态功能开发核心语言

> **文档版本**：v2.0

> **更新时间**：2026-04-28
> **官方文档**：[MDN JavaScript](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript)

JavaScript是前端开发的核心语言，用于实现网页交互逻辑。

---

## 一、是什么

JavaScript是一种轻量级、解释型的编程语言，是Web开发的核心技术之一。

### 应用场景

| 场景 | 说明 |
|------|------|
| 网页交互 | DOM操作、事件处理 |
| 前端框架 | React、Vue、Angular |
| 后端开发 | Node.js |
| 移动端开发 | React Native |
| 桌面应用 | Electron |

---

## 二、核心内容

### 2.1 基础语法

| 内容 | 说明 |
|------|------|
| 变量声明 | let、const、var |
| 数据类型 | string、number、boolean、null、undefined、symbol、bigint、object |
| 运算符 | 算术、比较、逻辑、赋值 |
| 条件语句 | if/else、switch |
| 循环语句 | for、while、for...of、for...in |
| 函数 | 函数声明、函数表达式、箭头函数 |

### 2.2 ES6+新特性

| 特性 | 说明 |
|------|------|
| let/const | 块级作用域、常量 |
| 箭头函数 | 简洁语法、this绑定 |
| 解构赋值 | 数组解构、对象解构 |
| 模板字符串 | 字符串插值 |
| 展开运算符 | 数组展开、对象展开 |
| 默认参数 | 函数参数默认值 |
| Promise | 异步编程 |
| async/await | 异步编程语法糖 |
| 模块化 | import/export |

#### 2.2.1 let/const 详细使用

**let 声明变量**：
```javascript
// 基本用法
let name = '张三';
let age = 25;

// 块级作用域
if (true) {
    let blockVar = '块级变量';
    console.log(blockVar); // 输出: 块级变量
}
// console.log(blockVar); // ReferenceError: blockVar is not defined

// 不允许重复声明
let x = 1;
// let x = 2; // SyntaxError: Identifier 'x' has already been declared

// 暂时性死区（Temporal Dead Zone）
console.log(tdz); // ReferenceError: Cannot access 'tdz' before initialization
let tdz = '暂时性死区';
```

**const 声明常量**：
```javascript
// 基本用法 - 必须初始化
const PI = 3.14159;
// const VALUE; // SyntaxError: Missing initializer in const declaration

// 不能重新赋值
const MAX_SIZE = 100;
// MAX_SIZE = 200; // TypeError: Assignment to constant variable

// 对象属性可以修改（const保证引用不变）
const user = { name: '张三' };
user.name = '李四'; // 允许
user.age = 30; // 允许
// user = {}; // TypeError: Assignment to constant variable

// 数组元素可以修改
const arr = [1, 2, 3];
arr.push(4); // 允许
arr[0] = 10; // 允许
// arr = []; // TypeError

// 冻结对象（防止修改）
const frozenObj = Object.freeze({ name: '张三' });
frozenObj.name = '李四'; // 静默失败（严格模式报错）
console.log(frozenObj.name); // 输出: 张三
```

**最佳实践**：
```javascript
// 默认使用const
const API_URL = 'https://api.example.com';
const config = { timeout: 5000 };

// 需要重新赋值时使用let
let count = 0;
let isLoading = false;

// 避免使用var
// var functionScoped = '不推荐';
```

#### 2.2.2 箭头函数详细使用

**基本语法**：
```javascript
// 传统函数
function add(a, b) {
    return a + b;
}

// 箭头函数
const add = (a, b) => {
    return a + b;
};

// 单行表达式可省略大括号和return
const add = (a, b) => a + b;

// 单个参数可省略括号
const double = x => x * 2;

// 无参数
const sayHello = () => console.log('Hello!');

// 返回对象字面量需要加括号
const createUser = (name, age) => ({ name, age });
console.log(createUser('张三', 25)); // { name: '张三', age: 25 }
```

**this绑定特性**：
```javascript
// 传统函数的this问题
const obj = {
    name: '张三',
    greet: function() {
        console.log(this.name); // 张三
        
        setTimeout(function() {
            console.log(this.name); // undefined（this指向window）
        }, 100);
    }
};

// 箭头函数继承外层this
const obj = {
    name: '张三',
    greet: function() {
        console.log(this.name); // 张三
        
        setTimeout(() => {
            console.log(this.name); // 张三（继承外层this）
        }, 100);
    }
};

// 类中使用箭头函数
class Counter {
    constructor() {
        this.count = 0;
    }
    
    // 箭头函数自动绑定this
    increment = () => {
        this.count++;
        console.log(this.count);
    }
}

const counter = new Counter();
const btn = document.querySelector('#btn');
btn.addEventListener('click', counter.increment); // 正确工作
```

**注意事项**：
```javascript
// 1. 没有自己的arguments对象
const fn = () => {
    // console.log(arguments); // ReferenceError
};

// 使用rest参数替代
const fn = (...args) => {
    console.log(args);
};

// 2. 不能作为构造函数
const Person = (name) => {
    this.name = name;
};
// const p = new Person('张三'); // TypeError

// 3. 不能使用call/apply/bind改变this
const arrow = () => console.log(this);
arrow.call({ x: 1 }); // 仍然输出window/global
```

#### 2.2.3 解构赋值详细使用

**数组解构**：
```javascript
// 基本用法
const [a, b, c] = [1, 2, 3];
console.log(a, b, c); // 1 2 3

// 跳过元素
const [first, , third] = [1, 2, 3];
console.log(first, third); // 1 3

// 默认值
const [x = 0, y = 0] = [1];
console.log(x, y); // 1 0

// 剩余元素
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head); // 1
console.log(tail); // [2, 3, 4, 5]

// 交换变量
let m = 1, n = 2;
[m, n] = [n, m];
console.log(m, n); // 2 1

// 函数返回数组解构
function getCoords() {
    return [100, 200];
}
const [x, y] = getCoords();
```

**对象解构**：
```javascript
// 基本用法
const { name, age } = { name: '张三', age: 25 };
console.log(name, age); // 张三 25

// 重命名变量
const { name: userName, age: userAge } = { name: '张三', age: 25 };
console.log(userName, userAge); // 张三 25

// 默认值
const { x = 10, y = 20 } = { x: 5 };
console.log(x, y); // 5 20

// 嵌套解构
const user = {
    id: 1,
    info: {
        name: '张三',
        address: {
            city: '北京'
        }
    }
};
const { info: { name, address: { city } } } = user;
console.log(name, city); // 张三 北京

// 剩余属性
const { a, ...rest } = { a: 1, b: 2, c: 3 };
console.log(a); // 1
console.log(rest); // { b: 2, c: 3 }

// 函数参数解构
function printUser({ name, age, city = '未知' }) {
    console.log(`${name}, ${age}岁, 来自${city}`);
}
printUser({ name: '张三', age: 25 }); // 张三, 25岁, 来自未知
```

**实际应用场景**：
```javascript
// 从模块导入
import { useState, useEffect } from 'react';

// API响应处理
const response = {
    data: {
        users: [{ id: 1, name: '张三' }],
        total: 1
    },
    status: 200
};
const { data: { users, total }, status } = response;

// 配置对象
function createConfig(options) {
    const {
        timeout = 5000,
        headers = {},
        baseUrl = ''
    } = options;
    
    return { timeout, headers, baseUrl };
}
```

#### 2.2.4 模板字符串

**基本用法**：
```javascript
// 字符串插值
const name = '张三';
const age = 25;
const greeting = `你好，我是${name}，今年${age}岁`;
console.log(greeting); // 你好，我是张三，今年25岁

// 多行字符串
const html = `
<div class="card">
    <h2>${name}</h2>
    <p>年龄：${age}</p>
</div>
`;

// 表达式计算
const price = 100;
const quantity = 3;
const total = `总价：${price * quantity}元`;

// 调用函数
function formatPrice(price) {
    return `¥${price.toFixed(2)}`;
}
const message = `商品价格：${formatPrice(99.9)}`;
```

**标签模板**：
```javascript
// 安全的HTML转义
function safeHtml(strings, ...values) {
    let result = strings[0];
    for (let i = 0; i < values.length; i++) {
        const escaped = String(values[i])
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;');
        result += escaped + strings[i + 1];
    }
    return result;
}

const userInput = '<script>alert("XSS")</script>';
const safe = safeHtml`用户输入：${userInput}`;
console.log(safe); // 用户输入：&lt;script&gt;alert("XSS")&lt;/script&gt;
```

#### 2.2.5 展开运算符

**数组展开**：
```javascript
// 合并数组
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const merged = [...arr1, ...arr2];
console.log(merged); // [1, 2, 3, 4, 5, 6]

// 复制数组
const original = [1, 2, 3];
const copy = [...original];
copy.push(4);
console.log(original); // [1, 2, 3]（原数组不变）

// 函数参数
const numbers = [1, 2, 3];
console.log(Math.max(...numbers)); // 3

// 数组转参数
function sum(a, b, c) {
    return a + b + c;
}
console.log(sum(...[1, 2, 3])); // 6
```

**对象展开**：
```javascript
// 合并对象
const defaults = { theme: 'light', lang: 'zh' };
const userConfig = { theme: 'dark' };
const config = { ...defaults, ...userConfig };
console.log(config); // { theme: 'dark', lang: 'zh' }

// 复制对象
const original = { a: 1, b: 2 };
const copy = { ...original, c: 3 };
console.log(copy); // { a: 1, b: 2, c: 3 }

// 更新对象属性
const user = { id: 1, name: '张三', age: 25 };
const updatedUser = { ...user, age: 26 };
console.log(updatedUser); // { id: 1, name: '张三', age: 26 }

// 注意：展开是浅拷贝
const nested = { info: { name: '张三' } };
const shallowCopy = { ...nested };
shallowCopy.info.name = '李四';
console.log(nested.info.name); // 李四（原对象被修改）
```

#### 2.2.6 默认参数

```javascript
// 基本用法
function greet(name = '访客') {
    console.log(`你好，${name}！`);
}
greet(); // 你好，访客！
greet('张三'); // 你好，张三！

// 与解构结合
function createUser({ name = '匿名', age = 0, role = 'user' } = {}) {
    return { name, age, role };
}
createUser(); // { name: '匿名', age: 0, role: 'user' }
createUser({ name: '张三' }); // { name: '张三', age: 0, role: 'user' }

// 默认值可以是表达式
function getConfig(baseUrl = window.location.origin) {
    return { baseUrl };
}

// 默认值引用前面的参数
function greet(name, greeting = `你好，${name}`) {
    console.log(greeting);
}
greet('张三'); // 你好，张三
```

### 2.3 DOM操作

| 内容 | 说明 |
|------|------|
| 元素选择 | getElementById、querySelector、querySelectorAll |
| 元素创建 | createElement、createTextNode |
| 元素操作 | appendChild、removeChild、innerHTML、textContent |
| 属性操作 | getAttribute、setAttribute、classList |
| 样式操作 | style、className |

#### 2.3.1 元素选择方法

**getElementById**：
```javascript
// 通过ID获取单个元素
const header = document.getElementById('header');
console.log(header);

// 如果元素不存在，返回null
const notExist = document.getElementById('not-exist');
console.log(notExist); // null
```

**querySelector/querySelectorAll**：
```javascript
// querySelector - 获取第一个匹配元素
const firstItem = document.querySelector('.item');
const submitBtn = document.querySelector('#submit');
const link = document.querySelector('a[href^="https"]');

// querySelectorAll - 获取所有匹配元素
const allItems = document.querySelectorAll('.item');
const paragraphs = document.querySelectorAll('p');

// 遍历NodeList
allItems.forEach(item => {
    item.style.color = 'red';
});

// 转换为数组
const itemsArray = Array.from(allItems);
const itemsArray2 = [...allItems];

// 在特定元素内查找
const container = document.querySelector('.container');
const btnInContainer = container.querySelector('.btn');
```

**其他选择方法**：
```javascript
// 通过标签名
const divs = document.getElementsByTagName('div'); // HTMLCollection

// 通过类名
const items = document.getElementsByClassName('item'); // HTMLCollection

// 通过name属性
const inputs = document.getElementsByName('email'); // NodeList

// 获取特殊元素
const html = document.documentElement;
const head = document.head;
const body = document.body;
const title = document.title;
```

#### 2.3.2 元素创建和插入

**创建元素**：
```javascript
// 创建元素
const div = document.createElement('div');
div.className = 'card';
div.id = 'card-1';
div.textContent = '这是一个卡片';

// 创建文本节点
const text = document.createTextNode('文本内容');

// 创建文档片段（减少DOM操作次数）
const fragment = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
    const li = document.createElement('li');
    li.textContent = `项目 ${i + 1}`;
    fragment.appendChild(li);
}
document.querySelector('ul').appendChild(fragment);
```

**插入元素**：
```javascript
const parent = document.querySelector('.container');
const newElement = document.createElement('div');
newElement.textContent = '新元素';

// appendChild - 添加到末尾
parent.appendChild(newElement);

// insertBefore - 在指定元素前插入
const reference = document.querySelector('.reference');
parent.insertBefore(newElement, reference);

// insertAdjacentHTML - 在指定位置插入HTML
element.insertAdjacentHTML('beforebegin', '<p>在元素前插入</p>');
element.insertAdjacentHTML('afterbegin', '<p>在元素内部开头插入</p>');
element.insertAdjacentHTML('beforeend', '<p>在元素内部末尾插入</p>');
element.insertAdjacentHTML('afterend', '<p>在元素后插入</p>');

// prepend/append - 在开头/末尾插入
parent.prepend(newElement); // 开头
parent.append(newElement); // 末尾

// before/after - 在元素前/后插入
element.before(newElement);
element.after(newElement);
```

**删除和替换元素**：
```javascript
// 删除元素
const element = document.querySelector('.item');
element.remove(); // 现代方法

// 旧方法
const parent = element.parentNode;
parent.removeChild(element);

// 替换元素
const newDiv = document.createElement('div');
newDiv.textContent = '替换后的内容';
oldElement.replaceWith(newDiv);

// 清空元素内容
element.innerHTML = '';
element.textContent = '';
```

#### 2.3.3 内容和属性操作

**内容操作**：
```javascript
const element = document.querySelector('.content');

// innerHTML - 获取/设置HTML内容
console.log(element.innerHTML);
element.innerHTML = '<strong>加粗文本</strong>';

// textContent - 获取/设置纯文本
console.log(element.textContent);
element.textContent = '<strong>不会被解析为HTML</strong>';

// innerText - 获取可见文本（考虑CSS样式）
console.log(element.innerText);

// outerHTML - 包含元素自身的HTML
console.log(element.outerHTML);
```

**属性操作**：
```javascript
const link = document.querySelector('a');

// 获取属性
const href = link.getAttribute('href');
const target = link.getAttribute('target');

// 设置属性
link.setAttribute('href', 'https://example.com');
link.setAttribute('target', '_blank');

// 删除属性
link.removeAttribute('title');

// 检查属性是否存在
if (link.hasAttribute('download')) {
    console.log('有download属性');
}

// data-* 属性
const card = document.querySelector('.card');
card.dataset.id = '123'; // 设置 data-id
card.dataset.userName = '张三'; // 设置 data-user-name
console.log(card.dataset.id); // 获取 data-id
console.log(card.dataset.userName); // 获取 data-user-name
```

**classList操作**：
```javascript
const element = document.querySelector('.box');

// 添加类
element.classList.add('active');
element.classList.add('class1', 'class2');

// 删除类
element.classList.remove('active');
element.classList.remove('class1', 'class2');

// 切换类
element.classList.toggle('active');
element.classList.toggle('active', true); // 强制添加
element.classList.toggle('active', false); // 强制删除

// 检查是否包含类
if (element.classList.contains('active')) {
    console.log('元素有active类');
}

// 替换类
element.classList.replace('old-class', 'new-class');
```

#### 2.3.4 样式操作

**style属性**：
```javascript
const element = document.querySelector('.box');

// 设置单个样式
element.style.color = 'red';
element.style.backgroundColor = '#fff';
element.style.fontSize = '16px';
element.style.marginTop = '10px';

// 设置多个样式
Object.assign(element.style, {
    color: 'red',
    backgroundColor: '#fff',
    padding: '10px'
});

// 获取计算后的样式
const computed = window.getComputedStyle(element);
console.log(computed.color);
console.log(computed.backgroundColor);
```

**className操作**：
```javascript
const element = document.querySelector('.box');

// 设置类名（会覆盖原有类）
element.className = 'box active';

// 获取类名
console.log(element.className);

// 追加类名
element.className += ' highlighted';
```

### 2.4 事件处理

| 内容 | 说明 |
|------|------|
| 事件绑定 | addEventListener、onclick |
| 事件对象 | event、target、currentTarget |
| 事件冒泡 | 冒泡机制、stopPropagation |
| 事件委托 | 事件代理 |
| 常见事件 | click、input、change、submit、load、DOMContentLoaded |

#### 2.4.1 事件绑定方式

**addEventListener（推荐）**：
```javascript
const btn = document.querySelector('#btn');

// 基本用法
btn.addEventListener('click', function() {
    console.log('按钮被点击');
});

// 使用箭头函数
btn.addEventListener('click', () => {
    console.log('按钮被点击');
});

// 带事件对象
btn.addEventListener('click', (event) => {
    console.log('事件类型:', event.type);
    console.log('触发元素:', event.target);
});

// 添加多个监听器
btn.addEventListener('click', handler1);
btn.addEventListener('click', handler2);

// 移除监听器
function handleClick() {
    console.log('点击');
}
btn.addEventListener('click', handleClick);
btn.removeEventListener('click', handleClick);

// 使用选项对象
btn.addEventListener('click', handler, {
    once: true,      // 只执行一次
    capture: false,  // 是否在捕获阶段触发
    passive: true    // 不会调用preventDefault
});
```

**事件对象常用属性**：
```javascript
element.addEventListener('click', (event) => {
    // 事件类型
    console.log(event.type); // 'click'
    
    // 触发事件的元素
    console.log(event.target);
    
    // 绑定事件的元素
    console.log(event.currentTarget);
    
    // 鼠标位置
    console.log(event.clientX, event.clientY); // 相对于视口
    console.log(event.pageX, event.pageY);     // 相对于文档
    console.log(event.offsetX, event.offsetY); // 相对于元素
    
    // 键盘事件
    console.log(event.key);      // 按键值
    console.log(event.code);     // 物理按键码
    console.log(event.keyCode);  // 已废弃，但仍可用
    
    // 修饰键
    console.log(event.ctrlKey, event.shiftKey, event.altKey, event.metaKey);
});
```

#### 2.4.2 事件冒泡和捕获

**事件流**：
```javascript
// 事件流：捕获阶段 -> 目标阶段 -> 冒泡阶段
// 
// document
//   └── html
//         └── body
//               └── div (目标元素)
// 
// 捕获：document -> html -> body -> div
// 冒泡：div -> body -> html -> document

const parent = document.querySelector('.parent');
const child = document.querySelector('.child');

// 默认在冒泡阶段触发
parent.addEventListener('click', () => console.log('父元素'));
child.addEventListener('click', () => console.log('子元素'));
// 点击子元素输出：子元素 -> 父元素

// 在捕获阶段触发
parent.addEventListener('click', () => console.log('父元素-捕获'), true);
child.addEventListener('click', () => console.log('子元素-捕获'), true);
// 点击子元素输出：父元素-捕获 -> 子元素-捕获 -> 子元素 -> 父元素
```

**阻止事件传播**：
```javascript
// 阻止冒泡
child.addEventListener('click', (event) => {
    event.stopPropagation();
    console.log('子元素点击，不会冒泡');
});

// 阻止捕获和冒泡
event.stopImmediatePropagation(); // 同时阻止同元素的其他监听器

// 阻止默认行为
const link = document.querySelector('a');
link.addEventListener('click', (event) => {
    event.preventDefault(); // 阻止链接跳转
});
```

#### 2.4.3 事件委托

**基本原理**：
```javascript
// 传统方式：为每个元素绑定事件
document.querySelectorAll('.item').forEach(item => {
    item.addEventListener('click', handler);
});

// 事件委托：在父元素上绑定事件
const list = document.querySelector('.list');
list.addEventListener('click', (event) => {
    // 判断点击的是否为目标元素
    if (event.target.classList.contains('item')) {
        console.log('项目被点击:', event.target);
    }
    
    // 使用matches选择器
    if (event.target.matches('.item')) {
        console.log('项目被点击');
    }
    
    // 获取最近的匹配元素
    const item = event.target.closest('.item');
    if (item) {
        console.log('项目被点击:', item);
    }
});
```

**实际应用**：
```javascript
// 动态添加的元素也能响应事件
const todoList = document.querySelector('.todo-list');

todoList.addEventListener('click', (event) => {
    const deleteBtn = event.target.closest('.delete-btn');
    if (deleteBtn) {
        const item = deleteBtn.closest('.todo-item');
        item.remove();
        return;
    }
    
    const checkbox = event.target.closest('.checkbox');
    if (checkbox) {
        const item = checkbox.closest('.todo-item');
        item.classList.toggle('completed');
    }
});

// 添加新项目
function addTodo(text) {
    const item = document.createElement('li');
    item.className = 'todo-item';
    item.innerHTML = `
        <input type="checkbox" class="checkbox">
        <span>${text}</span>
        <button class="delete-btn">删除</button>
    `;
    todoList.appendChild(item);
}
```

#### 2.4.4 常见事件类型

**鼠标事件**：
```javascript
// 点击
element.addEventListener('click', handler);
element.addEventListener('dblclick', handler);

// 鼠标按下/抬起
element.addEventListener('mousedown', handler);
element.addEventListener('mouseup', handler);

// 鼠标移入/移出
element.addEventListener('mouseenter', handler); // 不冒泡
element.addEventListener('mouseleave', handler); // 不冒泡
element.addEventListener('mouseover', handler);  // 冒泡
element.addEventListener('mouseout', handler);   // 冒泡

// 鼠标移动
element.addEventListener('mousemove', handler);

// 滚轮
element.addEventListener('wheel', (event) => {
    console.log(event.deltaY); // 滚动方向和距离
});
```

**键盘事件**：
```javascript
// 按下、抬起、持续按下
input.addEventListener('keydown', (event) => {
    console.log(event.key);    // 'Enter', 'a', 'A'
    console.log(event.code);   // 'Enter', 'KeyA'
    
    // 常用判断
    if (event.key === 'Enter') {
        // 回车键
    }
    if (event.ctrlKey && event.key === 's') {
        event.preventDefault(); // 阻止浏览器保存
        // Ctrl+S 保存
    }
});

input.addEventListener('keyup', handler);
input.addEventListener('keypress', handler); // 已废弃
```

**表单事件**：
```javascript
const form = document.querySelector('form');
const input = document.querySelector('input');

// 输入事件（实时触发）
input.addEventListener('input', (event) => {
    console.log(event.target.value);
});

// 值改变（失去焦点后触发）
input.addEventListener('change', (event) => {
    console.log('值已改变:', event.target.value);
});

// 表单提交
form.addEventListener('submit', (event) => {
    event.preventDefault(); // 阻止默认提交
    
    const formData = new FormData(form);
    const data = Object.fromEntries(formData);
    console.log(data);
});

// 焦点事件
input.addEventListener('focus', () => console.log('获得焦点'));
input.addEventListener('blur', () => console.log('失去焦点'));
```

**文档和窗口事件**：
```javascript
// DOM加载完成
document.addEventListener('DOMContentLoaded', () => {
    console.log('DOM已加载');
});

// 页面加载完成
window.addEventListener('load', () => {
    console.log('页面和资源已加载');
});

// 页面卸载前
window.addEventListener('beforeunload', (event) => {
    event.preventDefault();
    event.returnValue = ''; // 显示确认对话框
});

// 滚动
window.addEventListener('scroll', () => {
    console.log(window.scrollY);
});

// 窗口大小改变
window.addEventListener('resize', () => {
    console.log(window.innerWidth, window.innerHeight);
});
```

### 2.5 异步编程

| 内容 | 说明 |
|------|------|
| 回调函数 | 传统异步方式 |
| Promise | Promise构造、then/catch/finally |
| async/await | 异步函数、await表达式 |
| fetch | 网络请求API |
| 定时器 | setTimeout、setInterval |

#### 2.5.1 Promise详解

**创建Promise**：
```javascript
// 基本创建
const promise = new Promise((resolve, reject) => {
    // 异步操作
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve('操作成功');
        } else {
            reject(new Error('操作失败'));
        }
    }, 1000);
});

// 封装异步操作
function readFile(path) {
    return new Promise((resolve, reject) => {
        // 模拟读取文件
        setTimeout(() => {
            if (path) {
                resolve(`文件内容: ${path}`);
            } else {
                reject(new Error('路径不能为空'));
            }
        }, 500);
    });
}
```

**Promise方法**：
```javascript
// then - 处理成功
promise.then((result) => {
    console.log('成功:', result);
});

// catch - 处理失败
promise.catch((error) => {
    console.error('失败:', error);
});

// finally - 无论成功失败都执行
promise
    .then(result => console.log(result))
    .catch(error => console.error(error))
    .finally(() => console.log('完成'));

// 链式调用
fetch('/api/user')
    .then(response => response.json())
    .then(user => fetch(`/api/posts/${user.id}`))
    .then(response => response.json())
    .then(posts => console.log(posts))
    .catch(error => console.error('请求失败:', error));

// 返回值传递
Promise.resolve(1)
    .then(value => value + 1)    // 2
    .then(value => value * 2)    // 4
    .then(value => console.log(value)); // 4
```

**静态方法**：
```javascript
// Promise.resolve - 创建已解决的Promise
Promise.resolve('成功').then(value => console.log(value));

// Promise.reject - 创建已拒绝的Promise
Promise.reject(new Error('失败')).catch(error => console.error(error));

// Promise.all - 所有Promise都成功
const promises = [
    fetch('/api/user/1'),
    fetch('/api/user/2'),
    fetch('/api/user/3')
];
Promise.all(promises)
    .then(responses => Promise.all(responses.map(r => r.json())))
    .then(users => console.log(users))
    .catch(error => console.error('有一个失败:', error));

// Promise.allSettled - 等待所有Promise完成
Promise.allSettled([
    Promise.resolve('成功1'),
    Promise.reject('失败'),
    Promise.resolve('成功2')
]).then(results => {
    console.log(results);
    // [
    //   { status: 'fulfilled', value: '成功1' },
    //   { status: 'rejected', reason: '失败' },
    //   { status: 'fulfilled', value: '成功2' }
    // ]
});

// Promise.race - 返回最先完成的Promise
Promise.race([
    fetch('/api/fast'),
    new Promise((_, reject) => 
        setTimeout(() => reject(new Error('超时')), 5000)
    )
])
    .then(response => response.json())
    .catch(error => console.error(error));

// Promise.any - 返回第一个成功的Promise
Promise.any([
    Promise.reject('失败1'),
    Promise.resolve('成功'),
    Promise.reject('失败2')
])
    .then(value => console.log(value)) // '成功'
    .catch(error => console.error('全部失败'));
```

#### 2.5.2 async/await详解

**基本用法**：
```javascript
// async函数返回Promise
async function fetchUser() {
    return '张三';
}
fetchUser().then(name => console.log(name)); // 张三

// await等待Promise解决
async function getData() {
    try {
        const response = await fetch('/api/data');
        const data = await response.json();
        console.log(data);
        return data;
    } catch (error) {
        console.error('请求失败:', error);
        throw error;
    }
}

// 调用async函数
getData()
    .then(data => console.log('获取成功:', data))
    .catch(error => console.error('错误:', error));
```

**错误处理**：
```javascript
// try/catch处理错误
async function fetchUser(id) {
    try {
        const response = await fetch(`/api/user/${id}`);
        
        if (!response.ok) {
            throw new Error(`HTTP错误: ${response.status}`);
        }
        
        const user = await response.json();
        return user;
    } catch (error) {
        console.error('获取用户失败:', error);
        return null;
    }
}

// 多个await的错误处理
async function fetchAll() {
    try {
        const user = await fetchUser(1);
        const posts = await fetchPosts(user.id);
        const comments = await fetchComments(posts[0].id);
        return { user, posts, comments };
    } catch (error) {
        console.error('获取数据失败:', error);
    }
}
```

**并行执行**：
```javascript
// 顺序执行（慢）
async function sequential() {
    const a = await fetchA(); // 等待1秒
    const b = await fetchB(); // 等待1秒
    // 总共2秒
    return [a, b];
}

// 并行执行（快）
async function parallel() {
    const [a, b] = await Promise.all([
        fetchA(),
        fetchB()
    ]);
    // 总共1秒
    return [a, b];
}

// 另一种写法
async function parallel2() {
    const promiseA = fetchA();
    const promiseB = fetchB();
    const a = await promiseA;
    const b = await promiseB;
    return [a, b];
}
```

**循环中的使用**：
```javascript
// 顺序执行
async function fetchUsersSequential(ids) {
    const users = [];
    for (const id of ids) {
        const user = await fetchUser(id);
        users.push(user);
    }
    return users;
}

// 并行执行
async function fetchUsersParallel(ids) {
    const promises = ids.map(id => fetchUser(id));
    const users = await Promise.all(promises);
    return users;
}

// 限制并发数
async function fetchUsersWithLimit(ids, limit = 3) {
    const results = [];
    const executing = [];
    
    for (const id of ids) {
        const promise = fetchUser(id).then(user => {
            results.push(user);
            executing.splice(executing.indexOf(promise), 1);
        });
        
        executing.push(promise);
        
        if (executing.length >= limit) {
            await Promise.race(executing);
        }
    }
    
    await Promise.all(executing);
    return results;
}
```

#### 2.5.3 fetch API详解

**基本用法**：
```javascript
// GET请求
fetch('/api/users')
    .then(response => response.json())
    .then(users => console.log(users))
    .catch(error => console.error('请求失败:', error));

// 使用async/await
async function getUsers() {
    try {
        const response = await fetch('/api/users');
        if (!response.ok) {
            throw new Error(`HTTP错误: ${response.status}`);
        }
        const users = await response.json();
        return users;
    } catch (error) {
        console.error('请求失败:', error);
    }
}
```

**请求配置**：
```javascript
// POST请求
async function createUser(userData) {
    const response = await fetch('/api/users', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': 'Bearer token123'
        },
        body: JSON.stringify(userData)
    });
    return response.json();
}

// 完整配置
fetch('/api/data', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
    },
    body: JSON.stringify({ name: '张三' }),
    mode: 'cors',           // cors, no-cors, same-origin
    credentials: 'include', // include, same-origin, omit
    cache: 'no-cache',      // default, no-cache, reload, force-cache
    redirect: 'follow',     // follow, error, manual
    referrer: 'no-referrer'
});
```

**处理响应**：
```javascript
async function handleResponse() {
    const response = await fetch('/api/data');
    
    // 状态码
    console.log(response.status);     // 200, 404, 500...
    console.log(response.ok);         // true (200-299)
    console.log(response.statusText); // 'OK', 'Not Found'...
    
    // 响应头
    console.log(response.headers.get('Content-Type'));
    
    // 不同格式的响应体
    const json = await response.json();       // JSON
    const text = await response.text();       // 文本
    const blob = await response.blob();       // 二进制
    const arrayBuffer = await response.arrayBuffer(); // ArrayBuffer
    const formData = await response.formData(); // FormData
}
```

**超时处理**：
```javascript
// 使用AbortController（推荐）
async function fetchWithTimeout(url, timeout = 5000) {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeout);
    
    try {
        const response = await fetch(url, {
            signal: controller.signal
        });
        clearTimeout(timeoutId);
        return response;
    } catch (error) {
        if (error.name === 'AbortError') {
            throw new Error('请求超时');
        }
        throw error;
    }
}

// 使用Promise.race
function fetchWithTimeout2(url, timeout = 5000) {
    return Promise.race([
        fetch(url),
        new Promise((_, reject) =>
            setTimeout(() => reject(new Error('请求超时')), timeout)
        )
    ]);
}
```

#### 2.5.4 定时器

**setTimeout**：
```javascript
// 基本用法
const timeoutId = setTimeout(() => {
    console.log('1秒后执行');
}, 1000);

// 传递参数
setTimeout((name, age) => {
    console.log(`${name}, ${age}岁`);
}, 1000, '张三', 25);

// 取消定时器
clearTimeout(timeoutId);

// 立即执行
setTimeout(() => {
    console.log('下一个事件循环执行');
}, 0);
```

**setInterval**：
```javascript
// 基本用法
let count = 0;
const intervalId = setInterval(() => {
    count++;
    console.log(`执行次数: ${count}`);
    
    if (count >= 5) {
        clearInterval(intervalId);
    }
}, 1000);

// 使用setTimeout替代setInterval（避免累积）
function myInterval(callback, delay) {
    function run() {
        callback();
        setTimeout(run, delay);
    }
    setTimeout(run, delay);
}
```

**requestAnimationFrame**：
```javascript
// 动画帧
let start = null;
function animate(timestamp) {
    if (!start) start = timestamp;
    const progress = timestamp - start;
    
    // 更新动画
    element.style.transform = `translateX(${progress / 10}px)`;
    
    if (progress < 2000) {
        requestAnimationFrame(animate);
    }
}
requestAnimationFrame(animate);

// 取消动画帧
const animationId = requestAnimationFrame(callback);
cancelAnimationFrame(animationId);
```

### 2.6 模块化

| 内容 | 说明 |
|------|------|
| ES Modules | import/export |
| CommonJS | require/module.exports |
| 动态导入 | import() |

#### 2.6.1 ES Modules详解

**导出（export）**：
```javascript
// utils.js

// 命名导出
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

export class Calculator {
    add(a, b) { return a + b; }
    subtract(a, b) { return a - b; }
}

// 统一导出
const name = 'utils';
const version = '1.0.0';
export { name, version };

// 重命名导出
export { add as sum, subtract as minus };

// 默认导出（每个模块只能有一个）
export default class User {
    constructor(name) {
        this.name = name;
    }
}

// 或
export { User as default };
```

**导入（import）**：
```javascript
// main.js

// 导入命名导出
import { add, subtract } from './utils.js';
console.log(add(1, 2)); // 3

// 导入并重命名
import { add as sum } from './utils.js';

// 导入所有命名导出
import * as utils from './utils.js';
console.log(utils.add(1, 2));

// 导入默认导出
import User from './user.js';
const user = new User('张三');

// 同时导入默认和命名导出
import User, { add, subtract } from './utils.js';

// 仅为副作用导入（执行模块代码）
import './polyfill.js';
```

**动态导入**：
```javascript
// 按需加载
async function loadModule() {
    const module = await import('./utils.js');
    console.log(module.add(1, 2));
}

// 条件加载
if (condition) {
    import('./feature.js').then(module => {
        module.init();
    });
}

// 路由懒加载
const routes = {
    home: () => import('./pages/Home.js'),
    about: () => import('./pages/About.js'),
    contact: () => import('./pages/Contact.js')
};
```

**在HTML中使用**：
```html
<!-- 模块脚本 -->
<script type="module">
    import { add } from './utils.js';
    console.log(add(1, 2));
</script>

<!-- 外部模块 -->
<script type="module" src="./main.js"></script>

<!-- nomodule回退（旧浏览器） -->
<script nomodule src="./fallback.js"></script>
```

#### 2.6.2 模块化最佳实践

**目录结构**：
```
src/
├── modules/
│   ├── utils/
│   │   ├── index.js      # 统一导出
│   │   ├── math.js
│   │   └── string.js
│   └── api/
│       ├── index.js
│       └── user.js
├── components/
│   └── Button.js
└── main.js
```

**统一导出**：
```javascript
// modules/utils/index.js
export { add, subtract } from './math.js';
export { capitalize, truncate } from './string.js';

// 使用时
import { add, capitalize } from './modules/utils/index.js';
```

**循环依赖处理**：
```javascript
// a.js
import { b } from './b.js';
export const a = 'a';

// b.js
import { a } from './a.js'; // 此时a可能是undefined
export const b = 'b';

// 解决方案：延迟访问
// b.js
import { a } from './a.js';
export function getA() {
    return a; // 在函数中访问，确保已初始化
}
```

---

## 三、学习路径

```
基础语法 → ES6+新特性 → DOM操作 → 事件处理 → 异步编程 → 模块化 → 实战项目
```

### 3.1 基础语法

**学习内容**：
- 变量和数据类型
- 运算符和表达式
- 条件语句和循环
- 函数定义和调用

**实践项目**：实现简单的计算器

### 3.2 ES6+新特性

**学习内容**：
- let/const和块级作用域
- 箭头函数
- 解构赋值和展开运算符
- Promise和async/await

**实践项目**：重构计算器代码

### 3.3 DOM操作

**学习内容**：
- 元素选择和创建
- 元素内容和属性操作
- 样式操作
- 动态渲染列表

**实践项目**：实现待办事项列表

### 3.4 事件处理

**学习内容**：
- 事件绑定方式
- 事件对象
- 事件冒泡和委托
- 表单事件

**实践项目**：实现表单验证

### 3.5 异步编程

**学习内容**：
- Promise基础
- async/await语法
- fetch请求
- 错误处理

**实践项目**：实现数据请求和渲染

---

## 四、调试技巧

### 4.1 console调试

**基本输出**：
```javascript
console.log('普通日志');
console.info('信息日志');
console.warn('警告日志');
console.error('错误日志');

// 输出多个值
console.log('用户:', user, '年龄:', age);

// 格式化输出
console.log('用户 %s, 年龄 %d', '张三', 25);

// 输出对象表格
console.table([
    { name: '张三', age: 25 },
    { name: '李四', age: 30 }
]);

// 分组输出
console.group('用户信息');
console.log('姓名: 张三');
console.log('年龄: 25');
console.groupEnd();

// 计时
console.time('操作耗时');
// ... 执行操作
console.timeEnd('操作耗时'); // 输出: 操作耗时: 123.45ms

// 计数
for (let i = 0; i < 5; i++) {
    console.count('循环次数');
}

// 堆栈跟踪
console.trace('调用栈');
```

### 4.2 断点调试

**debugger语句**：
```javascript
function calculateTotal(items) {
    let total = 0;
    debugger; // 代码会在此处暂停
    for (const item of items) {
        total += item.price * item.quantity;
    }
    return total;
}
```

**条件断点**：
```javascript
// 在开发者工具中设置条件断点
// 右键行号 -> Add conditional breakpoint
// 输入条件，如: i > 5
for (let i = 0; i < 10; i++) {
    console.log(i);
}
```

### 4.3 网络调试

**查看请求**：
```javascript
// 在Network面板查看：
// - 请求URL、方法、状态码
// - 请求头、响应头
// - 请求体、响应体
// - 请求时间、大小

// fetch调试
fetch('/api/users')
    .then(response => {
        console.log('状态码:', response.status);
        console.log('响应头:', response.headers);
        return response.json();
    })
    .then(data => console.log('响应数据:', data));
```

### 4.4 性能调试

**性能测量**：
```javascript
// 使用performance API
performance.mark('start');

// 执行操作
for (let i = 0; i < 1000000; i++) {
    // ...
}

performance.mark('end');
performance.measure('操作耗时', 'start', 'end');

const measures = performance.getEntriesByName('操作耗时');
console.log('耗时:', measures[0].duration, 'ms');

// 清理
performance.clearMarks();
performance.clearMeasures();
```

**内存分析**：
```javascript
// 查看内存使用
console.log('已使用堆内存:', performance.memory.usedJSHeapSize / 1024 / 1024, 'MB');

// 内存快照（开发者工具 -> Memory）
// 1. 堆快照
// 2. 分配时间线
// 3. 分配采样
```

### 4.5 常见错误处理

**错误类型**：
```javascript
// SyntaxError - 语法错误
// const a = ; // SyntaxError

// ReferenceError - 引用错误
// console.log(undefinedVar); // ReferenceError

// TypeError - 类型错误
// null.toString(); // TypeError

// RangeError - 范围错误
// const arr = new Array(-1); // RangeError
```

**错误捕获**：
```javascript
// try/catch
try {
    JSON.parse('invalid json');
} catch (error) {
    console.error('解析失败:', error.message);
    console.error('错误堆栈:', error.stack);
}

// 抛出自定义错误
function divide(a, b) {
    if (b === 0) {
        throw new Error('除数不能为0');
    }
    return a / b;
}

// 全局错误处理
window.addEventListener('error', (event) => {
    console.error('全局错误:', event.error);
});

// Promise未捕获错误
window.addEventListener('unhandledrejection', (event) => {
    console.error('未处理的Promise拒绝:', event.reason);
});
```

---

## 五、学习资源

### 5.1 官方文档

- [MDN JavaScript](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript) - 权威参考文档
- [ECMAScript规范](https://tc39.es/ecma262/) - 语言规范

### 5.2 教程网站

- [JavaScript.info](https://javascript.info/) - 现代JavaScript教程
- [ES6入门教程](https://es6.ruanyifeng.com/) - ES6+特性详解
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS) - 深入理解JavaScript

### 5.3 在线工具

- [JSFiddle](https://jsfiddle.net/) - 在线代码演示
- [CodePen](https://codepen.io/) - 前端代码分享
- [Babel REPL](https://babeljs.io/repl) - ES6+代码转换

---

> **注意**：
> - JavaScript规范持续更新，建议关注[TC39提案](https://github.com/tc39/proposals)
> - 浏览器兼容性可通过[Can I Use](https://caniuse.com/)查询
> - 使用[Babel](https://babeljs.io/)转换ES6+代码以兼容旧浏览器

---

[← 上一篇](01-HTML与CSS基础.md) | [返回目录](../README.md) | [下一篇 →](03-TypeScript详解.md)
