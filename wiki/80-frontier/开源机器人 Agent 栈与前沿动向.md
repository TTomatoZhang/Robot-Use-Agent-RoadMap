---
title: "开源机器人 Agent 栈与前沿动向"
entity_type: tool
domains: [frontier, vla-action, tool-use]
confidence: low
sources:
  - { name: "LeRobot (Hugging Face)", ref: "https://github.com/huggingface/lerobot", date: "2026", type: repo }
  - { name: "OpenVLA", ref: "https://openvla.github.io/", date: "2024-06", type: repo }
  - { name: "ROS 2", ref: "https://www.ros.org/", date: "2026", type: tool }
  - { name: "ALOHA / Mobile ALOHA / ALOHA Unleashed", ref: "https://aloha-policy.github.io/", date: "2024", type: paper }
  - { name: "VLA-Handbook (持续跟踪入口)", ref: "https://github.com/sou350121/VLA-Handbook", date: "2026-10", type: repo }
tags: [tool, open-source, frontier, tracking]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[VLA 动作模型总览]]", "[[技能库与 Robot API]]", "[[Robot-Use Agent 总览]]"]
---

# 开源机器人 Agent 栈与前沿动向

> 复现/选型入口：常用开源栈、用途、关键口径，以及怎么持续跟踪这个快速变化的领域。

## 常用开源栈（tool 实体）

| 名称 | 用途 | 入口/关注点 | 版本口径 |
|---|---|---|---|
| **LeRobot** | 数据集格式 + 训练/推理框架（ACT/Diffusion/Pi0 等） | GitHub huggingface/lerobot | 迭代快，按 commit/tag |
| **OpenVLA** | 开源 7B VLA 权重 + 微调栈 | openvla.github.io | 关注 action head（离散 vs OFT） |
| **ROS 2** | 机器人中间件/接口层，做 [[技能库与 Robot API]] 的底座 | ros.org | 发行版（Humble/Jazzy…）差异大 |
| **ALOHA / Mobile ALOHA** | 双臂/移动操作数据+ACT 训练范式 | aloha-policy.github.io | 硬件 BOM 不在本 wiki 深入 |

> ⚠️ 前沿模型与硬件频繁更新，本表只给入口与「核对版本」的提醒，参数一律回原文。

## 前沿动向（event 待拆分为独立页）

- **双系统 VLA**：Figure Helix（S1/S2），把 LLM 规划与高频动作策略缝合。见 [[端到端 VLA vs 分层 Agent+技能库]]。
- **Flow Matching 动作头**：π0 系列，提升训练稳定性与推理频率。见 [[VLA 动作模型总览]]。
- **数据采集路线**：手持/第一视角/自动真机/触觉多模态——口径见 VLA-Handbook deployment 专题。
- **世界模型 × VLA**：用预测模型做零样本策略（WAM / DreamZero 一类），属 50-world-memory，待 ingest。

## 怎么持续跟踪（承接 Karpathy 流程）

把新论文/发布/踩坑**先 Ingest 进 `raw/`**，再 Compile 成独立 event/tool 页，同步 [[Concept Index]] 与 [[Source Index]]。
VLA-Handbook 的 PULSE/双周报告可作为选题信号源，但结论需回到引用原文核对。

## 未验证项

- 本表「版本口径」栏多为占位，具体 commit/参数需在实际复现时填写，不要当作已核实事实。

## See Also
[[VLA 动作模型总览]] · [[技能库与 Robot API]] · [[Robot-Use Agent 总览]]
