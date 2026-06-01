# React框架

> **React框架**：Facebook开发的组件化前端UI框架

> **文档版本**：v2.0  

> **更新时间**：2026-04-28  
> **官方文档**：[React官网](https://react.dev/)  
> **React版本**：19.2.1 (2025年12月发布)

React是Facebook开发的前端框架，采用组件化和虚拟DOM，是当前最流行的前端框架之一。

---

## 一、是什么

React是一个用于构建用户界面的JavaScript库，采用声明式编程和组件化思想。

### 应用场景

| 场景 | 说明 |
|------|------|
| 单页应用 | SPA应用开发 |
| 企业级应用 | 后台管理系统 |
| 移动端应用 | React Native |
| 静态网站 | Next.js、Gatsby |
| 组件库 | UI组件开发 |

### React 19 新特性 ⚠️

> **注意**：以下内容随React版本更新可能变化

**React 19.2.1 (2025年12月)** 主要特性：
- **React Compiler（代号"Forget"）**：自动优化组件渲染，减少手动使用useMemo/useCallback
- **新的并发特性**：改进的并发渲染机制
- **Server Components**：服务端组件支持
- **改进的Suspense**：更好的异步渲染支持
- **新的Hook**：useFormStatus、useFormState、useOptimistic等

---

## 二、项目创建方法

### 2.1 使用 Vite 创建项目（推荐） ⭐

> **推荐理由**：Vite构建速度快，热更新快，是当前主流的项目创建方式

#### 安装步骤

```bash
# 使用 npm
npm create vite@latest my-react-app -- --template react

# 使用 yarn
yarn create vite my-react-app --template react

# 使用 pnpm
pnpm create vite my-react-app --template react

# 使用 TypeScript 模板
npm create vite@latest my-react-app -- --template react-ts
```

#### 项目结构

```
my-react-app/
├── node_modules/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.jsx
│   └── index.css
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

#### 启动项目

```bash
cd my-react-app
npm install
npm run dev
```

#### Vite配置示例

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true
  },
  build: {
    outDir: 'dist'
  }
})
```

### 2.2 使用 Create React App 创建项目

> **注意**：Create React App已不再积极维护，建议使用Vite

#### 安装步骤

```bash
# 使用 npx（推荐）
npx create-react-app my-react-app

# 使用 TypeScript
npx create-react-app my-react-app --template typescript
```

#### 项目结构

```
my-react-app/
├── node_modules/
├── public/
│   ├── index.html
│   ├── favicon.ico
│   └── manifest.json
├── src/
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── .gitignore
├── package.json
└── README.md
```

#### 启动项目

```bash
cd my-react-app
npm start
```

### 2.3 项目创建方式对比

| 特性 | Vite | Create React App |
|------|------|------------------|
| 构建工具 | Rollup | Webpack |
| 启动速度 | 极快（秒级） | 较慢（分钟级） |
| 热更新 | 快速 | 较慢 |
| 配置灵活性 | 高 | 低（需要eject） |
| 维护状态 | 活跃 | 不再积极维护 |
| 推荐程度 | ⭐⭐⭐⭐⭐ | ⭐⭐ |

---

## 三、JSX语法详细使用方法

### 3.1 JSX基础

JSX是JavaScript的语法扩展，允许在JavaScript中编写类似HTML的代码。

#### 基本语法

```jsx
const element = <h1>Hello, React!</h1>;

const container = (
  <div className="container">
    <h1>标题</h1>
    <p>段落内容</p>
  </div>
);
```

### 3.2 表达式插值

使用 `{}` 在JSX中嵌入JavaScript表达式。

```jsx
const name = 'React';
const age = 25;
const element = <h1>Hello, {name}!</h1>;

function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'John',
  lastName: 'Doe'
};

const greeting = (
  <h1>
    Hello, {formatName(user)}! Age: {age}
  </h1>
);
```

### 3.3 条件渲染

#### 使用 && 运算符

```jsx
function Mailbox(props) {
  const unreadMessages = props.unreadMessages;
  
  return (
    <div>
      <h1>Hello!</h1>
      {unreadMessages.length > 0 &&
        <h2>
          You have {unreadMessages.length} unread messages.
        </h2>
      }
    </div>
  );
}
```

#### 使用三元运算符

```jsx
function LoginButton(props) {
  const isLoggedIn = props.isLoggedIn;
  
  return (
    <button>
      {isLoggedIn ? 'Logout' : 'Login'}
    </button>
  );
}
```

#### 使用条件变量

```jsx
function Greeting(props) {
  const isLoggedIn = props.isLoggedIn;
  
  let button;
  if (isLoggedIn) {
    button = <LogoutButton />;
  } else {
    button = <LoginButton />;
  }
  
  return (
    <div>
      {button}
    </div>
  );
}
```

### 3.4 列表渲染

使用 `map()` 方法渲染列表，需要提供唯一的 `key` 属性。

```jsx
function NumberList(props) {
  const numbers = props.numbers;
  
  return (
    <ul>
      {numbers.map((number) => (
        <li key={number.toString()}>
          {number}
        </li>
      ))}
    </ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```

#### 列表渲染示例 - 用户列表

```jsx
function UserList({ users }) {
  return (
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>姓名</th>
          <th>邮箱</th>
        </tr>
      </thead>
      <tbody>
        {users.map(user => (
          <tr key={user.id}>
            <td>{user.id}</td>
            <td>{user.name}</td>
            <td>{user.email}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### 3.5 样式处理

#### 使用 className

```jsx
import './App.css';

function App() {
  return (
    <div className="container">
      <h1 className="title">Hello React</h1>
      <p className="description">This is a paragraph</p>
    </div>
  );
}
```

#### 使用内联样式

```jsx
const styleObj = {
  color: 'red',
  fontSize: '20px',
  backgroundColor: '#f0f0f0',
  padding: '10px'
};

function StyledComponent() {
  return (
    <div style={styleObj}>
      内联样式示例
    </div>
  );
}

function InlineStyleExample() {
  return (
    <button style={{
      color: 'white',
      backgroundColor: 'blue',
      padding: '10px 20px',
      border: 'none',
      borderRadius: '5px',
      cursor: 'pointer'
    }}>
      Click Me
    </button>
  );
}
```

#### 使用 CSS Modules ⚠️

> **注意**：需要配置构建工具支持

```jsx
import styles from './Button.module.css';

function Button() {
  return (
    <button className={styles.button}>
      Click Me
    </button>
  );
}
```

### 3.6 事件处理

#### 基本事件处理

```jsx
function Button() {
  const handleClick = () => {
    console.log('Button clicked!');
  };
  
  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

#### 传递参数

```jsx
function ItemList({ items }) {
  const handleDelete = (id) => {
    console.log('Delete item:', id);
  };
  
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => handleDelete(item.id)}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

#### 阻止默认行为

```jsx
function Form() {
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form submitted');
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input type="text" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

#### 事件对象

```jsx
function InputExample() {
  const handleChange = (e) => {
    console.log('Input value:', e.target.value);
  };
  
  return (
    <input 
      type="text" 
      onChange={handleChange}
      placeholder="Type something..."
    />
  );
}
```

### 3.7 JSX注意事项

| 规则 | 说明 |
|------|------|
| 单根节点 | JSX必须有一个根元素，或使用Fragment |
| 闭合标签 | 所有标签必须闭合，如 `<br />` |
| 驼峰命名 | HTML属性使用驼峰命名，如 `className`、`htmlFor` |
| JavaScript表达式 | `{}` 中只能使用表达式，不能使用语句 |
| 布尔值 | `true`、`false`、`null`、`undefined` 不会渲染 |

---

## 四、组件创建和使用方法

### 4.1 函数组件（推荐） ⭐

函数组件是现代React开发的主要方式，配合Hooks使用。

#### 基本函数组件

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const Welcome = (props) => {
  return <h1>Hello, {props.name}</h1>;
};
```

#### 使用解构Props

```jsx
function UserCard({ name, age, email }) {
  return (
    <div className="user-card">
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Email: {email}</p>
    </div>
  );
}

function App() {
  return (
    <UserCard 
      name="John Doe" 
      age={30} 
      email="john@example.com" 
    />
  );
}
```

#### 默认Props值

```jsx
function Button({ text = 'Click Me', color = 'blue' }) {
  return (
    <button style={{ backgroundColor: color }}>
      {text}
    </button>
  );
}

function App() {
  return (
    <div>
      <Button />
      <Button text="Submit" color="green" />
    </div>
  );
}
```

#### 完整函数组件示例

```jsx
import { useState } from 'react';

function Counter({ initialValue = 0 }) {
  const [count, setCount] = useState(initialValue);
  
  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(initialValue);
  
  return (
    <div className="counter">
      <h2>Counter: {count}</h2>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
      <button onClick={increment}>+</button>
    </div>
  );
}
```

### 4.2 类组件

类组件是传统的React组件方式，仍可使用但不推荐。

#### 基本类组件

```jsx
import { Component } from 'react';

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

#### 带状态的类组件

```jsx
import { Component } from 'react';

class Counter extends Component {
  constructor(props) {
    super(props);
    this.state = {
      count: props.initialValue || 0
    };
  }
  
  increment = () => {
    this.setState({ count: this.state.count + 1 });
  };
  
  decrement = () => {
    this.setState({ count: this.state.count - 1 });
  };
  
  render() {
    return (
      <div>
        <h2>Count: {this.state.count}</h2>
        <button onClick={this.decrement}>-</button>
        <button onClick={this.increment}>+</button>
      </div>
    );
  }
}
```

#### 类组件生命周期方法

```jsx
import { Component } from 'react';

class LifecycleDemo extends Component {
  constructor(props) {
    super(props);
    this.state = { data: null };
    console.log('1. Constructor');
  }
  
  static getDerivedStateFromProps(props, state) {
    console.log('2. getDerivedStateFromProps');
    return null;
  }
  
  componentDidMount() {
    console.log('3. componentDidMount');
    console.log('组件挂载完成，可以进行API请求');
  }
  
  shouldComponentUpdate(nextProps, nextState) {
    console.log('4. shouldComponentUpdate');
    return true;
  }
  
  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log('5. getSnapshotBeforeUpdate');
    return null;
  }
  
  componentDidUpdate(prevProps, prevState, snapshot) {
    console.log('6. componentDidUpdate');
  }
  
  componentWillUnmount() {
    console.log('7. componentWillUnmount');
    console.log('组件即将卸载，清理定时器、订阅等');
  }
  
  render() {
    console.log('Render');
    return <div>Lifecycle Demo</div>;
  }
}
```

### 4.3 组件通信

#### Props传递

```jsx
function Parent() {
  const [message, setMessage] = useState('Hello from Parent');
  
  return (
    <div>
      <Child message={message} />
    </div>
  );
}

function Child({ message }) {
  return <p>{message}</p>;
}
```

#### 子传父（回调函数）

```jsx
function Parent() {
  const [data, setData] = useState('');
  
  const handleDataFromChild = (childData) => {
    setData(childData);
  };
  
  return (
    <div>
      <p>Data from child: {data}</p>
      <Child sendData={handleDataFromChild} />
    </div>
  );
}

function Child({ sendData }) {
  const handleClick = () => {
    sendData('Hello from Child');
  };
  
  return (
    <button onClick={handleClick}>
      Send Data to Parent
    </button>
  );
}
```

### 4.4 组件组合

#### 使用 children

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2 className="card-title">{title}</h2>
      <div className="card-content">
        {children}
      </div>
    </div>
  );
}

function App() {
  return (
    <Card title="Welcome">
      <p>This is the card content.</p>
      <button>Click Me</button>
    </Card>
  );
}
```

#### 插槽模式

```jsx
function Layout({ header, sidebar, content, footer }) {
  return (
    <div className="layout">
      <header className="header">{header}</header>
      <div className="main">
        <aside className="sidebar">{sidebar}</aside>
        <main className="content">{content}</main>
      </div>
      <footer className="footer">{footer}</footer>
    </div>
  );
}

function App() {
  return (
    <Layout
      header={<Header />}
      sidebar={<Sidebar />}
      content={<Content />}
      footer={<Footer />}
    />
  );
}
```

### 4.5 组件类型对比

| 特性 | 函数组件 | 类组件 |
|------|----------|--------|
| 代码量 | 少 | 多 |
| 可读性 | 高 | 中 |
| Hooks支持 | 完全支持 | 不支持 |
| 生命周期 | useEffect | 生命周期方法 |
| this | 不需要 | 需要绑定 |
| 性能 | 略好 | 略差 |
| 推荐程度 | ⭐⭐⭐⭐⭐ | ⭐⭐ |

---

## 五、Hooks详细使用方法

### 5.1 useState - 状态管理

`useState` 用于在函数组件中添加状态。

#### 基本使用

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

#### 多个状态

```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);
  
  return (
    <form>
      <input 
        value={name} 
        onChange={(e) => setName(e.target.value)}
        placeholder="Name"
      />
      <input 
        value={email} 
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <input 
        type="number"
        value={age} 
        onChange={(e) => setAge(parseInt(e.target.value))}
        placeholder="Age"
      />
    </form>
  );
}
```

#### 对象状态

```jsx
function UserForm() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setUser({
      ...user,
      [name]: value
    });
  };
  
  return (
    <form>
      <input 
        name="name"
        value={user.name} 
        onChange={handleChange}
      />
      <input 
        name="email"
        value={user.email} 
        onChange={handleChange}
      />
    </form>
  );
}
```

#### 函数式更新

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  const increment = () => {
    setCount(prevCount => prevCount + 1);
  };
  
  const incrementFive = () => {
    setCount(prevCount => prevCount + 5);
  };
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+1</button>
      <button onClick={incrementFive}>+5</button>
    </div>
  );
}
```

