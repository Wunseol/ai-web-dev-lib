# Ant Design组件库

> **Ant Design组件库**：蚂蚁企业级 React UI 组件库，Ant Design 6.0，CSS-in-JS 架构，设计令牌系统

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Ant Design](https://ant.design/)

---

## 一、Ant Design是什么

### 1.1 定义
Ant Design 是由蚂蚁集团开发和维护的企业级 React UI 组件库，提供丰富的开箱即用组件和完善的设计规范。Ant Design 6.0 采用 CSS-in-JS 架构，引入设计令牌（Design Token）系统，支持深度主题定制，是全球最流行的 React UI 组件库之一。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 设计令牌 | Design Token 系统实现全局主题定制和动态切换 |
| CSS-in-JS | 6.0 采用 cssinjs 方案，运行时按需生成样式 |
| 组件丰富 | 60+ 企业级组件，覆盖表格、表单、图表等场景 |
| 国际化 | 内置 40+ 语言包，支持 RTL 布局 |
| 暗色主题 | 内置暗色算法，一行配置切换暗色模式 |
| 无障碍 | 遵循 WAI-ARIA 标准，支持键盘导航 |
| TypeScript | 完整类型定义，类型安全开发 |
| Pro 组件 | ProComponents 提供高级业务组件 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 中后台系统 | 管理后台、数据面板、运营平台 |
| 企业应用 | ERP、CRM、OA 等企业级应用 |
| 数据展示 | 复杂表格、图表、仪表盘 |
| 表单密集 | 复杂表单验证、多步表单、动态表单 |
| 国际化 | 多语言企业应用 |
| SaaS 产品 | 需要专业外观和交互的商业产品 |

---

## 二、核心概念

### 2.1 设计令牌（Design Token）
设计令牌是 Ant Design 5.0+ 引入的主题定制方案，通过修改令牌值实现全局样式定制：

```tsx
import { ConfigProvider, theme } from 'antd';

function App() {
  return (
    <ConfigProvider
      theme={{
        token: {
          colorPrimary: '#1677ff',
          borderRadius: 6,
          fontSize: 14,
          colorBgContainer: '#ffffff',
          colorText: 'rgba(0, 0, 0, 0.88)',
        },
        algorithm: theme.defaultAlgorithm,
      }}
    >
      <MyApp />
    </ConfigProvider>
  );
}
```

令牌层级：

| 层级 | 说明 | 示例 |
|------|------|------|
| 全局令牌 | 全局基础变量 | colorPrimary、borderRadius |
| 别名令牌 | 语义化别名 | colorBgContainer、colorText |
| 组件令牌 | 组件级定制 | Button.colorPrimary、Table.headerBg |

暗色模式：
```tsx
<ConfigProvider
  theme={{
    algorithm: theme.darkAlgorithm,
  }}
>
  <MyApp />
</ConfigProvider>
```

### 2.2 组件体系
Ant Design 提供完整的企业级组件体系：

| 分类 | 组件 | 说明 |
|------|------|------|
| 通用 | Button、Icon、Typography | 基础交互元素 |
| 布局 | Layout、Grid、Space | 页面布局容器 |
| 导航 | Menu、Breadcrumb、Pagination、Steps | 导航与引导 |
| 数据录入 | Form、Input、Select、DatePicker、Upload | 表单与输入 |
| 数据展示 | Table、List、Tree、Descriptions、Tag | 数据展示 |
| 反馈 | Modal、Message、Notification、Drawer | 操作反馈 |
| 其他 | ConfigProvider、LocaleProvider | 全局配置 |

### 2.3 主题定制
Ant Design 6.0 支持多维度主题定制：

**全局主题：**
```tsx
<ConfigProvider
  theme={{
    token: {
      colorPrimary: '#722ed1',
      colorSuccess: '#52c41a',
      colorWarning: '#faad14',
      colorError: '#ff4d4f',
      borderRadius: 8,
      fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
    },
  }}
>
  <App />
</ConfigProvider>
```

**组件级主题：**
```tsx
<ConfigProvider
  theme={{
    components: {
      Button: {
        colorPrimary: '#722ed1',
        algorithm: true,
        defaultBorderColor: '#d9d9d9',
      },
      Table: {
        headerBg: '#fafafa',
        rowHoverBg: '#f5f5f5',
      },
      Input: {
        colorBorder: '#d9d9d9',
        activeBorderColor: '#722ed1',
      },
    },
  }}
>
  <App />
</ConfigProvider>
```

**动态主题切换：**
```tsx
import { ConfigProvider, theme, Switch } from 'antd';
import { useState } from 'react';

function App() {
  const [isDark, setIsDark] = useState(false);

  return (
    <ConfigProvider
      theme={{
        algorithm: isDark ? theme.darkAlgorithm : theme.defaultAlgorithm,
        token: {
          colorPrimary: '#722ed1',
        },
      }}
    >
      <Switch
        checked={isDark}
        onChange={setIsDark}
        checkedChildren="🌙"
        unCheckedChildren="☀️"
      />
      <MyApp />
    </ConfigProvider>
  );
}
```

### 2.4 国际化
Ant Design 内置 40+ 语言包，通过 ConfigProvider 配置：

```tsx
import { ConfigProvider } from 'antd';
import zhCN from 'antd/locale/zh_CN';
import enUS from 'antd/locale/en_US';
import jaJP from 'antd/locale/ja_JP';

function App({ locale }) {
  const localeMap = {
    zh: zhCN,
    en: enUS,
    ja: jaJP,
  };

  return (
    <ConfigProvider locale={localeMap[locale]}>
      <MyApp />
    </ConfigProvider>
  );
}
```

---

## 三、安装与使用

### 3.1 安装
```bash
npm install antd @ant-design/icons
```

### 3.2 基础使用
```tsx
import { Button, Space, message } from 'antd';
import { PlusOutlined, DeleteOutlined } from '@ant-design/icons';

function Toolbar() {
  const [messageApi, contextHolder] = message.useMessage();

  const handleAdd = () => {
    messageApi.success('添加成功');
  };

  return (
    <>
      {contextHolder}
      <Space>
        <Button type="primary" icon={<PlusOutlined />} onClick={handleAdd}>
          新增
        </Button>
        <Button danger icon={<DeleteOutlined />}>
          删除
        </Button>
        <Button>取消</Button>
      </Space>
    </>
  );
}
```

### 3.3 表格组件
```tsx
import { Table, Tag, Space, Button } from 'antd';
import type { ColumnsType } from 'antd/es/table';

interface User {
  key: string;
  name: string;
  age: number;
  email: string;
  role: string;
  status: 'active' | 'inactive';
}

const columns: ColumnsType<User> = [
  { title: '姓名', dataIndex: 'name', key: 'name' },
  { title: '年龄', dataIndex: 'age', key: 'age' },
  { title: '邮箱', dataIndex: 'email', key: 'email' },
  { title: '角色', dataIndex: 'role', key: 'role' },
  {
    title: '状态',
    dataIndex: 'status',
    key: 'status',
    render: (status) => (
      <Tag color={status === 'active' ? 'green' : 'red'}>
        {status === 'active' ? '启用' : '禁用'}
      </Tag>
    ),
  },
  {
    title: '操作',
    key: 'action',
    render: (_, record) => (
      <Space>
        <Button type="link" size="small">编辑</Button>
        <Button type="link" size="small" danger>删除</Button>
      </Space>
    ),
  },
];

const data: User[] = [
  { key: '1', name: '张三', age: 28, email: 'zhangsan@example.com', role: '管理员', status: 'active' },
  { key: '2', name: '李四', age: 32, email: 'lisi@example.com', role: '编辑', status: 'inactive' },
];

<UserTable />
<Table columns={columns} dataSource={data} pagination={{ pageSize: 10 }} />
```

### 3.4 表单组件
```tsx
import { Form, Input, Select, Button, DatePicker, message } from 'antd';

function UserForm() {
  const [form] = Form.useForm();

  const onFinish = (values: any) => {
    message.success('提交成功');
    console.log(values);
  };

  return (
    <Form
      form={form}
      layout="vertical"
      onFinish={onFinish}
      initialValues={{ role: 'user' }}
    >
      <Form.Item name="name" label="姓名" rules={[{ required: true, message: '请输入姓名' }]}>
        <Input placeholder="请输入姓名" />
      </Form.Item>
      <Form.Item name="email" label="邮箱" rules={[{ required: true, type: 'email', message: '请输入有效邮箱' }]}>
        <Input placeholder="请输入邮箱" />
      </Form.Item>
      <Form.Item name="role" label="角色" rules={[{ required: true }]}>
        <Select options={[
          { value: 'admin', label: '管理员' },
          { value: 'editor', label: '编辑' },
          { value: 'user', label: '普通用户' },
        ]} />
      </Form.Item>
      <Form.Item name="birthday" label="生日">
        <DatePicker />
      </Form.Item>
      <Form.Item>
        <Button type="primary" htmlType="submit">提交</Button>
        <Button onClick={() => form.resetFields()} style={{ marginLeft: 8 }}>重置</Button>
      </Form.Item>
    </Form>
  );
}
```

---

## 四、与shadcn/ui对比

| 特性 | Ant Design | shadcn/ui |
|------|------------|-----------|
| 安装方式 | npm 包 | CLI 复制到项目 |
| 样式方案 | CSS-in-JS | Tailwind CSS |
| 主题系统 | Design Token | CSS 变量 |
| 组件数量 | 60+ | 40+ |
| 设计风格 | Ant Design 规范 | 极简可定制 |
| 开箱即用 | 高度封装，配置即用 | 需自行组合 |
| 定制难度 | Token 系统较易 | 直接修改源码 |
| 包体积 | 较大（按需引入） | 极小（按需复制） |
| 无障碍 | 内置支持 | Radix UI 内置 |
| 暗色模式 | 内置算法 | CSS 变量切换 |
| 国际化 | 内置 40+ 语言 | 需自行处理 |
| 适用场景 | 中后台、企业应用 | 高度定制项目 |
| 技术栈 | React | React |
| 学习曲线 | 中等 | 较低 |

---

## 五、适用场景

### 5.1 最佳场景
- **中后台管理系统**：表格、表单、权限管理开箱即用
- **企业级应用**：规范的设计体系和组件库
- **数据密集型**：ProTable/ProForm 提供高级数据操作
- **国际化项目**：内置多语言支持

### 5.2 ProComponents
Ant Design Pro 组件提供高级业务组件：

```bash
npm install @ant-design/pro-components
```

```tsx
import { ProTable } from '@ant-design/pro-components';

function UserManage() {
  return (
    <ProTable
      columns={[
        { title: '姓名', dataIndex: 'name' },
        { title: '邮箱', dataIndex: 'email' },
        { title: '角色', dataIndex: 'role', valueEnum: {
          admin: { text: '管理员', status: 'Success' },
          editor: { text: '编辑', status: 'Warning' },
        }},
      ]}
      request={async (params) => {
        const res = await fetch('/api/users', { params });
        return { data: res.data, total: res.total, success: true };
      }}
      search={{ labelWidth: 'auto' }}
      pagination={{ pageSize: 10 }}
    />
  );
}
```

### 5.3 不适合场景
- 轻量级项目（推荐 shadcn/ui 或 Headless UI）
- 非 React 项目
- 需要极致包体积优化的项目

---

## 六、学习资源

- [Ant Design 官方文档](https://ant.design/docs/react/introduce-cn)
- [Ant Design 组件列表](https://ant.design/components/overview-cn)
- [Ant Design Pro](https://pro.ant.design/)
- [ProComponents 文档](https://procomponents.ant.design/)
- [Ant Design GitHub](https://github.com/ant-design/ant-design)
- [Ant Design 主题编辑器](https://ant.design/theme-editor)

---

[← 上一篇](08-UnoCSS原子化CSS.md) | [下一篇 →](10-Element Plus组件库.md) | [返回目录](../README.md)
