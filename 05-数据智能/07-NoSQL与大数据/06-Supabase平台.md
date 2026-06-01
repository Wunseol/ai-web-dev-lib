# Supabase平台

> **开源后端即服务（BaaS）平台**

> **文档版本**：v1.0
> **更新时间**：2026-04-29
> **官方文档**：[Supabase官网](https://supabase.com/) | [Supabase文档](https://supabase.com/docs)

Supabase是开源的Firebase替代品，提供数据库、认证、存储、实时订阅等后端服务。

---

## 一、是什么

Supabase是一个开源的后端即服务（Backend-as-a-Service）平台，基于PostgreSQL构建，提供数据库、认证、存储、实时订阅、边缘函数等服务。

### 核心特点

| 特点 | 说明 |
|------|------|
| 开源 | 完全开源，可自托管 |
| PostgreSQL | 基于强大的PostgreSQL |
| 实时订阅 | WebSocket实时数据同步 |
| 内置认证 | 多种认证方式 |
| 存储服务 | 文件上传和管理 |
| 边缘函数 | 全球分布式函数 |

### 服务组件

| 组件 | 说明 |
|------|------|
| Database | PostgreSQL数据库 |
| Auth | 用户认证服务 |
| Storage | 文件存储服务 |
| Realtime | 实时数据订阅 |
| Edge Functions | 边缘计算函数 |
| Vector | AI向量存储 |

### 与Firebase对比

| 特性 | Supabase | Firebase |
|------|----------|----------|
| 数据库 | PostgreSQL | Firestore/Realtime DB |
| 开源 | ✅ 完全开源 | ❌ 闭源 |
| SQL支持 | ✅ 完整SQL | ❌ NoSQL |
| 自托管 | ✅ 支持 | ❌ 不支持 |
| 实时订阅 | ✅ 支持 | ✅ 支持 |
| 定价 | 按使用量 | 按使用量 |

---

## 二、项目创建

### 2.1 注册账号

1. 访问 [Supabase官网](https://supabase.com/)
2. 点击 "Start your project"
3. 使用GitHub账号登录或邮箱注册
4. 创建组织（Organization）

### 2.2 创建项目

1. 在组织下点击 "New Project"
2. 填写项目信息：
   - **项目名称**：如 `my-app`
   - **数据库密码**：设置强密码（务必保存）
   - **区域**：选择最近的区域（如 Singapore）
3. 点击 "Create new project"
4. 等待项目初始化（约2分钟）

### 2.3 获取项目配置

项目创建完成后，在 `Settings > API` 中获取：

```
Project URL: https://xxxxxxxx.supabase.co
anon public key: eyJhbGciOiJIUzI1NiIsInR5cCI6...
service_role key: eyJhbGciOiJIUzI1NiIsInR5cCI6...（保密）
```

---

## 三、数据库操作

### 3.1 创建表

**方式一：使用表编辑器**

1. 进入项目控制台
2. 点击左侧 "Table Editor"
3. 点击 "Create a new table"
4. 设置表名和字段

**方式二：使用SQL编辑器**

```sql
-- 创建用户表
CREATE TABLE profiles (
    id UUID REFERENCES auth.users(id) PRIMARY KEY,
    username TEXT UNIQUE,
    full_name TEXT,
    avatar_url TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建文章表
CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES auth.users(id) NOT NULL,
    title TEXT NOT NULL,
    content TEXT,
    published BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建评论表
CREATE TABLE comments (
    id BIGSERIAL PRIMARY KEY,
    post_id BIGINT REFERENCES posts(id) NOT NULL,
    user_id UUID REFERENCES auth.users(id) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建索引
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_published ON posts(published);
CREATE INDEX idx_comments_post_id ON comments(post_id);
```

### 3.2 行级安全策略（RLS）

Supabase使用PostgreSQL的RLS（Row Level Security）实现数据权限控制。

```sql
-- 启用RLS
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- 策略：用户只能查看自己的profile
CREATE POLICY "Users can view own profile"
ON profiles FOR SELECT
USING (auth.uid() = id);

-- 策略：用户可以更新自己的profile
CREATE POLICY "Users can update own profile"
ON profiles FOR UPDATE
USING (auth.uid() = id);

-- 策略：用户可以插入自己的profile
CREATE POLICY "Users can insert own profile"
ON profiles FOR INSERT
WITH CHECK (auth.uid() = id);

-- 策略：所有人可以查看已发布的文章
CREATE POLICY "Published posts are viewable by everyone"
ON posts FOR SELECT
USING (published = TRUE);

-- 策略：用户可以查看自己的文章（包括未发布）
CREATE POLICY "Users can view own posts"
ON posts FOR SELECT
USING (auth.uid() = user_id);

-- 策略：用户可以创建文章
CREATE POLICY "Users can create posts"
ON posts FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- 策略：用户可以更新自己的文章
CREATE POLICY "Users can update own posts"
ON posts FOR UPDATE
USING (auth.uid() = user_id);

-- 策略：用户可以删除自己的文章
CREATE POLICY "Users can delete own posts"
ON posts FOR DELETE
USING (auth.uid() = user_id);

-- 禁用RLS（不推荐用于生产环境）
ALTER TABLE posts DISABLE ROW LEVEL SECURITY;
```

### 3.3 使用客户端SDK操作数据

**安装SDK：**

```bash
# npm
npm install @supabase/supabase-js

# yarn
yarn add @supabase/supabase-js

# pnpm
pnpm add @supabase/supabase-js
```

**初始化客户端：**

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = 'https://xxxxxxxx.supabase.co'
const supabaseKey = 'your-anon-key'

export const supabase = createClient(supabaseUrl, supabaseKey)
```

**查询数据：**

```javascript
// 查询所有数据
const { data, error } = await supabase
    .from('posts')
    .select('*')

// 条件查询
const { data, error } = await supabase
    .from('posts')
    .select('*')
    .eq('published', true)
    .order('created_at', { ascending: false })
    .limit(10)

// 关联查询
const { data, error } = await supabase
    .from('posts')
    .select(`
        *,
        profiles:user_id(username, avatar_url),
        comments(count)
    `)

// 分页查询
const { data, error } = await supabase
    .from('posts')
    .select('*')
    .range(0, 9)  // 获取前10条

// 搜索
const { data, error } = await supabase
    .from('posts')
    .select('*')
    .textSearch('title', 'database')

// 计数
const { count, error } = await supabase
    .from('posts')
    .select('*', { count: 'exact', head: true })
```

**插入数据：**

```javascript
// 插入单条
const { data, error } = await supabase
    .from('posts')
    .insert({
        user_id: 'user-uuid',
        title: 'My First Post',
        content: 'Hello World!',
        published: true
    })
    .select()

// 批量插入
const { data, error } = await supabase
    .from('posts')
    .insert([
        { user_id: 'uuid1', title: 'Post 1' },
        { user_id: 'uuid2', title: 'Post 2' }
    ])
    .select()
```

**更新数据：**

```javascript
const { data, error } = await supabase
    .from('posts')
    .update({ published: true })
    .eq('id', 1)
    .select()
```

**删除数据：**

```javascript
const { error } = await supabase
    .from('posts')
    .delete()
    .eq('id', 1)
```

### 3.4 SQL编辑器

Supabase提供强大的SQL编辑器：

1. 点击左侧 "SQL Editor"
2. 点击 "New query"
3. 编写SQL语句
4. 点击 "Run" 执行

**保存常用查询：**

```sql
-- 保存为 "Get User Posts"
SELECT 
    p.*,
    pr.username,
    pr.avatar_url,
    COUNT(c.id) as comment_count
FROM posts p
LEFT JOIN profiles pr ON p.user_id = pr.id
LEFT JOIN comments c ON p.id = c.post_id
WHERE p.user_id = :user_id
GROUP BY p.id, pr.username, pr.avatar_url
ORDER BY p.created_at DESC;
```

---

## 四、认证服务

### 4.1 认证方式

| 方式 | 说明 |
|------|------|
| Email/Password | 邮箱密码登录 |
| Magic Link | 无密码魔法链接 |
| OAuth | 第三方登录 |
| Phone | 手机号登录 |
| Anonymous | 匿名登录 |

### 4.2 邮箱密码认证

**注册用户：**

```javascript
const { data, error } = await supabase.auth.signUp({
    email: 'user@example.com',
    password: 'secure-password',
    options: {
        data: {
            username: 'johndoe'
        }
    }
})
```

**登录：**

```javascript
const { data, error } = await supabase.auth.signInWithPassword({
    email: 'user@example.com',
    password: 'secure-password'
})
```

**登出：**

```javascript
const { error } = await supabase.auth.signOut()
```

**获取当前用户：**

```javascript
const { data: { user } } = await supabase.auth.getUser()

// 或监听认证状态变化
supabase.auth.onAuthStateChange((event, session) => {
    console.log(event, session)
})
```

### 4.3 OAuth登录

**配置OAuth提供商：**

1. 进入 `Authentication > Providers`
2. 启用需要的提供商（GitHub、Google、Apple等）
3. 配置Client ID和Client Secret

**使用OAuth登录：**

```javascript
// GitHub登录
const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'github',
    options: {
        redirectTo: 'https://your-app.com/callback'
    }
})