#### 惰性初始化

```jsx
function ExpensiveComponent() {
  const [state, setState] = useState(() => {
    const initialState = someExpensiveComputation();
    return initialState;
  });
  
  return <div>{state}</div>;
}

function someExpensiveComputation() {
  console.log('Computing...');
  return Math.random();
}
```

### 5.2 useEffect - 副作用处理

`useEffect` 用于处理副作用，如数据获取、订阅、DOM操作等。

#### 基本使用

```jsx
import { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    document.title = `You clicked ${count} times`;
  });
  
  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

#### 依赖数组

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);
  
  if (!user) return <div>Loading...</div>;
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

#### 清理函数

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  
  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
    
    return () => {
      clearInterval(interval);
    };
  }, []);
  
  return <div>Seconds: {seconds}</div>;
}
```

#### 订阅事件

```jsx
function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });
  
  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };
    
    window.addEventListener('resize', handleResize);
    
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []);
  
  return (
    <div>
      Width: {size.width}, Height: {size.height}
    </div>
  );
}
```

#### 数据获取

```jsx
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const fetchUsers = async () => {
      try {
        setLoading(true);
        const response = await fetch('/api/users');
        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };
    
    fetchUsers();
  }, []);
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

#### useEffect 依赖规则

| 依赖数组 | 执行时机 |
|----------|----------|
| 不提供 | 每次渲染后执行 |
| `[]` | 仅组件挂载时执行一次 |
| `[dep1, dep2]` | 依赖变化时执行 |

### 5.3 useRef - DOM引用和持久化

`useRef` 用于获取DOM元素或保存可变值。

#### 访问DOM元素

```jsx
import { useRef, useEffect } from 'react';

