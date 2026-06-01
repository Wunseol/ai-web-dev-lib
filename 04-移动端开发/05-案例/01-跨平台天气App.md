# 案例：跨平台天气App

> **Flutter 3.41 + Provider + HTTP 实战**

> **文档版本**：v2.0
> **更新时间**：2026-04-30

---

## 一、项目概述

### 1.1 项目简介

使用 Flutter 构建一个跨平台天气 App，实现城市搜索、实时天气展示、多日预报等功能。本项目涵盖 Flutter 项目搭建、Widget 开发、Provider 状态管理、HTTP 网络请求等核心技术。

### 1.2 技术栈

| 技术 | 版本 | 维护状态 | 官方文档 |
|------|------|----------|----------|
| Flutter | 3.41.8 | 活跃维护 | [flutter.dev](https://flutter.dev/) |
| Dart | 3.7 | 活跃维护 | [dart.dev](https://dart.dev/) |
| Provider | 6.x | 活跃维护 | [pub.dev/packages/provider](https://pub.dev/packages/provider) |
| HTTP | ^1.4.0 | 活跃维护 | [pub.dev/packages/http](https://pub.dev/packages/http) |

> ⚠️ Flutter 和 Dart 版本持续更新，本文档基于上述版本编写，部分 API 可能随版本变化调整，请以官方文档为准。

---

## 二、环境准备

### 2.1 Flutter SDK 安装

#### Windows 安装

```powershell
# 下载 Flutter SDK
# 访问 https://flutter.dev/docs/get-started/install/windows ⚠️ 下载地址可能随版本变化

# 解压到目标目录（如 C:\flutter）
# 添加环境变量 PATH: C:\flutter\bin

# 验证安装
flutter --version
```

预期输出：

```
Flutter 3.41.8 • channel stable • https://github.com/flutter/flutter.git
Framework • revision xxxxxxxxxx
Engine • revision xxxxxxxxxx
Tools • Dart 3.7 • DevTools 2.x.x
```

#### macOS 安装

```bash
brew install flutter

# 验证
flutter --version
```

#### 使用 FVM 版本管理（推荐）

> FVM（Flutter Version Management）可管理多个 Flutter 版本，适合团队协作确保版本一致。

```powershell
# 安装 FVM
dart pub global activate fvm

# 添加到环境变量 PATH
# Windows: C:\Users\你的用户名\AppData\Local\Pub\Cache\bin
# macOS/Linux: ~/.pub-cache/bin

# 安装指定版本
fvm install 3.41.8

# 设置全局版本
fvm global 3.41.8

# 项目内使用特定版本
fvm use 3.41.8

# 通过 FVM 运行命令
fvm flutter --version
fvm flutter pub get
fvm flutter run
```

### 2.2 模拟器配置

#### Android 模拟器

```bash
# 打开 Android Studio → Tools → Device Manager
# 创建虚拟设备（AVD）
# 选择设备型号（如 Pixel 7）
# 选择系统镜像（推荐 API 34，即 Android 14）⚠️ 系统镜像版本可能更新
# 完成创建并启动模拟器

# 命令行方式启动
flutter emulators --launch <emulator_id>

# 查看可用模拟器列表
flutter emulators
```

#### iOS 模拟器（仅 macOS）

```bash
# 打开 Xcode → Xcode → Open Developer Tool → Simulator
# 或命令行启动
open -a Simulator

# 选择设备型号
# Simulator → File → Open Simulator → 选择 iPhone 15 ⚠️ 设备型号随 Xcode 版本变化
```

### 2.3 版本检查命令

```bash
# 全面环境检查
flutter doctor -v
```

预期输出（关键项）：

```
[✓] Flutter (Channel stable, 3.41.8, on Microsoft Windows)
[✓] Android toolchain - develop for Android devices (Android SDK version 34.0.0)
[✓] Chrome - develop for the web
[✓] Android Studio
[✓] VS Code
[✓] Connected device (3 available)
[✓] Network resources
```

> 如果某项显示 `[✗]`，按照提示修复。常见问题：Android SDK 未安装、Xcode 命令行工具缺失等。

```bash
# 单独检查各组件版本
flutter --version          # Flutter 和 Dart 版本
dart --version             # Dart 版本
flutter doctor --android-licenses  # Android 许可证状态
```

### 2.4 IDE 配置

**VS Code（推荐）**

安装以下扩展：

| 扩展名 | 用途 |
|--------|------|
| Flutter | Flutter 开发支持、调试、热重载 |
| Dart | Dart 语言支持、代码补全 |
| Awesome Flutter Snippets | 常用代码片段 |
| Error Lens | 行内错误提示 |

**Android Studio**

安装插件：Settings → Plugins → 搜索 Flutter、Dart → Install

---

## 三、从零搭建

### 3.1 创建项目

```bash
flutter create weather_app
cd weather_app
```

**为什么这样做**：`flutter create` 生成标准 Flutter 项目模板，包含 `lib/main.dart` 入口文件、平台配置目录（android/、ios/、web/）和依赖配置文件 `pubspec.yaml`。

### 3.2 配置 pubspec.yaml

打开 `pubspec.yaml`，替换为以下内容：

```yaml
name: weather_app
description: A cross-platform weather application.
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.7.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.0
  http: ^1.4.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0

flutter:
  uses-material-design: true
```

**各依赖用途说明**：

| 依赖 | 版本 | 用途 |
|------|------|------|
| flutter | SDK | Flutter 框架核心 |
| provider | ^6.1.0 | 状态管理，实现 UI 与数据响应式绑定 |
| http | ^1.4.0 | HTTP 网络请求，调用天气 API |
| flutter_test | SDK | Flutter 官方测试框架 |
| flutter_lints | ^5.0.0 | Dart 代码规范和 lint 规则 ⚠️ 版本可能更新 |

**为什么这样做**：`environment.sdk` 限定 Dart SDK 范围，确保项目在兼容版本运行；`provider` 和 `http` 是本项目的核心依赖；`flutter_lints` 保证代码风格一致。

### 3.3 安装依赖

```bash
flutter pub get
```

**为什么这样做**：`pub get` 根据 `pubspec.yaml` 下载依赖到 `.dart_tool/` 和 `pubspec.lock` 锁定版本，确保团队使用相同依赖版本。

### 3.4 创建项目目录结构

```bash
mkdir lib\models
mkdir lib\services
mkdir lib\providers
mkdir lib\screens
mkdir lib\widgets
```

最终项目结构：

```
weather_app/
├── lib/
│   ├── main.dart                # 应用入口
│   ├── models/
│   │   └── weather.dart         # 天气数据模型
│   ├── services/
│   │   └── weather_service.dart # API 请求服务
│   ├── providers/
│   │   └── weather_provider.dart# 状态管理
│   ├── screens/
│   │   └── home_screen.dart     # 主页面
│   └── widgets/
│       ├── weather_card.dart    # 天气信息卡片
│       └── forecast_list.dart   # 预报列表组件
├── android/                     # Android 平台配置
├── ios/                         # iOS 平台配置
├── web/                         # Web 平台配置
├── pubspec.yaml                 # 依赖配置
└── pubspec.lock                 # 依赖版本锁定
```

**目录规范说明**：

| 目录 | 职责 | 说明 |
|------|------|------|
| `lib/models/` | 数据模型 | 定义数据结构、JSON 序列化/反序列化 |
| `lib/services/` | 服务层 | 封装 API 调用、本地存储等外部交互 |
| `lib/providers/` | 状态管理 | 基于 ChangeNotifier 的状态管理类 |
| `lib/screens/` | 页面 | 应用各页面，每个文件对应一个完整页面 |
| `lib/widgets/` | 自定义组件 | 可复用的 UI 组件 |

**为什么这样做**：按职责分层是 Flutter 项目的最佳实践，将数据模型、业务逻辑、UI 层分离，便于维护和扩展。

### 3.5 编写数据模型

创建 `lib/models/weather.dart`：

```dart
class Weather {
  final String cityName;
  final double temperature;
  final String description;
  final String icon;
  final int humidity;
  final double windSpeed;
  final List<Forecast> forecast;

  Weather({
    required this.cityName,
    required this.temperature,
    required this.description,
    required this.icon,
    required this.humidity,
    required this.windSpeed,
    required this.forecast,
  });

  factory Weather.fromJson(Map<String, dynamic> json) {
    return Weather(
      cityName: json['name'] ?? '',
      temperature: (json['main']['temp'] as num).toDouble(),
      description: json['weather'][0]['description'] ?? '',
      icon: json['weather'][0]['icon'] ?? '',
      humidity: json['main']['humidity'] ?? 0,
      windSpeed: (json['wind']['speed'] as num).toDouble(),
      forecast: [],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'name': cityName,
      'main': {
        'temp': temperature,
        'humidity': humidity,
      },
      'weather': [
        {
          'description': description,
          'icon': icon,
        }
      ],
      'wind': {
        'speed': windSpeed,
      },
    };
  }
}

class Forecast {
  final DateTime date;
  final double tempMax;
  final double tempMin;
  final String description;
  final String icon;

  Forecast({
    required this.date,
    required this.tempMax,
    required this.tempMin,
    required this.description,
    required this.icon,
  });

  factory Forecast.fromJson(Map<String, dynamic> json) {
    return Forecast(
      date: DateTime.fromMillisecondsSinceEpoch((json['dt'] as num).toInt() * 1000),
      tempMax: (json['temp']['max'] as num).toDouble(),
      tempMin: (json['temp']['min'] as num).toDouble(),
      description: json['weather'][0]['description'] ?? '',
      icon: json['weather'][0]['icon'] ?? '',
    );
  }
}
```

**为什么这样做**：`fromJson` 工厂构造函数将 API 返回的 JSON 映射为类型安全的 Dart 对象，避免在 UI 层直接操作 Map；`toJson` 方便本地缓存和调试；`??` 运算符提供默认值防止空指针异常。

### 3.6 编写 API 服务

创建 `lib/services/weather_service.dart`：

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/weather.dart';

class WeatherService {
  static const String _baseUrl = 'https://api.openweathermap.org/data/2.5';
  static const String _apiKey = 'YOUR_API_KEY';

  Future<Weather> getWeather(String city) async {
    final uri = Uri.parse(
      '$_baseUrl/weather?q=$city&appid=$_apiKey&units=metric&lang=zh_cn',
    );
    final response = await http.get(uri);

    if (response.statusCode == 200) {
      return Weather.fromJson(json.decode(response.body));
    } else {
      throw HttpException(
        '获取天气数据失败: ${response.statusCode}',
        uri: uri,
      );
    }
  }

  Future<List<Forecast>> getForecast(String city) async {
    final uri = Uri.parse(
      '$_baseUrl/forecast/daily?q=$city&appid=$_apiKey&units=metric&lang=zh_cn&cnt=7',
    );
    final response = await http.get(uri);

    if (response.statusCode == 200) {
      final data = json.decode(response.body);
      final list = data['list'] as List;
      return list.map((item) => Forecast.fromJson(item)).toList();
    } else {
      throw HttpException(
        '获取预报数据失败: ${response.statusCode}',
        uri: uri,
      );
    }
  }
}

class HttpException implements Exception {
  final String message;
  final Uri? uri;

  HttpException(this.message, {this.uri});

  @override
  String toString() => message;
}
```

> ⚠️ OpenWeatherMap API 需要注册获取 API Key，免费版有调用次数限制（60次/分钟）。注册地址：[openweathermap.org](https://openweathermap.org/api)。API 端点和参数可能随版本变化。

**为什么这样做**：将 API 调用封装在 Service 层，与 UI 和状态管理解耦；自定义 `HttpException` 提供更清晰的错误信息；`units=metric` 使用摄氏度，`lang=zh_cn` 返回中文描述。

### 3.7 编写状态管理

创建 `lib/providers/weather_provider.dart`：

```dart
import 'package:flutter/material.dart';
import '../models/weather.dart';
import '../services/weather_service.dart';

class WeatherProvider extends ChangeNotifier {
  final WeatherService _service = WeatherService();

  Weather? _weather;
  List<Forecast> _forecast = [];
  bool _loading = false;
  String? _error;

  Weather? get weather => _weather;
  List<Forecast> get forecast => _forecast;
  bool get loading => _loading;
  String? get error => _error;

  Future<void> fetchWeather(String city) async {
    _loading = true;
    _error = null;
    notifyListeners();

    try {
      _weather = await _service.getWeather(city);
      _forecast = await _service.getForecast(city);
    } catch (e) {
      _error = e.toString();
    } finally {
      _loading = false;
      notifyListeners();
    }
  }

  Future<void> refresh() async {
    if (_weather != null) {
      await fetchWeather(_weather!.cityName);
    }
  }
}
```

**为什么这样做**：`ChangeNotifier` 是 Provider 的核心模式，通过 `notifyListeners()` 通知 UI 更新；`finally` 确保 loading 状态一定会被重置，避免 UI 卡在加载状态；`refresh()` 方法基于当前城市刷新数据。

### 3.8 编写自定义组件

创建 `lib/widgets/weather_card.dart`：

```dart
import 'package:flutter/material.dart';
import '../models/weather.dart';

class WeatherCard extends StatelessWidget {
  final Weather weather;

  const WeatherCard({super.key, required this.weather});

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 4,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(16),
      ),
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          children: [
            Text(
              weather.cityName,
              style: const TextStyle(
                fontSize: 28,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 8),
            Text(
              '${weather.temperature.toStringAsFixed(1)}°C',
              style: const TextStyle(
                fontSize: 56,
                fontWeight: FontWeight.w300,
              ),
            ),
            const SizedBox(height: 4),
            Text(
              weather.description,
              style: const TextStyle(
                fontSize: 18,
                color: Colors.grey,
              ),
            ),
            const SizedBox(height: 16),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Icon(Icons.water_drop, size: 18, color: Colors.blue),
                const SizedBox(width: 4),
                Text('湿度: ${weather.humidity}%'),
                const SizedBox(width: 24),
                const Icon(Icons.air, size: 18, color: Colors.grey),
                const SizedBox(width: 4),
                Text('风速: ${weather.windSpeed} m/s'),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

创建 `lib/widgets/forecast_list.dart`：

```dart
import 'package:flutter/material.dart';
import '../models/weather.dart';

class ForecastList extends StatelessWidget {
  final List<Forecast> forecast;

  const ForecastList({super.key, required this.forecast});

  @override
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        const Padding(
          padding: EdgeInsets.symmetric(horizontal: 16, vertical: 8),
          child: Text(
            '未来预报',
            style: TextStyle(
              fontSize: 20,
              fontWeight: FontWeight.bold,
            ),
          ),
        ),
        SizedBox(
          height: 160,
          child: ListView.builder(
            scrollDirection: Axis.horizontal,
            padding: const EdgeInsets.symmetric(horizontal: 12),
            itemCount: forecast.length,
            itemBuilder: (context, index) {
              final item = forecast[index];
              final weekday = ['一', '二', '三', '四', '五', '六', '日'][item.date.weekday - 1];
              return Card(
                margin: const EdgeInsets.symmetric(horizontal: 4),
                child: Padding(
                  padding: const EdgeInsets.all(12),
                  child: Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      Text('周$weekday'),
                      const SizedBox(height: 4),
                      Text(
                        '${item.tempMax.toStringAsFixed(0)}°',
                        style: const TextStyle(fontWeight: FontWeight.bold),
                      ),
                      Text(
                        '${item.tempMin.toStringAsFixed(0)}°',
                        style: const TextStyle(color: Colors.grey),
                      ),
                      const SizedBox(height: 4),
                      Text(
                        item.description,
                        style: const TextStyle(fontSize: 12),
                      ),
                    ],
                  ),
                ),
              );
            },
          ),
        ),
      ],
    );
  }
}
```

**为什么这样做**：`WeatherCard` 和 `ForecastList` 作为独立的 `StatelessWidget`，职责单一、可复用；`ForecastList` 使用水平 `ListView` 展示多日预报，适合移动端横向滑动交互。

### 3.9 编写主页面

创建 `lib/screens/home_screen.dart`：

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../providers/weather_provider.dart';
import '../widgets/weather_card.dart';
import '../widgets/forecast_list.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final _cityController = TextEditingController();

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) {
      context.read<WeatherProvider>().fetchWeather('Beijing');
    });
  }

  @override
  void dispose() {
    _cityController.dispose();
    super.dispose();
  }

  void _search() {
    final city = _cityController.text.trim();
    if (city.isNotEmpty) {
      context.read<WeatherProvider>().fetchWeather(city);
      FocusScope.of(context).unfocus();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('天气'),
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh),
            onPressed: () => context.read<WeatherProvider>().refresh(),
          ),
        ],
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: TextField(
              controller: _cityController,
              decoration: InputDecoration(
                hintText: '输入城市名称（英文）',
                prefixIcon: const Icon(Icons.search),
                suffixIcon: IconButton(
                  icon: const Icon(Icons.arrow_forward),
                  onPressed: _search,
                ),
                border: OutlineInputBorder(
                  borderRadius: BorderRadius.circular(12),
                ),
              ),
              onSubmitted: (_) => _search(),
            ),
          ),
          Expanded(
            child: Consumer<WeatherProvider>(
              builder: (context, provider, _) {
                if (provider.loading) {
                  return const Center(child: CircularProgressIndicator());
                }

                if (provider.error != null) {
                  return Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        const Icon(Icons.error_outline, size: 48, color: Colors.red),
                        const SizedBox(height: 16),
                        Text(
                          provider.error!,
                          textAlign: TextAlign.center,
                          style: const TextStyle(color: Colors.red),
                        ),
                        const SizedBox(height: 16),
                        ElevatedButton(
                          onPressed: () => provider.refresh(),
                          child: const Text('重试'),
                        ),
                      ],
                    ),
                  );
                }

                if (provider.weather == null) {
                  return const Center(child: Text('暂无数据'));
                }

                return RefreshIndicator(
                  onRefresh: () => provider.refresh(),
                  child: ListView(
                    padding: const EdgeInsets.all(16),
                    children: [
                      WeatherCard(weather: provider.weather!),
                      const SizedBox(height: 16),
                      if (provider.forecast.isNotEmpty)
                        ForecastList(forecast: provider.forecast),
                    ],
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

**为什么这样做**：`initState` 中使用 `addPostFrameCallback` 延迟加载初始数据，避免在 `build` 过程中触发状态更新；`dispose` 中释放 `TextEditingController` 防止内存泄漏；`Consumer` 精确控制重建范围，只重建天气数据展示区域；`RefreshIndicator` 提供下拉刷新交互。

### 3.10 编写应用入口

替换 `lib/main.dart`：

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'providers/weather_provider.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => WeatherProvider(),
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: '天气App',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorSchemeSeed: Colors.blue,
        useMaterial3: true,
      ),
      home: const HomeScreen(),
    );
  }
}
```

**为什么这样做**：`ChangeNotifierProvider` 在 Widget 树顶层注入 `WeatherProvider`，所有子 Widget 可通过 `context` 访问；`useMaterial3: true` 启用 Material 3 设计规范；`debugShowCheckedModeBanner: false` 移除调试横幅。

---

## 四、工具使用详解

### 4.1 Widget 开发详解

#### StatelessWidget vs StatefulWidget

| 类型 | 特点 | 适用场景 |
|------|------|----------|
| StatelessWidget | 不可变，build 方法只执行一次 | 纯展示组件、无内部状态的 UI |
| StatefulWidget | 可变，通过 setState 触发重建 | 有交互的组件、需要管理内部状态 |

**选择原则**：如果组件需要响应用户操作或数据变化而更新 UI，使用 `StatefulWidget`；如果组件仅根据传入参数渲染，使用 `StatelessWidget`。

**StatelessWidget 示例**：

```dart
class GreetingCard extends StatelessWidget {
  final String title;

