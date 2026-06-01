# Flutter跨平台开发

> **Flutter跨平台开发**：Google跨平台UI框架

> **文档版本**：v2.0  
> **更新时间**：2026-04-29  
> **官方文档**：[Flutter官网](https://flutter.cn/) | [Dart官网](https://dart.cn/) | [Pub包管理](https://pub.dev/)

Flutter是Google开发的跨平台UI框架，一套代码可运行在iOS、Android、Web、桌面端。

> ⚠️ **时效性说明**：本文档基于 Flutter 3.41.7（2026-04-17发布）、Dart 3.11.5 编写。Flutter 3.41+ 默认使用 Impeller 渲染引擎，部分API可能随版本更新变化。

---

## 一、是什么

Flutter是一个开源的UI软件开发工具包，用于开发跨平台应用。

### 应用场景

| 场景 | 说明 |
|------|------|
| 移动应用 | iOS、Android应用 |
| Web应用 | 浏览器应用 |
| 桌面应用 | Windows、macOS、Linux |
| 嵌入式 | 物联网设备 |

### 核心特性

| 特性 | 说明 |
|------|------|
| 跨平台 | 一套代码，多端运行 |
| 热重载 | 开发时快速预览变更 |
| Skia/Impeller | 高性能渲染引擎 |
| Widget化 | 一切皆Widget |
| Dart语言 | AOT编译，高性能 |

---

## 二、环境搭建

### 2.1 Flutter SDK安装

#### Windows安装

**方式一：直接安装**

```powershell
# 下载Flutter SDK
# 访问 https://flutter.cn/docs/get-started/install/windows

# 解压到目标目录（如 C:\flutter）
# 添加环境变量 PATH: C:\flutter\bin

# 验证安装
flutter --version
flutter doctor
```

**方式二：使用FVM版本管理（推荐）**

> ⚠️ FVM是Flutter版本管理工具，推荐团队协作时使用，确保版本一致。

```powershell
# 安装Dart SDK（FVM依赖Dart）
choco install dart-sdk

# 安装FVM
dart pub global activate fvm

# 添加到环境变量
# PATH: C:\Users\你的用户名\AppData\Local\Pub\Cache\bin

# 安装指定Flutter版本
fvm install 3.41.7

# 设置全局版本
fvm global 3.41.7

# 项目内使用特定版本
fvm use 3.41.7

# 运行Flutter命令
fvm flutter --version
fvm flutter pub get
fvm flutter run
```

#### macOS安装

```bash
# 使用Homebrew安装
brew install flutter

# 或使用FVM
brew install dart
dart pub global activate fvm
fvm install 3.41.7
fvm global 3.41.7
```

#### Linux安装

```bash
# 安装依赖
sudo apt-get install curl git unzip xz-utils zip libglu1-mesa

# 下载并解压
git clone https://github.com/flutter/flutter.git -b 3.41.7

# 或使用FVM
sudo apt-get install dart
dart pub global activate fvm
fvm install 3.41.7
```

### 2.2 开发工具配置

**VS Code配置**

```bash
# 安装扩展
# - Flutter (Dart Code)
# - Dart (Dart Code)
# - Awesome Flutter Snippets
# - Error Lens
```

**Android Studio配置**

```bash
# 安装Flutter和Dart插件
# Settings -> Plugins -> 搜索 Flutter、Dart
```

### 2.3 环境检查

```bash
# 检查环境配置
flutter doctor -v

# 输出示例：
# [✓] Flutter (Channel stable, 3.41.7, on Microsoft Windows)
# [✓] Android toolchain
# [✓] Chrome - develop for the web
# [✓] Android Studio
# [✓] VS Code
```

---

## 三、Dart语言基础

> ⚠️ Dart版本：3.11.5，支持空安全（Null Safety）、Records、Patterns等新特性。

### 3.1 变量与数据类型

```dart
// 变量声明
var name = 'Flutter';           // 类型推断
String version = '3.41.7';      // 显式类型
final pi = 3.14159;             // 运行时常量
const appName = 'MyApp';        // 编译时常量

// 空安全（Null Safety）
String? nullableName;           // 可空类型
String nonNullable = 'Hello';   // 非空类型
late String lateInit;           // 延迟初始化

// 基本数据类型
int count = 100;
double price = 99.9;
bool isActive = true;
String message = 'Hello Dart';

// 集合类型
List<int> numbers = [1, 2, 3, 4, 5];
Map<String, dynamic> user = {'name': '张三', 'age': 25};
Set<String> tags = {'flutter', 'dart', 'mobile'};

// Records（Dart 3.0+）
var record = ('Flutter', version: '3.41.7');
print(record.$1);              // Flutter
print(record.version);         // 3.41.7
```

### 3.2 函数

```dart
// 基本函数
int add(int a, int b) {
  return a + b;
}

// 箭头函数
int multiply(int a, int b) => a * b;

// 可选参数
String greet(String name, [String? title]) {
  return '${title ?? ''}$name，你好！';
}

// 命名参数
void createUser({
  required String name,
  int age = 0,
  String? email,
}) {
  print('Name: $name, Age: $age, Email: $email');
}

// 调用
createUser(name: '张三', age: 25);

// 匿名函数与闭包
var numbers = [1, 2, 3, 4, 5];
var doubled = numbers.map((n) => n * 2).toList();

// 高阶函数
void execute(Function callback) {
  callback();
}
```

### 3.3 类与面向对象

```dart
// 类定义
class Person {
  String name;
  int _age;  // 私有属性（下划线前缀）
  
  // 构造函数
  Person(this.name, this._age);
  
  // 命名构造函数
  Person.guest() : name = 'Guest', _age = 0;
  
  // Getter
  int get age => _age;
  
  // Setter
  set age(int value) {
    if (value > 0) _age = value;
  }
  
  // 方法
  void introduce() {
    print('我是$name，今年$_age岁');
  }
}

// 继承
class Student extends Person {
  String school;
  
  Student(String name, int age, this.school) : super(name, age);
  
  @override
  void introduce() {
    super.introduce();
    print('我在$school上学');
  }
}

// Mixin混入
mixin Flying {
  void fly() => print('正在飞行');
}

mixin Swimming {
  void swim() => print('正在游泳');
}

class Duck with Flying, Swimming {}

// 使用
var duck = Duck();
duck.fly();   // 正在飞行
duck.swim();  // 正在游泳
```

### 3.4 异步编程

```dart
// Future基本使用
Future<String> fetchUser() async {
  await Future.delayed(Duration(seconds: 1));
  return '用户数据';
}

// async/await
Future<void> loadData() async {
  try {
    print('开始加载...');
    var user = await fetchUser();
    print('加载完成: $user');
  } catch (e) {
    print('加载失败: $e');
  }
}

// Stream流
Stream<int> countStream(int max) async* {
  for (int i = 1; i <= max; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}

// 监听Stream
void listenCount() {
  countStream(5).listen(
    (data) => print('数据: $data'),
    onError: (e) => print('错误: $e'),
    onDone: () => print('完成'),
  );
}

// await for
Future<void> processStream() async {
  await for (var value in countStream(3)) {
    print('收到: $value');
  }
}
```

---

## 四、Widget详解

> ⚠️ Flutter 3.41+ Widget API保持稳定，但部分组件可能有弃用警告。

### 4.1 StatelessWidget（无状态组件）

```dart
import 'package:flutter/material.dart';

class GreetingCard extends StatelessWidget {
  final String title;
  final String subtitle;
  
  const GreetingCard({
    super.key,
    required this.title,
    this.subtitle = '',
  });
  
  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 4,
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(
              title,
              style: Theme.of(context).textTheme.headlineSmall,
            ),
            if (subtitle.isNotEmpty)
              Text(
                subtitle,
                style: Theme.of(context).textTheme.bodyMedium,
              ),
          ],
        ),
      ),
    );
  }
}

// 使用
GreetingCard(
  title: '欢迎使用Flutter',
  subtitle: '构建精美跨平台应用',
)
```

### 4.2 StatefulWidget（有状态组件）

```dart
import 'package:flutter/material.dart';

class CounterWidget extends StatefulWidget {
  final int initialValue;
  
  const CounterWidget({super.key, this.initialValue = 0});
  
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  late int _count;
  
  @override
  void initState() {
    super.initState();
    _count = widget.initialValue;
  }
  
  void _increment() {
    setState(() {
      _count++;
    });
  }
  
  void _decrement() {
    setState(() {
      _count--;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(
              '计数器: $_count',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            SizedBox(height: 16),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                IconButton(
                  icon: Icon(Icons.remove),
                  onPressed: _decrement,
                ),
                SizedBox(width: 16),
                IconButton(
                  icon: Icon(Icons.add),
                  onPressed: _increment,
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

### 4.3 常用基础组件

```dart
import 'package:flutter/material.dart';

class BasicWidgetsDemo extends StatelessWidget {
  const BasicWidgetsDemo({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('基础组件示例'),
        actions: [
          IconButton(
            icon: Icon(Icons.settings),
            onPressed: () {},
          ),
        ],
      ),
      body: SingleChildScrollView(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // 文本组件
            Text(
              '文本示例',
              style: TextStyle(
                fontSize: 24,
                fontWeight: FontWeight.bold,
                color: Colors.blue,
              ),
            ),
            SizedBox(height: 16),
            
            // 图片组件
            Image.network(
              'https://flutter.cn/assets/images/flutter-logo.png',
              width: 100,
              height: 100,
              loadingBuilder: (context, child, loadingProgress) {
                if (loadingProgress == null) return child;
                return CircularProgressIndicator();
              },
              errorBuilder: (context, error, stackTrace) {
                return Icon(Icons.error, size: 50);
              },
            ),
            SizedBox(height: 16),
            
            // 容器组件
            Container(
              padding: EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: Colors.blue.shade100,
                borderRadius: BorderRadius.circular(12),
                border: Border.all(color: Colors.blue, width: 2),
              ),
              child: Text('带装饰的容器'),
            ),
            SizedBox(height: 16),
            
            // 按钮组件
            Row(
              children: [
                ElevatedButton(
                  onPressed: () => print('ElevatedButton'),
                  child: Text('升起按钮'),
                ),
                SizedBox(width: 8),
                OutlinedButton(
                  onPressed: () => print('OutlinedButton'),
                  child: Text('边框按钮'),
                ),
                SizedBox(width: 8),
                TextButton(
                  onPressed: () => print('TextButton'),
                  child: Text('文本按钮'),
                ),
              ],
            ),
            SizedBox(height: 16),
            
            // 输入框
            TextField(
              decoration: InputDecoration(
                labelText: '请输入内容',
                hintText: '提示文字',
                prefixIcon: Icon(Icons.search),
                border: OutlineInputBorder(
                  borderRadius: BorderRadius.circular(8),
                ),
              ),
              onChanged: (value) => print('输入: $value'),
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: Icon(Icons.add),
      ),
    );
  }
}
```

### 4.4 布局组件

```dart
import 'package:flutter/material.dart';

