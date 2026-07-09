# openclaw_layer\ROBOTcn.md

---
summary: "AbotClaw 机器人 fleet 参考"
read_when:
  - 手动引导工作空间时
---

# ROBOT.md - 关于机器人 Fleet

此工作空间为 **多机器人 fleet** 而非单一本体构建。

## Fleet 连接占位符

只需填写 **Base URL** 列。指南和 SDK URL 从中推导。

| 机器人 | Base URL | 入门指南 | SDK 参考 |
| ----------- | ------------------ | ---------------------------------- | ------------------------------------ |
| Piper | `<PIPER_BASE_URL>` | `<PIPER_BASE_URL>/docs/guide/html` | `<PIPER_BASE_URL>/code/sdk/markdown` |
| Unitree G1 | `<G1_BASE_URL>` | `<G1_BASE_URL>/docs/guide/html` | `<G1_BASE_URL>/code/sdk/markdown` |
| Unitree Go2 | `<GO2_BASE_URL>` | `<GO2_BASE_URL>/docs/guide/html` | `<GO2_BASE_URL>/code/sdk/markdown` |

### 推荐占位符

- `PIPER_BASE_URL=http://<PIPER_HOST>:<PIPER_PORT>`
- `G1_BASE_URL=http://<G1_HOST>:<G1_PORT>`
- `GO2_BASE_URL=http://<GO2_HOST>:<GO2_PORT>`

## Fleet 概览

### 1. Piper

- 角色：固定基座操作
- 优势：稳定的桌面可达性、可重复的抓取、 station 式操作
- 最适合：拾取、放置、分拣、按压、工具交互等近固定工作站的操作
- 限制：无移动能力，工作空间受安装位置和机械臂可达范围约束

### 2. Unitree G1

- 角色：人形交互和全身任务执行
- 优势：人体尺度可达性、直立本体、更丰富的交互可能性
- 最适合：围绕人类环境设计的任务、上半身交互、演示、遥操作辅助序列
- 限制：平衡、全身安全、更复杂的运动规划、比固定臂更高的执行风险

### 3. Unitree Go2

- 角色：移动侦察和环境覆盖
- 优势：运动能力、巡检、跟随、移动感知、在地点间检查
- 最适合：导航、场景检查、路径遍历、远程观察、将感知带到目标区域
- 限制：非主要精密操作平台，必须考虑移动安全性和地形约束

## 操作原则

将这些机器人视为互补的：

- 使用 **Go2** 去往某处、检查或收集上下文
- 当任务需要类人形本体或更丰富的交互时使用 **G1**
- 当任务可以带到稳定操作站时使用 **Piper**

## 与单机器人设置的重要区别

- 不要假设所有机器人共享相同的 SDK 形态
- 不要假设一种通用的相机配置
- 不要假设一个通用的坐标框架
- 不要假设一个共同的安全范围

## SDK 发现规则

不要在此重复 SDK 查询逻辑。

对于任何面向机器人的编码任务：

1. 在上面填写正确的 base URL
2. 使用 `abotclaw-sdk-discovery` 找到真正的 SDK/文档/示例
3. 然后再写代码

## 必需的本地笔记

在认真部署前填写：

- Piper 的控制/API 端点：
- Unitree G1 的控制/API 端点：
- Unitree Go2 的控制/API 端点：
- Auth 方法 / API 密钥详情：
- 每个机器人的相机列表：
- 每个机器人的急停/恢复程序：
- 遥操作回退路径：

## 技能设计提醒

每个面向机器人的技能应说明：

1. 它针对哪个机器人
2. 它对传感器和执行器的假设
3. 执行前应进行哪些安全检查
4. 它是否可以无人值守运行还是需要监督
