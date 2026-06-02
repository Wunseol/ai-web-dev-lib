# Maestro移动端测试

> **Maestro移动端测试**：YAML声明式移动端UI测试框架，2025年移动端测试新选择

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Maestro](https://maestro.mobile.dev/)

---

## 一、Maestro是什么

### 1.1 定义
Maestro是Mobile Dev开源的移动端UI测试框架，采用YAML声明式语法编写测试流程，支持iOS和Android双平台。它无需编译测试代码、无需嵌入测试SDK，直接操作设备屏幕元素，极大降低了移动端UI测试的编写与维护成本。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| YAML声明式 | 用简洁的YAML描述测试步骤，无需编写代码 |
| 跨平台 | 同一套YAML流程可同时在iOS和Android上运行 |
| 无需编译 | 测试脚本独立于应用代码，无需重新构建APP |
| 无需嵌入SDK | 不需要在应用中集成测试依赖 |
| 内置断言 | 支持文本可见性、元素存在性、截图对比等断言 |
| 快速执行 | 直接与设备渲染层交互，执行速度远超传统框架 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 回归测试 | 每次发版前快速验证核心流程 |
| 冒烟测试 | CI/CD流水线中快速验证关键路径 |
| 跨平台验证 | 一套YAML同时验证iOS和Android行为一致性 |
| 非技术人员参与 | 产品经理、QA可用YAML编写测试用例 |
| 快速原型验证 | 开发阶段快速验证UI交互逻辑 |

---

## 二、核心概念

### 2.1 Flow（测试流程）
Flow是Maestro的核心概念，一个YAML文件定义一个测试流程：

```yaml
appId: com.example.myapp
---
- launchApp
- assertVisible: "欢迎"
- tapOn: "开始使用"
- assertVisible: "请输入手机号"
- inputText: "13800138000"
- tapOn: "获取验证码"
- assertVisible: "验证码已发送"
```

### 2.2 选择器
Maestro提供多种元素定位方式：

| 选择器 | 语法 | 说明 |
|--------|------|------|
| 文本匹配 | `tapOn: "登录"` | 匹配可见文本 |
| ID匹配 | `tapOn: { id: "btn_login" }` | 匹配资源ID |
| 正则匹配 | `tapOn: "用户.*"` | 正则表达式匹配 |
| 点坐标 | `tapOn: { point: "50%,80%" }` | 按屏幕百分比点击 |
| 多条件组合 | `tapOn: { text: "提交", index: 1 }` | 组合条件与索引 |

### 2.3 断言与验证
```yaml
- assertVisible: "订单已创建"
- assertNotVisible: "加载中"
- assertTrue:
    label: "价格大于0"
    condition: "${price} > 0"
- assertSnapshot: "订单确认页"
```

### 2.4 环境变量与条件
```yaml
env:
  USERNAME: "test@example.com"
  PASSWORD: "test1234"
---
- inputText: "${USERNAME}"
- inputText: "${PASSWORD}"
- tapOn: "登录"
- runFlow:
    when:
      visible: "双因素验证"
    commands:
      - inputText: "123456"
      - tapOn: "验证"
```

---

## 三、技术对比

| 特性 | Maestro | Appium | Detox |
|------|---------|--------|-------|
| 编写方式 | YAML声明式 | 代码（JS/Python/Java） | 代码（JS/TS） |
| 学习成本 | 极低 | 高 | 中 |
| 跨平台 | iOS + Android | iOS + Android | iOS + Android（React Native） |
| 执行速度 | 快 | 慢（WebDriver协议） | 中 |
| 需要编译 | 否 | 否 | 是（需嵌入测试依赖） |
| 需要SDK | 否 | 否 | 是 |
| 元素定位 | 文本/ID/坐标 | XPath/UISelector | testID |
| CI集成 | 简单 | 复杂 | 中等 |
| 社区生态 | 成长中 | 成熟 | 成熟 |

---

## 四、快速上手

### 4.1 安装
```bash
curl -Ls "https://get.maestro.mobile.dev" | bash
maestro --version
```

### 4.2 编写测试流程
创建 `login.yaml`：

```yaml
appId: com.example.myapp
name: 登录流程测试
tags:
  - login
  - smoke
---
- launchApp
- assertVisible: "欢迎回来"
- tapOn: "手机号输入框"
- inputText: "13800138000"
- tapOn: "密码输入框"
- inputText: "Test@1234"
- tapOn: "登录"
- assertVisible: "首页"
- assertVisible: "推荐内容"
```

### 4.3 运行测试
```bash
maestro test login.yaml
maestro test --platform android login.yaml
maestro test --platform ios login.yaml
```

### 4.4 子流程复用
```yaml
appId: com.example.myapp
---
- runFlow: login.yaml
- tapOn: "我的订单"
- assertVisible: "订单列表"
- tapOn:
    text: "查看详情"
    index: 0
- assertVisible: "订单详情"
```

---

## 五、最佳实践

1. **流程拆分**：将复杂测试拆分为多个子Flow，通过`runFlow`组合复用
2. **环境变量管理**：使用`env`块管理测试数据，避免硬编码敏感信息
3. **标签分类**：使用`tags`对测试分类，CI中按标签选择运行范围
4. **等待策略**：Maestro自动等待元素出现，避免手动添加`sleep`，必要时用`assertVisible`做显式等待
5. **截图对比**：关键页面使用`assertSnapshot`进行视觉回归测试
6. **CI集成**：使用`maestro test --format junit`输出JUnit报告，集成到CI流水线

---

## 六、学习资源

- [Maestro官方文档](https://maestro.mobile.dev/)
- [Maestro GitHub](https://github.com/mobile-dev-inc/Maestro)
- [Maestro示例仓库](https://github.com/mobile-dev-inc/maestro-samples)
- [Maestro Cloud](https://cloud.maestro.mobile.dev/)
- [Maestro vs Appium对比](https://maestro.mobile.dev/getting-started/why-maestro)

---

[← 上一篇](06-性能测试.md) | [返回目录](../README.md)