// Google登录
const { data, error } = await supabase.auth.signInWithOAuth({
    provider: 'google',
    options: {
        scopes: 'email profile'
    }
})

// 获取OAuth用户信息
const { data: { user } } = await supabase.auth.getUser()
console.log(user.identities) // OAuth身份信息
```

### 4.4 魔法链接（无密码登录）

```javascript
// 发送魔法链接
const { data, error } = await supabase.auth.signInWithOtp({
    email: 'user@example.com',
    options: {
        emailRedirectTo: 'https://your-app.com/welcome'
    }
})

// 验证OTP
const { data, error } = await supabase.auth.verifyOtp({
    email: 'user@example.com',
    token: '123456',
    type: 'email'
})
```

### 4.5 手机号登录

```javascript
// 发送验证码
const { data, error } = await supabase.auth.signInWithOtp({
    phone: '+8613800138000'
})

// 验证登录
const { data, error } = await supabase.auth.verifyOtp({
    phone: '+8613800138000',
    token: '123456',
    type: 'sms'
})
```

### 4.6 用户管理

```javascript
// 更新用户信息
const { data, error } = await supabase.auth.updateUser({
    email: 'new-email@example.com',
    password: 'new-password',
    data: {
        username: 'newusername'
    }
})

// 发送密码重置邮件
const { data, error } = await supabase.auth.resetPasswordForEmail(
    'user@example.com',
    {
        redirectTo: 'https://your-app.com/reset-password'
    }
)

