# iOS原生开发

> **iOS原生开发**：Swift与SwiftUI苹果平台开发

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[Apple Developer](https://developer.apple.com/)

iOS原生开发使用Swift语言和SwiftUI/UIKit框架开发苹果平台应用。

---

## 一、是什么

iOS开发是为苹果设备（iPhone、iPad、Mac）开发应用程序的过程。

### 应用场景

| 场景 | 说明 |
|------|------|
| iPhone应用 | iOS应用 |
| iPad应用 | iPadOS应用 |
| Mac应用 | macOS应用 |
| Apple Watch | watchOS应用 |
| Apple TV | tvOS应用 |

---

## 二、环境搭建

### 2.1 Xcode安装

> ⚠️ **时效性说明**：本文档基于 Xcode 17 编写，具体界面可能随版本更新变化

**系统要求**：
- macOS Sonoma 14.0 或更高版本
- 至少 50GB 可用磁盘空间
- Apple ID（用于真机调试和发布）

**安装步骤**：

1. **通过 App Store 安装**（推荐）
   - 打开 Mac App Store
   - 搜索 "Xcode"
   - 点击"获取"并安装

2. **通过 Apple Developer 网站下载**
   - 访问 [Apple Developer Downloads](https://developer.apple.com/download/all/)
   - 登录 Apple ID
   - 下载 Xcode 17.x 版本

**首次配置**：

```bash
# 安装命令行工具
xcode-select --install

# 同意许可协议
sudo xcodebuild -license accept

# 验证安装
xcodebuild -version
# 输出: Xcode 17.x
```

### 2.2 Xcode配置

**开发者账号配置**：
1. 打开 Xcode → Preferences → Accounts
2. 点击 "+" 添加 Apple ID
3. 选择团队（个人开发者选择 Personal Team）

**模拟器管理**：
```bash
# 查看可用模拟器
xcrun simctl list devices

# 启动模拟器
open -a Simulator

# 安装应用到模拟器
xcrun simctl install booted /path/to/App.app
```

**真机调试配置**：
1. 连接 iPhone 到 Mac
2. 在 Xcode 中选择设备
3. 首次调试需要在设备上信任开发者证书
   - 设置 → 通用 → VPN与设备管理 → 信任开发者

---

## 三、Swift语言基础

> ⚠️ **时效性说明**：本文档基于 Swift 6.3（2026-03发布）编写

### 3.1 变量和常量

```swift
// 常量（不可变）
let pi = 3.14159
let name: String = "Swift"

// 变量（可变）
var counter = 0
var message: String = "Hello"

// 类型推断
var age = 25          // 自动推断为 Int
var price = 99.99     // 自动推断为 Double
var isActive = true   // 自动推断为 Bool

// 多行字符串
let description = """
这是一个
多行字符串
Swift 6 支持更多特性
"""

// 可选类型
var middleName: String? = nil
var nickname: String? = "Tom"

// 可选绑定
if let name = nickname {
    print("昵称: \(name)")
}

// 空合并运算符
let displayName = nickname ?? "匿名"
```

### 3.2 数据类型

```swift
// 基本类型
let integer: Int = 42
let float: Float = 3.14
let double: Double = 3.14159265359
let boolean: Bool = true
let character: Character = "A"
let string: String = "Hello, Swift!"

// 集合类型
var array: [Int] = [1, 2, 3, 4, 5]
var dictionary: [String: Int] = ["apple": 1, "banana": 2]
var set: Set<String> = ["a", "b", "c"]

// 数组操作
array.append(6)
array.insert(0, at: 0)
array.remove(at: 0)
let first = array.first
let last = array.last

// 字典操作
dictionary["orange"] = 3
let value = dictionary["apple"]
dictionary.removeValue(forKey: "banana")

// 区间
let range = 1...5      // 闭区间 1,2,3,4,5
let halfOpen = 1..<5   // 半开区间 1,2,3,4
```

### 3.3 函数

```swift
// 基本函数
func greet() {
    print("Hello!")
}

// 带参数函数
func greet(name: String) {
    print("Hello, \(name)!")
}

// 带返回值函数
func add(_ a: Int, _ b: Int) -> Int {
    return a + b
}
let sum = add(3, 5)  // 8

// 参数标签
func greet(person name: String, from city: String) -> String {
    return "\(name) 来自 \(city)"
}
let message = greet(person: "张三", from: "北京")

// 默认参数
func configure(timeout: Int = 30, retry: Bool = true) {
    print("超时: \(timeout), 重试: \(retry)")
}
configure()  // 使用默认值
configure(timeout: 60)

// 可变参数
func sum(_ numbers: Int...) -> Int {
    return numbers.reduce(0, +)
}
let total = sum(1, 2, 3, 4, 5)  // 15

// 输入输出参数
func swapValues(_ a: inout Int, _ b: inout Int) {
    let temp = a
    a = b
    b = temp
}
var x = 1, y = 2
swapValues(&x, &y)

// 函数类型
typealias MathOperation = (Int, Int) -> Int
let operation: MathOperation = { $0 + $1 }
```

### 3.4 闭包

```swift
// 闭包表达式
let multiply = { (a: Int, b: Int) -> Int in
    return a * b
}
let result = multiply(4, 5)  // 20

// 简化写法
let add: (Int, Int) -> Int = { $0 + $1 }

// 尾随闭包
func execute(completion: () -> Void) {
    completion()
}
execute {
    print("执行完成")
}

// 逃逸闭包
var handlers: [() -> Void] = []
func storeHandler(handler: @escaping () -> Void) {
    handlers.append(handler)
}

// 自动闭包
func assertCondition(_ condition: @autoclosure () -> Bool, message: String) {
    if !condition() {
        print("断言失败: \(message)")
    }
}
assertCondition(2 > 1, message: "数学错误")
```

### 3.5 类和结构体

```swift
// 结构体（值类型）
struct Point {
    var x: Double
    var y: Double
    
    // 计算属性
    var distance: Double {
        return sqrt(x * x + y * y)
    }
    
    // 方法
    func move(dx: Double, dy: Double) -> Point {
        return Point(x: x + dx, y: y + dy)
    }
    
    // 可变方法
    mutating func moveBy(dx: Double, dy: Double) {
        x += dx
        y += dy
    }
}

var point = Point(x: 3, y: 4)
print(point.distance)  // 5.0

// 类（引用类型）
class Person {
    var name: String
    var age: Int
    
    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
    
    deinit {
        print("\(name) 被释放")
    }
    
    func introduce() -> String {
        return "我是 \(name)，今年 \(age) 岁"
    }
}

let person = Person(name: "张三", age: 25)

// 继承
class Student: Person {
    var school: String
    
    init(name: String, age: Int, school: String) {
        self.school = school
        super.init(name: name, age: age)
    }
    
    override func introduce() -> String {
        return super.introduce() + "，就读于 \(school)"
    }
}

// 属性观察器
class Counter {
    var count = 0 {
        willSet {
            print("即将从 \(count) 变为 \(newValue)")
        }
        didSet {
            print("已从 \(oldValue) 变为 \(count)")
        }
    }
}
```

### 3.6 协议

```swift
// 定义协议
protocol Drawable {
    var area: Double { get }
    func draw()
}

// 协议扩展
extension Drawable {
    func draw() {
        print("绘制图形，面积: \(area)")
    }
}

// 遵循协议
struct Circle: Drawable {
    var radius: Double
    var area: Double {
        return .pi * radius * radius
    }
}

struct Rectangle: Drawable {
    var width: Double
    var height: Double
    var area: Double {
        return width * height
    }
}

let shapes: [Drawable] = [
    Circle(radius: 5),
    Rectangle(width: 4, height: 6)
]
shapes.forEach { $0.draw() }

// 关联类型
protocol Container {
    associatedtype Item
    var items: [Item] { get }
    mutating func append(_ item: Item)
}

// 协议组合
protocol Named {
    var name: String { get }
}

protocol Aged {
    var age: Int { get }
}

func wishHappyBirthday(to celebrator: Named & Aged) {
    print("祝 \(celebrator.name) \(celebrator.age) 岁生日快乐!")
}
```

### 3.7 异步编程

> ⚠️ **Swift 6 重要变化**：引入严格的并发安全检查，需要在并发上下文中正确处理数据竞争

```swift
// async/await 基础
func fetchUserID() async -> String {
    // 模拟网络请求
    try? await Task.sleep(nanoseconds: 1-000-000-000)
    return "user_12345"
}

func fetchUserProfile(id: String) async -> [String: String] {
    return ["id": id, "name": "张三", "email": "zhangsan@example.com"]
}

// 调用异步函数
func loadUserData() async {
    let userId = await fetchUserID()
    let profile = await fetchUserProfile(id: userId)
    print("用户信息: \(profile)")
}

// 并发执行多个任务
func loadAllData() async {
    async let user = fetchUserID()
    async let profile = fetchUserProfile(id: "default")
    
    let userData = await user
    let profileData = await profile
    print("数据加载完成")
}

// Task 创建异步任务
Task {
    await loadUserData()
}

// Task 优先级
Task(priority: .high) {
    print("高优先级任务")
}

Task(priority: .background) {
    print("后台任务")
}

// 任务取消
func longRunningTask() async throws {
    for i in 1...100 {
        try Task.checkCancellation()
        print("处理 \(i)")
        try await Task.sleep(nanoseconds: 100-000-000)
    }
}

let task = Task {
    try await longRunningTask()
}
task.cancel()

// Actor 保证线程安全
actor BankAccount {
    private var balance: Double = 0
    
    func deposit(_ amount: Double) {
        balance += amount
    }
    
    func withdraw(_ amount: Double) -> Bool {
        if balance >= amount {
            balance -= amount
            return true
        }
        return false
    }
    
    func getBalance() -> Double {
        return balance
    }
}

let account = BankAccount()
Task {
    await account.deposit(1000)
    let balance = await account.getBalance()
    print("余额: \(balance)")
}

// MainActor 确保在主线程执行
@MainActor
func updateUI() {
    // UI 更新代码
}

Task { @MainActor in
    // 在主线程执行
    updateUI()
}

// Sendable 协议（Swift 6）
struct User: Sendable {
    let id: String
    let name: String
}

func processUser(_ user: User) async {
    // 安全地跨并发域传递
}
```

### 3.8 错误处理

```swift
// 定义错误类型
enum NetworkError: Error {
    case noConnection
    case timeout
    case serverError(code: Int)
    case invalidResponse
}

// 抛出错误
func fetchData(from url: String) throws -> Data {
    guard !url.isEmpty else {
        throw NetworkError.invalidResponse
    }
    // 模拟错误
    throw NetworkError.serverError(code: 500)
}

// do-catch 处理
do {
    let data = try fetchData(from: "https://api.example.com")
    print("数据: \(data)")
} catch NetworkError.serverError(let code) {
    print("服务器错误: \(code)")
} catch NetworkError.timeout {
    print("请求超时")
} catch {
    print("未知错误: \(error)")
}

// try? 转为可选值
let data = try? fetchData(from: "https://api.example.com")

// try! 强制执行（确定不会出错时使用）
// let data = try! fetchData(from: "valid_url")

// 异步错误处理
func fetchAsync() async throws -> Data {
    try await Task.sleep(nanoseconds: 1-000-000-000)
    throw NetworkError.timeout
}

Task {
    do {
        let data = try await fetchAsync()
    } catch {
        print("错误: \(error)")
    }
}
```

---

## 四、SwiftUI详解

> ⚠️ **时效性说明**：SwiftUI 持续更新，部分 API 可能在新版本中变化

### 4.1 View协议

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello, SwiftUI!")
    }
}

