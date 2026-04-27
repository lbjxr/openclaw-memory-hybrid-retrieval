# 中文总览

这是一套面向 **Markdown 记忆/知识文件** 的本地优先 hybrid retrieval 方案。

它要解决的不是“全文搜索能不能搜到”，而是下面这类更真实的问题：

- 我只记得一个口语名，能不能稳定找到对应项目
- 我说的是自然语言，不是精确 slug，能不能召回正确记忆
- 我希望结果优先给我**具体证据文件**，而不是一堆泛文档
- 我需要一套能重建、能回归、能迁移的本地记忆检索链

---

## 这套方案的核心思路

不要把检索只押在一条链上。

而是拆成四层：

1. **向量检索**
   - 负责语义相关、改写、概念相近
2. **词法检索**
   - 负责精确项目名、别名、路径、标题、术语
3. **alias expansion**
   - 负责把“口语名 / 简称 / 习惯叫法”扩成更完整的检索提示
4. **融合排序**
   - 用 RRF 把 lexical + vector 结果合在一起
   - 再加一点 evidence-first 的轻量重排

一句话说：

> 不让向量检索单独背锅，也不让关键词检索单独硬撑。

---

## 为什么不是纯向量

纯向量检索通常会在这些场景变笨：

- 项目昵称
- 内部简称
- 精确 slug / 标识符
- 自然语言 + 精确术语混查

比如：

- “数据库项目”
- “AI数据库项目”
- 一个项目 slug
- 一个你平时口头才会说的简称

所以这类记忆系统，默认就应该做 **hybrid retrieval**。

---

## 当前推荐架构

### Source files

推荐至少覆盖：

- 长期记忆文件（例如 `MEMORY.md`）
- daily notes
- weekly summaries
- session notes
- topic notes

### Vector path

- 本地 embeddings 端点
- 一个稳定 embedding 模型
- chunk 级索引
- 文件 hash / chunk 复用

### Lexical path

- SQLite FTS5
- 文档级字段：
  - path
  - title
  - doc_type
  - headings
  - content
  - aliases

### Query path

- query normalization
- alias expansion
- lexical topN
- vector topN
- RRF 融合
- 轻量 rule bonus
- doc_type / freshness 轻权重

---

## 推荐的排序哲学

这套方案默认推荐：

> **证据优先，而不是摘要优先**

也就是说，面对事实型 query：

- 优先 daily / weekly / topic 这类更具体的证据文件
- 长期总结文件放在前几名，但不必永远压第一

这样结果更像“查事实”，不是只看摘要。

---

## 你应该先看哪些文档

如果你第一次接触这套方案，建议按这个顺序读：

1. [`architecture.md`](./architecture.md)
2. [`indexing.md`](./indexing.md)
3. [`querying.md`](./querying.md)
4. [`operations.md`](./operations.md)
5. [`migration.md`](./migration.md)
6. [`faq.md`](./faq.md)

---

## 迁移与部署建议

迁移时，优先迁这三类东西：

1. source files
2. retrieval scripts
3. alias expansion config

更稳的策略通常不是直接搬旧索引，而是：

> 迁 source + scripts，然后在目标机重建

这样能少很多环境绑定问题。

---

## 最小可用运维模型

一套成熟的 memory retrieval 系统，至少要有两个入口：

### 1. dirty-check / 增量入口

负责判断：

- source 文件有没有变
- alias 配置有没有变
- manifest / meta 是否缺失

### 2. full rebuild + verify

负责：

- 全量重建 vector
- 全量重建 lexical
- 跑一组核心回归 query
- 输出 summary

如果没有这两个入口，这套检索链迟早会烂掉。

---

## 适用范围

这套文档虽然以 OpenClaw 风格的记忆工作流为背景，但并不只适用于 OpenClaw。

它也适合：

- 任何本地 AI 助手
- 个人 Markdown 知识库
- 本地 RAG / memory 系统
- 需要 alias + lexical + vector 融合的轻量检索项目

---

## 下一步可以怎么用

如果你是来照着做的，最推荐的起点是：

1. 先读架构文档
2. 再看索引和查询文档
3. 最后按迁移文档在自己的机器上搭一版

如果你已经有自己的记忆系统，那最值得先借鉴的五个点是：

1. source files 分层清楚
2. vector / lexical 分层清楚
3. alias 独立配置
4. dirty-check 与 rebuild 入口清楚
5. 排序以“证据优先”为准
