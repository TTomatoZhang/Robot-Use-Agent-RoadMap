---
title: "端到端 VLA vs 分层 Agent+技能库"
entity_type: comparison
domains: [vla-action, agent-arch, task-planning]
confidence: medium
sources:
  - { name: "RT-2 / π0（端到端代表）", ref: "arXiv:2307.15818; arXiv:2410.24164", date: "2023-2024", type: paper }
  - { name: "SayCan / Code as Policies（分层代表）", ref: "arXiv:2204.01691; arXiv:2209.07753", date: "2022", type: paper }
  - { name: "Figure Helix（双系统）", ref: "https://www.figure.ai/news/helix", date: "2025-02", type: blog }
tags: [comparison, architecture, tradeoff]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[VLA 动作模型总览]]", "[[LLM 任务规划与分解]]", "[[技能库与 Robot API]]", "[[Sense-Plan-Act 循环]]", "[[Robot-Use Agent 总览]]"]
---

# 端到端 VLA vs 分层 Agent+技能库

> Robot-Use Agent 的核心架构选型：一个大模型直接出动作，还是 LLM 规划 + 封装技能？

## 对比维度

| 维度 | 分层 Agent + 技能库 | 端到端 VLA |
|---|---|---|
| 决策者 | LLM 出子任务/代码，低层执行 | 单一模型吃观测吐动作 |
| 控制频率 | 低层独立，高 | 受推理频率限制 |
| 长程/常识泛化 | 强（LLM 语义先验） | 受训练分布约束 |
| 强接触/高频操作 | 接口层难覆盖 | 强（联合建模感知-动作） |
| 可解释/可干预 | 高 | 低 |
| 数据成本 | 低（复用现成技能） | 高（真机示教） |
| 调试 | 逐技能定位 | 端到端难归因 |
| 代表 | SayCan / Code as Policies | RT-2 / OpenVLA / π0 |

## 何时选哪个

- **选分层**：任务长程、语义复杂、已有可靠低层技能、需要可干预/可审计。
- **选端到端 VLA**：短时程、依赖高频闭环与接触、有大规模同分布示教数据。
- **实际趋势：交汇**。双系统（slow LLM 规划 + fast VLA 动作头，如 Helix S1/S2）把两者缝进一个 [[Sense-Plan-Act 循环]]。

## 证据与口径

- 上述取舍来自各自论文设定与社区复现，**非统一评测下的结论**；跨 benchmark 比较需谨慎。
- 「谁更强」高度依赖任务、数据与算力，不存在无条件赢家。

## Counter-Arguments

- 反方一：端到派认为分层接口是信息瓶颈，动作-感知联合建模上限更高。
- 反方二：分层派认为 VLA 缺长程推理与可干预性，且真机数据采集成本不可持续。
- 现状：两类都在吸收对方优点（VLA 加规划头/世界模型，分层把 VLA 当技能调用）。

## See Also
[[VLA 动作模型总览]] · [[LLM 任务规划与分解]] · [[技能库与 Robot API]] · [[Sense-Plan-Act 循环]] · [[Robot-Use Agent 总览]]