class LayoutDemo extends StatelessWidget {
  const LayoutDemo({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('布局示例')),
      body: Column(
        children: [
          // Row水平布局
          Container(
            height: 100,
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                Container(width: 50, color: Colors.red),
                Container(width: 50, color: Colors.green),
                Container(width: 50, color: Colors.blue),
              ],
            ),
          ),
          
          // Column垂直布局
          Expanded(
            child: Row(
              children: [
                // Expanded填充剩余空间
                Expanded(
                  flex: 2,
                  child: Container(
                    color: Colors.yellow,
                    child: Center(child: Text('Flex: 2')),
                  ),
                ),
                Expanded(
                  flex: 1,
                  child: Container(
                    color: Colors.orange,
                    child: Center(child: Text('Flex: 1')),
                  ),
                ),
              ],
            ),
          ),
          
          // Stack层叠布局
          Container(
            height: 150,
            child: Stack(
              children: [
                Container(color: Colors.grey.shade300),
                Positioned(
                  top: 10,
                  left: 10,
                  child: Container(
                    padding: EdgeInsets.all(8),
                    color: Colors.black54,
                    child: Text('定位文本', style: TextStyle(color: Colors.white)),
                  ),
                ),
                Positioned(
                  bottom: 10,
                  right: 10,
                  child: Icon(Icons.star, color: Colors.amber, size: 40),
                ),
              ],
            ),
          ),
          
          // Wrap流式布局
          Wrap(
            spacing: 8,
            runSpacing: 8,
            children: List.generate(
              10,
              (index) => Chip(
                label: Text('标签${index + 1}'),
                avatar: CircleAvatar(child: Text('${index + 1}')),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

### 4.5 滚动组件

```dart
import 'package:flutter/material.dart';

class ScrollDemo extends StatelessWidget {
  final List<String> items = List.generate(50, (i) => '项目 ${i + 1}');
  
  ScrollDemo({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('滚动列表')),
      body: ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) {
          return ListTile(
            leading: CircleAvatar(child: Text('${index + 1}')),
            title: Text(items[index]),
            subtitle: Text('这是第${index + 1}个列表项'),
            trailing: Icon(Icons.chevron_right),
            onTap: () => ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text('点击了 ${items[index]}')),
            ),
          );
        },
      ),
    );
  }
}

// GridView网格布局
class GridDemo extends StatelessWidget {
  final List<Color> colors = [
    Colors.red, Colors.green, Colors.blue,
    Colors.yellow, Colors.purple, Colors.orange,
  ];
  
  GridDemo({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('网格布局')),
      body: GridView.builder(
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 8,
          crossAxisSpacing: 8,
          childAspectRatio: 1.5,
        ),
        itemCount: colors.length,
        itemBuilder: (context, index) {
          return Container(
            color: colors[index],
            child: Center(
              child: Text(
                '网格 ${index + 1}',
                style: TextStyle(color: Colors.white, fontSize: 18),
              ),
            ),
          );
        },
      ),
    );
  }
}
```

---

## 五、状态管理

> ⚠️ Provider 6.x 和 Riverpod 2.x 是当前主流状态管理方案。

### 5.1 Provider使用

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.0
```

**定义Model**

```dart
import 'package:flutter/foundation.dart';

class CounterModel extends ChangeNotifier {
  int _count = 0;
  int get count => _count;
  
  void increment() {
    _count++;
    notifyListeners();
  }
  
  void decrement() {
    _count--;
    notifyListeners();
  }
  
  void reset() {
    _count = 0;
    notifyListeners();
  }
}
```

**配置Provider**

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CounterModel(),
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: CounterPage(),
    );
  }
}
```

**使用Provider**

```dart
class CounterPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Provider示例')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // 消费数据
            Consumer<CounterModel>(
              builder: (context, counter, child) {
                return Text(
                  '计数: ${counter.count}',
                  style: Theme.of(context).textTheme.headlineMedium,
                );
              },
            ),
            SizedBox(height: 20),
            // 使用Provider.of
            Text(
              '另一种方式: ${context.watch<CounterModel>().count}',
              style: TextStyle(fontSize: 18),
            ),
          ],
        ),
      ),
      floatingActionButton: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            heroTag: 'add',
            onPressed: () => context.read<CounterModel>().increment(),
            child: Icon(Icons.add),
          ),
          SizedBox(height: 8),
          FloatingActionButton(
            heroTag: 'remove',
            onPressed: () => context.read<CounterModel>().decrement(),
            child: Icon(Icons.remove),
          ),
          SizedBox(height: 8),
          FloatingActionButton(
            heroTag: 'reset',
            onPressed: () => context.read<CounterModel>().reset(),
            child: Icon(Icons.refresh),
          ),
        ],
      ),
    );
  }
}
```

### 5.2 Riverpod使用

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.4.0
```

**定义Provider**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 简单状态Provider
final counterProvider = StateProvider<int>((ref) => 0);

// NotifierProvider（推荐）
class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;
  
  void increment() => state++;
  void decrement() => state--;
  void reset() => state = 0;
}

final counterNotifierProvider = NotifierProvider<CounterNotifier, int>(
  CounterNotifier.new,
);

// AsyncNotifierProvider（异步状态）
class UserNotifier extends AsyncNotifier<String> {
  @override
  Future<String> build() async {
    await Future.delayed(Duration(seconds: 1));
    return '用户数据';
  }
  
  Future<void> refresh() async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await Future.delayed(Duration(seconds: 1));
      return '刷新后的用户数据';
    });
  }
}

final userProvider = AsyncNotifierProvider<UserNotifier, String>(
  UserNotifier.new,
);
```

**使用Riverpod**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(ProviderScope(child: MyApp()));
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: RiverpodCounterPage(),
    );
  }
}

// 使用ConsumerWidget
class RiverpodCounterPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 监听状态变化
    final count = ref.watch(counterNotifierProvider);
    
    return Scaffold(
      appBar: AppBar(title: Text('Riverpod示例')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              '计数: $count',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            SizedBox(height: 20),
            // 异步数据示例
            AsyncValueWidget<String>(
              value: ref.watch(userProvider),
              data: (data) => Text('用户: $data'),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: () => ref.read(userProvider.notifier).refresh(),
              child: Text('刷新用户'),
            ),
          ],
        ),
      ),
      floatingActionButton: Column(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            heroTag: 'add',
            onPressed: () => ref.read(counterNotifierProvider.notifier).increment(),
            child: Icon(Icons.add),
          ),
          SizedBox(height: 8),
          FloatingActionButton(
            heroTag: 'remove',
            onPressed: () => ref.read(counterNotifierProvider.notifier).decrement(),
            child: Icon(Icons.remove),
          ),
        ],
      ),
    );
  }
}