// 预览
#Preview {
    ContentView()
}
```

### 4.2 常用视图

```swift
import SwiftUI

struct ViewsExample: View {
    var body: some View {
        ScrollView {
            VStack(spacing: 20) {
                // 文本
                Text("欢迎使用 SwiftUI")
                    .font(.title)
                    .fontWeight(.bold)
                    .foregroundColor(.blue)
                    .multilineTextAlignment(.center)
                
                // 图片
                Image(systemName: "star.fill")
                    .font(.system(size: 50))
                    .foregroundColor(.yellow)
                
                // 从资源加载图片
                Image("profile")
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: 100, height: 100)
                    .clipShape(Circle())
                
                // 按钮
                Button(action: {
                    print("按钮点击")
                }) {
                    Text("点击我")
                        .font(.headline)
                        .padding()
                        .background(Color.blue)
                        .foregroundColor(.white)
                        .cornerRadius(10)
                }
                
                // 文本框
                TextField("请输入用户名", text: .constant(""))
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding()
                
                // 安全文本框
                SecureField("请输入密码", text: .constant(""))
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding()
                
                // 开关
                Toggle("开启通知", isOn: .constant(true))
                    .padding()
                
                // 滑块
                Slider(value: .constant(0.5), in: 0...1)
                    .padding()
                
                // 选择器
                Picker("选择颜色", selection: .constant(0)) {
                    Text("红色").tag(0)
                    Text("绿色").tag(1)
                    Text("蓝色").tag(2)
                }
                .pickerStyle(SegmentedPickerStyle())
                .padding()
                
                // 进度条
                ProgressView("加载中...")
                    .padding()
                
                // 链接
                Link("访问 Apple", destination: URL(string: "https://apple.com")!)
            }
            .padding()
        }
    }
}
```

### 4.3 布局容器

```swift
import SwiftUI

