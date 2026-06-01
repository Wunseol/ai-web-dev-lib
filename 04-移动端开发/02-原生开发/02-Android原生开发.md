# Android原生开发

> **Android原生开发**：Kotlin与Jetpack Compose开发

> **文档版本**：v2.0
> **更新时间**：2026-04-29
> **官方文档**：[Android开发者](https://developer.android.com/) | [Kotlin官网](https://kotlinlang.org/) | [Jetpack Compose](https://developer.android.com/jetpack/compose)

Android原生开发使用Kotlin语言和Jetpack Compose开发Android平台应用。

---

## 一、是什么

Android开发是为Android设备开发应用程序的过程，使用Kotlin作为主要开发语言。

### 应用场景

| 场景 | 说明 |
|------|------|
| 手机应用 | Android应用 |
| 平板应用 | Android平板 |
| 智能手表 | Wear OS |
| 智能电视 | Android TV |
| 车载系统 | Android Auto |

### 版本信息 ⚠️

| 组件 | 版本 | 说明 |
|------|------|------|
| Kotlin | 2.3.20 | 2026-03-16发布，K2编译器默认启用 |
| Jetpack Compose | 1.11 | 现代UI工具包 |
| Android Studio | Meerkat | 官方IDE |
| Gradle | 8.9+ | 构建工具 |

---

## 二、开发环境搭建

### 2.1 Android Studio安装

#### 下载地址

[Android Studio官网下载](https://developer.android.com/studio)

#### 安装步骤

1. **下载安装包**
   - 访问官网下载对应操作系统的安装包
   - Windows: `.exe` 安装程序
   - macOS: `.dmg` 磁盘镜像
   - Linux: `.tar.gz` 压缩包

2. **运行安装程序**
   ```
   Windows: 双击安装程序，按向导完成安装
   macOS: 打开dmg文件，拖拽到Applications文件夹
   Linux: 解压后运行 ./bin/studio.sh
   ```

3. **初始配置**
   - 首次启动选择"Standard"安装类型
   - 下载SDK和模拟器镜像
   - 配置代理（国内用户推荐）

#### 国内镜像配置

在 `gradle.properties` 中添加：

```properties
systemProp.http.proxyHost=mirrors.opencas.cn
systemProp.http.proxyPort=80
systemProp.https.proxyHost=mirrors.opencas.cn
systemProp.https.proxyPort=80
```

### 2.2 Android Studio配置

#### SDK管理

```
File → Settings → Appearance & Behavior → System Settings → Android SDK
```

推荐安装的SDK版本：
- Android 15 (API 35) - 最新稳定版
- Android 14 (API 34) - 主流版本
- Build Tools
- Platform Tools
- Android Emulator

#### 项目结构

```
MyApplication/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/          # Kotlin/Java源码
│   │   │   ├── res/           # 资源文件
│   │   │   └── AndroidManifest.xml
│   │   ├── test/              # 单元测试
│   │   └── androidTest/       # UI测试
│   └── build.gradle.kts       # 模块配置
├── gradle/
│   └── libs.versions.toml     # 版本目录
├── build.gradle.kts           # 项目配置
└── settings.gradle.kts        # 项目设置
```

### 2.3 创建第一个项目

1. **新建项目**
   ```
   File → New → New Project → Empty Activity
   ```

2. **配置项目**
   - Name: MyApplication
   - Package name: com.example.myapplication
   - Language: Kotlin
   - Build configuration: Kotlin DSL (build.gradle.kts)

3. **项目配置文件**

`build.gradle.kts` (Project):
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
}
```

`build.gradle.kts` (Module):
```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
}

android {
    namespace = "com.example.myapplication"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.myapplication"
        minSdk = 24
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures {
        compose = true
    }

    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.15"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.androidx.material3)
}
```

---

## 三、Kotlin语言基础

### 3.1 变量与数据类型

#### 变量声明

```kotlin
// 不可变变量 (val - value)
val name: String = "Kotlin"
val age: Int = 10

// 可变变量 (var - variable)
var count: Int = 0
count = 1

// 类型推断
val message = "Hello"  // 自动推断为String
val pi = 3.14          // 自动推断为Double

