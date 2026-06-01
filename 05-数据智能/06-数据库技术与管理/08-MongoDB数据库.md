# MongoDB数据库

> **文档型数据库**

> **文档版本**：v2.0  
> **更新时间**：2026-04-29  
> **官方文档**：[MongoDB官网](https://www.mongodb.com/) | [MongoDB官方文档](https://docs.mongodb.com/)

MongoDB是流行的文档型数据库，适合存储非结构化数据，具有高性能、高可用、易扩展的特点。

> ⚠️ **版本说明**：本文档基于 MongoDB 8.2.6（2026-03-18发布）编写。MongoDB 8.0 是主要版本，包含重大性能改进。部分命令和特性可能随版本更新而变化，请以官方文档为准。

---

## 一、是什么

MongoDB是一个基于分布式文件存储的数据库，使用BSON格式存储文档数据。

### 应用场景

| 场景 | 说明 |
|------|------|
| 内容管理 | CMS、博客系统 |
| 社交应用 | 用户动态、评论 |
| 物联网 | 传感器数据 |
| 日志系统 | 日志存储分析 |
| 实时分析 | 数据聚合 |

---

## 二、安装方法

### 2.1 Windows安装

**下载安装**：

1. 访问 [MongoDB下载中心](https://www.mongodb.com/try/download/community)
2. 选择 Windows 版本，下载 .msi 安装包
3. 运行安装程序，选择 "Complete" 安装类型
4. 选择 "Install MongoDB as a Service"（作为服务安装）
5. 设置数据目录（默认：`C:\Program Files\MongoDB\Server\8.2\data`）
6. 设置日志目录（默认：`C:\Program Files\MongoDB\Server\8.2\log`）

**命令行安装**（使用 Chocolatey）：

```powershell
choco install mongodb -y
choco install mongodb-database-tools -y
```

**配置环境变量**：

```powershell
setx PATH "%PATH%;C:\Program Files\MongoDB\Server\8.2\bin"
```

**验证安装**：

```powershell
mongod --version
mongosh --version
```

### 2.2 macOS安装

**使用 Homebrew**：

```bash
brew tap mongodb/brew
brew install mongodb-community@8.2
```

**启动服务**：

```bash
brew services start mongodb-community@8.2
```

**停止服务**：

```bash
brew services stop mongodb-community@8.2
```

**手动启动**：

```bash
mongod --config /opt/homebrew/etc/mongod.conf --fork
```

### 2.3 Linux安装

**Ubuntu/Debian**：

```bash
wget -qO - https://www.mongodb.org/static/pgp/server-8.2.asc | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.2.gpg
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.2.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.2.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```

**启动服务**：

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
sudo systemctl status mongod
```

**CentOS/RHEL**：

```bash
sudo tee /etc/yum.repos.d/mongodb-org-8.2.repo <<EOF
[mongodb-org-8.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/\$releasever/mongodb-org/8.2/x86-64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-8.2.asc
EOF

sudo yum install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

### 2.4 Docker安装

**拉取镜像**：

```bash
docker pull mongo:8.2
```

**启动单节点容器**：

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password123 \
  -v mongodb_data:/data/db \
  -v mongodb_config:/data/configdb \
  mongo:8.2
```

**启动带认证的容器**：

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password123 \
  mongo:8.2 --auth
```

**连接Docker容器**：

```bash
docker exec -it mongodb mongosh -u admin -p password123
```

**Docker Compose配置**：

```yaml
version: '3.8'
services:
  mongodb:
    image: mongo:8.2
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
    volumes:
      - mongodb_data:/data/db
      - mongodb_config:/data/configdb

volumes:
  mongodb_data:
  mongodb_config:
```

> ⚠️ **注意**：生产环境请使用强密码，并配置网络隔离。

---

## 三、MongoDB Shell (mongosh) 使用

### 3.1 连接数据库

**本地连接**：

```bash
mongosh
```

**指定端口连接**：

```bash
mongosh --port 27017
```

**带认证连接**：

```bash
mongosh -u admin -p password123 --authenticationDatabase admin
```

**连接字符串**：

```bash
mongosh "mongodb://admin:password123@localhost:27017/admin"
mongosh "mongodb+srv://cluster0.example.com/mydb" --username admin
```

**连接远程服务器**：

```bash
mongosh --host 192.168.1.100 --port 27017 -u admin -p password123
```

### 3.2 基本命令

**查看数据库**：

```javascript
show dbs
show databases
```

**切换/创建数据库**：

```javascript
use mydb
```

**查看当前数据库**：

```javascript
db
```

**删除数据库**：

```javascript
db.dropDatabase()
```

**查看集合**：

```javascript
show collections
```

**创建集合**：

```javascript
db.createCollection("users")
```

**删除集合**：

```javascript
db.users.drop()
```

### 3.3 Shell配置

**设置显示格式**：

```javascript
config.set("displayBatchSize", 50)
config.set("editor", "vim")
```

**加载脚本文件**：

```javascript
load("/path/to/script.js")
```

**执行JavaScript**：

```javascript
let result = db.users.find().toArray()
printjson(result)
```

---

## 四、CRUD操作详解

### 4.1 插入文档

**insertOne - 插入单条文档**：

```javascript
db.users.insertOne({
  name: "张三",
  age: 25,
  email: "zhangsan@example.com",
  createdAt: new Date(),
  status: "active"
})
```

**insertMany - 插入多条文档**：

```javascript
db.users.insertMany([
  {
    name: "李四",
    age: 30,
    email: "lisi@example.com",
    department: "技术部",
    skills: ["Java", "MongoDB", "Redis"],
    createdAt: new Date()
  },
  {
    name: "王五",
    age: 28,
    email: "wangwu@example.com",
    department: "产品部",
    skills: ["Python", "MySQL"],
    createdAt: new Date()
  },
  {
    name: "赵六",
    age: 35,
    email: "zhaoliu@example.com",
    department: "技术部",
    skills: ["Go", "Kubernetes", "Docker"],
    createdAt: new Date()
  }
])
```

**插入嵌套文档**：

```javascript
db.orders.insertOne({
  orderNo: "ORD001",
  customer: {
    name: "张三",
    phone: "13800138000",
    address: {
      province: "北京",
      city: "北京市",
      street: "朝阳区xxx街道"
    }
  },
  items: [
    { product: "笔记本电脑", quantity: 1, price: 8999 },
    { product: "鼠标", quantity: 2, price: 99 }
  ],
  totalAmount: 9197,
  status: "pending",
  createdAt: new Date()
})
```

**自定义_id插入**：

```javascript
db.products.insertOne({
  _id: "PROD001",
  name: "iPhone 15",
  price: 7999,
  stock: 100
})
```

### 4.2 查询文档

**find - 查询所有文档**：

```javascript
db.users.find()
db.users.find().pretty()
```

**findOne - 查询单条文档**：

```javascript
db.users.findOne({ name: "张三" })
```

**条件查询**：

```javascript
db.users.find({ age: 25 })
db.users.find({ department: "技术部" })
db.users.find({ age: 25, department: "技术部" })
```

**投影（指定返回字段）**：

```javascript
db.users.find({}, { name: 1, email: 1, _id: 0 })
db.users.find({ department: "技术部" }, { name: 1, age: 1 })
```

**查询嵌套文档**：

```javascript
db.orders.find({ "customer.name": "张三" })
db.orders.find({ "customer.address.city": "北京市" })
```

**查询数组**：

```javascript
db.users.find({ skills: "Java" })
db.users.find({ skills: { $all: ["Java", "MongoDB"] } })
db.users.find({ "items.product": "笔记本电脑" })
```

**排序、分页**：

```javascript
db.users.find().sort({ age: 1 })
db.users.find().sort({ age: -1 })
db.users.find().sort({ age: -1, name: 1 })

db.users.find().limit(5)
db.users.find().skip(10).limit(5)

db.users.find().sort({ createdAt: -1 }).skip(0).limit(10)
```

**计数**：

```javascript
db.users.countDocuments()
db.users.countDocuments({ department: "技术部" })
db.users.estimatedDocumentCount()
```

### 4.3 更新文档

**updateOne - 更新单条文档**：

```javascript
db.users.updateOne(
  { name: "张三" },
  { $set: { age: 26, status: "inactive" } }
)
```

**updateMany - 更新多条文档**：

```javascript
db.users.updateMany(
  { department: "技术部" },
  { $set: { bonus: 1000 } }
)
```

**replaceOne - 替换文档**：

```javascript
db.users.replaceOne(
  { name: "张三" },
  {
    name: "张三",
    age: 26,
    email: "zhangsan_new@example.com",
    department: "管理部"
  }
)
```

**更新操作符详解**：

```javascript
db.users.updateOne(
  { name: "李四" },
  {
    $set: { status: "active" },
    $inc: { age: 1 },
    $push: { skills: "Docker" },
    $unset: { tempField: "" }
  }
)
```

**更新嵌套文档**：

```javascript
db.orders.updateOne(
  { orderNo: "ORD001" },
  { $set: { "customer.phone": "13900139000" } }
)
```

**更新数组元素**：

```javascript
db.orders.updateOne(
  { orderNo: "ORD001", "items.product": "鼠标" },
  { $set: { "items.$.quantity": 3 } }
)

db.orders.updateOne(
  { orderNo: "ORD001" },
  { $push: { items: { product: "键盘", quantity: 1, price: 299 } } }
)

db.orders.updateOne(
  { orderNo: "ORD001" },
  { $pull: { items: { product: "鼠标" } } }
)
```

**upsert操作**：

```javascript
db.users.updateOne(
  { email: "new@example.com" },
  { $set: { name: "新用户", age: 20 } },
  { upsert: true }
)
```

**批量更新**：

```javascript
db.users.updateMany(
  { status: { $exists: false } },
  { $set: { status: "active" } }
)
```

### 4.4 删除文档

**deleteOne - 删除单条文档**：

```javascript
db.users.deleteOne({ name: "张三" })
```

**deleteMany - 删除多条文档**：

```javascript
db.users.deleteMany({ status: "inactive" })
db.users.deleteMany({ age: { $lt: 18 } })
```

**删除所有文档**：

```javascript
db.users.deleteMany({})
```

**删除并返回文档**：

```javascript
db.users.findOneAndDelete({ name: "张三" })
```

---

## 五、查询操作符详解

### 5.1 比较操作符

```javascript
db.products.insertMany([
  { name: "iPhone 15", price: 7999, stock: 100, category: "手机" },
  { name: "MacBook Pro", price: 14999, stock: 50, category: "电脑" },
  { name: "iPad Pro", price: 6999, stock: 80, category: "平板" },
  { name: "AirPods Pro", price: 1999, stock: 200, category: "配件" },
  { name: "Apple Watch", price: 2999, stock: 150, category: "配件" }
])

db.products.find({ price: { $eq: 7999 } })
db.products.find({ price: { $ne: 7999 } })
db.products.find({ price: { $gt: 5000 } })
db.products.find({ price: { $gte: 5000 } })
db.products.find({ price: { $lt: 3000 } })
db.products.find({ price: { $lte: 3000 } })

db.products.find({ price: { $in: [1999, 2999, 6999] } })
db.products.find({ price: { $nin: [1999, 2999] } })
```

### 5.2 逻辑操作符

```javascript
db.products.find({
  $and: [
    { price: { $gte: 3000 } },
    { stock: { $gte: 50 } }
  ]
})

db.products.find({
  $or: [
    { category: "手机" },
    { category: "电脑" }
  ]
})

db.products.find({
  $nor: [
    { category: "配件" },
    { price: { $lt: 5000 } }
  ]
})

db.products.find({
  price: { $not: { $gte: 5000 } }
})
```

### 5.3 元素操作符

```javascript
db.users.find({ bonus: { $exists: true } })
db.users.find({ age: { $type: "int" } })
db.users.find({ age: { $type: 16 } })
```

### 5.4 数组操作符

```javascript
db.users.find({ skills: { $all: ["Java", "MongoDB"] } })
db.users.find({ skills: { $size: 3 } })
db.users.find({ skills: { $elemMatch: { $gt: "A" } } })

db.orders.find({
  items: {
    $elemMatch: {
      product: "笔记本电脑",
      quantity: { $gte: 1 }
    }
  }
})
```

### 5.5 正则表达式

```javascript
db.users.find({ name: /^张/ })
db.users.find({ email: /example\.com$/ })
db.users.find({ name: { $regex: "张", $options: "i" } })
db.users.find({ name: { $regex: "张三|李四" } })
```

### 5.6 文本搜索

```javascript
db.products.createIndex({ name: "text", description: "text" })

db.products.find({ $text: { $search: "iPhone" } })
db.products.find({ $text: { $search: "iPhone MacBook" } })
db.products.find({ $text: { $search: "\"MacBook Pro\"" } })

db.products.find(
  { $text: { $search: "iPhone" } },
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })
```

---

## 六、聚合管道详解

### 6.1 基本聚合阶段

**$match - 过滤文档**：

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } }
])

