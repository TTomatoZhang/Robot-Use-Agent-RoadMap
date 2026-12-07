---
title: "Robot-Use Agent 总览"
entity_type: overview
domains: [overview, agent-arch]
confidence: medium
sources:
  - { name: "VLA-Handbook (主题结构参考)", ref: "https://github.com/sou350121/VLA-Handbook", date: 2026-10, type: repo }
  - { name: "Karpathy LLM Wiki 模式", ref: "https://karpathy.bearblog.dev/", date: 2024, type: essay }
tags: [robot-agent, embodied-ai, overview]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[Sense-Plan-Act 循环]]", "[[LLM 任务规划与分解]]", "[[VLA 动作模型总览]]", "[[技能库与 Robot API]]", "[[端到端 VLA vs 分层 Agent+技能库]]"]
---

# Robot-Use Agent 总览

> 让智能体（agent）「使用」机器人完成任务：从语言意图到物理动作的端到端系统。

## 定位

Robot-Use Agent 研究的是 **agent 如何驱动机器人**：把「把桌上红色积木放进盒子」这类模糊指令，
变成感知、规划、动作、反馈的闭环。它横跨两条正在交汇的技术路线——
**分层 agent（LLM 规划 + 技能库/Robot API）** 与 **端到端 VLA（一个大模型直接出动作）**。

## 主题地图

| 子领域（目录） | 回答什么问题 | 入口文章 |
|---|---|---|
| 10-agent-arch | 整体控制回路长什么样 | [[Sense-Plan-Act 循环]] |
| 20-task-planning | 任务怎么分解、怎么反思 | [[LLM 任务规划与分解]] |
| 30-vla-action | 动作怎么直接生成 | [[VLA 动作模型总览]] |
| 40-tool-use | 技能/API/代码怎么调 | [[技能库与 Robot API]] · [[Code-as-Policy]] |
| 50-world-memory | 状态/记忆/世界模型 | [[世界模型与长程记忆]] |
| 60-manipulation | 操作/移动/灵巧手 | [[操作与移动：从抓取到全身控制]] |
| 70-sim-real-eval | 仿真→真机→评测 | [[Sim-to-Real 与评测口径]] |
| 80-frontier | 开源栈与前沿动向 | [[开源机器人 Agent 栈与前沿动向]] |

## 建议阅读顺序

1. [[Sense-Plan-Act 循环]] 建立全局回路；
2. [[LLM 任务规划与分解]] 看「慢思考」怎么拆任务；
3. [[VLA 动作模型总览]] 看「快执行」怎么出动作；
4. [[技能库与 Robot API]] + [[Code-as-Policy]] 看两者如何衔接；
5. [[端到端 VLA vs 分层 Agent+技能库]] 形成选型判断。

## 与其他 overview 的关系

本 overview 是全库根节点；各主题目录的 overview 待逐步 ingest 后挂到这里。
定位与「可回查、标注来源与未验证项」的风格承接 [[开源机器人 Agent 栈与前沿动向]]。