// 延迟初始化
lateinit var userName: String
val result by lazy {
    // 首次访问时初始化
    computeResult()
}
```

#### 基本数据类型

```kotlin
// 数值类型
val byte: Byte = 127
val short: Short = 32767
val int: Int = 2147483647
val long: Long = 9223372036854775807L
val float: Float = 3.14f
val double: Double = 3.14159265359

// 字符与布尔
val char: Char = 'A'
val boolean: Boolean = true

// 字符串
val text: String = "Hello Kotlin"
val multiLine: String = """
    多行字符串
    第二行
""".trimIndent()

// 字符串模板
val name = "World"
val greeting = "Hello, $name!"
val expression = "2 + 2 = ${2 + 2}"
```

#### 空安全 ⚠️

```kotlin
// 可空类型
var nullableName: String? = "Kotlin"
nullableName = null

// 非空断言 (可能抛出NPE)
val length = nullableName!!.length

// 安全调用
val safeLength = nullableName?.length

// Elvis操作符 (空值默认)
val nameLength = nullableName?.length ?: 0

// 安全转换
val number: Int? = value as? Int
```

### 3.2 函数

#### 函数定义

```kotlin
// 基本函数
fun add(a: Int, b: Int): Int {
    return a + b
}

// 表达式函数体
fun add(a: Int, b: Int) = a + b

// 默认参数
fun greet(name: String = "World"): String {
    return "Hello, $name!"
}

// 命名参数
greet(name = "Kotlin")

// 可变参数
fun sum(vararg numbers: Int): Int {
    return numbers.sum()
}
sum(1, 2, 3, 4, 5)
```

#### 高阶函数与Lambda

```kotlin
// Lambda表达式
val square: (Int) -> Int = { x -> x * x }
val result = square(5)

// 高阶函数
fun operate(a: Int, b: Int, operation: (Int, Int) -> Int): Int {
    return operation(a, b)
}

val sum = operate(3, 4) { x, y -> x + y }
val product = operate(3, 4) { x, y -> x * y }

// 常用集合高阶函数
val numbers = listOf(1, 2, 3, 4, 5)

val doubled = numbers.map { it * 2 }
val evens = numbers.filter { it % 2 == 0 }
val sum = numbers.reduce { acc, n -> acc + n }
val grouped = numbers.groupBy { if (it % 2 == 0) "even" else "odd" }

// let, run, with, apply, also
val person = Person().apply {
    name = "Kotlin"
    age = 10
}

person?.let {
    println(it.name)
}
```

### 3.3 类与对象

#### 类定义

```kotlin
// 基本类
class Person {
    var name: String = ""
    var age: Int = 0
    
    fun greet() {
        println("Hello, I'm $name")
    }
}

// 主构造函数
class User(val name: String, val age: Int) {
    init {
        require(age >= 0) { "Age must be non-negative" }
    }
}

// 次构造函数
class Student(val name: String) {
    var age: Int = 0
    
    constructor(name: String, age: Int) : this(name) {
        this.age = age
    }
}
```

#### 数据类

```kotlin
// 数据类自动生成equals, hashCode, toString, copy
data class User(
    val id: Int,
    val name: String,
    val email: String
)

val user = User(1, "Kotlin", "kotlin@example.com")
val copy = user.copy(name = "Java")
```

#### 密封类

```kotlin
// 密封类限制继承层级
sealed class Result {
    data class Success(val data: String) : Result()
    data class Error(val message: String) : Result()
    object Loading : Result()
}

fun handleResult(result: Result) = when (result) {
    is Result.Success -> println("Data: ${result.data}")
    is Result.Error -> println("Error: ${result.message}")
    Result.Loading -> println("Loading...")
}
```

#### 枚举类

```kotlin
enum class Direction {
    NORTH, SOUTH, EAST, WEST
}

enum class Status(val code: Int) {
    SUCCESS(200),
    ERROR(500),
    LOADING(0)
}
```

#### 对象与伴生对象

```kotlin
// 单例对象
object Database {
    fun connect() { }
}