db.orders.aggregate([
  { $match: { createdAt: { $gte: new Date("2026-01-01") } } }
])
```

**$group - 分组聚合**：

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$status",
      count: { $sum: 1 },
      totalAmount: { $sum: "$totalAmount" },
      avgAmount: { $avg: "$totalAmount" },
      maxAmount: { $max: "$totalAmount" },
      minAmount: { $min: "$totalAmount" }
    }
  }
])

db.orders.aggregate([
  {
    $group: {
      _id: {
        year: { $year: "$createdAt" },
        month: { $month: "$createdAt" }
      },
      totalSales: { $sum: "$totalAmount" },
      orderCount: { $sum: 1 }
    }
  }
])
```

**$project - 字段投影**：

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      email: 1,
      department: 1,
      ageGroup: {
        $cond: {
          if: { $gte: ["$age", 30] },
          then: "senior",
          else: "junior"
        }
      }
    }
  }
])

db.users.aggregate([
  {
    $project: {
      name: 1,
      skillsCount: { $size: "$skills" },
      hasJava: { $in: ["Java", "$skills"] }
    }
  }
])
```

**$sort - 排序**：

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $sort: { totalAmount: -1 } }
])
```

**$limit / $skip - 分页**：

```javascript
db.orders.aggregate([
  { $sort: { createdAt: -1 } },
  { $skip: 0 },
  { $limit: 10 }
])
```