struct LayoutExample: View {
    var body: some View {
        ScrollView {
            VStack(spacing: 20) {
                // VStack - 垂直布局
                VStack(alignment: .leading, spacing: 10) {
                    Text("VStack")
                        .font(.headline)
                    Text("垂直排列")
                    Text("从上到下")
                }
                .padding()
                .background(Color.gray.opacity(0.2))
                .cornerRadius(10)
                
                // HStack - 水平布局
                HStack(alignment: .center, spacing: 10) {
                    Text("HStack")
                        .font(.headline)
                    Text("水平排列")
                    Text("从左到右")
                }
                .padding()
                .background(Color.gray.opacity(0.2))
                .cornerRadius(10)
                
                // ZStack - 层叠布局
                ZStack {
                    Color.blue
                        .frame(width: 200, height: 200)
                        .cornerRadius(10)
                    
                    Text("ZStack")
                        .font(.title)
                        .foregroundColor(.white)
                }
                
                // Grid - 网格布局 (iOS 16+)
                Grid {
                    GridRow {
                        Text("1")
                        Text("2")
                        Text("3")
                    }
                    GridRow {
                        Text("4")
                        Text("5")
                        Text("6")
                    }
                }
                .padding()
                .background(Color.gray.opacity(0.2))
                .cornerRadius(10)
                
                // LazyVStack - 懒加载垂直布局
                LazyVStack(spacing: 10) {
                    ForEach(0..<20) { index in
                        Text("项目 \(index)")
                            .frame(maxWidth: .infinity)
                            .padding()
                            .background(Color.blue.opacity(0.2))
                            .cornerRadius(8)
                    }
                }
                .padding()
                
                // frame 修饰符
                Text("固定宽度")
                    .frame(width: 200, height: 50)
                    .background(Color.yellow.opacity(0.3))
                
                Text("最大宽度")
                    .frame(maxWidth: .infinity)
                    .background(Color.green.opacity(0.3))
                
                // spacing 和 padding
                VStack(spacing: 15) {
                    Text("间距控制")
                    Text("padding 默认")
                        .padding()
                        .background(Color.orange.opacity(0.3))
                    Text("padding 自定义")
                        .padding(.horizontal, 20)
                        .padding(.vertical, 10)
                        .background(Color.purple.opacity(0.3))
                }
            }
            .padding()
        }
    }
}
```

### 4.4 列表和滚动

```swift
import SwiftUI

struct Item: Identifiable {
    let id = UUID()
    let title: String
    let subtitle: String
}

struct ListExample: View {
    @State private var items = [
        Item(title: "项目 1", subtitle: "描述 1"),
        Item(title: "项目 2", subtitle: "描述 2"),
        Item(title: "项目 3", subtitle: "描述 3"),
    ]
    
    var body: some View {
        NavigationStack {
            List {
                // 基本列表
                Section("基本列表") {
                    ForEach(items) { item in
                        VStack(alignment: .leading) {
                            Text(item.title)
                                .font(.headline)
                            Text(item.subtitle)
                                .font(.subheadline)
                                .foregroundColor(.secondary)
                        }
                    }
                    .onDelete(perform: deleteItem)
                    .onMove(perform: moveItem)
                }
                
                // 分组样式
                Section("设置") {
                    HStack {
                        Image(systemName: "gear")
                        Text("通用设置")
                        Spacer()
                        Image(systemName: "chevron.right")
                            .foregroundColor(.gray)
                    }
                    HStack {
                        Image(systemName: "bell")
                        Text("通知")
                        Spacer()
                        Image(systemName: "chevron.right")
                            .foregroundColor(.gray)
                    }
                }
                
                // 可展开分组
                DisclosureGroup("高级选项") {
                    Toggle("自动更新", isOn: .constant(true))
                    Toggle("后台刷新", isOn: .constant(false))
                    Stepper("缓存大小: 100MB", value: .constant(100))
                }
            }
            .navigationTitle("列表示例")
            .toolbar {
                EditButton()
                Button("添加", action: addItem)
            }
        }
    }
    
    func addItem() {
        items.append(Item(title: "新项目", subtitle: "新描述"))
    }
    
    func deleteItem(at offsets: IndexSet) {
        items.remove(atOffsets: offsets)
    }
    
    func moveItem(from source: IndexSet, to destination: Int) {
        items.move(fromOffsets: source, toOffset: destination)
    }
}
```

### 4.5 状态管理

```swift
import SwiftUI

// @State - 本地状态
struct StateExample: View {
    @State private var counter = 0
    @State private var text = ""
    
    var body: some View {
        VStack(spacing: 20) {
            Text("计数: \(counter)")
                .font(.title)
            
            HStack {
                Button("-") { counter -= 1 }
                    .font(.title)
                    .frame(width: 50, height: 50)
                    .background(Color.red.opacity(0.3))
                    .cornerRadius(25)
                
                Button("+") { counter += 1 }
                    .font(.title)
                    .frame(width: 50, height: 50)
                    .background(Color.green.opacity(0.3))
                    .cornerRadius(25)
            }
            
            TextField("输入文本", text: $text)
                .textFieldStyle(RoundedBorderTextFieldStyle())
                .padding()
            
            Text("你输入了: \(text)")
        }
        .padding()
    }
}

// @Binding - 双向绑定
struct ChildView: View {
    @Binding var value: Int
    
    var body: some View {
        VStack {
            Text("子视图接收: \(value)")
            Button("增加") { value += 1 }
        }
    }
}

struct ParentView: View {
    @State private var value = 0
    
    var body: some View {
        VStack {
            Text("父视图: \(value)")
            ChildView(value: $value)
        }
    }
}

// @Observable - 可观察对象 (iOS 17+)
@Observable
class ViewModel {
    var username: String = ""
    var isLoggedIn: Bool = false
    var items: [String] = []
    
    func login() async {
        // 登录逻辑
        isLoggedIn = true
    }
    
    func addItem(_ item: String) {
        items.append(item)
    }
}

struct ObservableExample: View {
    @State private var viewModel = ViewModel()
    
    var body: some View {
        VStack {
            TextField("用户名", text: $viewModel.username)
                .textFieldStyle(RoundedBorderTextFieldStyle())
                .padding()
            
            Text("当前用户: \(viewModel.username)")
            
            Button("登录") {
                Task {
                    await viewModel.login()
                }
            }
            .disabled(viewModel.username.isEmpty)
        }
    }
}

// @Environment - 环境值
struct EnvironmentExample: View {
    @Environment(\.colorScheme) var colorScheme
    @Environment(\.dismiss) var dismiss
    
    var body: some View {
        VStack {
            Text("当前主题: \(colorScheme == .dark ? "深色" : "浅色")")
            
            Button("关闭") {
                dismiss()
            }
        }
    }
}

// @EnvironmentObject - 环境对象
class AppState: ObservableObject {
    @Published var user: String = ""
    @Published var isLoggedIn: Bool = false
}

struct EnvironmentObjectExample: View {
    @EnvironmentObject var appState: AppState
    
    var body: some View {
        VStack {
            Text("用户: \(appState.user)")
            Text("状态: \(appState.isLoggedIn ? "已登录" : "未登录")")
        }
    }
}

// App 入口
@main
struct MyApp: App {
    @StateObject var appState = AppState()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(appState)
        }
    }
}
```

### 4.6 导航

```swift
import SwiftUI

struct NavigationExample: View {
    @State private var path = NavigationPath()
    
    var body: some View {
        // NavigationStack - 导航栈 (iOS 16+)
        NavigationStack(path: $path) {
            VStack(spacing: 20) {
                NavigationLink("推送到详情", value: "detail")
                NavigationLink("推送到设置", value: "settings")
                
                Button("编程式导航") {
                    path.append("profile")
                }
                
                Button("返回根视图") {
                    path.removeLast(path.count)
                }
            }
            .navigationDestination(for: String.self) { value in
                switch value {
                case "detail":
                    DetailView(title: "详情页")
                case "settings":
                    SettingsView()
                case "profile":
                    ProfileView()
                default:
                    Text("未知页面")
                }
            }
            .navigationTitle("主页")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("编辑") {
                        print("编辑")
                    }
                }
            }
        }
    }
}

struct DetailView: View {
    let title: String
    @Environment(\.dismiss) var dismiss
    
    var body: some View {
        VStack {
            Text(title)
                .font(.title)
            
            Button("返回") {
                dismiss()
            }
        }
        .navigationTitle("详情")
        .navigationBarTitleDisplayMode(.inline)
    }
}