  const GreetingCard({super.key, required this.title});

  @override
  Widget build(BuildContext context) {
    return Card(child: Text(title));
  }
}
```

**StatefulWidget 示例**：

```dart
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Text('$_count');
  }
}
```

#### StatefulWidget 生命周期

```
创建 Widget
    ↓
initState()        ← 初始化：赋初值、添加监听器、发请求
    ↓
build()            ← 构建 UI
    ↓
setState() 触发    ← 状态变化时调用，重新执行 build()
    ↓
build()            ← 重建 UI
    ↓
dispose()          ← 销毁：移除监听器、释放资源
```

**生命周期方法详解**：

| 方法 | 调用时机 | 典型用途 |
|------|----------|----------|
| `initState` | 插入 Widget 树时调用一次 | 初始化变量、订阅事件、发起请求 |
| `build` | 每次需要渲染时调用 | 构建 Widget 树 |
| `dispose` | 从 Widget 树移除时调用 | 取消订阅、释放 Controller |

```dart
class _ExampleState extends State<Example> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    _controller.addListener(_onTextChange);
  }

  void _onTextChange() {
    setState(() {});
  }

  @override
  Widget build(BuildContext context) {
    return TextField(controller: _controller);
  }

  @override
  void dispose() {
    _controller.removeListener(_onTextChange);
    _controller.dispose();
    super.dispose();
  }
}
```

#### 常用 Widget

**Container**：通用容器，支持装饰、边距、填充等。

```dart
Container(
  padding: const EdgeInsets.all(16),
  margin: const EdgeInsets.symmetric(horizontal: 8),
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(12),
    boxShadow: [
      BoxShadow(color: Colors.black12, blurRadius: 4, offset: const Offset(0, 2)),
    ],
  ),
  child: const Text('内容'),
)
```

**Column**：垂直布局，子组件从上到下排列。

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: const [
    Text('第一行'),
    Text('第二行'),
    Text('第三行'),
  ],
)
```

