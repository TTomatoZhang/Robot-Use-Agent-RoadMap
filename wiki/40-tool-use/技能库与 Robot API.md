---
title: "技能库与 Robot API"
entity_type: concept
domains: [tool-use, agent-arch]
confidence: medium
sources:
  - { name: "SayCan (skill affordances)", ref: "arXiv:2204.01691", date: "2022-04", type: paper }
  - { name: "Voyager (skill library)", ref: "arXiv:2305.16444", date: "2023-05", type: paper }
  - { name: "Code as Policies", ref: "arXiv:2209.07753", date: "2022-09", type: paper }
tags: [skills, robot-api, abstraction, tool-use]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[LLM 任务规划与分解]]", "[[Code-as-Policy]]", "[[Sense-Plan-Act 循环]]", "[[端到端 VLA vs 分层 Agent+技能库]]"]
---

# 技能库与 Robot API

> 把机器人能力封装成「可被 agent 调用的技能/接口」，让 LLM 只关心调用什么、参数是什么。

## 直觉

这是「agent 使用机器人」最字面的那一层：机器人对外暴露一组 **tool / function**，
agent 像调用 API 一样调用 `pick(object)`、`open(drawer)`。分层架构的解耦点就在这里。

## 技能的抽象层级

- **原语级**：`move_to(pose)`、`grip(bool)` —— 直接映射控制/逆解。
- **参数化技能**：`pick(object_id)`、`place(obj, loc)` —— 内部含感知 + 规划 + 控制闭环。
- **任务级 / VLA 封装**：把一段 VLA 策略或 learned policy 包成一个 callable。见 [[VLA 动作模型总览]]。

## 设计要点

1. **可发现性**：给 LLM 清晰的 name + description + 参数 schema（function-calling / MCP 风格）。
2. **可行性反馈**：返回值要含成功/失败与原因，供重规划（呼应 [[LLM 任务规划与分解]] 的 affordance）。
3. **可增长**：Voyager 式——成功程序沉淀回技能库，逐步扩大能力边界。
4. **安全边界**：限位、力矩、速度上限由底层强制，不依赖 LLM 记得。

## 常见接口栈

ROS 2 topic/service/action、行为树（BT）、以及各家 SDK。
开源侧的统一训练/控制栈见 [[开源机器人 Agent 栈与前沿动向]]。

## 未验证项

- 「LLM 直接生成机器人底层控制指令」在实践中多被证伪——通常仍需一层 learned policy / 控制器兜底，接口层要诚实标注能力边界。

## See Also
[[LLM 任务规划与分解]] · [[Code-as-Policy]] · [[Sense-Plan-Act 循环]] · [[端到端 VLA vs 分层 Agent+技能库]]