// 伴生对象 (类似静态成员)
class Factory {
    companion object {
        fun create(): Factory = Factory()
    }
}

val instance = Factory.create()
```

### 3.4 协程 ⚠️

> Kotlin协程是轻量级线程，用于异步编程。

#### 基本使用

```kotlin
import kotlinx.coroutines.*

// 启动协程
fun main() = runBlocking {
    launch {
        delay(1000)
        println("World!")
    }
    println("Hello")
}

// 协程构建器
suspend fun fetchData(): String {
    return withContext(Dispatchers.IO) {
        // 网络请求等IO操作
        delay(1000)
        "Data"
    }
}

// async 并发
suspend fun fetchAll() = coroutineScope {
    val deferred1 = async { fetchUser() }
    val deferred2 = async { fetchPosts() }
    
    val user = deferred1.await()
    val posts = deferred2.await()
    
    Pair(user, posts)
}
```

#### 协程作用域

```kotlin
// ViewModel中使用
class MyViewModel : ViewModel() {
    fun loadData() {
        viewModelScope.launch {
            val data = repository.fetchData()
            _uiState.value = data
        }
    }
}

// Activity/Fragment中使用
class MainActivity : AppCompatActivity() {
    private val scope = MainScope()
    
    override fun onDestroy() {
        super.onDestroy()
        scope.cancel()
    }
}
```

#### Flow

```kotlin
// 冷流
fun getNumbers(): Flow<Int> = flow {
    for (i in 1..10) {
        delay(100)
        emit(i)
    }
}

// 收集Flow
lifecycleScope.launch {
    getNumbers().collect { number ->
        println(number)
    }
}

// StateFlow (热流)
private val _state = MutableStateFlow(0)
val state: StateFlow<Int> = _state.asStateFlow()

// SharedFlow
private val _events = MutableSharedFlow<String>()
val events: SharedFlow<String> = _events.asSharedFlow()
```

---

## 四、Jetpack Compose

### 4.1 Composable函数

#### 基本概念

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.Preview

// Composable函数
@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name!")
}

// 预览
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    MyApplicationTheme {
        Greeting("Android")
    }
}
```

#### 组合与重组

```kotlin
@Composable
fun UserProfile(user: User) {
    Column {
        Text(text = user.name)
        Text(text = user.email)
    }
}

// 重组：当user发生变化时，Composable会重新执行
```

### 4.2 布局

#### Column (垂直布局)

```kotlin
@Composable
fun VerticalLayout() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Item 1")
        Text("Item 2")
        Text("Item 3")
    }
}
```

#### Row (水平布局)

```kotlin
@Composable
fun HorizontalLayout() {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text("Left")
        Text("Right")
    }
}
```

#### Box (叠加布局)

```kotlin
@Composable
fun BoxLayout() {
    Box(
        modifier = Modifier
            .size(200.dp)
            .background(Color.Blue)
    ) {
        Text(
            text = "Center",
            modifier = Modifier.align(Alignment.Center)
        )
    }
}
```

#### LazyColumn (列表)

```kotlin
@Comotlin
fun UserList(users: List<User>) {
    LazyColumn(
        verticalArrangement = Arrangement.spacedBy(8.dp),
        contentPadding = PaddingValues(16.dp)
    ) {
        items(users, key = { it.id }) { user ->
            UserItem(user)
        }
    }
}

@Composable
fun UserItem(user: User) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
    ) {
        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Icon(Icons.Default.Person, contentDescription = null)
            Spacer(modifier = Modifier.width(8.dp))
            Column {
                Text(text = user.name, style = MaterialTheme.typography.titleMedium)
                Text(text = user.email, style = MaterialTheme.typography.bodyMedium)
            }
        }
    }
}
```

