# RPA基础概念

> **RPA**：机器人流程自动化入门

> **文档版本**：v1.0
> **更新时间**：2026-05-03

---

## 一、RPA是什么

RPA（Robotic Process Automation，机器人流程自动化）是一种软件技术，通过模拟人类操作，自动执行重复性、规则性的业务流程。

### 核心特点

| 特点   | 说明          |
| ---- | ----------- |
| 自动化  | 自动执行重复性任务   |
| 模拟操作 | 模拟人类的键盘鼠标操作 |
| 规则驱动 | 基于预设规则执行    |
| 非侵入式 | 不需要修改现有系统   |

### 适用场景

| 场景   | 说明        |
| ---- | --------- |
| 数据录入 | 自动填写表单    |
| 数据采集 | 自动抓取网页数据  |
| 报表生成 | 自动生成和发送报表 |
| 流程审批 | 自动处理审批流程  |

---

## 二、RPA工具对比

| 工具         | 特点         | 价格   | 推荐指数  |
| ---------- | ---------- | ---- | ----- |
| 影刀RPA      | 国产主流，可视化操作 | 商业软件 | ★★★★★ |
| Playwright | 开源，Web自动化  | 免费   | ★★★★★ |
| Selenium   | 开源，Web自动化  | 免费   | ★★★★☆ |
| UiPath     | 国际主流，功能强大  | 商业软件 | ★★★★☆ |

---

## 三、Playwright基础

### 3.1 安装

```bash
pip install playwright
playwright install
```

### 3.2 基本使用

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto('https://example.com')

    title = page.title()
    content = page.content()

    browser.close()
```

### 3.3 常用操作

| 操作   | 代码                                       |
| ---- | ---------------------------------------- |
| 打开页面 | `page.goto('url')`                       |
| 点击元素 | `page.click('selector')`                 |
| 输入文本 | `page.fill('selector', 'text')`          |
| 获取文本 | `page.text_content('selector')`          |
| 截图   | `page.screenshot(path='screenshot.png')` |

### 3.4 元素定位

| 选择器    | 示例                                 |
| ------ | ---------------------------------- |
| CSS选择器 | `page.click('.btn')`               |
| 文本选择器  | `page.click('text=登录')`            |
| 属性选择器  | `page.click('[data-id="submit"]')` |

---

## 四、数据采集实战

### 4.1 采集商品信息

```python
from playwright.sync_api import sync_playwright

def scrape_products(url):
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.goto(url)

        products = []
        items = page.query_selector_all('.product-item')

        for item in items:
            product = {
                'name': item.query_selector('.name').text_content(),
                'price': item.query_selector('.price').text_content(),
                'link': item.query_selector('a').get_attribute('href')
            }
            products.append(product)

        browser.close()
        return products
```

### 4.2 表单自动填写

```python
from playwright.sync_api import sync_playwright

def fill_form(url, data):
    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.goto(url)

        page.fill('#username', data['username'])
        page.fill('#password', data['password'])
        page.click('button[type="submit"]')

        page.wait_for_load_state('networkidle')
        browser.close()
```

---

## 五、高级技巧

### 5.1 处理弹窗

```python
page.on('dialog', lambda dialog: dialog.accept())
```

### 5.2 等待元素

```python
page.wait_for_selector('.loaded')
page.wait_for_load_state('networkidle')
```

### 5.3 处理iframe

```python
frame = page.frame_locator('iframe').locator('body')
frame.click('.btn')
```

---

## 六、影刀RPA简介

### 6.1 是什么

影刀RPA是国内主流的RPA工具，提供可视化操作界面，无需编程基础即可实现业务流程自动化。

### 6.2 特点

| 特点    | 说明           |
| ----- | ------------ |
| 国产主流  | 国内市场占有率高     |
| 可视化操作 | 拖拽式流程设计，无需编程 |
| 易上手   | 学习曲线平缓       |
| 本地化支持 | 中文文档、技术支持完善  |
| 企业级   | 支持大规模部署      |

### 6.3 与Playwright对比

| 对比项  | Playwright | 影刀RPA  |
| ---- | ---------- | ------ |
| 技术门槛 | 需要编程基础     | 无需编程   |
| 灵活性  | 高度灵活       | 可视化配置  |
| 适用场景 | Web自动化     | 全场景自动化 |
| 学习成本 | 中等         | 低      |
| 价格   | 开源免费       | 商业软件   |

---

## 七、学习资源

- [Playwright官方文档](https://playwright.dev/python/)
- [Playwright GitHub](https://github.com/microsoft/playwright-python)
- [影刀RPA官网](https://www.yingdao.com/)

---

[返回目录](../README.md) | [下一篇 →](02-Playwright详解.md)

> 文档更新时间：2026-05-03
> 维护者：镜星人工智能科技团队