struct SettingsView: View {
    var body: some View {
        List {
            Section("通用") {
                NavigationLink("账户设置", destination: AccountSettingsView())
                NavigationLink("隐私设置", destination: PrivacySettingsView())
            }
            
            Section("关于") {
                HStack {
                    Text("版本")
                    Spacer()
                    Text("2.0.0")
                        .foregroundColor(.secondary)
                }
            }
        }
        .navigationTitle("设置")
    }
}

struct ProfileView: View {
    var body: some View {
        VStack {
            Image(systemName: "person.circle.fill")
                .font(.system(size: 100))
                .foregroundColor(.blue)
            
            Text("用户资料")
                .font(.title)
        }
        .navigationTitle("个人资料")
    }
}

struct AccountSettingsView: View {
    var body: some View {
        Text("账户设置")
            .navigationTitle("账户")
    }
}

struct PrivacySettingsView: View {
    var body: some View {
        Text("隐私设置")
            .navigationTitle("隐私")
    }
}
```

### 4.7 动画

```swift
import SwiftUI

struct AnimationExample: View {
    @State private var isExpanded = false
    @State private var rotation = 0.0
    @State private var offset = CGSize.zero
    
    var body: some View {
        VStack(spacing: 40) {
            // 基础动画
            RoundedRectangle(cornerRadius: isExpanded ? 50 : 10)
                .fill(isExpanded ? Color.blue : Color.red)
                .frame(
                    width: isExpanded ? 200 : 100,
                    height: isExpanded ? 200 : 100
                )
                .animation(.spring(response: 0.5, dampingFraction: 0.5), value: isExpanded)
            
            Button("切换大小") {
                isExpanded.toggle()
            }
            
            // 旋转动画
            Image(systemName: "arrow.clockwise")
                .font(.system(size: 50))
                .rotationEffect(.degrees(rotation))
                .animation(.easeInOut(duration: 0.5), value: rotation)
            
            Button("旋转") {
                rotation += 360
            }
            
            // 位移动画
            Circle()
                .fill(Color.green)
                .frame(width: 50, height: 50)
                .offset(offset)
                .animation(.interpolatingSpring(stiffness: 100, damping: 10), value: offset)
            
            HStack {
                Button("左") { offset = CGSize(width: -100, height: 0) }
                Button("中") { offset = .zero }
                Button("右") { offset = CGSize(width: 100, height: 0) }
            }
            
            // 过渡动画
            if isExpanded {
                Text("显示的内容")
                    .font(.title)
                    .transition(.asymmetric(
                        insertion: .scale.combined(with: .opacity),
                        removal: .slide
                    ))
            }
        }
        .padding()
    }
}

// 自定义动画修饰符
struct ShakeModifier: ViewModifier {
    var shake: Bool
    
    func body(content: Content) -> some View {
        content
            .offset(x: shake ? -10 : 0)
            .animation(
                shake ? .spring(response: 0.2, dampingFraction: 0.2).repeatCount(3) : .default,
                value: shake
            )
    }
}

extension View {
    func shake(_ shake: Bool) -> some View {
        modifier(ShakeModifier(shake: shake))
    }
}
```

---

## 五、UIKit使用

> ⚠️ **注意**：UIKit 是传统框架，SwiftUI 是现代首选方案，但 UIKit 仍有其应用场景

### 5.1 UIViewController

```swift
import UIKit

class HomeViewController: UIViewController {
    
    private let label: UILabel = {
        let label = UILabel()
        label.text = "Hello UIKit"
        label.font = .systemFont(ofSize: 24, weight: .bold)
        label.textAlignment = .center
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()
    
    private let button: UIButton = {
        let button = UIButton(type: .system)
        button.setTitle("点击我", for: .normal)
        button.titleLabel?.font = .systemFont(ofSize: 18, weight: .medium)
        button.backgroundColor = .systemBlue
        button.setTitleColor(.white, for: .normal)
        button.layer.cornerRadius = 10
        button.translatesAutoresizingMaskIntoConstraints = false
        return button
    }()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
    }
    
    private func setupUI() {
        view.backgroundColor = .systemBackground
        
        view.addSubview(label)
        view.addSubview(button)
        
        NSLayoutConstraint.activate([
            label.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            label.centerYAnchor.constraint(equalTo: view.centerYAnchor, constant: -50),
            
            button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            button.topAnchor.constraint(equalTo: label.bottomAnchor, constant: 30),
            button.widthAnchor.constraint(equalToConstant: 150),
            button.heightAnchor.constraint(equalToConstant: 50)
        ])
        
        button.addTarget(self, action: #selector(buttonTapped), for: .touchUpInside)
    }
    
    @objc private func buttonTapped() {
        let detailVC = DetailViewController()
        detailVC.title = "详情页"
        navigationController?.pushViewController(detailVC, animated: true)
    }
}

class DetailViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        
        let label = UILabel()
        label.text = "详情页面"
        label.font = .systemFont(ofSize: 20)
        label.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(label)
        
        NSLayoutConstraint.activate([
            label.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            label.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        ])
    }
}
```

### 5.2 UITableView

```swift
import UIKit

struct ListItem {
    let title: String
    let subtitle: String
}

class TableViewController: UIViewController {
    
    private var items: [ListItem] = [
        ListItem(title: "项目 1", subtitle: "描述 1"),
        ListItem(title: "项目 2", subtitle: "描述 2"),
        ListItem(title: "项目 3", subtitle: "描述 3"),
    ]
    
    private lazy var tableView: UITableView = {
        let table = UITableView(frame: .zero, style: .insetGrouped)
        table.register(CustomCell.self, forCellReuseIdentifier: "CustomCell")
        table.dataSource = self
        table.delegate = self
        table.translatesAutoresizingMaskIntoConstraints = false
        return table
    }()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
    }
    
    private func setupUI() {
        title = "列表"
        view.backgroundColor = .systemBackground
        
        view.addSubview(tableView)
        NSLayoutConstraint.activate([
            tableView.topAnchor.constraint(equalTo: view.topAnchor),
            tableView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            tableView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            tableView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])
        
        navigationItem.rightBarButtonItem = UIBarButtonItem(
            barButtonSystemItem: .add,
            target: self,
            action: #selector(addItem)
        )
    }
    
    @objc private func addItem() {
        items.append(ListItem(title: "新项目", subtitle: "新描述"))
        tableView.reloadData()
    }
}

extension TableViewController: UITableViewDataSource, UITableViewDelegate {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "CustomCell", for: indexPath) as! CustomCell
        cell.configure(with: items[indexPath.row])
        return cell
    }
    
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        tableView.deselectRow(at: indexPath, animated: true)
        print("选中: \(items[indexPath.row].title)")
    }
    
    func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCell.EditingStyle, forRowAt indexPath: IndexPath) {
        if editingStyle == .delete {
            items.remove(at: indexPath.row)
            tableView.deleteRows(at: [indexPath], with: .automatic)
        }
    }
}

class CustomCell: UITableViewCell {
    
    static let identifier = "CustomCell"
    
