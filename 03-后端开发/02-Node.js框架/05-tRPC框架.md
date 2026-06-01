# tRPC框架学习文档

> **tRPC框架**：端到端类型安全的TypeScript API框架

## 技术概述

tRPC（TypeScript Remote Procedure Call）是一个端到端类型安全的API框架，允许你在不需要Schema定义的情况下，直接从TypeScript代码自动推断API类型。它让你能够像调用本地函数一样调用远程API，同时保持完整的类型安全。

### 核心特性

- **端到端类型安全**：从服务端到客户端的完整类型推断
- **零Schema定义**：无需GraphQL Schema或OpenAPI规范
- **自动补全**：IDE智能提示API和参数类型
- **轻量级**：核心包体积小，无运行时依赖
- **框架无关**：支持React、Vue、Svelte、Next.js等
- **开发体验优先**：热重载、错误提示友好

### 工作原理

1. 在服务端定义Router和Procedures
2. 导出Router的类型定义
3. 在客户端创建类型安全的客户端
4. 调用API时获得完整的类型检查和智能提示

## 安装方法

### 服务端安装

```bash
npm install @trpc/server
```

```bash
yarn add @trpc/server
```

```bash
pnpm add @trpc/server
```

### 客户端安装

```bash
npm install @trpc/client
```

```bash
yarn add @trpc/client
```

```bash
pnpm add @trpc/client
```

### React集成

```bash
npm install @trpc/server @trpc/client @trpc/react-query @tanstack/react-query
```

### Next.js集成

```bash
npm install @trpc/server @trpc/client @trpc/next
```

## 基本使用

### 服务端定义

创建Router和Procedures：

```typescript
import { initTRPC } from "@trpc/server";
import { z } from "zod";

const t = initTRPC.create();

const publicProcedure = t.procedure;
const router = t.router;

const userRouter = router({
  list: publicProcedure.query(() => {
    return [
      { id: 1, name: "Alice" },
      { id: 2, name: "Bob" },
    ];
  }),

  byId: publicProcedure
    .input(z.object({ id: z.number() }))
    .query(({ input }) => {
      return { id: input.id, name: "Alice" };
    }),

  create: publicProcedure
    .input(z.object({ name: z.string(), email: z.string().email() }))
    .mutation(({ input }) => {
      return { id: 3, ...input };
    }),
});

export const appRouter = router({
  user: userRouter,
});

export type AppRouter = typeof appRouter;
```

### 创建Context

```typescript
import { inferAsyncReturnType, initTRPC } from "@trpc/server";
import { CreateNextContextOptions } from "@trpc/server/adapters/next";

interface User {
  id: string;
  name: string;
}

export const createContext = async (opts: CreateNextContextOptions) => {
  const session = await getSession(opts.req);

  return {
    req: opts.req,
    res: opts.res,
    user: session?.user as User | undefined,
  };
};

export type Context = inferAsyncReturnType<typeof createContext>;

const t = initTRPC.context<Context>().create();
```

### 中间件

```typescript
const isAuthed = t.middleware(({ ctx, next }) => {
  if (!ctx.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({
    ctx: {
      user: ctx.user,
    },
  });
});

const protectedProcedure = t.procedure.use(isAuthed);
```

### 客户端调用

```typescript
import { createTRPCProxyClient, httpBatchLink } from "@trpc/client";
import type { AppRouter } from "../server/router";

const client = createTRPCProxyClient<AppRouter>({
  links: [
    httpBatchLink({
      url: "http://localhost:3000/api/trpc",
    }),
  ],
});

async function main() {
  const users = await client.user.list.query();
  console.log(users);

  const user = await client.user.byId.query({ id: 1 });
  console.log(user);

  const newUser = await client.user.create.mutate({
    name: "Charlie",
    email: "charlie@example.com",
  });
  console.log(newUser);
}

main();
```

## Procedures

### Query

用于获取数据，类似GET请求：

```typescript
const router = t.router({
  getUsers: t.procedure.query(() => {
    return db.user.findMany();
  }),

  getUser: t.procedure
    .input(z.object({ id: z.string() }))
    .query(({ input }) => {
      return db.user.findUnique({ where: { id: input.id } });
    }),
});
```

