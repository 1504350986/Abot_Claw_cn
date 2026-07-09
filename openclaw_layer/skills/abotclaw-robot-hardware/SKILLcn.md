# openclaw_layer/skills/abotclaw-robot-hardware/SKILLcn.md

---
name: abotclaw-robot-hardware
description: Piper、Unitree G1 和 Unitree Go2 的硬件角色、本体边界和任务适配指导。当决定哪个机器人应处理任务时、当推理本体约束时、或当在技能中记录机器人特定假设时使用。
---

# AbotClaw 机器人硬件

## Piper

使用 Piper 进行稳定的本地操作、重复拾取/放置和工作台式动作。

## Unitree G1

使用 G1 进行人体尺度交互、直立可达性和受益于人形本体的任务。

## Unitree Go2

使用 Go2 进行移动、侦察、巡检、检验和场景获取。

## 决策规则

选择本体自然适合任务的机器人。当更简单的机器人更安全可靠时，不要选择更"强大"的机器人。

## 技能要求

每个面向机器人的技能应说明目标机器人和对传感器、工作空间和监督的假设。
