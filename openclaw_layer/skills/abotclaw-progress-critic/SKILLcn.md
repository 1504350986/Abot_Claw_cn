# openclaw_layer/skills/abotclaw-progress-critic/SKILLcn.md

---
name: abotclaw-progress-critic
description: 使用部署的 VLAC 风格 vision-language-action critic 服务评估任务进度、从机器人相机帧比较当前观察与参考图像并判断任务完成度。当智能体需要外部进度监督、完成验证、失败检测或基于图像的任务状态比较用于 Piper、Unitree G1 或 Unitree Go2 时使用。
---

# AbotClaw 进度 Critic

当机器人任务需要外部裁判而非仅依赖手写启发式时使用本技能。

本技能关于 **使用** 已部署的 critic 服务，而非部署服务。

## 这个服务做什么

VLAC critic 可以比较：

- **当前帧**
- **参考帧**
- **任务描述**

并返回进度或完成相关判断。

这对于以下场景有用：

- 任务进度估算
- 任务完成验证
- 检测失败或未变化的任务状态
- 决定机器人应继续、重试还是停止

## 服务契约

对于此栈中的 FastAPI 服务：

- 端点：`POST /critic`
- 必需输入：
  - `image`
  - `reference_image`
  - `task_description`

重要：

- `image` 和 `reference_image` 必须在 **同一请求** 中发送
- **没有** 单独参考图像缓存/上传端点

## 最小请求格式

```json
{
  "image": "<base64_or_url_or_path>",
  "reference_image": "<base64_or_url_or_path>",
  "task_description": "..."
}
```

## 职责边界

本技能负责：

- 何时使用 critic
- 如何调用 `/critic`
- 如何准备当前图像 + 参考图像 + 任务描述
- 如何使用 critic 结果决定继续 / 重试 / 停止

本技能不负责机器人 SDK 发现。使用 `abotclaw-sdk-discovery` 学习每个机器人如何提供相机帧。

## 何时使用

当以下情况时使用 critic：

- 机器人需要视觉完成检查
- 手写成功条件不可靠
- 用户问"完成了吗？"或"成功了吗？"
- 任务需要来自图像的逐步监督
- 您想将当前状态与已知目标状态比较

## 标准工作流程

1. 使用 `abotclaw-sdk-discovery` 学习目标机器人如何暴露相机帧。
2. 从 Piper、G1 或 Go2 捕获当前帧。
3. 获取代表期望或比较状态的参考图像。
4. 写出匹配预期目标的任务描述。
5. 调用 critic 并根据结果决定继续/重试/停止。