// 异步数据Widget封装
class AsyncValueWidget<T> extends StatelessWidget {
  final AsyncValue<T> value;
  final Widget Function(T data) data;
  
  const AsyncValueWidget({
    super.key,
    required this.value,
    required this.data,
  });
  
  @override
  Widget build(BuildContext context) {
    return value.when(
      data: data,
      loading: () => CircularProgressIndicator(),
      error: (e, st) => Text('错误: $e'),
    );
  }
}
```

---

## 六、网络请求

> ⚠️ http 和 dio 是最常用的网络请求库。

### 6.1 使用http包

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  http: ^1.2.0
```

**GET请求示例**

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

class ApiService {
  static const baseUrl = 'https://jsonplaceholder.typicode.com';
  
  // GET请求
  static Future<List<dynamic>> fetchPosts() async {
    try {
      final response = await http.get(
        Uri.parse('$baseUrl/posts'),
        headers: {'Content-Type': 'application/json'},
      );
      
      if (response.statusCode == 200) {
        return jsonDecode(response.body);
      } else {
        throw Exception('请求失败: ${response.statusCode}');
      }
    } catch (e) {
      throw Exception('网络错误: $e');
    }
  }
  
  // POST请求
  static Future<Map<String, dynamic>> createPost({
    required String title,
    required String body,
    required int userId,
  }) async {
    try {
      final response = await http.post(
        Uri.parse('$baseUrl/posts'),
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode({
          'title': title,
          'body': body,
          'userId': userId,
        }),
      );
      
      if (response.statusCode == 201) {
        return jsonDecode(response.body);
      } else {
        throw Exception('创建失败: ${response.statusCode}');
      }
    } catch (e) {
      throw Exception('网络错误: $e');
    }
  }
}
```

### 6.2 使用dio包（推荐）

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  dio: ^5.4.0
```