// 删除用户（需要Service Role Key）
const { error } = await supabase.auth.admin.deleteUser('user-uuid')
```

### 4.7 自动创建用户Profile

使用数据库触发器自动创建用户profile：

```sql
-- 创建函数
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.profiles (id, username, full_name)
    VALUES (NEW.id, NEW.raw_user_meta_data->>'username', NEW.raw_user_meta_data->>'full_name');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 创建触发器
CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

---

## 五、存储服务

### 5.1 创建存储桶

1. 进入 `Storage` 菜单
2. 点击 "New bucket"
3. 设置桶名称和访问权限

**访问权限类型：**

| 类型 | 说明 |
|------|------|
| Public | 公开访问 |
| Private | 需要认证 |
| Custom | 自定义策略 |

### 5.2 上传文件

```javascript
// 上传文件
const { data, error } = await supabase.storage
    .from('avatars')
    .upload('user-1/avatar.jpg', file, {
        cacheControl: '3600',
        upsert: false
    })

// 上传带元数据
const { data, error } = await supabase.storage
    .from('documents')
    .upload('report.pdf', file, {
        contentType: 'application/pdf',
        metadata: {
            author: 'John Doe'
        }
    })
```

### 5.3 下载文件

```javascript
// 下载文件
const { data, error } = await supabase.storage
    .from('avatars')
    .download('user-1/avatar.jpg')

// 获取公开URL
const { data } = supabase.storage
    .from('public-bucket')
    .getPublicUrl('image.jpg')

// 创建签名URL（临时访问）
const { data, error } = await supabase.storage
    .from('private-bucket')
    .createSignedUrl('document.pdf', 60) // 60秒有效
```