### Mutation

用于修改数据，类似POST/PUT/DELETE请求：

```typescript
const router = t.router({
  createUser: t.procedure
    .input(z.object({ name: z.string(), email: z.string().email() }))
    .mutation(({ input }) => {
      return db.user.create({ data: input });
    }),

  updateUser: t.procedure
    .input(z.object({ id: z.string(), name: z.string().optional() }))
    .mutation(({ input }) => {
      return db.user.update({
        where: { id: input.id },
        data: { name: input.name },
      });
    }),

  deleteUser: t.procedure
    .input(z.object({ id: z.string() }))
    .mutation(({ input }) => {
      return db.user.delete({ where: { id: input.id } });
    }),
});
```

### Subscription

用于实时数据推送，基于WebSocket：

```typescript
import { observable } from "@trpc/server/observable";
import { EventEmitter } from "events";

const ee = new EventEmitter();

const router = t.router({
  onMessage: t.procedure.subscription(() => {
    return observable<{ message: string }>((emit) => {
      const onMessage = (data: { message: string }) => {
        emit.next(data);
      };

      ee.on("message", onMessage);

      return () => {
        ee.off("message", onMessage);
      };
    });
  }),

  sendMessage: t.procedure
    .input(z.object({ message: z.string() }))
    .mutation(({ input }) => {
      ee.emit("message", { message: input.message });
      return { success: true };
    }),
});
```

## 输入验证

### 使用Zod

```typescript
import { z } from "zod";

const router = t.router({
  createPost: t.procedure
    .input(
      z.object({
        title: z.string().min(1).max(100),
        content: z.string().optional(),
        tags: z.array(z.string()).default([]),
        published: z.boolean().default(false),
      })
    )
    .mutation(({ input }) => {
      return db.post.create({ data: input });
    }),
});
```

### 复杂验证

```typescript
const UserSchema = z.object({
  name: z.string(),
  email: z.string().email(),
  age: z.number().min(0).max(150).optional(),
  role: z.enum(["admin", "user", "guest"]).default("user"),
});

const router = t.router({
  createUser: t.procedure.input(UserSchema).mutation(({ input }) => {
    return db.user.create({ data: input });
  }),
});
```

### 输入合并

```typescript
const baseInput = z.object({
  page: z.number().default(1),
  limit: z.number().default(10),
});

const router = t.router({
  searchUsers: t.procedure
    .input(
      z.object({
        query: z.string(),
      })
    )
    .input(baseInput)
    .query(({ input }) => {
      return db.user.findMany({
        where: { name: { contains: input.query } },
        skip: (input.page - 1) * input.limit,
        take: input.limit,
      });
    }),
});
```

## 与Next.js集成

### 创建API Handler

pages/api/trpc/[trpc].ts:

```typescript
import * as trpcNext from "@trpc/server/adapters/next";
import { appRouter } from "../../../server/router";
import { createContext } from "../../../server/context";

export default trpcNext.createNextApiHandler({
  router: appRouter,
  createContext,
  onError({ error }) {
    if (error.code === "INTERNAL_SERVER_ERROR") {
      console.error("Something went wrong", error);
    }
  },
});
```

### 创建tRPC配置

server/utils/trpc.ts:

```typescript
import { initTRPC } from "@trpc/server";
import { Context } from "./context";

const t = initTRPC.context<Context>().create();

export const router = t.router;
export const publicProcedure = t.procedure;
```

### 客户端配置

utils/trpc.ts:

```typescript
import { createTRPCReact } from "@trpc/react-query";
import type { AppRouter } from "../server/router";

export const trpc = createTRPCReact<AppRouter>();
```

_pages/_app.tsx:

```typescript
import { trpc } from "../utils/trpc";
import { httpBatchLink } from "@trpc/client";
import superjson from "superjson";

function MyApp({ Component, pageProps }: AppProps) {
  const [trpcClient] = trpc.useClient({
    links: [
      httpBatchLink({
        url: "/api/trpc",
      }),
    ],
    transformer: superjson,
  });

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <Component {...pageProps} />
    </trpc.Provider>
  );
}

export default MyApp;
```

### App Router集成

app/api/trpc/[trpc]/route.ts:

```typescript
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter } from "@/server/router";
import { createContext } from "@/server/context";

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter,
    createContext,
  });

export { handler as GET, handler as POST };
```

app/providers.tsx:

```typescript
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { httpBatchLink } from "@trpc/client";
import { trpc } from "./trpc";
import { useState } from "react";

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient());
  const [trpcClient] = useState(() =>
    trpc.createClient({
      links: [
        httpBatchLink({
          url: "/api/trpc",
        }),
      ],
    })
  );

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    </trpc.Provider>
  );
}
```

### 在组件中使用

```typescript
import { trpc } from "../utils/trpc";

function UserList() {
  const users = trpc.user.list.useQuery();

  if (users.isLoading) return <div>Loading...</div>;
  if (users.isError) return <div>Error: {users.error.message}</div>;

  return (
    <ul>
      {users.data.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

function CreateUser() {
  const utils = trpc.useUtils();
  const mutation = trpc.user.create.useMutation({
    onSuccess: () => {
      utils.user.list.invalidate();
    },
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutation.mutate({ name: "New User", email: "new@example.com" });
  };

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" disabled={mutation.isLoading}>
        Create User
      </button>
    </form>
  );
}
```

## React Query集成

### 配置

```typescript
import { createTRPCReact, TRPCReactProvider } from "@trpc/react-query";
import type { AppRouter } from "../server/router";

export const trpc = createTRPCReact<AppRouter>();
```

### 查询选项

```typescript
function UserDetail({ id }: { id: string }) {
  const { data, isLoading, isError, error, refetch } = trpc.user.byId.useQuery(
    { id },
    {
      enabled: !!id,
      staleTime: 5 * 60 * 1000,
      retry: 3,
      refetchOnWindowFocus: false,
    }
  );

  if (isLoading) return <div>Loading...</div>;
  if (isError) return <div>Error: {error.message}</div>;

  return (
    <div>
      <h1>{data.name}</h1>
      <button onClick={() => refetch()}>Refresh</button>
    </div>
  );
}
```

### 无限滚动

```typescript
function InfinitePosts() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = trpc.post.infinite.useInfiniteQuery(
    { limit: 10 },
    {
      getNextPageParam: (lastPage) => lastPage.nextCursor,
    }
  );

  return (
    <div>
      {data?.pages.map((page, i) => (
        <div key={i}>
          {page.items.map((post) => (
            <div key={post.id}>{post.title}</div>
          ))}
        </div>
      ))}
      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage ? "Loading..." : "Load More"}
      </button>
    </div>
  );
}
```

### 乐观更新

```typescript
function TodoList() {
  const utils = trpc.useUtils();
  const updateTodo = trpc.todo.update.useMutation({
    onMutate: async (newTodo) => {
      await utils.todo.list.cancel();
      const previousTodos = utils.todo.list.getData();

      utils.todo.list.setData(undefined, (old) =>
        old?.map((todo) =>
          todo.id === newTodo.id ? { ...todo, ...newTodo } : todo
        )
      );

      return { previousTodos };
    },
    onError: (err, newTodo, context) => {
      utils.todo.list.setData(undefined, context?.previousTodos);
    },
    onSettled: () => {
      utils.todo.list.invalidate();
    },
  });

  return <div>{}</div>;
}
```

## 错误处理

### 服务端错误

```typescript
import { TRPCError } from "@trpc/server";

const router = t.router({
  getUser: t.procedure.input(z.object({ id: z.string() })).query(({ input }) => {
    const user = db.user.findUnique({ where: { id: input.id } });
    if (!user) {
      throw new TRPCError({
        code: "NOT_FOUND",
        message: "User not found",
      });
    }
    return user;
  }),
});
```

### 客户端错误处理

```typescript
function UserComponent() {
  const { data, error } = trpc.user.byId.useQuery({ id: "1" });

  if (error) {
    if (error.data?.code === "NOT_FOUND") {
      return <div>User not found</div>;
    }
    return <div>Error: {error.message}</div>;
  }

  return <div>{data?.name}</div>;
}
```

### 格式化错误

```typescript
const t = initTRPC.create({
  errorFormatter({ shape, error }) {
    return {
      ...shape,
      data: {
        ...shape.data,
        customError: error.cause,
      },
    };
  },
});
```