**Dio封装示例**

```dart
import 'package:dio/dio.dart';

class DioClient {
  late Dio _dio;
  
  DioClient() {
    _dio = Dio(BaseOptions(
      baseUrl: 'https://jsonplaceholder.typicode.com',
      connectTimeout: Duration(seconds: 10),
      receiveTimeout: Duration(seconds: 10),
      headers: {'Content-Type': 'application/json'},
    ));
    
    // 请求拦截器
    _dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) {
        print('请求: ${options.method} ${options.path}');
        // 添加token
        options.headers['Authorization'] = 'Bearer your_token';
        return handler.next(options);
      },
      onResponse: (response, handler) {
        print('响应: ${response.statusCode}');
        return handler.next(response);
      },
      onError: (error, handler) {
        print('错误: ${error.message}');
        return handler.next(error);
      },
    ));
    
    // 日志拦截器
    _dio.interceptors.add(LogInterceptor(
      request: true,
      responseBody: true,
      error: true,
    ));
  }
  
  // GET请求
  Future<Response> get(String path, {Map<String, dynamic>? queryParameters}) async {
    try {
      return await _dio.get(path, queryParameters: queryParameters);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }
  
  // POST请求
  Future<Response> post(String path, {dynamic data}) async {
    try {
      return await _dio.post(path, data: data);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }
  
  // PUT请求
  Future<Response> put(String path, {dynamic data}) async {
    try {
      return await _dio.put(path, data: data);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }
  
  // DELETE请求
  Future<Response> delete(String path) async {
    try {
      return await _dio.delete(path);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }
  
  Exception _handleError(DioException e) {
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
        return Exception('连接超时');
      case DioExceptionType.sendTimeout:
        return Exception('发送超时');
      case DioExceptionType.receiveTimeout:
        return Exception('接收超时');
      case DioExceptionType.badResponse:
        return Exception('服务器错误: ${e.response?.statusCode}');
      default:
        return Exception('网络错误: ${e.message}');
    }
  }
}

// 使用示例
final client = DioClient();

Future<void> fetchAndDisplayPosts() async {
  try {
    final response = await client.get('/posts');
    final posts = response.data as List;
    print('获取到 ${posts.length} 篇文章');
  } catch (e) {
    print('错误: $e');
  }
}
```