#### Scaffold (脚手架)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MainScreen() {
    var selectedItem by remember { mutableStateOf(0) }
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("My App") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        bottomBar = {
            NavigationBar {
                items.forEachIndexed { index, item ->
                    NavigationBarItem(
                        icon = { Icon(item.icon, contentDescription = item.label) },
                        label = { Text(item.label) },
                        selected = selectedItem == index,
                        onClick = { selectedItem = index }
                    )
                }
            }
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { }) {
                Icon(Icons.Default.Add, contentDescription = "Add")
            }
        }
    ) { padding ->
        ContentScreen(modifier = Modifier.padding(padding))
    }
}
```

### 4.3 状态管理

#### remember 和 mutableStateOf

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text("Count: $count", style = MaterialTheme.typography.headlineMedium)
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { count-- }) {
                Text("-")
            }
            Button(onClick = { count++ }) {
                Text("+")
            }
        }
    }
}
```

#### rememberSaveable

```kotlin
// 配置更改时保持状态
@Composable
fun PersistentCounter() {
    var count by rememberSaveable { mutableStateOf(0) }
    // ...
}
```

#### ViewModel集成

```kotlin
// ViewModel
class CounterViewModel : ViewModel() {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()
    
    fun increment() { _count.value++ }
    fun decrement() { _count.value-- }
}

// Composable
@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    val count by viewModel.count.collectAsState()
    
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text("Count: $count")
        Row {
            Button(onClick = { viewModel.decrement() }) { Text("-") }
            Button(onClick = { viewModel.increment() }) { Text("+") }
        }
    }
}
```

### 4.4 导航 ⚠️

#### 依赖配置

```kotlin
// build.gradle.kts
implementation("androidx.navigation:navigation-compose:2.8.9")
```

#### 导航实现

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Detail : Screen("detail/{itemId}") {
        fun createRoute(itemId: Int) = "detail/$itemId"
    }
    object Settings : Screen("settings")
}

@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(navController = navController, startDestination = Screen.Home.route) {
        composable(Screen.Home.route) {
            HomeScreen(
                onNavigateToDetail = { id ->
                    navController.navigate(Screen.Detail.createRoute(id))
                },
                onNavigateToSettings = {
                    navController.navigate(Screen.Settings.route)
                }
            )
        }
        
        composable(
            route = Screen.Detail.route,
            arguments = listOf(navArgument("itemId") { type = NavType.IntType })
        ) { backStackEntry ->
            val itemId = backStackEntry.arguments?.getInt("itemId") ?: 0
            DetailScreen(
                itemId = itemId,
                onBack = { navController.popBackStack() }
            )
        }
        
        composable(Screen.Settings.route) {
            SettingsScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

### 4.5 副作用

```kotlin
@Composable
fun DataScreen(viewModel: DataViewModel) {
    val data by viewModel.data.collectAsState()
    
    // LaunchedEffect: 首次组合时执行
    LaunchedEffect(Unit) {
        viewModel.loadData()
    }
    
    // DisposableEffect: 需要清理资源时
    DisposableEffect(Unit) {
        val listener = MyListener()
        listener.register()
        onDispose {
            listener.unregister()
        }
    }
    
    // sideEffect: 每次重组后执行
    SideEffect {
        // 更新非Compose状态
    }
}
```

---

## 五、传统UI开发

### 5.1 Activity

#### Activity生命周期

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
    
    override fun onStart() {
        super.onStart()
    }
    
    override fun onResume() {
        super.onResume()
    }
    
    override fun onPause() {
        super.onPause()
    }
    
    override fun onStop() {
        super.onStop()
    }
    
    override fun onDestroy() {
        super.onDestroy()
    }
}
```

#### Activity跳转

```kotlin
// 显式Intent
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("itemId", 123)
}
startActivity(intent)

// 获取参数
val itemId = intent.getIntExtra("itemId", 0)

// 带返回值
val intent = Intent(this, SelectActivity::class.java)
startActivityForResult(intent, REQUEST_CODE)

override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == REQUEST_CODE && resultCode == RESULT_OK) {
        val result = data?.getStringExtra("result")
    }
}
```

### 5.2 Fragment

#### Fragment定义

```kotlin
class HomeFragment : Fragment() {
    private var _binding: FragmentHomeBinding? = null
    private val binding get() = _binding!!
    
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentHomeBinding.inflate(inflater, container, false)
        return binding.root
    }
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        binding.textView.text = "Hello Fragment"
    }
    
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

#### Fragment导航