### 6.2 高级聚合阶段

**$lookup - 表连接**：

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "userDetails"
    }
  }
])

db.orders.aggregate([
  {
    $lookup: {
      from: "users",
      let: { userId: "$userId" },
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$userId"] } } },
        { $project: { name: 1, email: 1 } }
      ],
      as: "userDetails"
    }
  }
])
```

**$unwind - 展开数组**：

```javascript
db.orders.aggregate([
  { $unwind: "$items" },
  {
    $group: {
      _id: "$items.product",
      totalQuantity: { $sum: "$items.quantity" },
      totalRevenue: { $sum: { $multiply: ["$items.quantity", "$items.price"] } }
    }
  }
])

db.orders.aggregate([
  { $unwind: { path: "$items", preserveNullAndEmptyArrays: true } }
])
```

**$addFields - 添加字段**：

```javascript
db.orders.aggregate([
  {
    $addFields: {
      itemTotal: {
        $reduce: {
          input: "$items",
          initialValue: 0,
          in: { $add: ["$$value", { $multiply: ["$$this.quantity", "$$this.price"] }] }
        }
      }
    }
  }
])
```

**$facet - 多管道并行处理**：

```javascript
db.orders.aggregate([
  {
    $facet: {
      byStatus: [
        { $group: { _id: "$status", count: { $sum: 1 } } }
      ],
      topOrders: [
        { $sort: { totalAmount: -1 } },
        { $limit: 5 }
      ],
      totalStats: [
        {
          $group: {
            _id: null,
            totalOrders: { $sum: 1 },
            totalRevenue: { $sum: "$totalAmount" }
          }
        }
      ]
    }
  }
])
```

### 6.3 聚合管道示例

**销售统计报表**：

```javascript
db.orders.aggregate([
  { $match: { status: "completed", createdAt: { $gte: new Date("2026-01-01") } } },
  { $unwind: "$items" },
  {
    $group: {
      _id: {
        product: "$items.product",
        year: { $year: "$createdAt" },
        month: { $month: "$createdAt" }
      },
      totalQuantity: { $sum: "$items.quantity" },
      totalRevenue: { $sum: { $multiply: ["$items.quantity", "$items.price"] } }
    }
  },
  { $sort: { totalRevenue: -1 } },
  {
    $project: {
      product: "$_id.product",
      year: "$_id.year",
      month: "$_id.month",
      totalQuantity: 1,
      totalRevenue: 1,
      _id: 0
    }
  }
])
```

**用户行为分析**：

```javascript
db.userActions.aggregate([
  {
    $group: {
      _id: "$userId",
      totalActions: { $sum: 1 },
      lastAction: { $max: "$timestamp" },
      actionTypes: { $addToSet: "$actionType" }
    }
  },
  {
    $lookup: {
      from: "users",
      localField: "_id",
      foreignField: "_id",
      as: "user"
    }
  },
  { $unwind: "$user" },
  {
    $project: {
      userId: "$_id",
      userName: "$user.name",
      totalActions: 1,
      lastAction: 1,
      actionTypes: 1
    }
  },
  { $sort: { totalActions: -1 } },
  { $limit: 10 }
])
```

---

## 七、索引详解

### 7.1 索引类型

**单字段索引**：

```javascript
db.users.createIndex({ name: 1 })
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ createdAt: -1 })
```

**复合索引**：

```javascript
db.users.createIndex({ department: 1, age: -1 })
db.orders.createIndex({ status: 1, createdAt: -1 })
db.products.createIndex({ category: 1, price: 1, stock: -1 })
```

**文本索引**：

```javascript
db.products.createIndex({ name: "text", description: "text" })
db.articles.createIndex({ title: "text", content: "text" })
```

**地理空间索引**：

```javascript
db.stores.createIndex({ location: "2dsphere" })
db.places.createIndex({ location: "2d" })
```

**哈希索引**：

```javascript
db.users.createIndex({ _id: "hashed" })
```

**通配符索引**：

```javascript
db.products.createIndex({ "attributes.$**": 1 })
```

### 7.2 索引属性

**唯一索引**：

```javascript
db.users.createIndex({ email: 1 }, { unique: true })
```

**稀疏索引**：

```javascript
db.users.createIndex({ nickname: 1 }, { sparse: true })
```

**TTL索引（过期自动删除）**：

```javascript
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
```

**部分索引**：

```javascript
db.orders.createIndex(
  { status: 1, createdAt: -1 },
  { partialFilterExpression: { status: "completed" } }
)
```

**后台创建索引**：

```javascript
db.bigCollection.createIndex({ field: 1 }, { background: true })
```

### 7.3 索引管理

**查看索引**：

```javascript
db.users.getIndexes()
```

**删除索引**：

```javascript
db.users.dropIndex("name_1")
db.users.dropIndex({ name: 1 })
db.users.dropIndexes()
```

**重建索引**：

```javascript
db.users.reIndex()
```

**查看索引大小**：

```javascript
db.users.totalIndexSize()
db.users.stats().indexSizes
```

### 7.4 索引优化

**查看执行计划**：

```javascript
db.users.find({ department: "技术部", age: { $gte: 25 } }).explain("executionStats")
```

**强制使用索引**：

```javascript
db.users.find({ department: "技术部" }).hint({ department: 1 })
```

**禁止使用索引**：

```javascript
db.users.find({ department: "技术部" }).hint({ $natural: 1 })
```

**索引使用建议**：

1. 为常用查询条件创建索引
2. 复合索引遵循ESR原则（Equality-Sort-Range）
3. 避免创建过多索引（影响写入性能）
4. 定期使用 `explain()` 分析查询性能
5. 使用覆盖索引减少文档读取

---

## 八、复制集配置

### 8.1 复制集架构

```
┌─────────────────────────────────────────┐
│              复制集 (Replica Set)         │
├─────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐│
│  │ Primary  │  │ Secondary│  │ Secondary││
│  │  (主节点) │←→│ (从节点1) │←→│ (从节点2) ││
│  │  读写     │  │  只读     │  │  只读     ││
│  └──────────┘  └──────────┘  └──────────┘│
│       ↓              ↓              ↓     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐│
│  │ Arbiter  │  │  数据同步  │  │  选举投票  ││
│  │ (仲裁节点) │  │  Oplog    │  │  心跳检测  ││
│  └──────────┘  └──────────┘  └──────────┘│
└─────────────────────────────────────────┘
```

### 8.2 创建复制集

**配置文件（mongod.conf）**：

```yaml
storage:
  dbPath: /data/db
  journal:
    enabled: true

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 127.0.0.1,<服务器IP>