### 6.3 完整网络请求页面示例

```dart
import 'package:flutter/material.dart';
import 'package:dio/dio.dart';

class PostsPage extends StatefulWidget {
  const PostsPage({super.key});
  
  @override
  State<PostsPage> createState() => _PostsPageState();
}

class _PostsPageState extends State<PostsPage> {
  final Dio _dio = Dio(BaseOptions(
    baseUrl: 'https://jsonplaceholder.typicode.com',
  ));
  
  List<dynamic> _posts = [];
  bool _isLoading = true;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _fetchPosts();
  }
  
  Future<void> _fetchPosts() async {
    setState(() {
      _isLoading = true;
      _error = null;
    });
    
    try {
      final response = await _dio.get('/posts');
      setState(() {
        _posts = response.data;
        _isLoading = false;
      });
    } catch (e) {
      setState(() {
        _error = e.toString();
        _isLoading = false;
      });
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('文章列表'),
        actions: [
          IconButton(
            icon: Icon(Icons.refresh),
            onPressed: _fetchPosts,
          ),
        ],
      ),
      body: _buildBody(),
    );
  }
  
  Widget _buildBody() {
    if (_isLoading) {
      return Center(child: CircularProgressIndicator());
    }
    
    if (_error != null) {
      return Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('加载失败: $_error'),
            SizedBox(height: 16),
            ElevatedButton(
              onPressed: _fetchPosts,
              child: Text('重试'),
            ),
          ],
        ),
      );
    }
    
    return RefreshIndicator(
      onRefresh: _fetchPosts,
      child: ListView.builder(
        itemCount: _posts.length,
        itemBuilder: (context, index) {
          final post = _posts[index];
          return Card(
            margin: EdgeInsets.symmetric(horizontal: 8, vertical: 4),
            child: ListTile(
              title: Text(
                post['title'],
                maxLines: 1,
                overflow: TextOverflow.ellipsis,
              ),
              subtitle: Text(
                post['body'],
                maxLines: 2,
                overflow: TextOverflow.ellipsis,
              ),
              leading: CircleAvatar(child: Text('${post['id']}')),
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (context) => PostDetailPage(post: post),
                  ),
                );
              },
            ),
          );
        },
      ),
    );
  }
}

class PostDetailPage extends StatelessWidget {
  final Map<String, dynamic> post;
  
  const PostDetailPage({super.key, required this.post});
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('文章详情')),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(
              post['title'],
              style: Theme.of(context).textTheme.headlineSmall,
            ),
            SizedBox(height: 16),
            Text(post['body']),
          ],
        ),
      ),
    );
  }
}
```