```kotlin
// 使用Navigation组件
// navigation.xml
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    app:startDestination="@id/homeFragment">
    
    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.HomeFragment"
        android:label="Home">
        <action
            android:id="@+id/action_home_to_detail"
            app:destination="@id/detailFragment" />
    </fragment>
    
    <fragment
        android:id="@+id/detailFragment"
        android:name="com.example.DetailFragment"
        android:label="Detail">
        <argument
            android:name="itemId"
            app:argType="integer" />
    </fragment>
</navigation>

// 代码导航
findNavController().navigate(R.id.action_home_to_detail, bundleOf("itemId" to 123))
```

### 5.3 RecyclerView

#### Adapter实现

```kotlin
class UserAdapter(
    private val onItemClick: (User) -> Unit
) : RecyclerView.Adapter<UserAdapter.UserViewHolder>() {
    
    private var items = emptyList<User>()
    
    class UserViewHolder(private val binding: ItemUserBinding) : 
        RecyclerView.ViewHolder(binding.root) {
        
        fun bind(user: User, onItemClick: (User) -> Unit) {
            binding.tvName.text = user.name
            binding.tvEmail.text = user.email
            binding.root.setOnClickListener { onItemClick(user) }
        }
    }
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): UserViewHolder {
        val binding = ItemUserBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return UserViewHolder(binding)
    }
    
    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        holder.bind(items[position], onItemClick)
    }
    
    override fun getItemCount() = items.size
    
    fun submitList(newItems: List<User>) {
        val diffResult = DiffUtil.calculateDiff(
            UserDiffCallback(items, newItems)
        )
        items = newItems
        diffResult.dispatchUpdatesTo(this)
    }
}
```

#### 使用RecyclerView

```kotlin
class UserListFragment : Fragment() {
    private lateinit var adapter: UserAdapter
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        adapter = UserAdapter { user ->
            // 处理点击
        }
        
        binding.recyclerView.apply {
            layoutManager = LinearLayoutManager(requireContext())
            adapter = this@UserListFragment.adapter
            addItemDecoration(
                DividerItemDecoration(requireContext(), DividerItemDecoration.VERTICAL)
            )
        }
    }
}
```

---

## 六、数据持久化

### 6.1 Room数据库 ⚠️

#### 依赖配置

```kotlin
// build.gradle.kts
val room_version = "2.6.1"

implementation("androidx.room:room-runtime:$room_version")
implementation("androidx.room:room-ktx:$room_version")
ksp("androidx.room:room-compiler:$room_version")
```

#### Entity定义

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    
    @ColumnInfo(name = "name")
    val name: String,
    
    @ColumnInfo(name = "email")
    val email: String,
    
    @ColumnInfo(name = "created_at")
    val createdAt: Long = System.currentTimeMillis()
)
```

#### DAO定义

```kotlin
@Dao
interface UserDao {
    @Query("SELECT * FROM users ORDER BY created_at DESC")
    fun getAll(): Flow<List<User>>
    
    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: Int): User?
    
    @Query("SELECT * FROM users WHERE name LIKE '%' || :query || '%'")
    suspend fun search(query: String): List<User>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(user: User): Long
    
    @Update
    suspend fun update(user: User)
    
    @Delete
    suspend fun delete(user: User)
    
    @Query("DELETE FROM users")
    suspend fun deleteAll()
}
```

#### Database定义

```kotlin
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

#### 使用示例

```kotlin
class UserRepository @Inject constructor(
    private val userDao: UserDao
) {
    fun getAllUsers(): Flow<List<User>> = userDao.getAll()
    
    suspend fun addUser(user: User): Long = userDao.insert(user)
    
    suspend fun updateUser(user: User) = userDao.update(user)
    
    suspend fun deleteUser(user: User) = userDao.delete(user)
}

// ViewModel中使用
class UserViewModel(private val repository: UserRepository) : ViewModel() {
    val users = repository.getAllUsers().stateIn(
        viewModelScope,
        SharingStarted.WhileSubscribed(5000),
        emptyList()
    )
    
    fun addUser(name: String, email: String) {
        viewModelScope.launch {
            repository.addUser(User(name = name, email = email))
        }
    }
}
```