    private let titleLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 16, weight: .medium)
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()
    
    private let subtitleLabel: UILabel = {
        let label = UILabel()
        label.font = .systemFont(ofSize: 14)
        label.textColor = .secondaryLabel
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()
    
    override init(style: UITableViewCell.CellStyle, reuseIdentifier: String?) {
        super.init(style: style, reuseIdentifier: reuseIdentifier)
        setupUI()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func setupUI() {
        contentView.addSubview(titleLabel)
        contentView.addSubview(subtitleLabel)
        
        NSLayoutConstraint.activate([
            titleLabel.topAnchor.constraint(equalTo: contentView.topAnchor, constant: 12),
            titleLabel.leadingAnchor.constraint(equalTo: contentView.leadingAnchor, constant: 16),
            titleLabel.trailingAnchor.constraint(equalTo: contentView.trailingAnchor, constant: -16),
            
            subtitleLabel.topAnchor.constraint(equalTo: titleLabel.bottomAnchor, constant: 4),
            subtitleLabel.leadingAnchor.constraint(equalTo: titleLabel.leadingAnchor),
            subtitleLabel.trailingAnchor.constraint(equalTo: titleLabel.trailingAnchor),
            subtitleLabel.bottomAnchor.constraint(equalTo: contentView.bottomAnchor, constant: -12)
        ])
    }
    
    func configure(with item: ListItem) {
        titleLabel.text = item.title
        subtitleLabel.text = item.subtitle
    }
}
```

### 5.3 Auto Layout

```swift
import UIKit

class AutoLayoutExample: UIView {
    
    private let contentView: UIView = {
        let view = UIView()
        view.backgroundColor = .systemBlue
        view.translatesAutoresizingMaskIntoConstraints = false
        return view
    }()
    
    private let label: UILabel = {
        let label = UILabel()
        label.text = "Auto Layout 示例"
        label.textColor = .white
        label.font = .systemFont(ofSize: 18, weight: .medium)
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    required init?(coder: NSCoder) {
        super.init(coder: coder)
        setupUI()
    }
    
    private func setupUI() {
        backgroundColor = .systemBackground
        
        addSubview(contentView)
        contentView.addSubview(label)
        
        // 使用 NSLayoutConstraint
        NSLayoutConstraint.activate([
            // contentView 居中，固定大小
            contentView.centerXAnchor.constraint(equalTo: centerXAnchor),
            contentView.centerYAnchor.constraint(equalTo: centerYAnchor),
            contentView.widthAnchor.constraint(equalToConstant: 200),
            contentView.heightAnchor.constraint(equalToConstant: 100),
            
            // label 在 contentView 中居中
            label.centerXAnchor.constraint(equalTo: contentView.centerXAnchor),
            label.centerYAnchor.constraint(equalTo: contentView.centerYAnchor)
        ])
    }
}

// 使用 Visual Format Language
class VFLExample: UIView {
    
    private let redView: UIView = {
        let view = UIView()
        view.backgroundColor = .systemRed
        view.translatesAutoresizingMaskIntoConstraints = false
        return view
    }()
    
    private let blueView: UIView = {
        let view = UIView()
        view.backgroundColor = .systemBlue
        view.translatesAutoresizingMaskIntoConstraints = false
        return view
    }()
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    required init?(coder: NSCoder) {
        super.init(coder: coder)
        setupUI()
    }
    
    private func setupUI() {
        addSubview(redView)
        addSubview(blueView)
        
        let views = ["red": redView, "blue": blueView]
        let metrics = ["padding": 20, "height": 100]
        
        // 水平布局
        NSLayoutConstraint.activate(
            NSLayoutConstraint.constraints(
                withVisualFormat: "H:|-padding-[red]-padding-[blue(==red)]-padding-|",
                metrics: metrics,
                views: views
            )
        )
        
        // 垂直布局
        NSLayoutConstraint.activate(
            NSLayoutConstraint.constraints(
                withVisualFormat: "V:|-padding-[red(height)]",
                metrics: metrics,
                views: views
            )
        )
        
        NSLayoutConstraint.activate(
            NSLayoutConstraint.constraints(
                withVisualFormat: "V:|-padding-[blue(height)]",
                metrics: metrics,
                views: views
            )
        )
    }
}
```

---

## 六、数据持久化

### 6.1 UserDefaults

```swift
import Foundation

class UserDefaultsManager {
    static let shared = UserDefaultsManager()
    private let defaults = UserDefaults.standard
    
    private enum Keys {
        static let username = "username"
        static let isLoggedIn = "isLoggedIn"
        static let launchCount = "launchCount"
        static let lastLaunchDate = "lastLaunchDate"
        static let userPreferences = "userPreferences"
    }
    
    var username: String? {
        get { defaults.string(forKey: Keys.username) }
        set { defaults.set(newValue, forKey: Keys.username) }
    }
    
    var isLoggedIn: Bool {
        get { defaults.bool(forKey: Keys.isLoggedIn) }
        set { defaults.set(newValue, forKey: Keys.isLoggedIn) }
    }
    
    var launchCount: Int {
        get { defaults.integer(forKey: Keys.launchCount) }
        set { defaults.set(newValue, forKey: Keys.launchCount) }
    }
    
    var lastLaunchDate: Date? {
        get { defaults.object(forKey: Keys.lastLaunchDate) as? Date }
        set { defaults.set(newValue, forKey: Keys.lastLaunchDate) }
    }
    
    func savePreferences(_ preferences: [String: Any]) {
        defaults.set(preferences, forKey: Keys.userPreferences)
    }
    
    func loadPreferences() -> [String: Any]? {
        return defaults.dictionary(forKey: Keys.userPreferences)
    }
    
    func clearAll() {
        if let bundleID = Bundle.main.bundleIdentifier {
            defaults.removePersistentDomain(forName: bundleID)
        }
    }
}

// 使用示例
let manager = UserDefaultsManager.shared
manager.username = "张三"
manager.isLoggedIn = true
manager.launchCount += 1
manager.lastLaunchDate = Date()

print("用户名: \(manager.username ?? "未知")")
print("启动次数: \(manager.launchCount)")
```

### 6.2 SwiftData

> ⚠️ **时效性说明**：SwiftData 是 iOS 17 引入的新框架，替代 Core Data 的现代方案

```swift
import SwiftUI
import SwiftData

// 定义模型
@Model
final class TodoItem {
    var title: String
    var isCompleted: Bool
    var createdAt: Date
    var priority: Priority
    
    @Relationship(deleteRule: .cascade)
    var subtasks: [SubTask]
    
    init(title: String, priority: Priority = .medium) {
        self.title = title
        self.isCompleted = false
        self.createdAt = Date()
        self.priority = priority
        self.subtasks = []
    }
}

@Model
final class SubTask {
    var title: String
    var isCompleted: Bool
    
    init(title: String) {
        self.title = title
        self.isCompleted = false
    }
}

enum Priority: Int, Codable, CaseIterable {
    case low = 0
    case medium = 1
    case high = 2
    
    var displayName: String {
        switch self {
        case .low: return "低"
        case .medium: return "中"
        case .high: return "高"
        }
    }
    
    var color: Color {
        switch self {
        case .low: return .green
        case .medium: return .orange
        case .high: return .red
        }
    }
}

// SwiftUI 视图
struct SwiftDataExample: View {
    @Environment(\.modelContext) private var modelContext
    @Query(sort: \TodoItem.createdAt, order: .reverse) private var items: [TodoItem]
    @State private var newItemTitle = ""
    
    var body: some View {
        NavigationStack {
            List {
                ForEach(items) { item in
                    HStack {
                        VStack(alignment: .leading) {
                            Text(item.title)
                                .strikethrough(item.isCompleted)
                            Text(item.priority.displayName)
                                .font(.caption)
                                .foregroundColor(item.priority.color)
                        }
                        Spacer()
                        Image(systemName: item.isCompleted ? "checkmark.circle.fill" : "circle")
                            .foregroundColor(item.isCompleted ? .green : .gray)
                            .onTapGesture {
                                item.isCompleted.toggle()
                            }
                    }
                }
                .onDelete(perform: deleteItems)
            }
            .navigationTitle("待办事项")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    EditButton()
                }
                ToolbarItem {
                    Button(action: addItem) {
                        Label("添加项目", systemImage: "plus")
                    }
                }
            }
            .safeAreaInset(edge: .bottom) {
                HStack {
                    TextField("新待办事项", text: $newItemTitle)
                        .textFieldStyle(RoundedBorderTextFieldStyle())
                    Button("添加") {
                        addItem()
                    }
                    .disabled(newItemTitle.isEmpty)
                }
                .padding()
                .background(.ultraThinMaterial)
            }
        }
    }
    
    private func addItem() {
        guard !newItemTitle.isEmpty else { return }
        let newItem = TodoItem(title: newItemTitle)
        modelContext.insert(newItem)
        newItemTitle = ""
    }
    
    private func deleteItems(offsets: IndexSet) {
        for index in offsets {
            modelContext.delete(items[index])
        }
    }
}

