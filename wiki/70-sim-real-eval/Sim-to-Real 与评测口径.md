---
title: "Sim-to-Real 与评测口径"
entity_type: pattern
domains: [sim-real-eval, manipulation]
confidence: medium
sources:
  - { name: "Domain Randomization", ref: "arXiv:1703.06907", date: "2017-03", type: paper }
  - { name: "LIBERO benchmark", ref: "arXiv:2306.03310", date: "2023-06", type: paper }
  - { name: "SimVLA", ref: "https://github.com/sou350121/VLA-Handbook", date: "2026", type: repo }
  - { name: "VLA-Handbook deployment（采集/同步/选型）", ref: "https://github.com/sou350121/VLA-Handbook", date: "2026-10", type: repo }
tags: [pattern, sim2real, evaluation, checklist, data-collection]
created: 2026-12-06
updated: 2026-12-06
see_also: ["[[VLA 动作模型总览]]", "[[操作与移动：从抓取到全身控制]]", "[[世界模型与长程记忆]]", "[[技能库与 Robot API]]"]
---

# Sim-to-Real 与评测口径

> 把「仿真/训练里能用」变成「真机稳定能用」的工程套路与读评测的正确姿势。

## 适用场景
训练出 [[VLA 动作模型总览]] / 操作策略后上真机；或评估一个第三方结果是否可信。

## Sim-to-Real 断点（最常见的坑）

| 断点 | 现象 | 对策 |
|---|---|---|
| 感知差 | 仿真纹理/光照与真机不同 | 域随机化、真实数据微调、相机标定 |
| **多模态同步** | 相机/本体/触觉时间戳错位 | 硬件同步 + 时间戳对齐校验（采集验收第一步） |
| 动作空间对齐 | 归一化/维度/坐标系不一致 | 对齐 action space、检查 shape 口径 |
| 动力学/接触 | 摩擦、间隙、延迟未建模 | system identification、延迟注入 |
| 控制频率 | 仿真步频 ≠ 真机 | 以真机控制环频率为准做推理节流 |

> 多模态同步、Sim2Real 断点、动作空间对齐、触觉/灵巧手选型——这些「脏活」正是 VLA-Handbook 强调工程细节的原因。

## 评测口径：怎么读一个分数
1. **成功率还是别的？** 任务数、episode 数、seed 数、是否含未见物体/场景。
2. **数据集与分布**：训练/评测是否同分布，有无跨具身/零样本设定。
3. **baseline 是否同条件**：控制频率、算力、示教量是否对齐。
4. **可复现入口**：有无脚本、权重、超参与 shape 校验说明。

## 数据采集 checklist（上真机前）
- 同步核对（时间戳/丢帧）→ 动作连续性/限幅 → 去重 → 标注有效规模（≠ 原始帧数）→ 实测训练收益。

## 何时不用仿真
强接触、柔性物体、视障依赖触觉的任务，纯 sim 迁移差 → 直接小批量真机示教更划算，见 [[操作与移动：从抓取到全身控制]]。

## Counter-Arguments
- 「仿真里刷高分」不等于真机可用；也有观点认为大规模仿真 + sim-to-real 才是可扩展主路径。两边都要看具体 benchmark 与硬件设定，勿一概而论。

## See Also
[[VLA 动作模型总览]] · [[操作与移动：从抓取到全身控制]] · [[世界模型与长程记忆]] · [[技能库与 Robot API]]