### 6.2 DataStore ⚠️

#### Preferences DataStore

```kotlin
// 依赖
implementation("androidx.datastore:datastore-preferences:1.1.3")

// 创建DataStore
private val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

// 使用
class SettingsManager(private val context: Context) {
    private object PreferencesKeys {
        val DARK_MODE = booleanPreferencesKey("dark_mode")
        val FONT_SIZE = intPreferencesKey("font_size")
    }
    
    val settings: Flow<Settings> = context.dataStore.data.map { preferences ->
        Settings(
            darkMode = preferences[PreferencesKeys.DARK_MODE] ?: false,
            fontSize = preferences[PreferencesKeys.FONT_SIZE] ?: 14
        )
    }
    
    suspend fun setDarkMode(enabled: Boolean) {
        context.dataStore.edit { preferences ->
            preferences[PreferencesKeys.DARK_MODE] = enabled
        }
    }
    
    suspend fun setFontSize(size: Int) {
        context.dataStore.edit { preferences ->
            preferences[PreferencesKeys.FONT_SIZE] = size
        }
    }
}
```

#### Proto DataStore

```kotlin
// 依赖
implementation("androidx.datastore:datastore:1.1.3")

// Proto定义 (settings.proto)
syntax = "proto3";
option java_package = "com.example.datastore";

message Settings {
  bool dark_mode = 1;
  int32 font_size = 2;
}

// Serializer
object SettingsSerializer : Serializer<Settings> {
    override val defaultValue: Settings = Settings.getDefaultInstance()
    
    override suspend fun readFrom(input: InputStream): Settings {
        return Settings.parseFrom(input)
    }
    
    override suspend fun writeTo(t: Settings, output: OutputStream) {
        t.writeTo(output)
    }
}

// 使用
private val Context.settingsDataStore: DataStore<Settings> by dataStore(
    fileName = "settings.pb",
    serializer = SettingsSerializer
)
```

---

## 七、网络请求

### 7.1 Retrofit ⚠️

#### 依赖配置

```kotlin
// build.gradle.kts
val retrofit_version = "2.11.0"

implementation("com.squareup.retrofit2:retrofit:$retrofit_version")
implementation("com.squareup.retrofit2:converter-gson:$retrofit_version")
implementation("com.squareup.okhttp3:okhttp:4.12.0")
implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
```

#### API定义

```kotlin
data class UserResponse(
    val id: Int,
    val name: String,
    val email: String
)

data class UsersResponse(
    val data: List<UserResponse>,
    val total: Int
)

interface ApiService {
    @GET("users")
    suspend fun getUsers(
        @Query("page") page: Int = 1,
        @Query("per_page") perPage: Int = 20
    ): UsersResponse
    
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: Int): UserResponse
    
    @POST("users")
    suspend fun createUser(@Body user: UserResponse): UserResponse
    
    @PUT("users/{id}")
    suspend fun updateUser(
        @Path("id") id: Int,
        @Body user: UserResponse
    ): UserResponse
    
    @DELETE("users/{id}")
    suspend fun deleteUser(@Path("id") id: Int)
    
    @Multipart
    @POST("upload")
    suspend fun uploadFile(
        @Part file: MultipartBody.Part,
        @Part("description") description: RequestBody
    ): ResponseBody
}
```

#### Retrofit实例

```kotlin
object RetrofitClient {
    private const val BASE_URL = "https://api.example.com/v1/"
    
    private val loggingInterceptor = HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.BODY
    }
    
    private val okHttpClient = OkHttpClient.Builder()
        .addInterceptor(loggingInterceptor)
        .addInterceptor { chain ->
            val request = chain.request().newBuilder()
                .addHeader("Authorization", "Bearer token")
                .build()
            chain.proceed(request)
        }
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .build()
    
    val apiService: ApiService by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(ApiService::class.java)
    }
}
```

### 7.2 网络请求示例

#### Repository层

