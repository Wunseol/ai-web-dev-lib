# Selenium自动化（开源）

> **Selenium**：经典浏览器自动化工具

Selenium（开源）是最经典的浏览器自动化工具，支持多种编程语言和浏览器，生态成熟稳定，是Web自动化测试和RPA的首选工具之一。

---

## 一、是什么

Selenium（开源）是一个开源的浏览器自动化工具，支持多种浏览器（Chrome、Firefox、Safari、Edge等）和多种编程语言（Python、Java、JavaScript、C#等）。

### 应用场景

| 场景       | 说明          |
| -------- | ----------- |
| Web自动化测试 | 自动化测试Web应用  |
| 数据采集     | 网页数据抓取      |
| 表单自动填写   | 自动填写和提交表单   |
| 业务流程自动化  | 自动执行重复性业务操作 |

---

## 二、核心特点

| 特点   | 说明                           |
| ---- | ---------------------------- |
| 跨浏览器 | 支持Chrome、Firefox、Safari、Edge |
| 多语言  | 支持Python、Java、JavaScript、C#等 |
| 生态成熟 | 文档丰富，社区活跃                    |
| 稳定可靠 | 经过多年验证，生产可用                  |
| 开源免费 | 完全开源，可商用                     |

---

## 三、安装部署

### 3.1 安装Selenium

```bash
pip install selenium
```

### 3.2 安装浏览器驱动

```bash
pip install webdriver-manager
```

### 3.3 验证安装

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get("https://www.baidu.com")
print(driver.title)
driver.quit()
```

---

## 四、快速开始

### 4.1 基本浏览器操作

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

driver.get("https://www.baidu.com")

print(f"页面标题: {driver.title}")
print(f"当前URL: {driver.current_url}")

driver.quit()
```

### 4.2 元素定位

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get("https://www.baidu.com")

element_by_id = driver.find_element(By.ID, "kw")
element_by_name = driver.find_element(By.NAME, "wd")
element_by_class = driver.find_element(By.CLASS_NAME, "s_ipt")
element_by_css = driver.find_element(By.CSS_SELECTOR, "#kw")
element_by_xpath = driver.find_element(By.XPATH, '//input[@id="kw"]')

print("元素定位成功")

driver.quit()
```

### 4.3 表单操作

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get("https://www.baidu.com")

search_box = driver.find_element(By.ID, "kw")
search_box.send_keys("Selenium自动化")
search_box.send_keys(Keys.ENTER)

driver.implicitly_wait(5)

print(f"搜索结果页面: {driver.title}")

driver.quit()
```

---

## 五、核心功能详解

### 5.1 元素定位方式

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()

element = driver.find_element(By.ID, "username")
element = driver.find_element(By.NAME, "password")
element = driver.find_element(By.CLASS_NAME, "btn-primary")
element = driver.find_element(By.TAG_NAME, "input")
element = driver.find_element(By.LINK_TEXT, "登录")
element = driver.find_element(By.PARTIAL_LINK_TEXT, "登")
element = driver.find_element(By.CSS_SELECTOR, "#username")
element = driver.find_element(By.XPATH, '//input[@id="username"]')

elements = driver.find_elements(By.CLASS_NAME, "item")
print(f"找到 {len(elements)} 个元素")
```

### 5.2 元素操作

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys

driver = webdriver.Chrome()
driver.get("https://example.com/form")

element = driver.find_element(By.ID, "username")
element.send_keys("testuser")

element.clear()
element.send_keys("newuser")

print(f"元素文本: {element.text}")
print(f"元素属性: {element.get_attribute('value')}")

button = driver.find_element(By.ID, "submit")
button.click()

checkbox = driver.find_element(By.ID, "agree")
if not checkbox.is_selected():
    checkbox.click()

dropdown = driver.find_element(By.ID, "country")
dropdown.send_keys("China")
```

### 5.3 等待机制

**隐式等待**：

```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.implicitly_wait(10)

driver.get("https://example.com")
element = driver.find_element(By.ID, "content")
```

**显式等待**：

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://example.com")

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.presence_of_element_located((By.ID, "content"))
)

element = wait.until(
    EC.element_to_be_clickable((By.ID, "submit"))
)

element = wait.until(
    EC.visibility_of_element_located((By.ID, "message"))
)
```

### 5.4 浏览器操作

```python
from selenium import webdriver

driver = webdriver.Chrome()

driver.get("https://www.baidu.com")
driver.get("https://www.google.com")

driver.back()
driver.forward()
driver.refresh()

driver.maximize_window()
driver.set_window_size(1024, 768)

driver.save_screenshot("screenshot.png")

driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

result = driver.execute_script("return document.title;")
print(f"页面标题: {result}")
```

### 5.5 处理弹窗和框架

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()

driver.switch_to.frame("frame_name")
driver.switch_to.frame(0)
driver.switch_to.default_content()

driver.switch_to.alert.accept()
driver.switch_to.alert.dismiss()
alert_text = driver.switch_to.alert.text

driver.switch_to.window(driver.window_handles[1])
driver.close()
driver.switch_to.window(driver.window_handles[0])
```