replication:
  replSetName: "rs0"
```

**启动节点**：

```bash
mongod --config /etc/mongod.conf
```

**初始化复制集**：

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2 },
    { _id: 1, host: "mongo2:27017", priority: 1 },
    { _id: 2, host: "mongo3:27017", priority: 1 }
  ]
})
```

**添加仲裁节点**：

```javascript
rs.addArb("mongo-arbiter:27017")
```

**添加从节点**：

```javascript
rs.add("mongo4:27017")
```

### 8.3 复制集管理

**查看状态**：

```javascript
rs.status()
rs.conf()
rs.isMaster()
```

**查看Oplog**：

```javascript
use local
db.oplog.rs.find().sort({ ts: -1 }).limit(10)
db.oplog.rs.stats()
```

**调整配置**：

```javascript
let config = rs.conf()
config.members[0].priority = 3
rs.reconfig(config)
```

**删除成员**：

```javascript
rs.remove("mongo4:27017")
```

**降级主节点**：

```javascript
rs.stepDown(60)
```

### 8.4 读写分离

**连接字符串**：

```javascript
mongodb://user:password@mongo1:27017,mongo2:27017,mongo3:27017/mydb?replicaSet=rs0&readPreference=secondaryPreferred
```

**设置读偏好**：

```javascript
db.getMongo().setReadPref("secondary")
db.getMongo().setReadPref("secondaryPreferred")
db.getMongo().setReadPref("primaryPreferred")
db.getMongo().setReadPref("nearest")
```

