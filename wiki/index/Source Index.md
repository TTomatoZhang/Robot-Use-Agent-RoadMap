---
title: "Source Index"
entity_type: overview
domains: [meta]
updated: 2026-12-06
---

# Source Index — 资料 ↔ 文章映射

> 删除/更新某来源时，据此级联清理对应文章的 `sources[]` 与 `[[双链]]`。

| 来源 (name · type) | 引用它的文章 |
|---|---|
| SayCan · arXiv:2204.01691 · paper | [[Sense-Plan-Act 循环]] · [[LLM 任务规划与分解]] · [[技能库与 Robot API]] · [[端到端 VLA vs 分层 Agent+技能库]] |
| Inner Monologue · arXiv:2207.05608 · paper | [[Sense-Plan-Act 循环]] · [[LLM 任务规划与分解]] |
| ReAct · arXiv:2210.03629 · paper | [[Sense-Plan-Act 循环]] |
| Code as Policies · arXiv:2209.07753 · paper | [[LLM 任务规划与分解]] · [[技能库与 Robot API]] · [[Code-as-Policy]] · [[端到端 VLA vs 分层 Agent+技能库]] |
| Voyager · arXiv:2305.16444 · paper | [[LLM 任务规划与分解]] · [[技能库与 Robot API]] · [[Code-as-Policy]] |
| RT-1 · arXiv:2212.06817 · paper | [[VLA 动作模型总览]] |
| RT-2 · arXiv:2307.15818 · paper | [[VLA 动作模型总览]] · [[端到端 VLA vs 分层 Agent+技能库]] |
| OpenVLA · arXiv:2406.09246 · paper | [[VLA 动作模型总览]] · [[开源机器人 Agent 栈与前沿动向]] |
| π0 · arXiv:2410.24164 · paper | [[VLA 动作模型总览]] · [[端到端 VLA vs 分层 Agent+技能库]] |
| Diffusion Policy · arXiv:2303.04137 · paper | [[VLA 动作模型总览]] |
| Figure Helix · blog · 2025-02 | [[Sense-Plan-Act 循环]] · [[端到端 VLA vs 分层 Agent+技能库]] · [[开源机器人 Agent 栈与前沿动向]] |
| LeRobot · repo | [[开源机器人 Agent 栈与前沿动向]] |
| ROS 2 · tool | [[技能库与 Robot API]] · [[开源机器人 Agent 栈与前沿动向]] |
| ALOHA / Mobile ALOHA · paper/repo | [[开源机器人 Agent 栈与前沿动向]] · [[操作与移动：从抓取到全身控制]] |
| ACT / ALOHA · arXiv:2304.13766 · paper | [[操作与移动：从抓取到全身控制]] |
| Open X-Embodiment / RT-X · arXiv:2310.08864 · paper | [[操作与移动：从抓取到全身控制]] |
| Octo · arXiv:2405.12213 · paper | [[操作与移动：从抓取到全身控制]] |
| RDT-1B · arXiv:2410.07864 · paper | [[操作与移动：从抓取到全身控制]] |
| DreamerV3 · arXiv:2301.04104 · paper | [[世界模型与长程记忆]] |
| TD-MPC2 · arXiv:2310.06824 · paper | [[世界模型与长程记忆]] |
| V-JEPA · arXiv:2404.08471 · paper | [[世界模型与长程记忆]] |
| MemGPT · arXiv:2310.08560 · paper | [[世界模型与长程记忆]] |
| Domain Randomization · arXiv:1703.06907 · paper | [[Sim-to-Real 与评测口径]] |
| LIBERO benchmark · arXiv:2306.03310 · paper | [[Sim-to-Real 与评测口径]] |
| SimVLA · repo/paper | [[Sim-to-Real 与评测口径]] |
| VLA-Handbook · repo | [[Robot-Use Agent 总览]] · [[VLA 动作模型总览]] · [[开源机器人 Agent 栈与前沿动向]] · [[世界模型与长程记忆]] · [[Sim-to-Real 与评测口径]] |
| Karpathy LLM Wiki 模式 · essay | [[Robot-Use Agent 总览]] · [[SCHEMA]] |

> VLA-Handbook deployment 专题（数据采集/同步/选型）作为 [[Sim-to-Real 与评测口径]] 的结构参考。

## 说明

- 本批来源为**稳定公开文献/仓库**，作为骨架引用；具体超参与实验结果需按原文核对（各文章「未验证项」已标注）。
- 尚未使用 `raw/`：正式 ingest 后，来源应先在 `raw/` 留档，此表登记 `raw/` 路径 → 文章映射。