---

## 七、本地存储

> ⚠️ SharedPreferences适合简单键值存储，Hive适合复杂数据存储。

### 7.1 SharedPreferences

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  shared_preferences: ^2.2.0
```

**使用示例**

```dart
import 'package:shared_preferences/shared_preferences.dart';

class StorageService {
  late SharedPreferences _prefs;
  
  // 初始化
  Future<void> init() async {
    _prefs = await SharedPreferences.getInstance();
  }
  
  // 存储字符串
  Future<bool> setString(String key, String value) async {
    return await _prefs.setString(key, value);
  }
  
  // 获取字符串
  String? getString(String key) {
    return _prefs.getString(key);
  }
  
  // 存储整数
  Future<bool> setInt(String key, int value) async {
    return await _prefs.setInt(key, value);
  }
  
  // 获取整数
  int? getInt(String key) {
    return _prefs.getInt(key);
  }
  
  // 存储布尔值
  Future<bool> setBool(String key, bool value) async {
    return await _prefs.setBool(key, value);
  }
  
  // 获取布尔值
  bool? getBool(String key) {
    return _prefs.getBool(key);
  }
  
  // 存储字符串列表
  Future<bool> setStringList(String key, List<String> value) async {
    return await _prefs.setStringList(key, value);
  }
  
  // 获取字符串列表
  List<String>? getStringList(String key) {
    return _prefs.getStringList(key);
  }
  
  // 删除数据
  Future<bool> remove(String key) async {
    return await _prefs.remove(key);
  }
  
  // 清空所有数据
  Future<bool> clear() async {
    return await _prefs.clear();
  }
  
  // 检查key是否存在
  bool containsKey(String key) {
    return _prefs.containsKey(key);
  }
}

// 使用示例
Future<void> example() async {
  final storage = StorageService();
  await storage.init();
  
  // 存储用户信息
  await storage.setString('username', '张三');
  await storage.setInt('age', 25);
  await storage.setBool('isDarkMode', true);
  await storage.setStringList('tags', ['flutter', 'dart', 'mobile']);
  
  // 读取数据
  print(storage.getString('username'));  // 张三
  print(storage.getInt('age'));          // 25
  print(storage.getBool('isDarkMode'));  // true
}
```

### 7.2 Hive数据库

**添加依赖**

```yaml
# pubspec.yaml
dependencies:
  hive: ^2.2.3
  hive_flutter: ^1.1.0

dev_dependencies:
  hive_generator: ^2.0.0
  build_runner: ^2.4.0
```

**初始化Hive**

```dart
import 'package:hive_flutter/hive_flutter.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Hive.initFlutter();
  
  // 注册适配器
  Hive.registerAdapter(UserAdapter());
  
  // 打开Box
  await Hive.openBox('settings');
  await Hive.openBox<User>('users');
  
  runApp(MyApp());
}
```

**定义数据模型**

```dart
import 'package:hive/hive.dart';

part 'user.g.dart';

@HiveType(typeId: 0)
class User extends HiveObject {
  @HiveField(0)
  String name;
  
  @HiveField(1)
  int age;
  
  @HiveField(2)
  String email;
  
  User({
    required this.name,
    required this.age,
    required this.email,
  });
}
```

**生成适配器代码**

```bash
flutter pub run build_runner build
```

**Hive使用示例**

```dart
import 'package:hive_flutter/hive_flutter.dart';

class HiveService {
  static const String userBoxName = 'users';
  static const String settingsBoxName = 'settings';
  
  late Box<User> _userBox;
  late Box _settingsBox;
  
  Future<void> init() async {
    _userBox = await Hive.openBox<User>(userBoxName);
    _settingsBox = await Hive.openBox(settingsBoxName);
  }
  
  // 添加用户
  Future<void> addUser(User user) async {
    await _userBox.add(user);
  }
  
  // 获取所有用户
  List<User> getAllUsers() {
    return _userBox.values.toList();
  }
  
  // 根据key获取用户
  User? getUser(int key) {
    return _userBox.get(key);
  }
  
