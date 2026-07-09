# openclaw_layer/skills/abotclaw-robot-connection/SKILLcn.md

---
name: abotclaw-robot-connection
description: AbotClaw fleet 的机器人连接和可达性指导。当识别正确机器人 base URL、auth 方法、健康检查、最安全首次连接测试或调试 Piper、Unitree G1、Unitree Go2 为何无法连接时使用。
---

# AbotClaw 机器人连接

本技能负责连接和可达性。

它 **不** 负责完整 SDK 发现。当需要学习机器人实际使用方法时，使用 `abotclaw-sdk-discovery`。

## 覆盖的机器人

- Piper
- Unitree G1
- Unitree Go2

## 职责边界

本技能负责：

- 正确的 base URL
- auth 方法
- 健康检查或可达性测试
- 最安全首次连接测试
- 连接失败调试
- 任何与连接故障排除相关的操作员安全说明

本技能不负责：

- 指南阅读工作流程
- SDK 方法发现
- 示例发现
- 详细机器人使用模式

## 要确定的内容

对于目标机器人，确定：

1. 正确的 base URL
2. 是否需要认证
3. 可用的健康或状态端点
4. 最安全首次查询以确认连接
5. 与连接故障排除相关的任何特殊操作员安全说明

## 默认工作流程

1. 读取 `service.md`
2. 读取 `ROBOT.md`
3. 识别正确的机器人 base URL
4. 检查是否存在健康或状态端点
5. 运行最安全的可能连接测试
6. 如果机器人可达，移交绘 `abotclaw-sdk-discovery` 进行用法发现

## 好的结果

本技能的好结果是简短的机器人特定连接总结：

- base URL
- auth 要求
- 健康或状态检查
- 首次安全连接测试
- 故障排除的特殊说明

## 规则

不要假设每个机器人有相同的端点布局。在依赖前确认实际暴露了什么。