function TextInput() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

#### 保存可变值

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef(null);
  
  const startTimer = () => {
    intervalRef.current = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
  };
  
  const stopTimer = () => {
    clearInterval(intervalRef.current);
  };
  
  return (
    <div>
      <p>Seconds: {seconds}</p>
      <button onClick={startTimer}>Start</button>
      <button onClick={stopTimer}>Stop</button>
    </div>
  );
}
```

#### 保存前一次的值

```jsx
function PreviousValue({ value }) {
  const prevRef = useRef();
  
  useEffect(() => {
    prevRef.current = value;
  }, [value]);
  
  return (
    <div>
      <p>Current: {value}</p>
      <p>Previous: {prevRef.current}</p>
    </div>
  );
}
```

### 5.4 useContext - 上下文消费

`useContext` 用于消费Context，避免prop drilling。

#### 创建和使用Context

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext('light');
const UserContext = createContext(null);

function App() {
  const [theme, setTheme] = useState('dark');
  const [user, setUser] = useState({ name: 'John', role: 'admin' });
  
  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <Dashboard />
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);
  
  return (
    <div className={`dashboard ${theme}`}>
      <h1>Welcome, {user.name}</h1>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

### 5.5 useReducer - 复杂状态管理

`useReducer` 用于管理复杂的状态逻辑。

#### 基本使用

```jsx
import { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return { count: action.payload };
    default:
      throw new Error('Unknown action');
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  
  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset', payload: 0 })}>
        Reset
      </button>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
    </div>
  );
}
```

#### 复杂表单状态

```jsx
const formReducer = (state, action) => {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        values: {
          ...state.values,
          [action.field]: action.value
        }
      };
    case 'SET_ERROR':
      return {
        ...state,
        errors: {
          ...state.errors,
          [action.field]: action.error
        }
      };
    case 'RESET':
      return action.initialState;
    default:
      return state;
  }
};