**读取关注级别**：

```javascript
db.orders.find().readConcern("local")
db.orders.find().readConcern("majority")
db.orders.find().readConcern("linearizable")
```

**写入关注级别**：

```javascript
db.orders.insertOne(
  { orderNo: "ORD002" },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
)
```

---

## 九、分片集群配置

### 9.1 分片集群架构

```
┌─────────────────────────────────────────────────────────────┐
│                    分片集群 (Sharded Cluster)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                 mongos (路由层)                       │    │
│  │         应用连接入口，路由请求到正确分片                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           Config Servers (配置服务器)                  │    │
│  │         存储集群元数据和分片配置信息                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Shard 1   │  │  Shard 2   │  │  Shard 3   │            │
│  │ (复制集)    │  │ (复制集)    │  │ (复制集)    │            │
│  │  数据块1-3  │  │  数据块4-6  │  │  数据块7-9  │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 部署分片集群

**Config Server配置**：

```yaml
sharding:
  clusterRole: configsvr

replication:
  replSetName: configReplSet

net:
  port: 27019
```

**Shard Server配置**：

```yaml
sharding:
  clusterRole: shardsvr

replication:
  replSetName: shard1ReplSet

net:
  port: 27018
```

**Mongos配置**：

```yaml
sharding:
  configDB: configReplSet/config1:27019,config2:27019,config3:27019