### 5.4 文件管理

```javascript
// 列出文件
const { data, error } = await supabase.storage
    .from('avatars')
    .list('user-1', {
        limit: 100,
        offset: 0,
        sortBy: { column: 'name', order: 'asc' }
    })

// 删除文件
const { data, error } = await supabase.storage
    .from('avatars')
    .remove(['user-1/avatar.jpg', 'user-1/old-avatar.jpg'])

// 移动文件
const { data, error } = await supabase.storage
    .from('avatars')
    .move('user-1/avatar.jpg', 'user-1/profile/avatar.jpg')

// 复制文件
const { data, error } = await supabase.storage
    .from('templates')
    .copy('template.html', 'copies/template-copy.html')
```

### 5.5 存储桶策略

```sql
-- 允许用户上传自己的头像
CREATE POLICY "Users can upload own avatar"
ON storage.objects FOR INSERT
WITH CHECK (
    bucket_id = 'avatars' 
    AND auth.uid()::text = (storage.foldername(name))[1]
);

-- 允许用户查看自己的文件
CREATE POLICY "Users can view own files"
ON storage.objects FOR SELECT
USING (
    bucket_id = 'avatars' 
    AND auth.uid()::text = (storage.foldername(name))[1]
);

-- 允许用户删除自己的文件
CREATE POLICY "Users can delete own files"
ON storage.objects FOR DELETE
USING (
    bucket_id = 'avatars' 
    AND auth.uid()::text = (storage.foldername(name))[1]
);
```

---

## 六、实时订阅

### 6.1 实时功能概述

Supabase基于PostgreSQL的复制功能，通过WebSocket实现实时数据订阅。

**支持的订阅类型：**

| 类型 | 说明 |
|------|------|
| INSERT | 监听新增数据 |
| UPDATE | 监听数据更新 |
| DELETE | 监听数据删除 |
| * | 监听所有变更 |

### 6.2 订阅数据变更

```javascript
// 订阅表的所有变更
const channel = supabase
    .channel('schema-db-changes')
    .on(
        'postgres_changes',
        {
            event: '*',
            schema: 'public',
            table: 'posts'
        },
        (payload) => {
            console.log('Change received!', payload)
        }
    )
    .subscribe()

// 只订阅INSERT事件
const channel = supabase
    .channel('new-posts')
    .on(
        'postgres_changes',
        {
            event: 'INSERT',
            schema: 'public',
            table: 'posts'
        },
        (payload) => {
            console.log('New post:', payload.new)
        }
    )
    .subscribe()

// 订阅特定行的变更
const channel = supabase
    .channel('post-updates')
    .on(
        'postgres_changes',
        {
            event: 'UPDATE',
            schema: 'public',
            table: 'posts',
            filter: 'id=eq.1'
        },
        (payload) => {
            console.log('Post updated:', payload)
        }
    )
    .subscribe()

// 取消订阅
await supabase.removeChannel(channel)
```

### 6.3 实时聊天示例

```javascript
// 发送消息
async function sendMessage(roomId, userId, content) {
    const { error } = await supabase
        .from('messages')
        .insert({
            room_id: roomId,
            user_id: userId,
            content: content
        })
}

// 订阅房间消息
function subscribeToRoom(roomId, onMessage) {
    return supabase
        .channel(`room:${roomId}`)
        .on(
            'postgres_changes',
            {
                event: 'INSERT',
                schema: 'public',
                table: 'messages',
                filter: `room_id=eq.${roomId}`
            },
            (payload) => onMessage(payload.new)
        )
        .subscribe()
}

// 使用示例
const channel = subscribeToRoom('room-1', (message) => {
    console.log('New message:', message)
    // 更新UI显示新消息
})

// 离开房间时取消订阅
await supabase.removeChannel(channel)
```

