# 维护指南 — quanttide-operation-lab

面向在实验室改原型的人（含 AI）。结构与平台仓 `apps/qtcloud-operation` 一致，规矩比平台松：先跑通，再补规范。

## 目录

| 路径 | 内容 |
| :--- | :--- |
| `src/cli/` | 原型命令行（Rust） |
| `src/lite/` | 轻端原型：为内部用户交付物料 |
| `src/site/` | 门面站原型 |
| `src/provider/` | 服务端原型（Go） |
| `src/studio/` | 工作台原型（Flutter） |
| `docs/` | 文档站（MyST） |
| `manifests/` | 实验用部署清单 |
| `scripts/` | 仓内脚本 |
| `tests/` | 集成验证 |

## 验证

改动落在哪个 scope 就跑到哪个 scope：

- `cd src/lite && npm run lint && npm run build`，`src/site` 同
- `cd src/provider && go build ./...`
- `cd src/cli && cargo build`
- `cd src/studio && flutter analyze && flutter test`

## 成熟与搬家

原型跑通并定型，进平台仓 `apps/qtcloud-operation` 或标准库 `packages/quanttide-operation-toolkit`，实验室里不再保留第二份。发布口径照平台仓，各 scope 各自打 `<scope>/vX.Y.Z`。
