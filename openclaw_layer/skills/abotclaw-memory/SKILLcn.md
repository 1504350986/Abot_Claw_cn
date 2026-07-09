# openclaw_layer/skills/abotclaw-memory/SKILLcn.md

---
name: abotclaw-memory
description: 基于 SpatialMemoryHub 的机器人记忆查询、写入和检索。当智能体需要存储或检索对象记忆、地点记忆、关键帧记忆或语义帧记忆时使用；当检查记忆服务是否运行正常时使用；当使用机器人 SDK 相机帧进行记忆摄入或记忆引导检索时使用；或将机器人任务基于先前视觉/空间体验时使用。
---

# AbotClaw 记忆

当机器人行为应依赖记忆地点、物体、视觉证据或过去观察时使用本技能。

## 这个记忆模块是什么

SpatialMemoryHub 是一个统一的机器人记忆服务。支持四种记忆类型：

1. **对象记忆** — 带有姿态和证据的具体检测物体
2. **地点记忆** — 命名语义地点和锚点
3. **关键帧记忆** — 用于大规模场景记忆构建的离线提取关键帧
4. **语义帧记忆** — 可通过文本语义检索的图像记忆

## 服务位置

假设 SpatialMemoryHub 服务器已在运行。

从 `service.md` 获取正确的主机和端口。

本技能关于 **使用** 记忆服务，而非部署它。

## 总是先检查健康状态

依赖记忆前，测试服务：

```bash
curl -s <MEMORY_BASE_URL>/health
```

如果服务不健康，不要假装记忆可用。

## 核心端点

### 写入端点

```bash
POST /memory/object/upsert
POST /memory/place/upsert
POST /memory/semantic/ingest
POST /memory/keyframe/ingest-batch
```

### 查询端点

```bash
POST /query/object
POST /query/place
POST /query/position
POST /query/semantic/text
POST /query/unified
```

### 任务端点

```bash
POST /pipeline/tasks
GET /pipeline/tasks/{task_id}
```

## 统一结果格式

所有检索结果应作为导航可用的记忆命中读取。期望字段如：

- `memory_type`
- `target_pose`
- `confidence`
- `evidence`

## 如何查询记忆

### 对象记忆

当用户问以下问题时使用：
- 杯子在哪里？
- 你见过遥控器吗？

示例：

```bash
curl -s -X POST <MEMORY_BASE_URL>/query/object \
  -H 'Content-Type: application/json' \
  -d '{"name":"cup"}'
```

### 地点记忆

当用户问以下问题时使用：
- 厨房在哪里？
- 去工具桌

示例：

```bash
curl -s -X POST <MEMORY_BASE_URL>/query/place \
  -H 'Content-Type: application/json' \
```

## 规则

不要假装记忆可用。如果服务不健康，明确说明。