**Row**：水平布局，子组件从左到右排列。

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  children: const [
    Icon(Icons.star),
    Icon(Icons.star),
    Icon(Icons.star),
  ],
)
```

**ListView**：可滚动列表，支持大量数据懒加载。

```dart
ListView.builder(
  itemCount: 100,
  itemBuilder: (context, index) {
    return ListTile(title: Text('Item $index'));
  },
)
```

**TextField**：文本输入框。

```dart
TextField(
  controller: _controller,
  decoration: const InputDecoration(
    labelText: '标签',
    hintText: '提示文字',
    border: OutlineInputBorder(),
  ),
  onChanged: (value) {},
  onSubmitted: (value) {},
)
```

### 4.2 Provider 状态管理详解

#### ChangeNotifier 模式

`ChangeNotifier` 是 Flutter 提供的简单观察者模式实现：

```dart
class CounterModel extends ChangeNotifier {
  int _count = 0;
  int get count => _count;

  void increment() {
    _count++;
    notifyListeners();
  }
}
```

**核心流程**：

1. 定义 Model 类继承 `ChangeNotifier`
2. 数据变化时调用 `notifyListeners()`
3. 通过 `ChangeNotifierProvider` 注入 Widget 树
4. UI 通过 `Consumer` 或 `context.watch` 监听变化并重建

#### Consumer 和 Selector

**Consumer**：监听整个 Provider，任何 `notifyListeners()` 都会触发重建。

```dart
Consumer<WeatherProvider>(
  builder: (context, provider, child) {
    return Text(provider.weather?.cityName ?? '');
  },
)
```

**Selector**：精确监听 Provider 中的特定字段，只有选中值变化时才重建，性能更优。

```dart
Selector<WeatherProvider, String?>(
  selector: (_, provider) => provider.weather?.cityName,
  builder: (context, cityName, _) {
    return Text(cityName ?? '');
  },
)
```

| 方式 | 重建触发条件 | 性能 | 适用场景 |
|------|-------------|------|----------|
| Consumer | Provider 任何 notifyListeners | 较低 | 简单场景、数据量少 |
| Selector | 选中的特定值变化 | 较高 | 大型 Provider、性能敏感区域 |

#### Provider.of vs context.read vs context.watch

| 方式 | 是否监听重建 | 适用场景 |
|------|-------------|----------|
| `Provider.of<T>(context, listen: false)` | 否 | 获取实例但不监听（等同于 read） |
| `Provider.of<T>(context)` | 是 | 监听并重建（等同于 watch） |
| `context.read<T>()` | 否 | 事件回调中调用方法（如 onPressed） |
| `context.watch<T>()` | 是 | build 方法中读取并监听数据 |

**关键区别**：`context.read` 不触发重建，适合在回调中调用方法；`context.watch` 触发重建，适合在 `build` 中读取数据。

```dart
@override
Widget build(BuildContext context) {
  final cityName = context.watch<WeatherProvider>().weather?.cityName;

  return ElevatedButton(
    onPressed: () {
      context.read<WeatherProvider>().fetchWeather('Shanghai');
    },
    child: Text(cityName ?? ''),
  );
}
```

> 在 `onPressed` 等回调中使用 `context.read`，在 `build` 方法中使用 `context.watch` 或 `Consumer`。

#### 多 Provider 组合

当应用有多个状态管理类时，使用 `MultiProvider`：

```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => WeatherProvider()),
        ChangeNotifierProvider(create: (_) => ThemeProvider()),
        ChangeNotifierProvider(create: (_) => SettingsProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

子 Widget 中访问：

```dart
final weather = context.watch<WeatherProvider>();
final theme = context.watch<ThemeProvider>();
```

**为什么这样做**：`MultiProvider` 避免深层嵌套，代码更清晰；每个 Provider 独立管理各自领域，职责分离。

### 4.3 HTTP 请求详解

#### http 包使用

**GET 请求**：

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<Map<String, dynamic>> fetchData(String url) async {
  final response = await http.get(
    Uri.parse(url),
    headers: {'Content-Type': 'application/json'},
  );

  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('请求失败: ${response.statusCode}');
  }
}
```

**POST 请求**：

```dart
Future<Map<String, dynamic>> postData(String url, Map<String, dynamic> data) async {
  final response = await http.post(
    Uri.parse(url),
    headers: {'Content-Type': 'application/json'},
    body: json.encode(data),
  );

  if (response.statusCode == 200 || response.statusCode == 201) {
    return json.decode(response.body);
  } else {
    throw Exception('请求失败: ${response.statusCode}');
  }
}
```

> ⚠️ http 包的 API 接口相对稳定，但服务器端点、请求参数和响应格式可能随时变化。

#### JSON 解析

**fromJson**：将 JSON Map 转为 Dart 对象。

```dart
factory Weather.fromJson(Map<String, dynamic> json) {
  return Weather(
    cityName: json['name'] ?? '',
    temperature: (json['main']['temp'] as num).toDouble(),
  );
}
```

**toJson**：将 Dart 对象转为 JSON Map。

```dart
Map<String, dynamic> toJson() {
  return {
    'name': cityName,
    'main': {'temp': temperature},
  };
}
```

**解析要点**：

- 使用 `as num` 再 `.toDouble()` 安全转换数值类型
- 使用 `??` 提供默认值处理可能为 null 的字段
- 嵌套 JSON 通过链式访问 `json['main']['temp']`

#### 错误处理

```dart
Future<Weather> fetchWeather(String city) async {
  try {
    final response = await http.get(Uri.parse('...'));

    if (response.statusCode == 200) {
      return Weather.fromJson(json.decode(response.body));
    } else if (response.statusCode == 404) {
      throw Exception('城市未找到');
    } else if (response.statusCode == 401) {
      throw Exception('API Key 无效');
    } else {
      throw Exception('服务器错误: ${response.statusCode}');
    }
  } on FormatException {
    throw Exception('数据格式错误');
  } on http.ClientException {
    throw Exception('网络连接失败');
  } catch (e) {
    throw Exception('未知错误: $e');
  }
}
```

#### 异步操作

**Future**：表示一个异步操作的结果。

```dart
Future<String> fetchCity() async {
  await Future.delayed(const Duration(seconds: 1));
  return 'Beijing';
}
```

**async/await**：简化异步代码书写，使异步逻辑看起来像同步代码。

```dart
Future<void> loadData() async {
  try {
    final city = await fetchCity();
    final weather = await fetchWeather(city);
    print(weather.temperature);
  } catch (e) {
    print('加载失败: $e');
  }
}
```

**并行请求**：

```dart
Future<void> loadAll() async {
  final results = await Future.wait([
    fetchWeather('Beijing'),
    fetchWeather('Shanghai'),
  ]);
}
```

### 4.4 调试方法

#### Flutter DevTools

Flutter DevTools 是官方调试工具套件，提供性能分析、Widget 检查、网络监控等功能。

```bash
# 启动 DevTools
flutter pub global activate devtools
flutter pub global run devtools

