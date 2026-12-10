# Proposal

## Why

DevAgent 可以查找文本，却难以判断命中的同名方法属于哪个模块或重载。PCE 的目标是让 Agent 从一次查询取得可复核的代码证据，再交由 SDD 工具链作出开发决策。

## What Changes

- 在 M0 建立工程组织、分析流程、核心模型和模块职责的设计基线。
- 为后续查询约定证据、三态解析、离线只读及结果限量的共同语义。
- 给出 M0–M7 的交付边界、验收样例和逐阶段开发者确认机制。本次交付物为评审文档。

## Capabilities

### New Capabilities

- `analysis-evidence` 规定 PCE 提供的分析事实如何定位、如何表达不确定性，以及 Agent 如何识别部分结果。M0 交付契约，运行行为由各能力所属里程碑实现并验收。

### Modified Capabilities

无。

## Impact

使用当前仓库已有的 OpenSpec 工具链。Java/Maven 工程布局在设计中定义。本次无依赖清单变更、可执行程序、目标项目改动或部署操作。
