---
title: "Dashboard"
entity_type: overview
domains: [meta]
updated: 2026-12-06
---

# Dashboard — 知识库总览

主题：**Robot-Use Agent（机器人使用智能体全景）** · 语言：中英混合 · 方法：[[SCHEMA]]（Karpathy LLM Wiki）

## 统计（2026-12-06）

| 指标 | 数值 |
|---|---|
| 文章数 | 11 |
| 主题目录 | 9 个（全部已建种子文章） |
| 原始素材 (raw/) | 0 |
| 待深入 | 各主题目录内的细分文章、80-frontier 的独立 event 页 |

## 按实体类型

- overview ×1：[[Robot-Use Agent 总览]]
- concept ×6：[[Sense-Plan-Act 循环]] · [[LLM 任务规划与分解]] · [[VLA 动作模型总览]] · [[技能库与 Robot API]] · [[世界模型与长程记忆]] · [[操作与移动：从抓取到全身控制]]
- pattern ×2：[[Code-as-Policy]] · [[Sim-to-Real 与评测口径]]
- comparison ×1：[[端到端 VLA vs 分层 Agent+技能库]]
- tool ×1：[[开源机器人 Agent 栈与前沿动向]]

## 快速导航

- 首次上手：[[Robot-Use Agent 总览]] 的「建议阅读顺序」
- 完整文章目录：[[Concept Index]]
- 资料↔文章映射：[[Source Index]]
- 操作历史：[[log]]

## 知识缺口（建议下一步 Ingest / Compile）

1. 把 80-frontier 里的 event（Helix、π0、RDT2-UMI 等）拆成独立 entity 页。
2. 各主题目录补细分概念：如 [[世界模型与长程记忆]] 下的 scene graph / latent rollout 专页。
3. 正式 ingest：把上述论文 PDF/正文落入 `raw/`，再回填 `Source Index` 的 raw 路径映射。
4. 可选：增加 `person` 实体页（Physical Intelligence、Figure、StanfordChelsea Finn 团队等）。

> 驱动方式见根目录 `SKILL.md`：`ingest → compile → query → lint`。