# 或在 flutter run 时按 v 打开 DevTools
```

DevTools 主要功能：

| 功能 | 说明 | 文档 |
|------|------|------|
| Widget Inspector | 查看 Widget 树、属性 | [官方文档](https://docs.flutter.dev/tools/devtools/inspector) |
| Performance | 分析帧率、渲染性能 | [官方文档](https://docs.flutter.dev/tools/devtools/performance) |
| Network | 监控网络请求 | [官方文档](https://docs.flutter.dev/tools/devtools/network) |
| Memory | 分析内存使用 | [官方文档](https://docs.flutter.dev/tools/devtools/memory) |
| CPU Profiler | 分析 CPU 使用 | [官方文档](https://docs.flutter.dev/tools/devtools/cpu-profiler) |

#### 热重载 vs 热重启

| 操作 | 快捷键 | 作用 | 保留状态 |
|------|--------|------|----------|
| 热重载 | `r` | 注入更新后的源代码到 Dart VM | ✅ 保留 |
| 热重启 | `R` | 重启应用，重新执行 main() | ❌ 重置 |

**热重载限制**：修改 `main()` 函数、全局变量初始化、枚举定义等需要热重启才能生效。

#### 日志输出

```dart
import 'dart:developer' as developer;

void debugLog(String message) {
  developer.log(message, name: 'WeatherApp');
}
```

```bash
# 查看设备日志
flutter logs