net:
  port: 27017
```

**启动顺序**：

```bash
mongod --config /etc/mongod-config.conf
mongod --config /etc/mongod-shard1.conf
mongod --config /etc/mongod-shard2.conf
mongos --config /etc/mongos.conf
```

**添加分片**：

```javascript
sh.addShard("shard1ReplSet/shard1a:27018,shard1b:27018,shard1c:27018")
sh.addShard("shard2ReplSet/shard2a:27018,shard2b:27018,shard2c:27018")
```

### 9.3 分片管理

**启用分片**：

```javascript
sh.enableSharding("mydb")
```

**对集合分片**：

```javascript
sh.shardCollection("mydb.users", { userId: "hashed" })
sh.shardCollection("mydb.orders", { orderId: 1 })
sh.shardCollection("mydb.logs", { timestamp: 1 }, { numInitialChunks: 64 })
```

**查看分片状态**：

```javascript
sh.status()
db.users.getShardDistribution()
db.orders.getShardDistribution()
```

**手动迁移数据块**：

```javascript
sh.moveChunk("mydb.users", { userId: "user100" }, "shard2")
```

**均衡器管理**：

```javascript
sh.startBalancer()
sh.stopBalancer()
sh.setBalancerState(false)
sh.isBalancerRunning()
```

**标签分片**：

```javascript
sh.addShardTag("shard1", "zoneA")
sh.addShardTag("shard2", "zoneB")