  // 更新用户
  Future<void> updateUser(int key, User user) async {
    await _userBox.put(key, user);
  }
  
  // 删除用户
  Future<void> deleteUser(int key) async {
    await _userBox.delete(key);
  }
  
  // 清空用户
  Future<void> clearUsers() async {
    await _userBox.clear();
  }
  
  // 设置相关
  Future<void> setTheme(String theme) async {
    await _settingsBox.put('theme', theme);
  }
  
  String getTheme() {
    return _settingsBox.get('theme', defaultValue: 'light');
  }
}

// 使用示例
Future<void> hiveExample() async {
  final hiveService = HiveService();
  await hiveService.init();
  
  // 添加用户
  await hiveService.addUser(User(
    name: '张三',
    age: 25,
    email: 'zhangsan@example.com',
  ));
  
  // 获取所有用户
  final users = hiveService.getAllUsers();
  for (var user in users) {
    print('${user.name} - ${user.email}');
  }
}
```

---

## 八、调试与打包发布

### 8.1 调试方法

**调试命令**

```bash
# 运行调试模式
flutter run

# 热重载（运行时按 r）
# 热重启（运行时按 R）

# 查看日志
flutter logs

# 分析代码
flutter analyze

# 格式化代码
dart format .

# 运行测试
flutter test
```

**DevTools调试**

```bash
# 启动DevTools
flutter pub global activate devtools
flutter pub global run devtools

# 或在运行时按 v 打开DevTools
```

**断点调试**

1. 在VS Code中点击行号左侧设置断点
2. 按 F5 启动调试
3. 使用调试面板查看变量、调用栈

**性能分析**

```dart
import 'dart:developer' as developer;

void performanceTest() {
  developer.Timeline.startSync('myTask');
  // 执行耗时操作
  for (int i = 0; i < 1000000; i++) {
    // 模拟计算
  }
  developer.Timeline.finishSync();
}
```

### 8.2 打包发布

#### Android打包

```bash
# 生成签名密钥（首次）
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias

# 配置 android/key.properties
storePassword=your_password
keyPassword=your_password
keyAlias=my-key-alias
storeFile=../my-release-key.jks

# 配置 android/app/build.gradle
android {
    ...
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}

# 构建APK
flutter build apk --release

# 构建App Bundle（推荐上传Google Play）
flutter build appbundle --release

# 输出位置
# APK: build/app/outputs/flutter-apk/app-release.apk
# AAB: build/app/outputs/bundle/release/app-release.aab
```

#### iOS打包

```bash
# 需要macOS和Xcode

# 安装CocoaPods依赖
cd ios && pod install && cd ..

# 构建iOS
flutter build ios --release

# 打开Xcode进行签名和发布
open ios/Runner.xcworkspace

# 或使用命令行
flutter build ipa --release

# 输出位置
# build/ios/ipa/*.ipa
```

#### Web打包

```bash
# 构建Web
flutter build web --release

# 输出位置
# build/web/
```

#### 桌面端打包

```bash
# Windows
flutter build windows --release
# 输出: build/windows/runner/Release/

# macOS
flutter build macos --release
# 输出: build/macos/Build/Products/Release/

# Linux
flutter build linux --release
# 输出: build/linux/x64/release/bundle/
```

### 8.3 版本配置

```yaml
# pubspec.yaml
name: my_app
description: A Flutter application.
publish_to: 'none'
version: 1.0.0+1  # version: major.minor.patch+build_number

environment:
  sdk: '>=3.0.0 <4.0.0'
  flutter: '>=3.41.0'

dependencies:
  flutter:
    sdk: flutter

flutter:
  uses-material-design: true
```

---

## 九、项目创建示例

### 9.1 创建新项目

```bash
# 创建Flutter项目
flutter create my_app

# 指定平台
flutter create --platforms=android,ios,web my_app

# 指定组织名
flutter create --org com.example my_app

