---
name: robot-use-agent-wiki
description: Maintain a Karpathy-style LLM Wiki on the "Robot-Use Agent" (机器人使用智能体) topic. Use when the user wants to ingest a source, compile/answer questions, or lint this knowledge base, or says "按 Karpathy 方法维护本知识库". Drives the raw→wiki→outputs→log pipeline in this repo.
version: 1.0.0
---

# Robot-Use Agent Wiki — Skill

驱动本仓库的知识库四阶段流水线。LLM 是写手，用户是主编：**你 steer，LLM write**。
规则细节见 [`wiki/SCHEMA.md`](wiki/SCHEMA.md)；方向见 [`purpose.md`](purpose.md)。

## 铁律 (Iron Rules)
1. `raw/` 不可变：只读，不就地编辑；来源更新时重新 ingest。
2. `log.md` 仅追加：每阶段结束追加一条，不改历史。
3. 先读 `purpose.md` + `wiki/index/Concept Index.md` 对齐，再动手（渐进加载，省 token）。
4. 回答本库问题时先定位已有文章再作答，并引用 `[[文章]]`，不凭空作答。
5. 写入 wiki 前按 entity_type 先做结构化分析；更新已有文章用 Current/Proposed/Reason/Source 逐条 Diff。
6. **反链审计不可跳过**：写完扫描被链文章，补上 `## See Also` 回链。
7. 来源可追溯：每篇 frontmatter 必填 `sources[]`；删除源时级联清理引用。
8. 诚实标注：区分「作者结果 / 本文分析 / 未验证项」；多来源矛盾并列写 Counter-Arguments，`confidence` 不夸大。

## 命令

### init（已执行，重建时复用）
建目录骨架：`raw/_inbox · wiki/{index,<topics>} · outputs/{queries,reports}`，写 purpose/SCHEMA/log 与三级索引。幂等：缺则补，存在跳过。

### ingest  <url | file | pasted-text>
1. 原样存入 `raw/_inbox/YYYY-MM-DD_slug.md`，记来源类型与 SHA256（命中已有哈希则跳过）。
2. 分类：判定涉及的 entity_type（overview/concept/pattern/comparison/tool/event/person）与 `domains`。
3. 在 [[log]] 追加一条 ingest。
   > ingest 只做采集与分类，不写正文。

### compile  <主题或文章名>
1. 读相关 raw + 现有 wiki（先索引后全文）。
2. 结构化分析：抽取实体、与已有文章的矛盾/关联、应归入哪个 `wiki/<topic>/`。
3. 按 [[SCHEMA]] 的 entity_type 章节模板写正文；frontmatter 填全（含 `sources[]`、`confidence`）。
4. 同步 `wiki/index/Concept Index.md`（Unicode 字母序）、`wiki/index/Source Index.md`。
5. 反链审计 + 更新目标文章。
6. [[log]] 追加 compile 记录。

### query  <自然语言问题>
1. 在 `wiki/` 检索命中文章（标题优先 → 关键词 → 去泛词搜正文）。
2. 基于已有文章综合作答，末尾 cite `[[文章]]`；缺口处标「未覆盖」。
3. 结果存 `outputs/queries/`；优质回答用 promote 转成正式文章（回填复利）。

### promote
把 `outputs/queries/` 里被标记的优质回答，按 entity_type 编译进 `wiki/<topic>/`，更新索引与反链。

### lint
检查并（仅索引类）自动修复：
1. 索引一致性：Concept Index ↔ 实际文章双向齐全。
2. 链接目标存在性：所有 `[[X]]` 有对应文章。
3. 双向链接对称：报告「意向性单向」供人判断。
4. frontmatter/来源：entity_type、sources[]、confidence 完整。
5. 孤儿页 / 知识缺口：建议下一篇 compile 的主题。
报告写 `outputs/reports/`，[[log]] 追加。

## 目录约定
```
raw/_inbox/  wiki/<NN-topic>/<文章>.md  wiki/index/{Dashboard,Concept Index,Source Index}.md
wiki/SCHEMA.md  wiki/log.md  purpose.md  outputs/{queries,reports}/
```
主题目录：00-overview · 10-agent-arch · 20-task-planning · 30-vla-action · 40-tool-use ·
50-world-memory · 60-manipulation · 70-sim-real-eval · 80-frontier。

## 用法示例
- `ingest https://arxiv.org/abs/2410.24164`
- `compile 世界模型与长程记忆`
- `query 端到端 VLA 和分层 agent 各自的优劣？`
- `lint`

## 安全边界
对 `wiki/` 已有文件的修改（除 init/ingest/compile 端到端验证场景外）先告知用户；
`raw/`、`outputs/` 由流程管理；不删除用户素材，删除走可恢复回收。
