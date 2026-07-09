# openclaw_layer/READMEcn.md

# AbotClaw OpenClaw 配置指南

本配置将 OpenClaw 适配为面向 **硬件优先** 的 AbotClaw 机器人 fleet 技能智能体。与围绕单个移动机械臂和模拟器的工作流程不同，本配置假设 OpenClaw 可以操作多个具有不同优势的实体机器人。

## 快速开始

```bash
# 将 AbotClaw 工作空间文件合并到现有 OpenClaw 配置
./setup.sh

# 或重建 OpenClaw 工作空间，然后应用 AbotClaw 文件
./setup.sh --fresh
```

## 模式

**集成模式** 保留您现有的 OpenClaw 会话、记忆和身份文件，然后在其上叠加 AbotClaw 特定的任务提示和硬件说明。

**全新模式** 从干净状态重建工作空间，在可行时保留 auth/config，然后安装 AbotClaw 模板。

## 此配置的变化内容

它将：

- 按需安装 OpenClaw
- 将 AbotClaw 任务和机器人配置文件复制到 `~/.openclaw/workspace/`
- 保持工作空间与 **真实硬件、多机器人工作流程** 对齐
- 重启 OpenClaw 网关以使更改生效

## 包含的工作空间文件

```text
workspace/
├── MISSION.md      # 多机器人任务与决策规则
├── ROBOT.md        # Fleet 概览：Piper + Unitree G1 + Unitree Go2
├── HEARTBEAT.md    # 技能进度与 fleet 就绪状态定期检查
├── skills/         # AbotClaw 特定的硬件和技能工作流程
└── docs/           # SDK 发现和操作员参考说明
```

## 操作理念

智能体不应假设一种通用本体。它应该决定：

- 这个任务应该由 Piper、G1 还是 Go2 完成？
- 任务是感知任务、移动任务、操作任务还是协调任务？
- 是否已有可以最小化适配后重用的技能？
- 现在直接在硬件上运行是否安全？

## 智能体应如何查询机器人 SDK

智能体不应模糊地"查找文档"。它应尝试具体查询。

### 首先尝试机器人托管的文档

```bash
curl -s -L http://<ROBOT_IP>:8880/docs/guide/html
curl -s -L http://<ROBOT_IP>:8880/code/sdk/markdown
```

这些对应于：

1. 入门指南
2. 带有方法/类的 SDK 参考

如果您的机器人使用其他主机或端口，请相应替换 `<ROBOT_IP>:8880`。

### 预期结果

配置完成后，智能体的行为应更像是您自己硬件堆栈的机器人技能操作员，而不是通用编码助手。