# 使用模板
flutter create --template=app my_app
flutter create --template=plugin my_plugin
flutter create --template=package my_package
```

### 9.2 项目结构

```
my_app/
├── lib/
│   ├── main.dart          # 入口文件
│   ├── models/            # 数据模型
│   ├── providers/         # 状态管理
│   ├── screens/           # 页面
│   ├── widgets/           # 自定义组件
│   ├── services/          # 服务层
│   └── utils/             # 工具类
├── assets/                # 静态资源
│   ├── images/
│   └── fonts/
├── test/                  # 测试文件
├── android/               # Android配置
├── ios/                   # iOS配置
├── web/                   # Web配置
├── pubspec.yaml           # 依赖配置
└── README.md
```

### 9.3 完整示例项目

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int _currentIndex = 0;
  
  final List<Widget> _pages = [
    const HomeTab(),
    const DiscoverTab(),
    const ProfileTab(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_currentIndex],
      bottomNavigationBar: NavigationBar(
        selectedIndex: _currentIndex,
        onDestinationSelected: (index) {
          setState(() => _currentIndex = index);
        },
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: '首页'),
          NavigationDestination(icon: Icon(Icons.explore), label: '发现'),
          NavigationDestination(icon: Icon(Icons.person), label: '我的'),
        ],
      ),
    );
  }
}

class HomeTab extends StatelessWidget {
  const HomeTab({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('首页'),
        actions: [
          IconButton(
            icon: const Icon(Icons.search),
            onPressed: () {},
          ),
        ],
      ),
      body: ListView.builder(
        itemCount: 20,
        itemBuilder: (context, index) {
          return Card(
            margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
            child: ListTile(
              leading: CircleAvatar(
                child: Text('${index + 1}'),
              ),
              title: Text('列表项 ${index + 1}'),
              subtitle: const Text('点击查看详情'),
              trailing: const Icon(Icons.chevron_right),
              onTap: () {
                ScaffoldMessenger.of(context).showSnackBar(
                  SnackBar(content: Text('点击了第 ${index + 1} 项')),
                );
              },
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: const Icon(Icons.add),
      ),
    );
  }
}

class DiscoverTab extends StatelessWidget {
  const DiscoverTab({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('发现')),
      body: GridView.builder(
        padding: const EdgeInsets.all(16),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 16,
          crossAxisSpacing: 16,
        ),
        itemCount: 6,
        itemBuilder: (context, index) {
          final colors = [
            Colors.red, Colors.green, Colors.blue,
            Colors.orange, Colors.purple, Colors.teal,
          ];
          return Container(
            decoration: BoxDecoration(
              color: colors[index].withOpacity(0.3),
              borderRadius: BorderRadius.circular(12),
            ),
            child: Center(
              child: Text(
                '分类 ${index + 1}',
                style: const TextStyle(fontSize: 18),
              ),
            ),
          );
        },
      ),
    );
  }
}

class ProfileTab extends StatelessWidget {
  const ProfileTab({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('我的')),
      body: ListView(
        children: [
          const UserAccountsDrawerHeader(
            accountName: Text('Flutter开发者'),
            accountEmail: Text('developer@flutter.cn'),
            currentAccountPicture: CircleAvatar(
              child: Icon(Icons.person, size: 40),
            ),
          ),
          ListTile(
            leading: const Icon(Icons.settings),
            title: const Text('设置'),
            trailing: const Icon(Icons.chevron_right),
            onTap: () {},
          ),
          ListTile(
            leading: const Icon(Icons.help),
            title: const Text('帮助'),
            trailing: const Icon(Icons.chevron_right),
            onTap: () {},
          ),
          ListTile(
            leading: const Icon(Icons.info),
            title: const Text('关于'),
            trailing: const Icon(Icons.chevron_right),
            onTap: () {},
          ),
        ],
      ),
    );
  }
}
```

---

## 十、学习资源

### 官方资源

- [Flutter官网](https://flutter.cn/)
- [Dart官网](https://dart.cn/)
- [Flutter中文网](https://flutterchina.club/)
- [Pub包管理](https://pub.dev/)
- [Flutter GitHub](https://github.com/flutter/flutter)

### 学习路径

```
Dart语言 → Widget基础 → 布局系统 → 状态管理 → 网络请求 → 实战项目
```

### 推荐书籍

| 书名 | 说明 |
|------|------|
| 《Flutter实战》 | Flutter中文网出品 |
| 《Flutter开发指南》 | 官方文档 |
| 《Dart语言程序设计》 | Dart语言基础 |

---

## 十一、常见问题

### Q1: 热重载不生效？

```bash
# 尝试热重启（按 R）
# 或完全重启应用
flutter run
```

### Q2: 依赖冲突？

```bash
# 清理并重新获取依赖
flutter clean
flutter pub get
```

### Q3: iOS打包失败？

```bash
# 更新CocoaPods
cd ios
pod repo update
pod install
cd ..
flutter build ios
```

### Q4: Android编译错误？

```bash
# 清理Gradle缓存
cd android
./gradlew clean
cd ..
flutter clean
flutter build apk
```

---

## 文档信息

| 项目 | 内容 |
|------|------|
| 文档版本 | v2.0 |
| 更新时间 | 2026-04-29 |
| 维护者 | 互联网开发科技树项目组 |
| Flutter版本 | 3.41.7 (2026-04-17发布) |
| Dart版本 | 3.11.5 |
| 渲染引擎 | Impeller (Flutter 3.41+) |

 | [下一篇 →](02-React Native开发.md)

> ⚠️ **提示**：本文档会随Flutter版本更新而调整，请关注官方文档获取最新信息。

[返回目录](../README.md) | [下一篇 →](02-React Native开发.md)
