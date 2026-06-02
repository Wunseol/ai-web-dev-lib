# WebAssembly详解

> **WebAssembly详解**：浏览器端高性能运行时，Wasm GC提案推进，多语言编译目标

> **文档版本**：v1.0
> **更新时间**：2026-06-02
> **官方文档**：[WebAssembly](https://webassembly.org/) · [MDN WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly)

---

## 一、WebAssembly是什么

### 1.1 定义
WebAssembly（简称 Wasm）是一种低级字节码格式，可在浏览器中以接近原生的速度运行。它不是一门编程语言，而是一种编译目标——C、C++、Rust、Go 等语言都可以编译为 Wasm，在 Web 平台安全高效地执行。

### 1.2 核心特点
| 特点 | 说明 |
|------|------|
| 近原生性能 | 字节码直接被浏览器 JIT 编译为机器码，执行效率接近原生应用 |
| 安全沙箱 | 运行在内存安全的沙箱环境中，遵循同源策略和安全策略 |
| 多语言支持 | C/C++/Rust/Go/AssemblyScript 等均可编译为 Wasm |
| Wasm GC | 新提案支持垃圾回收语言（如 Java/Kotlin）直接编译目标 |
| 紧凑二进制 | 二进制格式体积小，加载和解析速度远快于 JavaScript |
| 可移植性 | 不仅限于浏览器，WASI 使其可运行在服务端和嵌入式设备 |

### 1.3 适用场景
| 场景 | 说明 |
|------|------|
| 游戏引擎 | Unity/Unreal 导出 Wasm，在浏览器中运行 3D 游戏 |
| 音视频处理 | FFmpeg 编译为 Wasm，浏览器端视频转码与剪辑 |
| 计算密集型 | 图像处理、科学计算、密码学运算等 CPU 密集任务 |
| AI 推理 | ONNX Runtime Web、TensorFlow.js Wasm 后端加速推理 |
| CAD/设计工具 | Figma 使用 Wasm 实现高性能渲染引擎 |
| 区块链 | 智能合约运行时（如 CosmWasm） |

---

## 二、核心概念

### 2.1 模块（Module）
Wasm 的基本部署单元，类似于 JavaScript 的模块。一个 `.wasm` 文件包含函数、内存表、全局变量等，可被实例化多次。

### 2.2 线性内存（Linear Memory）
Wasm 使用连续的可增长字节数组作为内存模型，通过 `WebAssembly.Memory` 对象与 JavaScript 交互，支持手动内存管理。

### 2.3 导入与导出
Wasm 模块可以导入 JavaScript 函数和内存，也可以导出函数供 JavaScript 调用，实现双向互操作。

### 2.4 Wasm GC 提案
Wasm GC（Garbage Collection）提案为 Wasm 添加了内置垃圾回收支持，使 Java、Kotlin、Dart 等语言可以直接编译为 Wasm 而无需自带 GC 运行时，大幅减小产物体积。

### 2.5 WASI（WebAssembly System Interface）
WASI 定义了 Wasm 在浏览器之外的系统接口标准，使 Wasm 可以安全地访问文件系统、网络等系统资源，拓展了 Wasm 的应用边界。

---

## 三、技术对比

| 技术 | 特点 | 适用场景 |
|------|------|----------|
| WebAssembly | 近原生性能、低级字节码、多语言编译 | 计算密集、性能敏感场景 |
| JavaScript | 动态类型、JIT 优化、生态丰富 | 通用 Web 开发、DOM 操作 |
| asm.js | Wasm 前身、JS 子集、AOT 优化提示 | 已被 Wasm 取代 |
| Native | 最高性能、无沙箱限制 | 桌面/服务端原生应用 |

---

## 四、快速上手

### 4.1 安装
```bash
cargo install wasm-pack
```

### 4.2 基础使用
```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

#[wasm_bindgen]
pub fn process_image(data: &[u8], width: u32, height: u32) -> Vec<u8> {
    let mut output = data.to_vec();
    for i in (0..output.len()).step_by(4) {
        let gray = (output[i] as f32 * 0.299
            + output[i + 1] as f32 * 0.587
            + output[i + 2] as f32 * 0.114) as u8;
        output[i] = gray;
        output[i + 1] = gray;
        output[i + 2] = gray;
    }
    output
}
```

```javascript
const wasm = await import('./pkg/my_wasm.js');
await wasm.default();
const result = wasm.fibonacci(40);
console.log('Fibonacci(40) =', result);
```

### 4.3 构建与发布
```bash
wasm-pack build --target web
wasm-pack build --target bundler
wasm-pack publish
```

---

## 五、最佳实践

1. **合理划分边界**：将计算密集部分放在 Wasm 中，DOM 操作留在 JavaScript，减少跨边界调用开销
2. **内存管理**：注意 Wasm 线性内存的手动管理，避免内存泄漏，及时释放不再使用的内存
3. **产物优化**：使用 `wasm-opt` 进行二进制优化，启用 LTO 减小体积
4. **渐进增强**：检测浏览器 Wasm 支持情况，提供 JavaScript 降级方案
5. **调试技巧**：使用 `wasm-bindgen` 的 debug 模式，配合浏览器 DevTools 的 Wasm 调试支持
6. **流式编译**：使用 `WebAssembly.compileStreaming()` 实现边下载边编译

---

## 六、Wasm 生态工具

| 工具 | 说明 |
|------|------|
| Emscripten | C/C++ 编译为 Wasm 的工具链，生态最成熟 |
| wasm-pack | Rust → Wasm 的构建与发布工具 |
| wasm-bindgen | Rust 与 JavaScript 互操作桥梁 |
| AssemblyScript | TypeScript 语法编写 Wasm |
| wasmtime | WASI 标准的 Wasm 运行时 |
| WasmEdge | 轻量级 Wasm 运行时，适合边缘计算 |

---

## 七、学习资源

- [WebAssembly 官方规范](https://webassembly.github.io/spec/)
- [MDN WebAssembly 教程](https://developer.mozilla.org/en-US/docs/WebAssembly)
- [Rust and WebAssembly 书籍](https://rustwasm.github.io/docs/book/)
- [Wasm by Example](https://wasmbyexample.dev/)
- [WebAssembly Weekly](https://wasmweekly.news/)

---

[← 上一篇](03-TypeScript详解.md) | [返回目录](../README.md)
