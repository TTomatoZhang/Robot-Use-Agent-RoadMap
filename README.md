# Robot-Use Agent Wiki

> 让智能体「使用」机器人的全景知识库。方法采用 **Karpathy LLM Wiki 模式**，
> 主题划分与「工程实战 + 可回查」定位参考 [VLA-Handbook](https://github.com/sou350121/VLA-Handbook)。
> 语言：中英混合（术语保留英文）。

## 这是什么

一个**持续复利增长**的个人知识库，不是一次性问答。LLM 把素材编译成结构化、双向链接的 wiki 页，
每次新增来源或提问都让知识更厚实。当前阶段：**完整骨架 + 11 篇种子文章 + 驱动用 SKILL.md**。

## 目录结构

```
rua/
├── purpose.md          # 知识库灵魂：目标 / 核心问题 / 范围 / 演进论点
├── SKILL.md            # 驱动契约：init/ingest/compile/query/lint（给 Agent 用）
├── README.md           # 本文件
├── raw/                # 不可变原始素材（_inbox = 待 ingest 队列）
├── wiki/
│   ├── SCHEMA.md       # frontmatter 规范 + 四阶段操作规程
│   ├── log.md          # 仅追加操作日志
│   ├── index/          # 三级索引：Dashboard / Concept Index / Source Index
│   └── <NN-topic>/     # 主题目录（见下）
└── outputs/            # queries/ 查询暂存 · reports/ Lint 报告
```

| 主题目录 | 内容 |
|---|---|
| 00-overview | 全库总览与主题地图 |
| 10-agent-arch | Sense-Plan-Act 控制回路 |
| 20-task-planning | LLM 任务规划与分解 |
| 30-vla-action | VLA 动作模型 + 架构选型 |
| 40-tool-use | 技能库 / Robot API / Code-as-Policy |
| 50-world-memory | 世界模型 / 长程记忆 |
| 60-manipulation | 操作 / 移动 / 灵巧手 |
| 70-sim-real-eval | Sim-to-Real / 评测口径 |
| 80-frontier | 开源栈与前沿动向 |

## 从哪开始读

1. [`wiki/index/Dashboard.md`](wiki/index/Dashboard.md) — 总览与统计
2. [`wiki/00-overview/Robot-Use Agent 总览.md`](wiki/00-overview/Robot-Use%20Agent%20总览.md) — 主题地图与阅读顺序
3. 按 Concept Index 逐篇深入

## 怎么用（四阶段）

```
Ingest  → 把文章/PDF/链接丢进 raw/_inbox/
Compile → 按 SCHEMA 的 entity_type 编译进 wiki/<topic>/，同步索引与反链
Query   → 对 wiki 提问，优质回答 promote 成正式文章
Lint    → 查索引一致性 / 链接 / 孤儿页，报告进 outputs/reports/
```

详见 [`wiki/SCHEMA.md`](wiki/SCHEMA.md)。在支持 SKILL.md 的 Agent 里说「按 Karpathy 方法维护本知识库」即可。

## 状态

- 9 个主题目录均已建种子文章（共 11 篇）；`raw/` 待正式 ingest 后回填资料映射。
- 前沿内容更新快——文章里的「未验证项」与 `confidence` 字段是有意保留的诚实标注，回查原文为准。

License: 结构参考 CC BY 4.0 的 VLA-Handbook 与 Karpathy LLM Wiki 理念。
