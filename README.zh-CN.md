# OpenClaw Memory Hybrid Retrieval

一个面向 Markdown 记忆/知识文件的本地优先 hybrid retrieval 文档项目。

这个项目总结了一套可落地的检索架构，核心思路是把以下能力组合起来：

- 本地 embeddings 向量检索
- SQLite FTS5 词法检索
- query normalization
- alias expansion
- RRF（Reciprocal Rank Fusion）融合排序
- 轻量 evidence-first 重排
- dirty-check 驱动的重建与回归验证

它适合：

- 本地 AI 助手的记忆系统
- Markdown 知识库
- 个人笔记检索
- 需要“口语名 / 别名 / 精确项目名”稳定召回的检索场景

## 为什么需要这套方案

纯向量检索通常不够稳，尤其面对这些查询时：

- 项目昵称
- 口语别名
- 精确 slug / 标识符
- 自然语言 + 精确术语混合查询

Hybrid retrieval 的价值就在这里：

> 不让向量检索单独背锅，也不让关键词检索单独硬撑。

## 文档结构

- `README.md` — 英文总览
- `docs/overview.zh-CN.md` — 中文总览 / 阅读导航
- `docs/architecture.md` — 架构分层
- `docs/indexing.md` — 索引构建
- `docs/querying.md` — 查询与排序
- `docs/migration.md` — 迁移部署
- `docs/operations.md` — 运维与回归
- `docs/reference-implementation.md` — 最小实现骨架
- `docs/faq.md` — 常见问题
- `examples/query_expansions.example.json` — alias 配置示例

## 核心原则

1. memory retrieval 和 general workspace search 要分开。
2. alias expansion 是正式组件，不是临时补丁。
3. 事实型 query 默认应“证据优先”，不是“摘要优先”。
4. rebuild / verify / dirty-check 必须是显式入口。
5. 尽量保持 local-first，避免无必要的重量级外部依赖。

## 架构图

- SVG 静态图：`docs/architecture.svg`
- Mermaid 版本：见英文 `README.md`

## 推荐入口

如果你第一次看，建议按这个顺序读：

1. `docs/overview.zh-CN.md`
2. `docs/architecture.md`
3. `docs/indexing.md`
4. `docs/querying.md`
5. `docs/operations.md`
6. `docs/reference-implementation.md`
7. `docs/migration.md`

## 许可证

MIT
