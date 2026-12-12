# AGENTS（quanttide-operation-lab）

量潮产品运营实验室的 agent 工作约定。领域纪律见 [域仓库 AGENTS.md](../../AGENTS.md)。本仓结构与平台仓 `apps/qtcloud-operation` 一致，区别在成型度：这里是原型，允许先跑通再规范。

## 六个 scope

| scope | 形态 | 现状 |
| :--- | :--- | :--- |
| `src/cli` | Rust clap 骨架 | 骨架已起 |
| `src/lite` | Vite + React + TypeScript | 骨架已起 |
| `src/site` | Vite + React + TypeScript | 骨架已起 |
| `src/provider` | Go 单二进制 | 骨架已起 |
| `src/studio` | Flutter（Web／桌面包） | 骨架已起 |
| `docs` | MyST 文档站 | 已起站 |

## 纪律

- 实验一个想法一条提交，跑通再谈规范；跑通并定型后进平台仓或标准库，实验室不做第二遍；
- 事实源在域仓的 `data/`，原型里不另存内容数据；
- 各 scope 结构照平台仓，命名与落位不改，方便定型后整块搬。

## 提交与推送

提交后直接推送；目录级改动自成一条提交，随领域仓指针一并推进。