function Form() {
  const [state, dispatch] = useReducer(formReducer, {
    values: { name: '', email: '' },
    errors: { name: '', email: '' }
  });
  
  const handleChange = (e) => {
    dispatch({
      type: 'SET_FIELD',
      field: e.target.name,
      value: e.target.value
    });
  };
  
  return (
    <form>
      <input 
        name="name"
        value={state.values.name}
        onChange={handleChange}
      />
      {state.errors.name && <span>{state.errors.name}</span>}
    </form>
  );
}
```

### 5.6 useCallback - 函数缓存

`useCallback` 用于缓存函数，避免不必要的重新渲染。

```jsx
import { useState, useCallback, memo } from 'react';

const Button = memo(({ onClick, children }) => {
  console.log('Button rendered');
  return <button onClick={onClick}>{children}</button>;
});

function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');
  
  const handleClick = useCallback(() => {
    setCount(prev => prev + 1);
  }, []);
  
  return (
    <div>
      <p>Count: {count}</p>
      <Button onClick={handleClick}>Increment</Button>
      <input 
        value={text} 
        onChange={(e) => setText(e.target.value)}
      />
    </div>
  );
}
```

### 5.7 useMemo - 值缓存

`useMemo` 用于缓存计算结果，避免重复计算。

```jsx
import { useState, useMemo } from 'react';