sh.addTagRange("mydb.users", { region: "east" }, { region: "east" }, "zoneA")
sh.addTagRange("mydb.users", { region: "west" }, { region: "west" }, "zoneB")
```

### 9.4 分片键选择

**选择原则**：

1. 高基数（Cardinality）：分片键值多样性高
2. 低频率（Frequency）：单个值出现频率低
3. 非单调变化：避免热点问题

**分片键类型**：

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| 范围分片 | 按值范围分布 | 范围查询 |
| 哈希分片 | 按哈希值分布 | 随机写入 |
| 复合分片键 | 多字段组合 | 复杂查询 |

```javascript
sh.shardCollection("mydb.orders", { orderId: 1 })
sh.shardCollection("mydb.users", { userId: "hashed" })
sh.shardCollection("mydb.events", { userId: 1, timestamp: 1 })
```

---

## 十、学习路径

```
文档模型 → CRUD操作 → 查询操作符 → 索引 → 聚合管道 → 复制集 → 分片集群 → 实战项目
```

### 10.1 文档模型

**学习内容**：
- BSON格式
- 文档结构设计
- 嵌套文档
- 模式设计最佳实践

**实践项目**：设计用户文档结构

### 10.2 CRUD操作

**学习内容**：
- 插入文档（insertOne/insertMany）
- 查询文档（find/findOne）
- 更新文档（updateOne/updateMany）
- 删除文档（deleteOne/deleteMany）

**实践项目**：实现数据CRUD

### 10.3 查询操作符

**学习内容**：
- 比较操作符
- 逻辑操作符
- 元素操作符
- 数组操作符

**实践项目**：实现复杂查询

### 10.4 索引

**学习内容**：
- 索引类型
- 索引创建
- 索引优化
- 执行计划分析

**实践项目**：优化查询性能

### 10.5 聚合管道

**学习内容**：
- 管道阶段
- 聚合操作
- 性能优化

**实践项目**：实现数据统计

### 10.6 高可用架构

**学习内容**：
- 复制集原理
- 选举机制
- 读写分离
- 故障转移

**实践项目**：搭建高可用集群

### 10.7 分片集群

**学习内容**：
- 分片原理
- 分片键选择
- 均衡器
- 运维管理

**实践项目**：搭建分片集群

---

## 十一、学习资源

### 官方资源

- [MongoDB官网](https://www.mongodb.com/)
- [MongoDB官方文档](https://docs.mongodb.com/)
- [MongoDB大学](https://university.mongodb.com/)
- [MongoDB GitHub](https://github.com/mongodb)

### 中文资源

- [MongoDB中文社区](https://mongoing.com/)
- [MongoDB中文文档](https://docs.mongoing.com/)

### 工具推荐

| 工具 | 说明 |
|------|------|
| MongoDB Compass | 官方GUI工具 |
| MongoDB Atlas | 云数据库服务 |
| Studio 3T | 第三方GUI工具 |
| NoSQLBooster | MongoDB IDE |

---

## 十二、常见问题

### Q1: 如何选择分片键？

选择分片键需要考虑：
1. **高基数**：分片键值应该有足够的多样性
2. **低频率**：避免单个值出现频率过高
3. **非单调**：避免使用单调递增的字段（如ObjectId）
4. **查询模式**：考虑常用查询条件

### Q2: 如何优化查询性能？

1. 使用 `explain()` 分析查询计划
2. 创建合适的索引
3. 使用覆盖索引
4. 限制返回字段
5. 合理使用分页

### Q3: 复制集和分片集群如何选择？

- **复制集**：数据量适中，需要高可用
- **分片集群**：数据量大，需要水平扩展
- 可以组合使用：分片集群中每个分片都是复制集

---

> ⚠️ **时效性说明**：本文档基于 MongoDB 8.2.6 版本编写，部分命令和特性可能随版本更新而变化。建议参考官方最新文档获取准确信息。

---

**文档信息**：
- 文档版本：v2.0
- 更新时间：2026-04-29
- 维护者：互联网开发科技树项目组
- 参考文档：[MongoDB官方文档](https://docs.mongodb.com/)

---

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队

[← 上一篇](07-DBeaver.md) | [返回目录](../README.md) | [下一篇 →](09-Redis缓存.md)