```kotlin
class UserRepository @Inject constructor(
    private val apiService: ApiService,
    private val userDao: UserDao
) {
    fun getUsers(): Flow<List<User>> = userDao.getAll()
    
    suspend fun refreshUsers() {
        val response = apiService.getUsers()
        userDao.deleteAll()
        response.data.forEach { userDao.insert(it.toEntity()) }
    }
    
    suspend fun getUser(id: Int): Result<User> {
        return try {
            val response = apiService.getUser(id)
            Result.success(response.toEntity())
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

#### ViewModel层

```kotlin
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel() {
    
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
    
    val users = repository.getUsers()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())
    
    init {
        loadUsers()
    }
    
    fun loadUsers() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            repository.refreshUsers()
            _uiState.value = UiState.Success
        }
    }
    
    sealed class UiState {
        object Loading : UiState()
        object Success : UiState()
        data class Error(val message: String) : UiState()
    }
}
```

#### Compose UI层

```kotlin
@Composable
fun UserListScreen(
    viewModel: UserViewModel = hiltViewModel()
) {
    val users by viewModel.users.collectAsState()
    val uiState by viewModel.uiState.collectAsState()
    
    val pullRefreshState = rememberPullRefreshState(
        refreshing = uiState is UserViewModel.UiState.Loading,
        onRefresh = { viewModel.loadUsers() }
    )
    
    Box(modifier = Modifier.pullRefresh(pullRefreshState)) {
        when (uiState) {
            is UserViewModel.UiState.Loading -> {
                CircularProgressIndicator(
                    modifier = Modifier.align(Alignment.Center)
                )
            }
            is UserViewModel.UiState.Error -> {
                ErrorView(
                    message = (uiState as UserViewModel.UiState.Error).message,
                    onRetry = { viewModel.loadUsers() }
                )
            }
            is UserViewModel.UiState.Success -> {
                LazyColumn {
                    items(users, key = { it.id }) { user ->
                        UserItem(user = user)
                    }
                }
            }
        }
        
        PullRefreshIndicator(
            refreshing = uiState is UserViewModel.UiState.Loading,
            state = pullRefreshState,
            modifier = Modifier.align(Alignment.TopCenter)
        )
    }
}
```

---

## 八、App打包发布

### 8.1 签名配置

#### 生成签名密钥

```bash
keytool -genkey -v -keystore my-release-key.jks \
    -keyalg RSA -keysize 2048 -validity 10000 \
    -alias my-key-alias
```

#### build.gradle.kts配置

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("my-release-key.jks")
            storePassword = "your_store_password"
            keyAlias = "my-key-alias"
            keyPassword = "your_key_password"
        }
    }
    
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

### 8.2 构建APK/AAB

#### 构建命令

```bash
# 构建APK
./gradlew assembleRelease

# 构建AAB (推荐用于Google Play)
./gradlew bundleRelease
```

#### 输出位置

```
app/build/outputs/
├── apk/release/
│   └── app-release.apk
└── bundle/release/
    └── app-release.aab
```

### 8.3 发布到Google Play

#### 发布步骤

1. **创建开发者账号**
   - 访问 [Google Play Console](https://play.google.com/console)
   - 支付一次性注册费用 $25

2. **创建应用**
   - 点击"创建应用"
   - 填写应用信息

3. **上传AAB**
   - 导航到"发布" → "生产"
   - 上传AAB文件

4. **填写商店信息**
   - 应用详情
   - 图标和截图
   - 分类和标签
   - 隐私政策

5. **发布**
   - 审核通过后自动发布

### 8.4 版本管理

```kotlin
android {
    defaultConfig {
        versionCode = 2      // 每次更新递增
        versionName = "1.1.0"
    }
}
```

---

## 九、完整项目示例

### 9.1 项目结构

```
MyApp/
├── app/
│   ├── src/main/java/com/example/myapp/
│   │   ├── data/
│   │   │   ├── local/
│   │   │   │   ├── database/
│   │   │   │   └── datastore/
│   │   │   ├── remote/
│   │   │   │   └── ApiService.kt
│   │   │   └── repository/
│   │   ├── domain/
│   │   │   └── model/
│   │   ├── ui/
│   │   │   ├── screen/
│   │   │   ├── component/
│   │   │   └── theme/
│   │   ├── di/
│   │   └── MainActivity.kt
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
└── settings.gradle.kts
```

### 9.2 完整示例代码

#### MainActivity.kt

```kotlin
package com.example.myapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.ui.Modifier
import com.example.myapp.ui.theme.MyAppTheme
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyAppTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    AppNavigation()
                }
            }
        }
    }
}
```

#### AppNavigation.kt

```kotlin
package com.example.myapp.ui

