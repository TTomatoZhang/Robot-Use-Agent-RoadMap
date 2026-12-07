---
title: "Sense-Plan-Act 循环"
entity_type: concept
domains: [agent-arch]
confidence: high
sources:
  - { name: "ReAct", ref: "arXiv:2210.03629", date: "2022-10", type: paper }
  - { name: "Inner Monologue", ref: "arXiv:2207.05608", date: "2022-07", type: paper }
  - { name: "SayCan", ref: "arXiv:2204.01691", date: "2022-04", type: paper }
tags: [agent, control-loop, closed-loop]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[Robot-Use Agent 总览]]", "[[LLM 任务规划与分解]]", "[[VLA 动作模型总览]]", "[[技能库与 Robot API]]"]
---

# Sense-Plan-Act 循环

> 机器人 agent 的基本控制回路：感知世界 → 规划下一步 → 执行动作 → 读取反馈。

## 直觉

把它想成人干活：先看一眼（Sense），想一想下一步做什么（Plan），动手（Act），再确认结果对不对、纠正。
LLM/agent 的价值主要在 **Plan**，以及把执行反馈喂回去做 **闭环修正**（Inner Monologue / ReAct）。

## 机制

- **Sense**：多模态观测（RGB/深度/本体感知/触觉）→ 结构化状态或场景描述。
- **Plan**：LLM 生成子任务序列、可执行代码、或高层动作 token。见 [[LLM 任务规划与分解]]。
- **Act**：交给动作策略（技能/低层控制/VLA 头）执行。见 [[技能库与 Robot API]]、[[VLA 动作模型总览]]。
- **Feedback**：成功/失败信号、场景变化回灌，触发重规划。

两种典型耦合方式：
1. **慢-快分层**：LLM 低频出高层目标（~Hz 或更低），专门策略高频出关节/末端指令（几十~上百 Hz）。代表：Figure Helix 的 S1/S2 双系统。
2. **统一模型**：一个 VLA 直接吃观测吐动作，回路在模型内部闭环。

## 取舍

| 维度 | 分层（回路里 LLM 只规划） | 统一 VLA |
|---|---|---|
| 控制频率 | 高（低层独立） | 受模型推理频率限制 |
| 可解释/可干预 | 强（子任务级） | 弱 |
| 泛化到未见长任务 | 依赖 LLM 常识 | 依赖训练分布 |
| 工程复杂度 | 接口/标定成本高 | 数据/算力成本高 |

## 未验证项

- 双系统之间的「handoff 频率」各家口径不一，需回到具体实现核对；不要把一个模型的步数/频率推广到整类。

## See Also
[[Robot-Use Agent 总览]] · [[LLM 任务规划与分解]] · [[VLA 动作模型总览]] · [[技能库与 Robot API]]