### 6.4 Presence（在线状态）

```javascript
// 加入房间并跟踪用户状态
const channel = supabase.channel('room-1', {
    config: {
        presence: {
            key: 'user-1'
        }
    }
})

// 订阅Presence
channel
    .on('presence', { event: 'sync' }, () => {
        const state = channel.presenceState()
        console.log('Online users:', state)
    })
    .on('presence', { event: 'join' }, ({ newPresences }) => {
        console.log('User joined:', newPresences)
    })
    .on('presence', { event: 'leave' }, ({ leftPresences }) => {
        console.log('User left:', leftPresences)
    })
    .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
            await channel.track({
                user: 'user-1',
                username: 'John Doe',
                online_at: new Date().toISOString()
            })
        }
    })

// 更新状态
await channel.track({
    user: 'user-1',
    username: 'John Doe',
    status: 'typing'
})
```

### 6.5 Broadcast（广播消息）

```javascript
// 创建广播频道
const channel = supabase.channel('game-room')

// 发送广播
channel.subscribe((status) => {
    if (status === 'SUBSCRIBED') {
        channel.send({
            type: 'broadcast',
            event: 'move',
            payload: { x: 100, y: 200 }
        })
    }
})

// 接收广播
channel
    .on('broadcast', { event: 'move' }, (payload) => {
        console.log('Player moved:', payload)
    })
    .subscribe()
```

---

## 七、边缘函数

### 7.1 创建边缘函数

```bash
# 安装Supabase CLI
npm install -g supabase

# 登录
supabase login

# 初始化项目
supabase init

# 创建函数
supabase functions new hello-world
```

### 7.2 编写函数

```typescript
// supabase/functions/hello-world/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"

serve(async (req) => {
    const { name } = await req.json()
    
    const data = {
        message: `Hello ${name}!`
    }
    
    return new Response(
        JSON.stringify(data),
        { 
            headers: { 
                "Content-Type": "application/json",
                "Connection": "keep-alive"
            } 
        }
    )
})
```

### 7.3 部署函数

```bash
# 部署函数
supabase functions deploy hello-world

# 本地测试
supabase functions serve hello-world --env-file .env.local

# 设置环境变量
supabase secrets set API_KEY=your-api-key
```

### 7.4 调用函数

```javascript
// 从客户端调用
const { data, error } = await supabase.functions.invoke('hello-world', {
    body: { name: 'World' }
})

// 使用fetch调用
const response = await fetch('https://xxxxxxxx.supabase.co/functions/v1/hello-world', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${supabaseKey}`
    },
    body: JSON.stringify({ name: 'World' })
})
const data = await response.json()
```

---

## 八、CLI工具

### 8.1 安装CLI

```bash
# npm
npm install -g supabase

# macOS
brew install supabase/tap/supabase

# Windows (Scoop)
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

### 8.2 常用命令

```bash
# 登录
supabase login

# 初始化项目
supabase init

# 启动本地开发环境
supabase start

# 停止本地环境
supabase stop

# 查看本地环境状态
supabase status

# 链接远程项目
supabase link --project-ref xxxxxxxx

# 推送数据库变更
supabase db push

# 拉取远程数据库
supabase db pull

# 生成类型定义
supabase gen types typescript --local > types/supabase.ts

# 部署边缘函数
supabase functions deploy function-name

# 管理密钥
supabase secrets list
supabase secrets set KEY=value
```

---

## 九、类型安全

### 9.1 生成TypeScript类型

```bash
# 从远程项目生成
supabase gen types typescript --project-id your-project-id > types/supabase.ts

# 从本地数据库生成
supabase gen types typescript --local > types/supabase.ts
```

### 9.2 使用类型