# 过滤日志（PowerShell）
flutter logs | Select-String "WeatherApp"
```

---

## 五、运行与验证

### 5.1 运行项目

```bash
# 检查可用设备
flutter devices

# 运行到指定设备
flutter run -d <device_id>

# 运行到 Android
flutter run -d android

# 运行到 iOS（仅 macOS）
flutter run -d ios

# 运行到 Chrome
flutter run -d chrome
```

### 5.2 验证步骤

1. **启动验证**：应用启动后应显示北京天气数据
2. **搜索验证**：输入城市名（如 Shanghai），点击搜索，应显示对应天气
3. **刷新验证**：点击右上角刷新按钮或下拉页面，数据应重新加载
4. **错误验证**：输入不存在的城市名，应显示错误提示和重试按钮
5. **加载验证**：搜索时显示加载指示器，数据返回后消失

### 5.3 构建发布包

```bash
# Android APK
flutter build apk --release

# Android App Bundle（推荐上传 Google Play）
flutter build appbundle --release

# iOS（仅 macOS）
flutter build ios --release

# Web
flutter build web --release
```

> ⚠️ 构建发布包前需配置签名。Android 需要生成签名密钥（keytool），iOS 需要 Apple Developer 账号和证书。

---

## 六、常见问题

### Q1: flutter pub get 失败？

```bash
# 清理缓存重试
flutter pub cache repair
flutter pub get

