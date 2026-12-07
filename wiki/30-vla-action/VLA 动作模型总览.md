---
title: "VLA 动作模型总览"
entity_type: concept
domains: [vla-action]
confidence: medium
sources:
  - { name: "RT-1", ref: "arXiv:2212.06817", date: "2022-12", type: paper }
  - { name: "RT-2", ref: "arXiv:2307.15818", date: "2023-07", type: paper }
  - { name: "OpenVLA", ref: "arXiv:2406.09246", date: "2024-06", type: paper }
  - { name: "π0", ref: "arXiv:2410.24164", date: "2024-10", type: paper }
  - { name: "Diffusion Policy", ref: "arXiv:2303.04137", date: "2023-03", type: paper }
  - { name: "VLA-Handbook vla-core / diffusion-flow", ref: "https://github.com/sou350121/VLA-Handbook", date: "2026-10", type: repo }
tags: [vla, action-generation, policy]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[Robot-Use Agent 总览]]", "[[Sense-Plan-Act 循环]]", "[[端到端 VLA vs 分层 Agent+技能库]]", "[[开源机器人 Agent 栈与前沿动向]]"]
---

# VLA 动作模型总览

> Vision-Language-Action：一个模型吃进图像+语言，直接输出机器人动作（轨迹 chunk 或动作 token）。

## 一句话结构

输入（视觉 + 语言）→ Backbone（多为 VLM）→ Action Head → 机器人动作。
演化主线：RT-1（Transformer + 离散动作）→ RT-2（VLM 直接吐 token 动作）→ OpenVLA（开源）→ π0（Flow Matching 动作头）。

## 动作生成三范式

| 范式 | 代表 | 机制 | 取舍 |
|---|---|---|---|
| 离散 Token | RT-1 / RT-2 / OpenVLA | 动作量化成 token，自回归解码 | 复用 LLM 架构；精度/频率受限 |
| Diffusion | Diffusion Policy | 去噪生成动作 chunk | 多模态分布建模好；推理步数影响实时 |
| Flow Matching | π0 | 概率路径/速度场一步或几步采样 | 训练稳、推理快；实现细节需核对 |

> ⚠️ 不要把某个模型的采样步数/控制频率推广为整类方法的保证；以具体实现与实验条件为准。

## 在 robot-use-agent 里的位置

VLA 通常充当 [[Sense-Plan-Act 循环]] 中「快执行」的动作头：吃高层目标或原始观测，输出低层动作。
与「LLM 规划 + 技能库」的关系是选型与交汇，详见 [[端到端 VLA vs 分层 Agent+技能库]]。

## 复现入口（口径提醒）

- 关注：action chunking、state/proprioception 归一化、action space 维度对齐、控制频率。
- shape 校验和关键超参比「看摘要」更重要——这也是 VLA-Handbook 的整理取向。

## 未验证项

- 各 VLA 的跨具身/零样本泛化能力差异大，需按具体模型与 benchmark 回查原文，勿一概而论。

## See Also
[[Robot-Use Agent 总览]] · [[Sense-Plan-Act 循环]] · [[端到端 VLA vs 分层 Agent+技能库]] · [[开源机器人 Agent 栈与前沿动向]]