// App 配置
@main
struct TodoApp: App {
    var body: some Scene {
        WindowGroup {
            SwiftDataExample()
        }
        .modelContainer(for: TodoItem.self)
    }
}

// 预览配置
#Preview {
    SwiftDataExample()
        .modelContainer(for: TodoItem.self, inMemory: true)
}
```

### 6.3 Core Data

> ⚠️ **注意**：Core Data 是传统方案，新项目推荐使用 SwiftData

```swift
import CoreData
import SwiftUI

class CoreDataManager {
    static let shared = CoreDataManager()
    
    let persistentContainer: NSPersistentContainer
    
    var viewContext: NSManagedObjectContext {
        return persistentContainer.viewContext
    }
    
    init(inMemory: Bool = false) {
        persistentContainer = NSPersistentContainer(name: "DataModel")
        
        if inMemory {
            persistentContainer.persistentStoreDescriptions.first?.url = URL(fileURLWithPath: "/dev/null")
        }
        
        persistentContainer.loadPersistentStores { description, error in
            if let error = error {
                fatalError("Core Data 加载失败: \(error)")
            }
        }
    }
    
    func save() {
        let context = persistentContainer.viewContext
        if context.hasChanges {
            do {
                try context.save()
            } catch {
                print("保存失败: \(error)")
            }
        }
    }
}

// 实体类（自动生成）
// extension Item: Identifiable {}

class CoreDataViewModel: ObservableObject {
    @Published var items: [Item] = []
    
    private let manager = CoreDataManager.shared
    private var context: NSManagedObjectContext {
        manager.viewContext
    }
    
    func fetchItems() {
        let request: NSFetchRequest<Item> = Item.fetchRequest()
        request.sortDescriptors = [NSSortDescriptor(keyPath: \Item.createdAt, ascending: false)]
        
        do {
            items = try context.fetch(request)
        } catch {
            print("获取数据失败: \(error)")
        }
    }
    
    func addItem(title: String) {
        let newItem = Item(context: context)
        newItem.id = UUID()
        newItem.title = title
        newItem.createdAt = Date()
        newItem.isCompleted = false
        
        save()
    }
    
    func updateItem(_ item: Item) {
        save()
    }
    
    func deleteItem(_ item: Item) {
        context.delete(item)
        save()
    }
    
    private func save() {
        manager.save()
        fetchItems()
    }
}

struct CoreDataExample: View {
    @StateObject private var viewModel = CoreDataViewModel()
    @State private var newItemTitle = ""
    
    var body: some View {
        NavigationStack {
            List {
                ForEach(viewModel.items, id: \.self) { item in
                    HStack {
                        Text(item.title ?? "")
                            .strikethrough(item.isCompleted)
                        Spacer()
                        Button {
                            item.isCompleted.toggle()
                            viewModel.updateItem(item)
                        } label: {
                            Image(systemName: item.isCompleted ? "checkmark.circle.fill" : "circle")
                        }
                    }
                }
                .onDelete { indexSet in
                    indexSet.forEach { viewModel.deleteItem(viewModel.items[$0]) }
                }
            }
            .navigationTitle("Core Data 示例")
            .toolbar {
                ToolbarItem {
                    Button("添加") {
                        if !newItemTitle.isEmpty {
                            viewModel.addItem(title: newItemTitle)
                            newItemTitle = ""
                        }
                    }
                }
            }
            .safeAreaInset(edge: .bottom) {
                TextField("输入标题", text: $newItemTitle)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding()
            }
        }
        .onAppear {
            viewModel.fetchItems()
        }
    }
}
```

---

## 七、网络请求

### 7.1 URLSession + async/await

```swift
import Foundation

struct User: Codable {
    let id: Int
    let name: String
    let email: String
    let phone: String?
}

struct Post: Codable {
    let userId: Int
    let id: Int
    let title: String
    let body: String
}

enum APIError: Error, LocalizedError {
    case invalidURL
    case invalidResponse
    case decodingError(Error)
    case serverError(Int)
    case noData
    
    var errorDescription: String? {
        switch self {
        case .invalidURL: return "无效的URL"
        case .invalidResponse: return "无效的响应"
        case .decodingError(let error): return "解码错误: \(error.localizedDescription)"
        case .serverError(let code): return "服务器错误: \(code)"
        case .noData: return "无数据"
        }
    }
}

class APIClient {
    static let shared = APIClient()
    
    private let baseURL = "https://jsonplaceholder.typicode.com"
    private let session: URLSession
    
    private init() {
        let config = URLSessionConfiguration.default
        config.timeoutIntervalForRequest = 30
        config.timeoutIntervalForResource = 60
        config.waitsForConnectivity = true
        self.session = URLSession(configuration: config)
    }
    
    func get<T: Codable>(_ endpoint: String) async throws -> T {
        guard let url = URL(string: baseURL + endpoint) else {
            throw APIError.invalidURL
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = "GET"
        request.addValue("application/json", forHTTPHeaderField: "Accept")
        
        let (data, response) = try await session.data(for: request)
        
        guard let httpResponse = response as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }
        
        guard (200...299).contains(httpResponse.statusCode) else {
            throw APIError.serverError(httpResponse.statusCode)
        }
        
        do {
            let decoder = JSONDecoder()
            return try decoder.decode(T.self, from: data)
        } catch {
            throw APIError.decodingError(error)
        }
    }
    
    func post<T: Codable, U: Encodable>(_ endpoint: String, body: U) async throws -> T {
        guard let url = URL(string: baseURL + endpoint) else {
            throw APIError.invalidURL
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.addValue("application/json", forHTTPHeaderField: "Content-Type")
        request.addValue("application/json", forHTTPHeaderField: "Accept")
        
        let encoder = JSONEncoder()
        request.httpBody = try encoder.encode(body)
        
        let (data, response) = try await session.data(for: request)
        
        guard let httpResponse = response as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }
        
        guard (200...299).contains(httpResponse.statusCode) else {
            throw APIError.serverError(httpResponse.statusCode)
        }
        
        do {
            let decoder = JSONDecoder()
            return try decoder.decode(T.self, from: data)
        } catch {
            throw APIError.decodingError(error)
        }
    }
    