# 切换国内镜像（中国用户）
# PowerShell 临时设置
$env:PUB_HOSTED_URL="https://pub.flutter-io.cn"
$env:FLUTTER_STORAGE_BASE_URL="https://storage.flutter-io.cn"
flutter pub get
```

> ⚠️ 国内镜像地址可能变化，参考 [Flutter 中国镜像](https://flutter.cn/community/china)。

### Q2: 热重载不生效？

```bash
# 尝试热重启（按 R）
# 如果仍不生效，完全重启
flutter run
```

热重载不生效的常见原因：修改了 `main()` 函数、全局变量、泛型类型等，这些修改需要热重启。

### Q3: Android 编译错误？

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

### Q4: iOS 打包失败？

```bash
cd ios
pod repo update
pod install
cd ..
flutter build ios
```

> iOS 打包必须在 macOS 上进行，且需要安装 Xcode 和 CocoaPods。

### Q5: API Key 无效或请求被拒绝？

- 确认 API Key 已激活（OpenWeatherMap 新 Key 激活可能需要等待 2 小时）⚠️
- 检查免费版调用限制（60次/分钟）
- 确认城市名使用英文（如 Beijing 而非 北京）

### Q6: Provider 状态不更新？

- 确认调用了 `notifyListeners()`
- 确认使用 `context.watch` 或 `Consumer` 监听，而非 `context.read`
- 确认 Provider 在 Widget 树上层注入

### Q7: 依赖冲突？

```bash
flutter clean
rm pubspec.lock
flutter pub get
```

> ⚠️ `rm` 在 Windows PowerShell 中为 `Remove-Item pubspec.lock`。

---

## 七、学习要点总结

| 技术点 | 本案例中的使用 | 掌握程度要求 |
|--------|---------------|-------------|
| Flutter 项目结构 | models/services/providers/screens/widgets 分层 | 必须掌握 |
| StatelessWidget | WeatherCard、ForecastList 等纯展示组件 | 必须掌握 |
| StatefulWidget | HomeScreen 等有交互的页面 | 必须掌握 |
| StatefulWidget 生命周期 | initState 初始化、dispose 释放资源 | 必须掌握 |
| 常用 Widget | Container、Column、Row、ListView、TextField | 必须掌握 |
| Provider 状态管理 | ChangeNotifier + Consumer + context.read/watch | 必须掌握 |
| Consumer vs Selector | Consumer 监听整体、Selector 精确监听 | 推荐掌握 |
| 多 Provider 组合 | MultiProvider 管理多个状态 | 推荐掌握 |
| HTTP 网络请求 | http 包 GET 请求、JSON 解析 | 必须掌握 |
| 异步编程 | Future、async/await、try-catch | 必须掌握 |
| 错误处理 | HTTP 状态码判断、异常捕获、用户提示 | 必须掌握 |
| Flutter DevTools | 性能分析、Widget 检查 | 推荐掌握 |
| 热重载/热重启 | 开发效率提升 | 必须掌握 |

### 学习路径建议

```
Dart 语法基础 → Widget 体系 → 布局系统 → 状态管理（Provider）→ 网络请求 → 本案例实战
```

### 扩展方向

- 接入定位服务自动获取当前城市
- 添加城市收藏功能（本地存储）
- 实现主题切换（深色/浅色模式）
- 添加天气预警通知
- 接入多数据源（和风天气、心知天气等）⚠️ API 可能变化

---

[返回目录](../README.md) | [下一篇 →](02-React Native待办App.md)