### 5.6 高级用户交互

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.action_chains import ActionChains

driver = webdriver.Chrome()
driver.get("https://example.com")

actions = ActionChains(driver)

element = driver.find_element(By.ID, "draggable")
target = driver.find_element(By.ID, "droppable")
actions.drag_and_drop(element, target).perform()

element = driver.find_element(By.ID, "menu")
actions.move_to_element(element).perform()

element = driver.find_element(By.ID, "item")
actions.context_click(element).perform()

element = driver.find_element(By.ID, "input")
actions.double_click(element).perform()
```

---

## 六、实战案例

### 6.1 自动登录

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

def auto_login(url, username, password):
    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

    try:
        driver.get(url)

        wait = WebDriverWait(driver, 10)

        username_input = wait.until(
            EC.presence_of_element_located((By.ID, "username"))
        )
        username_input.send_keys(username)

        password_input = driver.find_element(By.ID, "password")
        password_input.send_keys(password)

        login_button = driver.find_element(By.ID, "submit")
        login_button.click()

        wait.until(EC.url_contains("dashboard"))
        print("登录成功")

        return driver

    except Exception as e:
        print(f"登录失败: {e}")
        driver.quit()
        return None

driver = auto_login("https://example.com/login", "user", "pass")
if driver:
    print(f"当前页面: {driver.current_url}")
    driver.quit()
```

### 6.2 数据采集

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import time

def scrape_products(url):
    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

    products = []

    try:
        driver.get(url)
        time.sleep(2)

        items = driver.find_elements(By.CLASS_NAME, "product-item")

        for item in items:
            try:
                name = item.find_element(By.CLASS_NAME, "product-name").text
                price = item.find_element(By.CLASS_NAME, "product-price").text

                products.append({
                    "name": name,
                    "price": price
                })
            except:
                continue

        next_button = driver.find_elements(By.CLASS_NAME, "next-page")
        if next_button:
            next_button[0].click()
            time.sleep(2)

    finally:
        driver.quit()

    return products

products = scrape_products("https://example.com/products")
for p in products[:5]:
    print(f"商品: {p['name']}, 价格: {p['price']}")
```

### 6.3 表单批量填写

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import time

def fill_forms(url, data_list):
    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

    try:
        for data in data_list:
            driver.get(url)
            time.sleep(1)

            driver.find_element(By.ID, "name").send_keys(data["name"])
            driver.find_element(By.ID, "email").send_keys(data["email"])
            driver.find_element(By.ID, "phone").send_keys(data["phone"])

            driver.find_element(By.ID, "submit").click()

            time.sleep(1)
            print(f"已提交: {data['name']}")

    finally:
        driver.quit()

data_list = [
    {"name": "张三", "email": "zhangsan@example.com", "phone": "13800138001"},
    {"name": "李四", "email": "lisi@example.com", "phone": "13800138002"},
]

fill_forms("https://example.com/form", data_list)
```

---

## 七、与Playwright对比

| 对比项   | Selenium                      | Playwright                |
| ----- | ----------------------------- | ------------------------- |
| 发布时间  | 2004年                         | 2020年                     |
| 语言支持  | Python, Java, JS, C#等         | Python, JS, Java, .NET    |
| 浏览器支持 | Chrome, Firefox, Safari, Edge | Chromium, Firefox, WebKit |
| 自动等待  | 需手动配置                         | 内置智能等待                    |
| API设计 | 相对传统                          | 更现代化                      |
| 学习曲线  | 相对平缓                          | 稍陡峭                       |
| 生态成熟度 | 非常成熟                          | 快速发展                      |
| 推荐场景  | 传统项目、测试团队                     | 新项目、现代Web应用               |

---

## 八、常见问题

### 8.1 元素找不到

**问题**：NoSuchElementException

**解决方案**：

- 检查定位器是否正确
- 使用显式等待
- 检查是否在iframe中

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
element = wait.until(EC.presence_of_element_located((By.ID, "element")))
```

### 8.2 浏览器驱动版本不匹配

**问题**：SessionNotCreatedException

**解决方案**：使用webdriver-manager自动管理驱动

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
```

---

## 九、学习资源

- [Selenium官方文档](https://www.selenium.dev/documentation/)
- [Selenium Python文档](https://selenium-python.readthedocs.io/)
- [Selenium GitHub](https://github.com/SeleniumHQ/selenium)
- [WebDriver Manager](https://github.com/SergeyPirogov/webdriver_manager)

---

[← 上一篇](02-Playwright详解.md) | [返回目录](../README.md) | [下一篇 →](04-影刀RPA详解.md)

> 文档更新时间：2026-05-17
> 维护者：镜星人工智能科技团队
