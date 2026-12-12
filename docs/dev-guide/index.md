# 开发者指南

结构与平台仓一致，六个 scope 各自独立发版：

| scope | 语言／形态 |
| :--- | :--- |
| `src/cli` | Rust clap |
| `src/lite` | Vite + React + TypeScript |
| `src/site` | Vite + React + TypeScript |
| `src/provider` | Go 单二进制 |
| `src/studio` | Flutter（Web／桌面） |
| `docs` | MyST 文档站 |

原型跑通后进平台仓或标准库，搬家的判据是「能过平台仓的构建与检查」。