```typescript
import { createClient } from '@supabase/supabase-js'
import { Database } from './types/supabase'

type Post = Database['public']['Tables']['posts']['Row']
type PostInsert = Database['public']['Tables']['posts']['Insert']
type PostUpdate = Database['public']['Tables']['posts']['Update']

const supabase = createClient<Database>(
    'https://xxxxxxxx.supabase.co',
    'your-anon-key'
)

// 类型安全的查询
const { data } = await supabase
    .from('posts')
    .select('*')
    .returns<Post[]>()
```

---

## 十、最佳实践

### 10.1 安全性

```sql
-- 始终启用RLS
ALTER TABLE your_table ENABLE ROW LEVEL SECURITY;

-- 使用最小权限原则创建策略
CREATE POLICY "Users can only access own data"
ON sensitive_table FOR ALL
USING (auth.uid() = user_id);

-- 验证用户输入
CREATE POLICY "Validate email format"
ON users FOR INSERT
WITH CHECK (email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+[.][A-Za-z]+$');
```

### 10.2 性能优化

```sql
-- 创建合适的索引
CREATE INDEX idx_posts_user_published ON posts(user_id, published);

-- 使用部分索引减少索引大小
CREATE INDEX idx_active_users ON users(email) WHERE status = 'active';

-- 使用物化视图预计算
CREATE MATERIALIZED VIEW user_stats AS
SELECT user_id, COUNT(*) as post_count
FROM posts
GROUP BY user_id;
```

### 10.3 错误处理

```javascript
try {
    const { data, error } = await supabase
        .from('posts')
        .insert({ title: 'New Post' })
    
    if (error) {
        // 处理Supabase错误
        console.error('Database error:', error.message)
        return
    }
    
    console.log('Success:', data)
} catch (err) {
    // 处理网络错误等
    console.error('Unexpected error:', err)
}
```

---

## 十一、学习路径

```
Supabase基础 → 数据库操作 → 认证服务 → 存储服务 → 实时订阅 → 边缘函数
```

### 11.1 Supabase基础

**学习内容**：
- 项目创建
- 控制台使用
- 客户端SDK

**实践项目**：创建第一个Supabase项目

### 11.2 数据库操作

**学习内容**：
- 表创建和管理
- RLS策略
- SQL编辑器

**实践项目**：设计数据模型

### 11.3 认证服务

**学习内容**：
- 邮箱密码认证
- OAuth登录
- 用户管理

**实践项目**：实现用户系统

### 11.4 存储服务

**学习内容**：
- 存储桶管理
- 文件上传下载
- 权限控制

**实践项目**：实现文件管理

### 11.5 实时订阅

**学习内容**：
- 数据变更订阅
- Presence
- Broadcast

**实践项目**：实现实时聊天

---

## 十二、学习资源

- [Supabase官网](https://supabase.com/)
- [Supabase文档](https://supabase.com/docs)
- [Supabase GitHub](https://github.com/supabase/supabase)
- [Supabase YouTube](https://www.youtube.com/supabase)
- [Supabase Discord](https://discord.supabase.com/)

---

## 十三、定价参考

> ⚠️ **时效性说明**：定价可能随时变化，请以官网为准

| 计划 | 价格 | 说明 |
|------|------|------|
| Free | $0 | 适合个人项目和小型应用 |
| Pro | $25/月 | 适合生产环境 |
| Team | $599/月 | 适合团队协作 |
| Enterprise | 联系销售 | 大型企业定制 |

**免费计划包含**：
- 500MB数据库
- 1GB文件存储
- 5GB带宽
- 50,000月活用户

---

> **文档信息**
> - **更新时间**：2026-04-29
> - **文档版本**：v1.0
> - **维护者**：互联网开发科技树项目组
> - **参考文档**：[Supabase Documentation](https://supabase.com/docs)
> - **技术基础**：PostgreSQL数据库

---

[← 上一篇](05-ClickHouse列式数据库.md) | [返回目录](../README.md) | [下一篇 →](07-PlanetScale平台.md)

> 文档更新时间：2026-04-29
> 维护者：镜星人工智能科技团队
