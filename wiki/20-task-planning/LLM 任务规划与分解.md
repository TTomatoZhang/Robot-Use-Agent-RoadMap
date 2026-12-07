---
title: "LLM 任务规划与分解"
entity_type: concept
domains: [task-planning, agent-arch]
confidence: high
sources:
  - { name: "SayCan", ref: "arXiv:2204.01691", date: "2022-04", type: paper }
  - { name: "Code as Policies", ref: "arXiv:2209.07753", date: "2022-09", type: paper }
  - { name: "Inner Monologue", ref: "arXiv:2207.05608", date: "2022-07", type: paper }
  - { name: "Voyager", ref: "arXiv:2305.16444", date: "2023-05", type: paper }
tags: [planning, decomposition, affordance, llm]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[Sense-Plan-Act 循环]]", "[[Code-as-Policy]]", "[[技能库与 Robot API]]", "[[端到端 VLA vs 分层 Agent+技能库]]"]
---

# LLM 任务规划与分解

> 用 LLM 把高层指令拆成机器人可执行的子步骤，并在失败时重规划。

## 直觉

LLM 读过海量文本，知道「先打开抽屉才能放进去」这类常识因果。规划就是让 LLM 当「调度员」，
决定「此刻做哪个技能、按什么顺序」，而不是自己去算关节角。

## 三种主流机制

1. **可行性 + 效用打分（SayCan）**：对每个候选技能，值函数问「LLM 觉得该不该做」，affordance 模型问「机器人现在做得到吗」，两者相乘选下一步。
   —— 关键：把 LLM 的语义先验与机器人**可行性**结合，避免幻想做不到的动作。
2. **直接生成程序（Code as Policies）**：让 LLM 写代码，代码里调用感知/控制原语。见 [[Code-as-Policy]]。
   —— 适合循环、条件、坐标变换等结构化控制流。
3. **闭环语言反馈（Inner Monologue）**：把执行结果、场景描述用自然语言回灌，逐步引导重规划。
   —— 无需微调，靠 prompt 内的成功/失败信号纠错。

## 层次化与技能学习

- **Hierarchical**：LLM 出高层子目标，下层策略/技能执行。对应 [[Sense-Plan-Act 循环]] 的慢-快分层。
- **技能库自动增长（Voyager 式）**：把成功执行的程序存入 library，后续复用、组合。见 [[技能库与 Robot API]]。

## 取舍 / 常见坑

- 规划粒度太细 → 误差累积；太粗 → 低层无法承接。
- LLM 不知道机器人真实 affordance → 生成做不到的计划（SayCan 要解决的核心）。
- 长程任务的上下文与记忆管理，需要 50-world-memory 主题补齐（待 ingest）。

## See Also
[[Sense-Plan-Act 循环]] · [[Code-as-Policy]] · [[技能库与 Robot API]] · [[端到端 VLA vs 分层 Agent+技能库]]