function ExpensiveCalculation({ list }) {
  const [filter, setFilter] = useState('');
  
  const filteredList = useMemo(() => {
    console.log('Filtering...');
    return list.filter(item => 
      item.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [list, filter]);
  
  const sortedList = useMemo(() => {
    return [...filteredList].sort((a, b) => a.name.localeCompare(b.name));
  }, [filteredList]);
  
  return (
    <div>
      <input 
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
        placeholder="Filter..."
      />
      <ul>
        {sortedList.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

### 5.8 自定义Hook

自定义Hook用于复用状态逻辑。

#### useLocalStorage

```jsx
function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });
  
  const setValue = (value) => {
    try {
      const valueToStore = value instanceof Function 
        ? value(storedValue) 
        : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(error);
    }
  };
  
  return [storedValue, setValue];
}

function App() {
  const [name, setName] = useLocalStorage('name', '');
  
  return (
    <input 
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Name"
    />
  );
}
```

#### useFetch

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        const json = await response.json();
        setData(json);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };
    
    fetchData();
  }, [url]);
  
  return { data, loading, error };
}

function UserList() {
  const { data, loading, error } = useFetch('/api/users');
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <ul>
      {data.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

#### useDebounce

```jsx
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);
  
  return debouncedValue;
}

function SearchInput() {
  const [search, setSearch] = useState('');
  const debouncedSearch = useDebounce(search, 500);
  
  useEffect(() => {
    if (debouncedSearch) {
      console.log('Searching for:', debouncedSearch);
    }
  }, [debouncedSearch]);
  
  return (
    <input 
      value={search}
      onChange={(e) => setSearch(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

### 5.9 Hooks使用规则

| 规则 | 说明 |
|------|------|
| 只在顶层调用 | 不要在循环、条件或嵌套函数中调用Hook |
| 只在React函数中调用 | 在函数组件或自定义Hook中调用 |
| 依赖数组完整性 | useEffect、useMemo等依赖数组要完整 |

---

## 六、状态管理使用方法

### 6.1 Context API

Context用于跨组件共享数据，适合中小型应用。

#### 创建Context

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext(undefined);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function useTheme() {
  const context = useContext(ThemeContext);
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}

export { ThemeProvider, useTheme };
```

#### 使用Context

```jsx
import { ThemeProvider, useTheme } from './ThemeContext';

function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
    </ThemeProvider>
  );
}

function Header() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <header className={`header ${theme}`}>
      <button onClick={toggleTheme}>
        Toggle Theme
      </button>
    </header>
  );
}
```

### 6.2 Redux Toolkit ⚠️

> **注意**：Redux Toolkit是Redux官方推荐的使用方式，简化了Redux配置

#### 安装

```bash
npm install @reduxjs/toolkit react-redux
```

#### 创建Store

```jsx
import { configureStore, createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer
  }
});

export default store;
```

#### Provider配置

```jsx
import { Provider } from 'react-redux';
import store from './store';

function App() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}
```

#### 使用Redux

```jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

function Counter() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch(decrement())}>-</button>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```

#### 异步操作（createAsyncThunk）

```jsx
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const fetchUsers = createAsyncThunk(
  'users/fetchUsers',
  async () => {
    const response = await fetch('/api/users');
    return response.json();
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: {
    users: [],
    loading: false,
    error: null
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});
```

### 6.3 Zustand ⚠️

> **推荐**：Zustand是一个轻量级状态管理库，API简洁，适合中小型项目

#### 安装

```bash
npm install zustand
```

#### 创建Store

```jsx
import { create } from 'zustand';

const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 })
}));

export default useStore;
```

#### 使用Store

```jsx
function Counter() {
  const count = useStore((state) => state.count);
  const increment = useStore((state) => state.increment);
  const decrement = useStore((state) => state.decrement);
  const reset = useStore((state) => state.reset);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
      <button onClick={increment}>+</button>
    </div>
  );
}
```

#### 异步操作

```jsx
const useUserStore = create((set) => ({
  users: [],
  loading: false,
  error: null,
  
  fetchUsers: async () => {
    set({ loading: true });
    try {
      const response = await fetch('/api/users');
      const users = await response.json();
      set({ users, loading: false });
    } catch (error) {
      set({ error: error.message, loading: false });
    }
  }
}));

function UserList() {
  const { users, loading, fetchUsers } = useUserStore();
  
  useEffect(() => {
    fetchUsers();
  }, [fetchUsers]);
  
  if (loading) return <div>Loading...</div>;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

#### 持久化存储

```jsx
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

const useCartStore = create(
  persist(
    (set) => ({
      items: [],
      addItem: (item) => set((state) => ({
        items: [...state.items, item]
      })),
      removeItem: (id) => set((state) => ({
        items: state.items.filter(item => item.id !== id)
      }))
    }),
    {
      name: 'cart-storage'
    }
  )
);
```

### 6.4 状态管理方案对比

| 方案 | 适用场景 | 学习曲线 | 代码量 | 推荐程度 |
|------|----------|----------|--------|----------|
| Context | 小型应用、简单状态 | 低 | 少 | ⭐⭐⭐ |
| Redux Toolkit | 大型应用、复杂状态 | 中 | 中 | ⭐⭐⭐⭐ |
| Zustand | 中小型应用 | 低 | 少 | ⭐⭐⭐⭐⭐ |
| Jotai | 原子化状态管理 | 中 | 少 | ⭐⭐⭐⭐ |

---

## 七、React Router使用方法 ⚠️

> **注意**：React Router版本更新较快，以下基于v6.x

### 7.1 安装

```bash
npm install react-router-dom
```

### 7.2 基本路由配置

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users">Users</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users" element={<Users />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

function Home() {
  return <h1>Home Page</h1>;
}

function About() {
  return <h1>About Page</h1>;
}

function Users() {
  return <h1>Users Page</h1>;
}

function NotFound() {
  return <h1>404 Not Found</h1>;
}
```

### 7.3 嵌套路由

```jsx
import { BrowserRouter, Routes, Route, Link, Outlet } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="users" element={<Users />}>
            <Route index element={<UserList />} />
            <Route path=":userId" element={<UserDetail />} />
          </Route>
          <Route path="settings" element={<Settings />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

function Layout() {
  return (
    <div>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/users">Users</Link>
        <Link to="/settings">Settings</Link>
      </nav>
      <main>
        <Outlet />
      </main>
    </div>
  );
}

function Users() {
  return (
    <div>
      <h2>Users</h2>
      <Outlet />
    </div>
  );
}

function UserList() {
  return (
    <ul>
      <li><Link to="/users/1">User 1</Link></li>
      <li><Link to="/users/2">User 2</Link></li>
    </ul>
  );
}

function UserDetail() {
  const { userId } = useParams();
  return <h3>User ID: {userId}</h3>;
}
```

### 7.4 编程式导航

```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    const success = await login();
    if (success) {
      navigate('/dashboard');
      navigate('/dashboard', { replace: true });
      navigate(-1);
      navigate(1);
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Login</button>
    </form>
  );
}
```

### 7.5 路由参数

```jsx
import { useParams, useSearchParams, useLocation } from 'react-router-dom';

function ProductDetail() {
  const { productId } = useParams();
  const [searchParams, setSearchParams] = useSearchParams();
  const location = useLocation();
  
  const category = searchParams.get('category');
  const page = searchParams.get('page') || '1';
  
  const handlePageChange = (newPage) => {
    setSearchParams({ category, page: newPage });
  };
  
  return (
    <div>
      <h1>Product: {productId}</h1>
      <p>Category: {category}</p>
      <p>Page: {page}</p>
      <p>Path: {location.pathname}</p>
    </div>
  );
}
```

### 7.6 路由守卫

```jsx
import { Navigate, useLocation } from 'react-router-dom';

function PrivateRoute({ children }) {
  const isAuthenticated = localStorage.getItem('token');
  const location = useLocation();
  
  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  
  return children;
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />
        <Route
          path="/dashboard"
          element={
            <PrivateRoute>
              <Dashboard />
            </PrivateRoute>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}

function Login() {
  const location = useLocation();
  const from = location.state?.from?.pathname || '/';
  
  return <div>Login Page. Redirect from: {from}</div>;
}
```

### 7.7 动态路由

```jsx
import { lazy, Suspense } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Users = lazy(() => import('./pages/Users'));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>Loading...</div>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/users" element={<Users />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

---

## 八、React调试工具使用方法

### 8.1 React Developer Tools

#### 安装

**Chrome扩展**：
1. 打开Chrome网上应用店
2. 搜索 "React Developer Tools"
3. 点击"添加至Chrome"

**Firefox扩展**：
1. 打开Firefox附加组件商店
2. 搜索 "React Developer Tools"
3. 点击"添加到Firefox"

#### 使用方法

1. **打开开发者工具**：按 `F12` 或 `Ctrl+Shift+I`
2. **切换到React标签**：在开发者工具中找到 "Components" 或 "Profiler" 标签
3. **查看组件树**：在 "Components" 标签中查看组件层级
4. **检查Props和State**：点击组件查看其props、state、hooks
5. **高亮更新**：在设置中启用"Highlight updates"查看组件渲染

#### 功能说明

| 功能 | 说明 |
|------|------|
| Components | 查看组件树、Props、State、Hooks |
| Profiler | 分析组件渲染性能 |
| Highlight Updates | 高亮显示组件更新 |
| Search | 搜索组件名称 |
| Filters | 过滤组件显示 |

### 8.2 React DevTools Profiler

#### 基本使用

```jsx
import { Profiler } from 'react';

function onRenderCallback(
  id,
  phase,
  actualDuration,
  baseDuration,
  startTime,
  commitTime
) {
  console.log(`${id} ${phase}`);
  console.log(`Actual duration: ${actualDuration}ms`);
  console.log(`Base duration: ${baseDuration}ms`);
}

function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <MyComponent />
    </Profiler>
  );
}
```

#### 性能分析步骤

1. 打开React DevTools
2. 切换到 "Profiler" 标签
3. 点击录制按钮（圆点图标）
4. 执行需要分析的操作
5. 点击停止录制
6. 查看火焰图和排名图

### 8.3 常用调试技巧

#### console.log调试

```jsx
function MyComponent({ data }) {
  console.log('MyComponent rendered:', data);
  
  useEffect(() => {
    console.log('Effect ran');
    return () => console.log('Effect cleanup');
  }, []);
  
  return <div>{data}</div>;
}
```

#### 使用debugger

```jsx
function handleClick() {
  debugger;
  console.log('Button clicked');
}
```

#### React严格模式

```jsx
import { StrictMode } from 'react';

function App() {
  return (
    <StrictMode>
      <MyApp />
    </StrictMode>
  );
}
```

#### 错误边界

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}

function App() {
  return (
    <ErrorBoundary>
      <MyComponent />
    </ErrorBoundary>
  );
}
```

### 8.4 常见问题排查

| 问题 | 排查方法 |
|------|----------|
| 组件不更新 | 检查state/props是否变化，查看引用类型 |
| 无限循环渲染 | 检查useEffect依赖，避免在渲染中setState |
| 内存泄漏 | 检查useEffect清理函数，取消订阅 |
| 性能问题 | 使用Profiler分析，检查不必要的渲染 |

---

## 九、性能优化

### 9.1 避免不必要的渲染

```jsx
import { memo, useMemo, useCallback } from 'react';

const ChildComponent = memo(function ChildComponent({ data, onClick }) {
  console.log('Child rendered');
  return <button onClick={onClick}>{data}</button>;
});

function ParentComponent() {
  const [count, setCount] = useState(0);
  
  const data = useMemo(() => 'Click me', []);
  const handleClick = useCallback(() => {
    console.log('Clicked');
  }, []);
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <ChildComponent data={data} onClick={handleClick} />
    </div>
  );
}
```

### 9.2 代码分割

```jsx
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### 9.3 虚拟列表

```bash
npm install react-window
```

```jsx
import { FixedSizeList } from 'react-window';

function VirtualList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <FixedSizeList
      height={400}
      width={300}
      itemCount={items.length}
      itemSize={35}
    >
      {Row}
    </FixedSizeList>
  );
}
```

---

## 十、学习路径

```
JSX语法 → 函数组件 → Hooks基础 → 状态管理 → 路由 → 性能优化 → 实战项目
```

### 10.1 JSX和组件基础

**学习内容**：
- JSX语法
- 函数组件和类组件
- Props传递
- 事件处理
- 条件和列表渲染

**实践项目**：实现简单的计数器和待办列表

### 10.2 Hooks基础

**学习内容**：
- useState
- useEffect
- useRef
- 自定义Hook

**实践项目**：实现数据请求和本地存储

### 10.3 状态管理

**学习内容**：
- Context API
- Redux基础
- Redux Toolkit
- Zustand

**实践项目**：实现购物车功能

### 10.4 路由

**学习内容**：
- React Router基础
- 路由配置
- 导航和参数
- 路由守卫

**实践项目**：实现多页面应用

### 10.5 性能优化

**学习内容**：
- memo和useMemo
- useCallback
- 代码分割
- 性能分析工具

**实践项目**：优化大型列表渲染

---

## 十一、学习资源

- [React官网](https://react.dev/)
- [React Router](https://reactrouter.com/)
- [Redux](https://redux.js.org/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Zustand](https://zustand-demo.pmnd.rs/)
- [React新文档](https://react.dev/learn)

---

[返回目录](../README.md) | [下一篇 →](02-React Router与状态管理.md)
