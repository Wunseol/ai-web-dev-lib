# Kotlin Multiplatform

> **Kotlin Multiplatform**：Kotlin跨平台共享逻辑层，2025稳定版发布，Android/iOS共享业务逻辑标准方案

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html)

---

## 一、Kotlin Multiplatform是什么

### 1.1 定义
Kotlin Multiplatform（KMP）是JetBrains推出的跨平台技术方案，允许使用Kotlin语言编写共享的业务逻辑代码，编译到Android、iOS、Web、桌面等多个平台。2024年KMP正式发布稳定版，成为Android/iOS共享逻辑层的行业标准方案。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 共享逻辑层 | 网络请求、数据存储、业务规则等逻辑一次编写多端复用 |
| expect/actual机制 | 声明平台无关接口，各平台提供具体实现 |
| 原生UI | 各平台保留原生UI，体验无妥协 |
| Gradle多平台 | 统一构建系统管理多平台依赖与编译 |
| 互操作性 | 与Swift/Objective-C/Java无缝互调 |
| Compose Multiplatform | 可选共享UI层，基于Jetpack Compose |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| Android+iOS双端开发 | 共享网络层、数据层、业务逻辑 |
| SDK/库开发 | 跨平台SDK一次发布多端可用 |
| 渐进式迁移 | 从Android端逐步扩展到iOS，无需重写 |
| 企业级应用 | 共享核心业务规则，确保多端一致性 |
| Compose多平台 | 需要共享UI的中小型应用 |

---

## 二、核心概念

### 2.1 expect/actual机制
KMP通过`expect`声明平台无关的接口，各平台通过`actual`提供具体实现：

```kotlin
expect class PlatformDateFormatter() {
    fun formatDate(timestamp: Long): String
}
```

```kotlin
actual class PlatformDateFormatter actual constructor() {
    actual fun formatDate(timestamp: Long): String {
        val sdf = java.text.SimpleDateFormat("yyyy-MM-dd", java.util.Locale.getDefault())
        return sdf.format(java.util.Date(timestamp))
    }
}
```

```kotlin
actual class PlatformDateFormatter actual constructor() {
    actual fun formatDate(timestamp: Long): String {
        val formatter = NSDateFormatter()
        formatter.dateFormat = "yyyy-MM-dd"
        return formatter.stringFromDate(NSDate(dateWithTimeIntervalSince1970 = timestamp / 1000.0))
    }
}
```

### 2.2 项目结构
```
shared/
├── build.gradle.kts
├── src/
│   ├── commonMain/kotlin/       # 共享代码
│   ├── commonTest/kotlin/       # 共享测试
│   ├── androidMain/kotlin/      # Android实现
│   ├── androidTest/kotlin/
│   ├── iosMain/kotlin/          # iOS实现
│   └── iosTest/kotlin/
androidApp/                      # Android应用
iosApp/                          # iOS应用（Xcode工程）
```

### 2.3 共享模块配置
```kotlin
kotlin {
    androidTarget()
    iosX64()
    iosArm64()
    iosSimulatorArm64()

    sourceSets {
        commonMain.dependencies {
            implementation("io.ktor:ktor-client-core:3.0.0")
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
            implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.0")
        }
        androidMain.dependencies {
            implementation("io.ktor:ktor-client-okhttp:3.0.0")
        }
        iosMain.dependencies {
            implementation("io.ktor:ktor-client-darwin:3.0.0")
        }
    }
}
```

### 2.4 Compose Multiplatform
Compose Multiplatform基于Jetpack Compose，支持Android、iOS、桌面、Web四端共享UI：

```kotlin
@Composable
fun GreetingScreen(name: String) {
    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Hello, $name!", style = MaterialTheme.typography.headlineMedium)
        Button(onClick = { }) {
            Text("点击我")
        }
    }
}
```

---

## 三、技术对比

| 特性 | KMP | Flutter | React Native |
|------|-----|---------|--------------|
| 语言 | Kotlin | Dart | TypeScript/JavaScript |
| 共享范围 | 逻辑层（可选UI） | 逻辑+UI | 逻辑+UI |
| UI方案 | 原生UI/Compose | 自绘引擎 | 原生组件 |
| 性能 | 原生级别 | 接近原生 | 接近原生 |
| iOS集成 | 框架直接嵌入 | 需要引擎嵌入 | 需要桥接层 |
| 生态成熟度 | 高（Kotlin/JetBrains） | 高（Google） | 高（Meta） |
| 学习曲线 | 低（Android开发者） | 中 | 低（前端开发者） |

---

## 四、快速上手

### 4.1 安装
```bash
curl -s https://get.sdkman.io | bash
sdk install kotlin
```

### 4.2 创建项目
```bash
kotlin multiplatform-create \
    --name MyApp \
    --template multiplatform-app \
    --shared-module shared
```

或使用Android Studio的KMP项目模板。

### 4.3 共享网络层
```kotlin
class ApiClient(private val httpClient: HttpClient) {
    suspend fun fetchUsers(): List<User> {
        return httpClient.get("https://api.example.com/users").body()
    }
}

val sharedModule = module {
    single { HttpClient(get()) { install(ContentNegotiation) { json() } } }
    single { ApiClient(get()) }
}
```

### 4.4 iOS集成
在Xcode中直接引用KMP编译生成的`.xcframework`：

```swift
import shared

class UserRepository {
    let apiClient = ApiClient(httpClient: HttpClient())

    func loadUsers() async throws -> [User] {
        return try await apiClient.fetchUsers()
    }
}
```

---

## 五、最佳实践

1. **逻辑层共享优先**：优先共享网络层、数据层、业务规则，UI层保持原生或使用Compose
2. **合理使用expect/actual**：仅对平台差异部分使用expect/actual，核心逻辑放在commonMain
3. **依赖注入**：使用Koin Multiplatform管理跨平台依赖，统一Android和iOS的DI配置
4. **网络层统一**：使用Ktor作为跨平台HTTP客户端，统一网络请求逻辑
5. **序列化**：使用kotlinx-serialization替代Gson/Moshi，确保多平台兼容
6. **渐进式采用**：从共享工具类开始，逐步扩展到网络层、数据层，降低迁移风险

---

## 六、学习资源

- [Kotlin Multiplatform官方文档](https://kotlinlang.org/docs/multiplatform.html)
- [Compose Multiplatform文档](https://www.jetbrains.com/lp/compose-multiplatform/)
- [KMP示例项目](https://github.com/terrakok/kmm-awesome)
- [Ktor框架文档](https://ktor.io/)
- [Koin Multiplatform](https://insert-koin.io/docs/reference/koin-mp/)

---

[← 上一篇](05-Expo开发平台.md) | [返回目录](../README.md)