## 数据转换

### 使用SuperJSON

```bash
npm install superjson
```

服务端：

```typescript
import { initTRPC } from "@trpc/server";
import superjson from "superjson";

const t = initTRPC.create({
  transformer: superjson,
});
```

客户端：

```typescript
import { createTRPCProxyClient, httpBatchLink } from "@trpc/client";
import superjson from "superjson";

const client = createTRPCProxyClient<AppRouter>({
  transformer: superjson,
  links: [
    httpBatchLink({
      url: "/api/trpc",
    }),
  ],
});
```

### 支持的类型

- Date对象
- Map、Set
- BigInt
- undefined
- Error对象

## 完整示例

### 服务端

server/router.ts:

```typescript
import { initTRPC, TRPCError } from "@trpc/server";
import { z } from "zod";
import { Context } from "./context";

const t = initTRPC.context<Context>().create();

const isAuthed = t.middleware(({ ctx, next }) => {
  if (!ctx.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({ ctx: { user: ctx.user } });
});

const publicProcedure = t.procedure;
const protectedProcedure = t.procedure.use(isAuthed);

const posts = [
  { id: "1", title: "First Post", content: "Hello World", authorId: "1" },
  { id: "2", title: "Second Post", content: "tRPC is awesome", authorId: "1" },
];

export const appRouter = t.router({
  post: t.router({
    list: publicProcedure.query(() => posts),

    byId: publicProcedure
      .input(z.object({ id: z.string() }))
      .query(({ input }) => {
        const post = posts.find((p) => p.id === input.id);
        if (!post) {
          throw new TRPCError({ code: "NOT_FOUND" });
        }
        return post;
      }),

    create: protectedProcedure
      .input(
        z.object({
          title: z.string().min(1),
          content: z.string(),
        })
      )
      .mutation(({ input, ctx }) => {
        const post = {
          id: String(posts.length + 1),
          ...input,
          authorId: ctx.user.id,
        };
        posts.push(post);
        return post;
      }),

    delete: protectedProcedure
      .input(z.object({ id: z.string() }))
      .mutation(({ input, ctx }) => {
        const index = posts.findIndex((p) => p.id === input.id);
        if (index === -1) {
          throw new TRPCError({ code: "NOT_FOUND" });
        }
        if (posts[index].authorId !== ctx.user.id) {
          throw new TRPCError({ code: "FORBIDDEN" });
        }
        posts.splice(index, 1);
        return { success: true };
      }),
  }),
});

export type AppRouter = typeof appRouter;
```

### 客户端

components/PostList.tsx:

```typescript
import { trpc } from "../utils/trpc";

export function PostList() {
  const utils = trpc.useUtils();
  const { data: posts, isLoading } = trpc.post.list.useQuery();
  const deleteMutation = trpc.post.delete.useMutation({
    onSuccess: () => {
      utils.post.list.invalidate();
    },
  });

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <h1>Posts</h1>
      <ul>
        {posts?.map((post) => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <p>{post.content}</p>
            <button onClick={() => deleteMutation.mutate({ id: post.id })}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

components/CreatePost.tsx:

```typescript
import { trpc } from "../utils/trpc";
import { useState } from "react";

export function CreatePost() {
  const utils = trpc.useUtils();
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");

  const mutation = trpc.post.create.useMutation({
    onSuccess: () => {
      utils.post.list.invalidate();
      setTitle("");
      setContent("");
    },
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutation.mutate({ title, content });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Title"
      />
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        placeholder="Content"
      />
      <button type="submit" disabled={mutation.isLoading}>
        Create Post
      </button>
    </form>
  );
}
```

## 官方文档链接

- 官方网站：https://trpc.io/
- 官方文档：https://trpc.io/docs/
- GitHub仓库：https://github.com/trpc/trpc
- 示例集合：https://github.com/trpc/trpc/tree/main/examples

## 时效性标注

- 文档版本：tRPC 11.x
- 最后更新：2026年4月
- 注意：tRPC持续更新中，API可能有所变化，请以官方文档为准

---

[← 上一篇](04-Hono框架.md) | [返回目录](../README.md)
