# Chrome DevTools

> **Chrome DevTools**：浏览器内置开发者调试工具

> **官方文档**：[Chrome DevTools](https://developer.chrome.com/docs/devtools/)

---

## 一、工具简介

Chrome DevTools是Chrome浏览器内置的开发者工具，用于调试网页、分析性能、检查元素。它是前端开发必备的调试工具。

### 核心功能

| 功能 | 说明 |
|------|------|
| 元素检查 | 查看和编辑DOM、CSS |
| 控制台 | JavaScript交互式环境 |
| 网络分析 | 查看网络请求和响应 |
| 性能分析 | 分析页面性能瓶颈 |
| 应用存储 | 管理本地存储、Cookie |
| 安全检查 | 查看证书、安全问题 |

---

## 二、打开方式

### 快捷键打开

| 操作 | Windows/Linux | macOS |
|------|---------------|-------|
| 打开DevTools | F12 | Cmd+Option+I |
| 打开元素面板 | Ctrl+Shift+C | Cmd+Option+C |
| 打开控制台 | Ctrl+Shift+J | Cmd+Option+J |

### 菜单打开

1. 右键页面 → 检查
2. Chrome菜单 → 更多工具 → 开发者工具

### 命令菜单

按 `Ctrl+Shift+P` (Windows/Linux) 或 `Cmd+Shift+P` (macOS) 打开命令菜单，可以快速访问所有功能。

---

## 三、面板功能

### Elements面板

**查看DOM结构：**
- 展开节点查看子元素
- 搜索元素：`Ctrl+F` / `Cmd+F`

**编辑DOM：**
- 双击元素名可修改
- 双击属性可修改
- 右键 → Edit as HTML

**查看CSS：**
- 选中元素后，右侧显示样式
- 点击样式值可修改
- 取消勾选可禁用样式

**计算样式：**
- 切换到Computed标签
- 查看最终计算的样式值

**盒模型：**
- 在Styles面板顶部显示
- 可视化查看margin、border、padding

### Console面板

**基本输出：**
```javascript
console.log('普通日志');
console.info('信息日志');
console.warn('警告日志');
console.error('错误日志');
console.debug('调试日志');
```

**格式化输出：**
```javascript
// 表格输出
console.table([{name: '张三', age: 25}, {name: '李四', age: 30}]);

// 分组输出
console.group('用户信息');
console.log('姓名：张三');
console.log('年龄：25');
console.groupEnd();

// 计时
console.time('操作耗时');
// ... 代码执行
console.timeEnd('操作耗时');
```

**选择元素：**
```javascript
// 选择单个元素
document.querySelector('div')
$('div')  // 简写

// 选择多个元素
document.querySelectorAll('div')
$$('div')  // 简写

// 选择最近 inspected 的元素
$0
```

**执行代码：**
```javascript
// 直接输入代码执行
2 + 2  // 输出 4

// 定义变量
let name = '张三';

// 定义函数
function greet(name) {
  return `Hello, ${name}!`;
}
```

### Network面板

**查看请求：**
1. 打开Network面板
2. 刷新页面捕获请求
3. 点击请求查看详情

**请求详情：**

| 标签 | 说明 |
|------|------|
| Headers | 请求头和响应头 |
| Preview | 响应预览 |
| Response | 原始响应 |
| Timing | 请求时间线 |

**过滤请求：**
```bash
# 按类型过滤
method:POST

# 按域名过滤
domain:api.example.com

# 按状态码过滤
status-code:200

# 组合过滤
method:POST status-code:200
```

**禁用缓存：**
- 勾选"Disable cache"
- 或在Network面板打开时按住Shift刷新

### Sources面板

**查看源代码：**
- 左侧文件树导航
- 点击文件查看源码

**断点调试：**
1. 点击行号添加断点
2. 刷新页面或触发代码
3. 代码在断点处暂停

**断点类型：**
- 普通断点：点击行号
- 条件断点：右键行号 → Add conditional breakpoint
- DOM断点：右键元素 → Break on

**调试控制：**
- Resume (F8)：继续执行
- Step Over (F10)：单步跳过
- Step Into (F11)：单步进入
- Step Out (Shift+F11)：跳出

**Watch表达式：**
- 右侧Watch面板
- 点击"+"添加表达式
- 实时查看变量值

### Performance面板

**录制性能：**
1. 点击录制按钮（圆点图标）
2. 操作页面
3. 点击停止录制
4. 分析结果

**性能指标：**

| 指标 | 说明 |
|------|------|
| FPS | 每秒帧数 |
| CPU | CPU使用情况 |
| NET | 网络请求时间线 |
| Main | 主线程活动 |

**分析建议：**
- 红色标记表示性能问题
- 点击查看详细信息
- 查看调用栈

### Application面板

**存储管理：**

| 存储 | 说明 |
|------|------|
| Local Storage | 本地存储 |
| Session Storage | 会话存储 |
| IndexedDB | 数据库存储 |
| Cookies | Cookie管理 |
| Cache Storage | 缓存存储 |

**查看存储：**
1. 展开存储类型
2. 点击域名
3. 查看键值对

**清除存储：**
1. Application → Storage
2. 点击"Clear site data"

---

## 四、调试技巧

### 断点调试

**代码断点：**
```javascript
function calculate(a, b) {
  debugger;  // 代码会在这一行暂停
  return a + b;
}
```

**条件断点：**
1. 右键行号
2. 选择"Add conditional breakpoint"
3. 输入条件表达式
4. 条件为true时暂停

**DOM断点：**
1. Elements面板右键元素
2. Break on → Subtree modifications / Attribute modifications / Node removal

### 网络调试

**模拟慢速网络：**
1. Network面板 → No throttling下拉
2. 选择预设（Slow 3G、Fast 3G）
3. 或自定义速度

**阻止请求：**
1. Network面板 → 右键请求
2. Block request URL

**重放请求：**
1. 右键请求
2. Copy → Copy as fetch
3. 在Console中修改并执行

### 移动端调试

**设备模拟：**
1. 点击设备工具栏图标
2. 选择设备型号
3. 调整视口大小

**触摸模拟：**
- 点击"Toggle device toolbar"
- 选择设备类型

**真机调试：**
1. 手机开启USB调试
2. 连接电脑
3. 访问 chrome://inspect

---

## 五、常用快捷键

### 通用快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 打开DevTools | F12 | Cmd+Option+I |
| 命令菜单 | Ctrl+Shift+P | Cmd+Shift+P |
| 切换面板 | Ctrl+[ / ] | Cmd+[ / ] |
| 切换抽屉 | Esc | Esc |

### Elements面板

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 编辑属性 | Enter | Enter |
| 隐藏元素 | H | H |
| 删除元素 | Delete | Delete |

### Console面板

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 清空控制台 | Ctrl+L | Ctrl+L |
| 执行代码 | Enter | Enter |
| 多行输入 | Shift+Enter | Shift+Enter |

### Sources面板

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 继续 | F8 | F8 |
| 单步跳过 | F10 | F10 |
| 单步进入 | F11 | F11 |
| 单步跳出 | Shift+F11 | Shift+F11 |

---

## 六、实用技巧

### 快捷操作

**快速选择元素：**
- `Ctrl+Shift+C` / `Cmd+Option+C`
- 点击页面元素

**截图：**
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. 输入"screenshot"
3. 选择截图类型

**查看事件监听：**
1. Elements面板选中元素
2. 右侧Event Listeners标签
3. 展开查看绑定的监听器

### 性能优化

**Lighthouse审计：**
1. 点击Lighthouse标签
2. 选择审计类别
3. 点击"Analyze page load"
4. 查看优化建议

**Coverage分析：**
1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. 输入"Show Coverage"
3. 点击录制
4. 查看未使用的代码

### 安全检查

**查看证书：**
1. 点击地址栏锁图标
2. 查看证书信息

**安全面板：**
1. Security标签
2. 查看安全状态
3. 查看证书详情

---

## 七、常见问题

### Q: 控制台输出太多，如何过滤？

使用过滤框：
```javascript
// 只显示错误
-/info -/warn -/log

// 只显示包含特定文字
搜索关键词

// 正则表达式
/regex/
```

### Q: 如何查看元素的事件？

1. Elements面板选中元素
2. 右侧Event Listeners标签
3. 展开查看所有事件
4. 点击跳转到代码位置

### Q: 如何模拟地理位置？

1. `Ctrl+Shift+P` / `Cmd+Shift+P`
2. 输入"Sensors"
3. 选择地理位置或自定义坐标

---

## 八、学习资源

- [Chrome DevTools文档](https://developer.chrome.com/docs/devtools/)
- [DevTools技巧](https://developer.chrome.com/docs/devtools/tips/)
- [Console API参考](https://developer.chrome.com/docs/devtools/console/api/)
- [Command Menu参考](https://developer.chrome.com/docs/devtools/command-menu/)

---

---

[返回目录](../README.md) | [下一篇 →](02-VS Code编辑器.md)

*文档更新时间：2026-04-29*
*维护者：技术团队*
*版本信息更新：参照Chrome DevTools官方文档*
