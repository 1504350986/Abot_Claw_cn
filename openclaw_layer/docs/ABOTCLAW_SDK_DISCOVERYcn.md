# openclaw_layer/docs/ABOTCLAW_SDK_DISCOVERYcn.md

# ABOTCLAW_SDK_DISCOVERY.md

本说明解释 OpenClaw 应如何在 AbotClaw 设置中发现 **机器人的使用方法**。

目标不是盲目搜索所有地方。目标是回答一个实际问题：

- 如何与这个机器人通信？
- 如何读取其相机/状态？
- 如何安全地发送动作？

## 核心规则

对于 AbotClaw，SDK 发现应从 **已知的机器人服务地址** 开始，而非本地文件系统猜测。

这意味着：

1. 检查 `service.md`
2. 获取机器人 base URL
3. 查询机器人指南
4. 查询机器人 SDK 参考
5. 总结真正的使用模式
6. 然后再写代码

## 真实来源

首先使用这些文件：

- `service.md` — 服务主机和端口
- `ROBOT.md` — 机器人列表和 base URL 占位符

除非远程文档缺失或不完整，否则不要从本地仓库扫描开始。

## 标准发现流程

对于目标机器人：

### 1. 识别 base URL

从 `ROBOT.md` / `service.md` 找到机器人 base URL。

示例：

- `PIPER_BASE_URL=http://<PIPER_HOST>:<PIPER_PORT>`
- `G1_BASE_URL=http://<G1_HOST>:<G1_PORT>`
- `GO2_BASE_URL=http://<GO2_HOST>:<GO2_PORT>`

### 2. 读取入门指南

```bash
curl -s -L <ROBOT_BASE_URL>/docs/guide/html
```

这应该是写机器人代码前第一个要读的内容。

### 3. 读取 SDK 参考

```bash
curl -s -L <ROBOT_BASE_URL>/code/sdk/markdown
```

使用它来了解可用方法、类和 API 形态。

### 4. 如需要检查基本可达性

如果系统暴露了健康检查端点，在更深层调用前检查它。

示例：

```bash
curl -s <ROBOT_BASE_URL>/health
```

### 5. 提取真正的控制模式

阅读指南和 SDK 参考后，总结：

- 如何连接
- 如何读取相机
- 如何读取机器人姿态/状态
- 如何发送动作或命令
