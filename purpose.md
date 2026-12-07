---
title: "Purpose — Robot-Use Agent Wiki"
entity_type: overview
domains: [meta]
updated: 2026-12-06
---

# purpose.md — 这个知识库的灵魂

> 每次 Ingest / Compile / Query / Lint 之前，LLM 先读本文件对齐方向。

## 目标 (Goal)

把「机器人使用智能体（Robot-Use Agent）」这一宽域主题，沉淀成一个**持续复利增长、可检索、可体检**的结构化 wiki。
不是把论文重新摘要一遍，而是整理**从概念到落地的入口、关键设计取舍、口径与未验证项**。

## 核心问题 (Core Questions)

1. 一个 LLM/Agent 如何「使用」机器人——从任务理解到动作执行的完整链路是什么？
2. 分层架构（Agent + 技能库/Robot API）与端到端（VLA）各在什么场景占优？
3. 规划、记忆、世界模型、工具调用这些 agent 能力，如何映射到物理执行？
4. 从仿真到真机的断点在哪里？评测口径怎么读？
5. 复现/选型时，每个工作的入口脚本、关键超参、适用边界是什么？

## 研究范围 (Scope)

**覆盖（in scope）**
- Agent 驱动机器人：Sense-Plan-Act 循环、任务规划与分解、Code-as-Policy
- VLA / 动作策略模型（π0、OpenVLA、RT-2 等）作为「动作头」的一支
- 工具调用 / 技能库 / Robot API / SDK（ROS 2、LeRobot 等）
- 世界模型、场景图、记忆与长程推理
- 操作与移动（manipulation / locomotion）、灵巧手、跨具身
- Sim-to-Real、数据采集、评测基准
- 前沿模型与产业动向（作为 event / person / tool 实体）

**不深入（out / defer）**
- 纯 CV/NLP 通用模型细节 → 只保留与机器人执行相关的接口层
- 硬件 BOM/电路级设计 → 只到选型口径

## 演进论点 (Working Thesis)

当前主线：**「大模型负责意图与规划，专门策略负责动作闭环，中间用技能库/Robot API 解耦」**。
端到端 VLA 与分层 Agent 正在交汇（如双系统 fast/slow）。本 wiki 记录这一交汇的证据与争议，
而非给出统一结论——每篇文章标注 confidence 与 sources，矛盾并列保留。

## 风格约定 (Style)

- 语言：中英混合。术语、模型名、论文名保留英文（VLA、RT-2、π0、SayCan、Code as Policies），解释用中文。
- 目录名：英文 kebab-case，带数字前缀，便于排序与 grep。
- 文件内容遵循 [[SCHEMA]]；正文用 `[[双链]]`，来源写进 frontmatter `sources[]`。
- 遵循 Karpathy LLM Wiki 四阶段流水线：Ingest → Compile → Query → Lint（见 [[log]] 与 SCHEMA）。