    func downloadImage(from urlString: String) async throws -> Data {
        guard let url = URL(string: urlString) else {
            throw APIError.invalidURL
        }
        
        let (data, response) = try await session.data(from: url)
        
        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            throw APIError.invalidResponse
        }
        
        return data
    }
}

// 使用示例
class UserViewModel: ObservableObject {
    @Published var users: [User] = []
    @Published var posts: [Post] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let apiClient = APIClient.shared
    
    @MainActor
    func fetchUsers() async {
        isLoading = true
        errorMessage = nil
        
        do {
            users = try await apiClient.get("/users")
        } catch {
            errorMessage = error.localizedDescription
        }
        
        isLoading = false
    }
    
    @MainActor
    func fetchPosts(userId: Int) async {
        isLoading = true
        errorMessage = nil
        
        do {
            posts = try await apiClient.get("/users/\(userId)/posts")
        } catch {
            errorMessage = error.localizedDescription
        }
        
        isLoading = false
    }
    
    @MainActor
    func createPost(title: String, body: String, userId: Int) async {
        let newPost = [
            "title": title,
            "body": body,
            "userId": String(userId)
        ] as [String: Any]
        
        do {
            let createdPost: Post = try await apiClient.post("/posts", body: newPost)
            posts.insert(createdPost, at: 0)
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}

// SwiftUI 视图
struct NetworkExample: View {
    @StateObject private var viewModel = UserViewModel()
    
    var body: some View {
        NavigationStack {
            Group {
                if viewModel.isLoading {
                    ProgressView("加载中...")
                } else if let error = viewModel.errorMessage {
                    VStack {
                        Text("错误: \(error)")
                            .foregroundColor(.red)
                        Button("重试") {
                            Task {
                                await viewModel.fetchUsers()
                            }
                        }
                    }
                } else {
                    List(viewModel.users) { user in
                        VStack(alignment: .leading) {
                            Text(user.name)
                                .font(.headline)
                            Text(user.email)
                                .font(.subheadline)
                                .foregroundColor(.secondary)
                        }
                    }
                }
            }
            .navigationTitle("用户列表")
            .refreshable {
                await viewModel.fetchUsers()
            }
        }
        .task {
            await viewModel.fetchUsers()
        }
    }
}
```

### 7.2 并发请求

```swift
import SwiftUI

struct ConcurrentRequests: View {
    @State private var users: [User] = []
    @State private var posts: [Post] = []
    @State private var isLoading = false
    
    var body: some View {
        VStack {
            if isLoading {
                ProgressView("加载中...")
            } else {
                List {
                    Section("用户 (\(users.count))") {
                        ForEach(users.prefix(5)) { user in
                            Text(user.name)
                        }
                    }
                    
                    Section("帖子 (\(posts.count))") {
                        ForEach(posts.prefix(5)) { post in
                            Text(post.title)
                        }
                    }
                }
            }
        }
        .task {
            await loadAllData()
        }
    }
    
    private func loadAllData() async {
        isLoading = true
        
        // 并发执行多个请求
        async let usersTask: [User] = APIClient.shared.get("/users")
        async let postsTask: [Post] = APIClient.shared.get("/posts")
        
        do {
            let (loadedUsers, loadedPosts) = try await (usersTask, postsTask)
            users = loadedUsers
            posts = loadedPosts
        } catch {
            print("加载失败: \(error)")
        }
        
        isLoading = false
    }
}
```

---

## 八、App打包发布

### 8.1 证书和配置文件

> ⚠️ **时效性说明**：Apple 开发者中心界面可能更新，具体操作以官网为准

**开发者账号类型**：
| 类型 | 费用 | 适用场景 |
|------|------|----------|
| 个人 | $99/年 | 个人开发者 |
| 组织 | $99/年 | 公司/团队 |
| 企业 | $299/年 | 内部分发 |

**证书类型**：
- **开发证书**：用于开发和测试
- **发布证书**：用于 App Store 发布
- **推送证书**：用于推送通知

**配置文件类型**：
- **Development**：开发调试
- **App Store**：App Store 发布
- **Ad Hoc**：测试分发
- **Enterprise**：企业分发

### 8.2 打包流程

**1. 配置项目**

```bash
# 在 Xcode 中：
# 1. 选择项目 Target
# 2. 设置 Bundle Identifier
# 3. 选择 Team
# 4. 配置 Signing & Capabilities
```

**2. 归档打包**

```bash
# 方式一：Xcode GUI
# Product → Archive → Distribute App

# 方式二：命令行
xcodebuild -scheme MyApp -configuration Release \
  -archivePath build/MyApp.xcarchive archive

xcodebuild -exportArchive \
  -archivePath build/MyApp.xcarchive \
  -exportOptionsPlist ExportOptions.plist \
  -exportPath build/release
```

**ExportOptions.plist 示例**：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>uploadSymbols</key>
    <true/>
    <key>uploadBitcode</key>
    <false/>
</dict>
</plist>
```

### 8.3 App Store 发布

**发布步骤**：

1. **上传到 App Store Connect**
   ```bash
   # 使用 altool（已弃用，推荐使用 altool 的替代方案）
   xcrun altool --upload-app \
     --type ios \
     --file "MyApp.ipa" \
     --apiKey YOUR_API_KEY \
     --apiIssuer YOUR_ISSUER_ID
   ```

2. **在 App Store Connect 配置**
   - 填写 App 信息（名称、描述、关键词）
   - 上传截图和预览
   - 设置价格和销售范围
   - 提交审核

3. **审核流程**
   - 平均审核时间：1-3 天
   - 可能被拒原因：崩溃、违规内容、功能不完整
   - 被拒后可修改重新提交

### 8.4 版本号管理

```swift
// 获取版本信息
let version = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String
let build = Bundle.main.infoDictionary?["CFBundleVersion"] as? String

print("版本: \(version ?? "未知")")
print("构建号: \(build ?? "未知")")
```

### 8.5 TestFlight 测试

**内部测试**：
- 最多 100 个内部测试员
- 即时分发
- 无需审核

**外部测试**：
- 最多 10,000 个测试员
- 需要简要审核
- 通过邀请链接加入

---

## 九、完整项目示例

### 9.1 SwiftUI 项目结构

```
MyApp/
├── MyApp.swift              # App 入口
├── ContentView.swift        # 主视图
├── Models/                  # 数据模型
│   ├── User.swift
│   └── Post.swift
├── ViewModels/              # 视图模型
│   └── UserViewModel.swift
├── Views/                   # 视图
│   ├── HomeView.swift
│   ├── DetailView.swift
│   └── Components/
│       └── UserCard.swift
├── Services/                # 服务
│   ├── APIClient.swift
│   └── DataService.swift
├── Utils/                   # 工具
│   └── Extensions.swift
├── Resources/               # 资源
│   └── Assets.xcassets
└── Info.plist              # 配置文件
```

### 9.2 完整示例：待办事项应用

```swift
import SwiftUI
import SwiftData

@main
struct TodoApp: App {
    var body: some Scene {
        WindowGroup {
            TodoListView()
        }
        .modelContainer(for: TodoItem.self)
    }
}

@Model
final class TodoItem {
    var title: String
    var detail: String
    var isCompleted: Bool
    var priority: Int
    var createdAt: Date
    
    init(title: String, detail: String = "", priority: Int = 1) {
        self.title = title
        self.detail = detail
        self.isCompleted = false
        self.priority = priority
        self.createdAt = Date()
    }
}

struct TodoListView: View {
    @Environment(\.modelContext) private var modelContext
    @Query(sort: \TodoItem.createdAt, order: .reverse) private var items: [TodoItem]
    @State private var showingAddSheet = false
    @State private var filter: FilterType = .all
    
    enum FilterType: String, CaseIterable {
        case all = "全部"
        case active = "进行中"
        case completed = "已完成"
        
        func predicate() -> Predicate<TodoItem>? {
            switch self {
            case .all: return nil
            case .active: return #Predicate { !$0.isCompleted }
            case .completed: return #Predicate { $0.isCompleted }
            }
        }
    }
    
    var filteredItems: [TodoItem] {
        let descriptor = FetchDescriptor<TodoItem>(
            predicate: filter.predicate(),
            sortBy: [SortDescriptor(\TodoItem.createdAt, order: .reverse)]
        )
        return (try? modelContext.fetch(descriptor)) ?? items
    }
    
    var body: some View {
        NavigationStack {
            List {
                ForEach(filteredItems) { item in
                    TodoRowView(item: item)
                        .contentShape(Rectangle())
                        .onTapGesture {
                            item.isCompleted.toggle()
                        }
                }
                .onDelete(perform: deleteItems)
            }
            .navigationTitle("待办事项")
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Menu {
                        ForEach(FilterType.allCases, id: \.self) { type in
                            Button {
                                filter = type
                            } label: {
                                Label(type.rawValue, systemImage: filter == type ? "checkmark" : "")
                            }
                        }
                    } label: {
                        Image(systemName: "line.3.horizontal.decrease.circle")
                    }
                }
                
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button {
                        showingAddSheet = true
                    } label: {
                        Image(systemName: "plus")
                    }
                }
            }
            .sheet(isPresented: $showingAddSheet) {
                AddTodoView()
            }
            .overlay {
                if items.isEmpty {
                    ContentUnavailableView(
                        "暂无待办事项",
                        systemImage: "checkmark.circle",
                        description: Text("点击右上角 + 添加新事项")
                    )
                }
            }
        }
    }
    
    private func deleteItems(offsets: IndexSet) {
        for index in offsets {
            modelContext.delete(filteredItems[index])
        }
    }
}

struct TodoRowView: View {
    let item: TodoItem
    
    var priorityColor: Color {
        switch item.priority {
        case 0: return .green
        case 1: return .orange
        case 2: return .red
        default: return .gray
        }
    }
    
    var body: some View {
        HStack {
            Image(systemName: item.isCompleted ? "checkmark.circle.fill" : "circle")
                .foregroundColor(item.isCompleted ? .green : .gray)
                .font(.title2)
            
            VStack(alignment: .leading, spacing: 4) {
                Text(item.title)
                    .font(.headline)
                    .strikethrough(item.isCompleted)
                    .foregroundColor(item.isCompleted ? .secondary : .primary)
                
                if !item.detail.isEmpty {
                    Text(item.detail)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                        .lineLimit(2)
                }
            }
            
            Spacer()
            
            Circle()
                .fill(priorityColor)
                .frame(width: 12, height: 12)
        }
        .padding(.vertical, 4)
    }
}

struct AddTodoView: View {
    @Environment(\.modelContext) private var modelContext
    @Environment(\.dismiss) private var dismiss
    
    @State private var title = ""
    @State private var detail = ""
    @State private var priority = 1
    
    var isValid: Bool {
        !title.trimmingCharacters(in: .whitespaces).isEmpty
    }
    
    var body: some View {
        NavigationStack {
            Form {
                Section("标题") {
                    TextField("输入待办事项", text: $title)
                }
                
                Section("详情") {
                    TextEditor(text: $detail)
                        .frame(height: 100)
                }
                
                Section("优先级") {
                    Picker("优先级", selection: $priority) {
                        Text("低").tag(0)
                        Text("中").tag(1)
                        Text("高").tag(2)
                    }
                    .pickerStyle(.segmented)
                }
            }
            .navigationTitle("新建待办")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button("取消") {
                        dismiss()
                    }
                }
                
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("保存") {
                        let newItem = TodoItem(
                            title: title.trimmingCharacters(in: .whitespaces),
                            detail: detail,
                            priority: priority
                        )
                        modelContext.insert(newItem)
                        dismiss()
                    }
                    .disabled(!isValid)
                }
            }
        }
    }
}

#Preview {
    TodoListView()
        .modelContainer(for: TodoItem.self, inMemory: true)
}
```

---

## 十、学习路径

```
Swift语言 → SwiftUI → UIKit → 数据持久化 → 网络请求 → 实战项目
```

### 10.1 Swift语言（2-3周）

**学习内容**：
- 基础语法
- 面向对象
- 协议和扩展
- 异步编程

**实践项目**：编写Swift命令行程序

### 10.2 SwiftUI（3-4周）

**学习内容**：
- 视图和布局
- 状态管理
- 导航
- 动画

**实践项目**：实现简单UI界面

### 10.3 UIKit（2-3周）

**学习内容**：
- 视图控制器
- 视图和控件
- 自动布局
- 导航

**实践项目**：实现复杂UI界面

### 10.4 数据与网络（2-3周）

**学习内容**：
- 数据持久化
- 网络请求
- 数据解析

**实践项目**：实现数据请求和缓存

---

## 十一、学习资源

### 官方资源

- [Swift官网](https://swift.org/)
- [Apple Developer](https://developer.apple.com/)
- [SwiftUI教程](https://developer.apple.com/tutorials/swiftui)
- [Swift文档](https://docs.swift.org/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

### 第三方资源

- [Hacking with Swift](https://www.hackingwithswift.com/)
- [Swift by Sundell](https://www.swiftbysundell.com/)
- [Ray Wenderlich](https://www.raywenderlich.com/)
- [SwiftUI Lab](https://swiftui-lab.com/)

---

## 十二、常见问题

### Q1: SwiftUI 和 UIKit 如何选择？

**推荐**：新项目优先使用 SwiftUI，需要维护的老项目或特定需求使用 UIKit。

| 特性 | SwiftUI | UIKit |
|------|---------|-------|
| 学习曲线 | 较低 | 较高 |
| 开发效率 | 高 | 中 |
| 系统要求 | iOS 13+ | iOS 2+ |
| 自定义能力 | 中 | 高 |
| 预览功能 | 有 | 无 |

### Q2: SwiftData 和 Core Data 如何选择？

**推荐**：iOS 17+ 项目使用 SwiftData，需要支持老系统使用 Core Data。

### Q3: 如何处理异步任务？

**推荐**：使用 async/await，这是 Swift 5.5+ 的现代异步方案。

---

[返回目录](../README.md) | [下一篇 →](02-Android原生开发.md)

> **更新时间**：2026-04-29
> **维护者**：互联网开发科技树项目组
> **版本历史**：v1.0 (2026-04-28) → v2.0 (2026-04-29)
