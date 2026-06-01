# Playwright详解

> **Playwright**：现代浏览器自动化工具

> **官方文档**：[Playwright Python](https://playwright.dev/python/)
> **GitHub**：[microsoft/playwright](https://github.com/microsoft/playwright)
> **最新版本**：v1.59.1
> **文档版本**：v1.1
> **更新时间**：2026-05-03
> **预计学时**：4小时

⚠️ **版本变更警告**：Playwright版本更新频繁，API可能随版本变化。请以[官方文档](https://playwright.dev/python/)为准。

📌 **版本要求**：

- Python >= 3.8
- playwright >= 1.40.0

---

## 一、概述

### 1.1 是什么

Playwright是微软开发的现代浏览器自动化工具，支持Chromium、Firefox、WebKit三种浏览器引擎，可用于Web自动化测试、数据采集、RPA等场景。

### 1.2 能做什么

- Web自动化测试
- 网页数据采集
- 表单自动填写
- 截图和PDF生成
- 自动化业务流程

### 1.3 学习前置条件

- 已完成 [RPA基础概念](./01-RPA基础概念.md)
- Python基础（变量、函数、类）
- 了解HTML基础

---

## 二、环境准备

### 2.1 安装步骤

**安装Playwright**：

```bash
# 安装Playwright包
pip install playwright

# 安装浏览器
playwright install

# 如果只需要安装特定浏览器
playwright install chromium
```

**验证安装**：

```bash
# 查看版本
playwright --version
```

### 2.2 项目初始化

```bash
# 创建项目目录
mkdir playwright-demo
cd playwright-demo

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# 安装Playwright
pip install playwright
playwright install
```

### 2.3 常见问题

**Q1：安装浏览器失败？**

```bash
# 使用国内镜像
set PLAYWRIGHT_DOWNLOAD_HOST=https://npmmirror.com/mirrors/playwright/
playwright install
```

**Q2：运行报错"Executable doesn't exist"？**

```bash
# 重新安装浏览器
playwright install --force
```

---

## 三、核心概念

### 3.1 基础架构

```
Browser（浏览器）
    └── Browser Context（浏览器上下文/无痕模式）
            └── Page（页面/标签页）
                    └── Locator（元素定位器）
```

### 3.2 核心组件

| 组件      | 说明     | 示例                                       |
| ------- | ------ | ---------------------------------------- |
| Browser | 浏览器实例  | `browser = playwright.chromium.launch()` |
| Context | 浏览器上下文 | `context = browser.new_context()`        |
| Page    | 页面实例   | `page = context.new_page()`              |
| Locator | 元素定位器  | `page.locator('button')`                 |

### 3.3 定位器（Locator）

**常用定位方式**：

| 方式     | 语法                                | 示例                               |
| ------ | --------------------------------- | -------------------------------- |
| CSS选择器 | `page.locator('css=selector')`    | `page.locator('css=.btn')`       |
| 文本     | `page.get_by_text('text')`        | `page.get_by_text('登录')`         |
| 角色     | `page.get_by_role('role')`        | `page.get_by_role('button')`     |
| 标签     | `page.get_by_label('label')`      | `page.get_by_label('用户名')`       |
| 占位符    | `page.get_by_placeholder('text')` | `page.get_by_placeholder('请输入')` |
| 测试ID   | `page.get_by_test_id('id')`       | `page.get_by_test_id('submit')`  |

---

## 四、快速开始

### 4.1 第一个示例

**同步模式**：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    # 启动浏览器
    browser = p.chromium.launch(headless=False)

    # 创建上下文和页面
    context = browser.new_context()
    page = context.new_page()

    # 访问网页
    page.goto('https://www.example.com')

    # 获取页面标题
    title = page.title()
    print(f'页面标题: {title}')

    # 截图
    page.screenshot(path='screenshot.png')

    # 关闭浏览器
    browser.close()
```

**异步模式**：

```python
import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=False)
        page = await browser.new_page()
        await page.goto('https://www.example.com')
        title = await page.title()
        print(f'页面标题: {title}')
        await browser.close()

asyncio.run(main())
```

### 4.2 代码解析

```python
# 1. 导入Playwright
from playwright.sync_api import sync_playwright

# 2. 创建Playwright上下文管理器
with sync_playwright() as p:

    # 3. 启动浏览器
    # headless=False 表示显示浏览器窗口
    browser = p.chromium.launch(headless=False)

    # 4. 创建页面
    page = browser.new_page()

    # 5. 访问网页
    page.goto('https://www.example.com')

    # 6. 操作页面
    # ...

    # 7. 关闭浏览器
    browser.close()
```

### 4.3 运行结果

```
页面标题: Example Domain
```

---

## 五、进阶使用

### 5.1 元素操作

**点击元素**：

```python
# 方式1：使用CSS选择器
page.click('button.submit')

# 方式2：使用文本
page.get_by_text('登录').click()

# 方式3：使用角色
page.get_by_role('button', name='提交').click()

# 方式4：使用Locator
button = page.locator('button.submit')
button.click()
```

**输入文本**：

```python
# 方式1：直接输入
page.fill('input[name="username"]', 'admin')

# 方式2：使用Locator
username = page.get_by_label('用户名')
username.fill('admin')

# 方式3：逐字符输入（模拟真实输入）
page.type('input[name="password"]', '123456', delay=100)
```

**选择下拉框**：

```python
# 选择选项
page.select_option('select#country', 'China')

# 通过值选择
page.select_option('select#country', value='cn')

# 通过标签选择
page.select_option('select#country', label='中国')
```

### 5.2 等待机制

**自动等待**：
Playwright会自动等待元素可操作，无需手动添加等待。

```python
# Playwright会自动等待按钮可点击
page.click('button')  # 自动等待
```

**显式等待**：

```python
# 等待元素出现
page.wait_for_selector('.result')

# 等待元素消失
page.wait_for_selector('.loading', state='hidden')

# 等待导航完成
page.wait_for_load_state('networkidle')

# 等待特定时间
page.wait_for_timeout(1000)  # 等待1秒
```

### 5.3 数据采集

**获取文本**：

```python
# 获取单个元素文本
text = page.locator('.title').text_content()

# 获取多个元素文本
texts = page.locator('.item').all_text_contents()

# 获取元素属性
href = page.locator('a.link').get_attribute('href')
```

**获取数据**：

```python
# 采集商品列表
products = page.locator('.product-item').all()
for product in products:
    name = product.locator('.name').text_content()
    price = product.locator('.price').text_content()
    print(f'{name}: {price}')
```

### 5.4 登录示例

```python
from playwright.sync_api import sync_playwright

def login_example():
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=False)
        page = browser.new_page()

        # 访问登录页
        page.goto('https://example.com/login')

        # 填写表单
        page.fill('input[name="username"]', 'admin')
        page.fill('input[name="password"]', '123456')

        # 点击登录
        page.click('button[type="submit"]')

        # 等待登录成功
        page.wait_for_url('**/dashboard')

        print('登录成功！')

        browser.close()

login_example()
```

### 5.5 最佳实践

**1. 使用Locator而非选择器字符串**：

```python
# 推荐
button = page.get_by_role('button', name='提交')
button.click()

# 不推荐
page.click('button.submit-btn')
```

**2. 使用上下文隔离**：

```python
# 每个测试使用独立的上下文
context = browser.new_context()
page = context.new_page()
```

**3. 保存登录状态**：

```python
# 保存状态
context.storage_state(path='auth.json')

# 加载状态
context = browser.new_context(storage_state='auth.json')
```

---

## 六、实践练习

### 6.1 练习任务

**任务1：基础操作**

1. 启动浏览器访问 https://www.baidu.com
2. 在搜索框输入"Playwright"
3. 点击搜索按钮
4. 截图保存结果

**任务2：数据采集**

1. 访问任意新闻网站
2. 采集首页新闻标题列表
3. 输出标题和链接

**任务3：表单操作**

1. 找一个有表单的网页
2. 自动填写表单
3. 提交表单

### 6.2 参考答案

**任务1参考代码**：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    page = browser.new_page()

    page.goto('https://www.baidu.com')
    page.fill('input#kw', 'Playwright')
    page.click('input#su')

    page.wait_for_load_state('networkidle')
    page.screenshot(path='baidu_result.png')

    browser.close()
```

### 6.3 验收标准

| 标准   | 要求                 |
| ---- | ------------------ |
| 环境搭建 | 能独立安装和配置Playwright |
| 基础操作 | 能完成页面访问、元素操作、截图    |
| 数据采集 | 能采集网页数据并保存         |

---

## 七、问题排查

### 7.1 常见错误

**错误1：元素未找到**

```
Error: strict mode violation: locator resolved to 2 elements
```

解决：使用更精确的选择器或 `.first` / `.nth(index)`

**错误2：超时**

```
Error: page.goto: Timeout 30000ms exceeded
```

解决：增加超时时间 `page.goto(url, timeout=60000)`

**错误3：元素不可交互**

```
Error: element is not attached to the DOM
```

解决：等待页面稳定后再操作

### 7.2 调试技巧

**开启调试模式**：

```bash
# 启动调试模式
playwright codegen https://example.com

# 运行时调试
PWDEBUG=1 python script.py
```

**慢动作模式**：

```python
browser = p.chromium.launch(
    headless=False,
    slow_mo=1000  # 每个操作延迟1秒
)
```

**截图调试**：

```python
# 失败时截图
try:
    page.click('button')
except Exception as e:
    page.screenshot(path='error.png')
    raise e
```

### 7.3 资源链接

- [Playwright官方文档](https://playwright.dev/python/)
- [Playwright GitHub](https://github.com/microsoft/playwright-python)
- [选择器最佳实践](https://playwright.dev/python/docs/selectors)

---

## 八、下一步学习

完成本学习文档后，建议继续学习：

- [05_LangChain基础.md](./05-LangChain基础.md) - 学习LangChain框架
- [Dify平台详解](../02-工作流设计/05-Dify平台.md) - 学习低代码AI应用平台

---

[← 返回技术栈清单](./00-技术栈清单.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队

[← 上一篇](01-RPA基础概念.md) | [返回目录](../README.md) | [下一篇 →](03-Selenium自动化.md)