import androidx.compose.runtime.Composable
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.example.myapp.ui.screen.HomeScreen
import com.example.myapp.ui.screen.DetailScreen
import com.example.myapp.ui.screen.SettingsScreen

sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Detail : Screen("detail/{itemId}") {
        fun createRoute(itemId: Int) = "detail/$itemId"
    }
    object Settings : Screen("settings")
}

@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(navController = navController, startDestination = Screen.Home.route) {
        composable(Screen.Home.route) {
            HomeScreen(
                onNavigateToDetail = { id -> navController.navigate(Screen.Detail.createRoute(id)) },
                onNavigateToSettings = { navController.navigate(Screen.Settings.route) }
            )
        }
        composable(
            route = Screen.Detail.route,
            arguments = listOf(navArgument("itemId") { type = NavType.IntType })
        ) { backStackEntry ->
            val itemId = backStackEntry.arguments?.getInt("itemId") ?: 0
            DetailScreen(itemId = itemId, onBack = { navController.popBackStack() })
        }
        composable(Screen.Settings.route) {
            SettingsScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

---

## 十、学习路径

```
Kotlin语言 → Jetpack Compose → 传统UI → 数据持久化 → 网络请求 → 实战项目
```

### 10.1 Kotlin语言

**学习内容**：
- 基础语法
- 面向对象
- 协程
- 空安全

**实践项目**：编写Kotlin程序

### 10.2 Jetpack Compose

**学习内容**：
- Composable函数
- 布局和状态
- 导航
- 动画

**实践项目**：实现简单UI界面

### 10.3 传统UI

**学习内容**：
- Activity和Fragment
- View和布局
- RecyclerView
- Navigation

**实践项目**：实现复杂UI界面

### 10.4 数据与网络

**学习内容**：
- Room数据库
- Retrofit网络请求
- 协程异步

**实践项目**：实现数据请求和缓存

---

## 十一、学习资源

### 官方文档

- [Android开发者](https://developer.android.com/)
- [Kotlin官网](https://kotlinlang.org/)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Android Codelabs](https://codelabs.developers.google.com/)
- [Material Design 3](https://m3.material.io/)

### 推荐书籍

- 《Kotlin实战》
- 《Android开发艺术探索》
- 《Jetpack Compose实战》

### 社区资源

- [Android Developers YouTube](https://www.youtube.com/androiddevelopers)
- [Kotlin Blog](https://blog.jetbrains.com/kotlin/)
- [Android Weekly](https://androidweekly.net/)

---

## 版本信息 ⚠️

| 组件 | 版本 | 发布日期 | 说明 |
|------|------|----------|------|
| Kotlin | 2.3.20 | 2026-03-16 | K2编译器默认启用 |
| Jetpack Compose | 1.11 | 2026-04 | 现代UI工具包 |
| Android Studio | Meerkat | 2026-03 | 官方IDE |
| Gradle | 8.9+ | 2026-01 | 构建工具 |
| Room | 2.6.1 | 2024-11 | 数据库ORM |
| Retrofit | 2.11.0 | 2024-05 | 网络请求 |
| DataStore | 1.1.3 | 2025-01 | 数据存储 |
| Navigation Compose | 2.8.9 | 2026-03 | 导航组件 |

> ⚠️ 以上版本信息可能随时间变化，请以官方最新文档为准。

---

## 更新日志

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v2.0 | 2026-04-29 | 添加详细工具使用方法、代码示例、时效性标注 |
| v1.0 | 2026-04-28 | 初始版本 |

---

[← 上一篇](01-iOS原生开发.md) | [返回目录](../README.md) | [下一篇 →](03-鸿蒙开发.md)

**文档维护者**：互联网开发科技树项目组  
**最后更新**：2026-04-29  
**反馈渠道**：项目Issue
