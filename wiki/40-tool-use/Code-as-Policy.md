---
title: "Code-as-Policy"
entity_type: pattern
domains: [tool-use, task-planning]
confidence: high
sources:
  - { name: "Code as Policies", ref: "arXiv:2209.07753", date: "2022-09", type: paper }
  - { name: "Voyager", ref: "arXiv:2305.16444", date: "2023-05", type: paper }
tags: [pattern, code-generation, control-flow, llm]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[技能库与 Robot API]]", "[[LLM 任务规划与分解]]", "[[Sense-Plan-Act 循环]]"]
---

# Code-as-Policy

> 让 LLM 直接生成程序，用代码承载循环/条件/坐标变换，再在运行时调用感知与控制原语。

## 适用场景

- 任务含**结构化控制流**：重复 N 次、遍历物体、if/else 分支、空间关系推理。
- 需要可复用、可调试的中间产物（代码比一串自然语言步骤更确定）。

## 结构

```
LLM  ──生成──>  policy code
                    │  调用
                    v
   perceiving / controller / skill APIs   (见 [[技能库与 Robot API]])
```

代码里出现的 `get_object_pc`、`Place`、`On`、`above` 等，是预先提供的感知与约束原语。

## 步骤

1. 给 LLM 一份原语/技能签名文档（含参数与语义）。
2. Prompt 要求输出可执行 Python（或 DSL），禁止裸关节角。
3. 运行时执行；异常/失败回灌触发重写（Inner Monologue 式）。
4. 成功程序可存入技能库复用（Voyager 式）。

## 坑

- **幻觉原语**：LLM 调用不存在的函数 → 必须给严格 schema 并校验。
- **数值控制**：让代码直接写精确轨迹易碎 → 把数值精度交给底层原语/策略。
- **沙箱安全**：执行前静态检查 + 运行时限位，避免危险动作。

## 何时不用

高动态、强接触、需要毫秒级反馈的任务，代码层调度频率不够 → 交给 [[VLA 动作模型总览]] 类端到端策略闭环。

## See Also
[[技能库与 Robot API]] · [[LLM 任务规划与分解]] · [[Sense-Plan-Act 循环]]
