---
title: "SCHEMA — 编写与操作规程"
entity_type: overview
domains: [meta]
updated: 2026-12-06
---

# SCHEMA.md — frontmatter 规范与四阶段操作规程

本 wiki 采用 Andrej Karpathy 提出的 **LLM Wiki** 模式：LLM 写、人导（steer），每个回答复利沉淀。
方法参考 VLA-Handbook 的主题目录组织与「工程实战 + 可回查」定位。

## 目录语义 (read/write zones)

| 区域 | 性质 | 谁写 |
|---|---|---|
| `raw/_inbox/` | 不可变原始素材（待 ingest） | 人投喂，LLM 只读 |
| `wiki/<topic>/` | 编译后的知识页 | LLM（人确认后） |
| `wiki/index/` | 三级索引：Dashboard / Concept Index / Source Index | 增删文章时同步 |
| `outputs/queries/` `outputs/reports/` | 查询暂存 / Lint 报告 | LLM |
| `log.md` | 仅追加操作日志 | 每阶段后追加 |

设计原则：`raw/` 不可变；`log.md` 仅追加；`purpose.md` 锚定方向；**先分类再提取**；编译前先分析；
**反链审计不可跳过**；更新用结构化 Diff（Current/Proposed/Reason/Source）；来源可追溯；缺口驱动研究。

## 7 种实体类型 (entity_type)

| 类型 | 适用 | 必需章节 |
|---|---|---|
| `overview` | 领域/子领域总览 | 定位 / 地图 / 阅读顺序 / 与其他 overview 的关系 |
| `concept` | 抽象概念/算法/范式 | 一句话定义 / 直觉 / 机制 / 取舍 / 关键工作 / 未验证项 |
| `pattern` | 方法论/流程/最佳实践 | 适用场景 / 结构 / 步骤 / 坑 / 例子 |
| `comparison` | 多方案对比 | 对比维度表 / 何时选 A/B / 证据 / 反论 |
| `tool` | 框架/平台/硬件栈 | 用途 / 入口 / 关键参数 / 版本口径 / 替代 |
| `event` | 发布/突破/历史节点 | 事实 / 时间 / 影响 / 来源与日期 |
| `person` | 人物/团队/组织 | 角色 / 贡献 / 关联工作 |

## YAML frontmatter 规范

```yaml
---
title: "文章标题（与文件名/正文 H1 一致）"
entity_type: concept          # 上表之一
domains: [vla-action, agent-arch]  # 可跨多个主题目录的 slug
confidence: medium            # high / medium / low（综合多来源可升，单一未复现可降）
sources:                      # 可追溯：URL / 论文 / VLA-Handbook 路径 / 社区条目 + 日期
  - { name: "RT-2", ref: "arXiv:2307.15818", date: 2023-07, type: paper }
tags: [vla, robot-agent]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[Sense-Plan-Act 循环]]", "[[VLA 动作模型总览]]"]
---
```

- `sources[]` 是删除级联、更新溯源、Query 引用的基础，务必填。
- `confidence: high` 仅用于多来源交叉或官方一手资料；把「作者报告结果 / 本文分析 / 未验证项」分开写。

## 正文规范

- H1 = 标题；开头一句话定义（≤60 字）。
- 每段 ≤150 字；用具体数字/口径而非「很多/大量」。
- 末尾 `## See Also` 用 `[[文章名]]` 双向链接；写完做反链审计（被链到的页要回链）。
- 综合 3+ 来源的文章加 `## Counter-Arguments` 段，防偏见累积。

## 四阶段流水线 (Ingest → Compile → Query → Lint)

1. **Ingest**：素材进 `raw/_inbox/`（按 `YYYY-MM-DD_slug.md`），分类来源/实体类型，SHA 去重。
2. **Compile**：先结构化分析（实体、矛盾、关联），再按 entity_type 章节写 `wiki/<topic>/`，同步索引与反链。
3. **Query**：对 wiki 提问 → 存 `outputs/queries/`，优质回答 promote 成正式文章（回填复利）。
4. **Lint**：查缺补漏——索引一致性、链接目标存在性、双向对称、置信度与来源、孤儿页、建议新文章 → `outputs/reports/`。

每阶段结束在 [[log]] 追加一条。
