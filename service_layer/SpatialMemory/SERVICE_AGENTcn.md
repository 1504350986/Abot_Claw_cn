# service_layer/SpatialMemory/SERVICE_AGENTcn.md

# SpatialMemory Agent 接入手册

## 1. 服务定位

SpatialMemory 是独立的统一记忆服务，面向机器人 Agent 提供四类空间记忆能力:

- 对象记忆 Object Memory
- 地点记忆 Place Memory
- 关键帧记忆 Keyframe Memory
- 语义帧记忆 Semantic Frame Memory

设计目标:

- 统一写入入口
- 统一检索模型
- 统一导航返回结构
- 在线与离线流程可并行工作

## 2. 四大类记忆能力说明

### 2.1 对象记忆 Object Memory

适用场景:

- 相机经过检测模型后，记录 cup、bottle、remote 等物体出现位置
- 支持按 object_name 检索

关键字段:

- object_name
- object_pose
- robot_id, robot_type, robot_pose
- detect_confidence
- bbox_xyxy
- image (可选)

### 2.2 地点记忆 Place Memory

适用场景:

- 机器人建图或巡视时，用户标注"这里是厨房/客厅/充电区"
- 支持按 place_name 或位置半径检索

关键字段:

- place_name
- place_pose
- alias
- robot_id, robot_type
- note

### 2.3 关键帧记忆 Keyframe Memory

适用场景:

- 离线视频关键帧批量入库
- 对巡检过程进行回放式空间记忆构建

关键字段:

- camera_source
- score, rank
- timestamp, timestamp_ns
- pose
- image

### 2.4 语义帧记忆 Semantic Frame Memory

适用场景:

- 保存图像 + 语义注释，用于文本回忆检索

关键字段:

- image
- robot_pose
- note, tags
- source, task_id

## 3. 推荐调用流程

在线流程:

1. 调用 GET /health 确认服务状态
2. 根据感知结果写入对象/地点/语义帧记忆
3. 通过 query 接口检索目标
4. 将返回中的 target_pose 下发导航模块

离线流程:

1. 调用 POST /pipeline/tasks 创建离线任务
2. 调用 GET /pipeline/tasks/{task_id} 查询进度
3. 任务完成后通过 query 接口验证记忆可检索性

## 4. API 详细说明与请求示例

### 4.1 健康检查

接口: `GET /health`

返回字段：
- `status`
- `version`
- `service_start_time`

### 4.2 对象记忆写入

接口: `POST /memory/object/upsert`

请求示例：
```json
{
  "object_name": "cup",
  "object_pose": {"position": {"x": 1.0, "y": 2.0, "z": 0.5}, "orientation": {...}},
  "robot_id": "robot_01",
  "robot_type": "piper",
  "robot_pose": {"position": {"x": 0.0, "y": 0.0, "z": 0.0}},
  "detect_confidence": 0.95,
  "bbox_xyxy": [100, 100, 300, 300],
  "image": "<base64>"
}
```

### 4.3 对象记忆查询

接口: `POST /query/object`

请求示例：
```json
{
  "name": "cup",
  "top_k": 5
}
```

返回示例：
```json
{
  "results": [
    {
      "memory_type": "object",
      "target_pose": {...},
      "confidence": 0.95,
      "evidence": {...}
    }
  ]
}
```

### 4.4 地点记忆写入

接口: `POST /memory/place/upsert`

请求示例：
```json
{
  "place_name": "kitchen",
  "place_pose": {"position": {"x": 1.0, "y": 0.0, "z": 0.0}},
  "alias": ["cooking_area"],
  "robot_id": "robot_01",
  "note": "first floor kitchen"
}
```

### 4.5 地点记忆查询

接口: `POST /query/place`

请求示例：
```json
{
  "place_name": "kitchen"
}
```

### 4.6 位置半径查询

接口: `POST /query/position`

请求示例：
```json
{
  "position": {"x": 1.0, "y": 2.0, "z": 0.5},
  "radius": 2.0,
  "memory_type": ["object", "place"]
}
```

### 4.7 语义帧写入

接口: `POST /memory/semantic/ingest`

请求示例：
```json
{
  "image": "<base64>",
  "robot_pose": {...},
  "note": "new scene near elevator",
  "tags": ["elevator", "corridor"]
}
```

### 4.8 语义检索

接口: `POST /query/semantic/text`

请求示例：
```json
{
  "text": "elevator",
  "top_k": 5
}
```

### 4.9 统一检索

接口: `POST /query/unified`

请求示例：
```json
{
  "query": "cup on kitchen table",
  "top_k": 10
}
```

### 4.10 离线任务

接口: `POST /pipeline/tasks`

请求示例：
```json
{
  "task_type": "keyframe_extraction",
  "video_path": "/path/to/video.mp4"
}
```

查询: `GET /pipeline/tasks/{task_id}`

## 5. 返回结构规范

所有 query 接口返回统一结构：

```json
{
  "results": [
    {
      "memory_type": "object|place|semantic|keyframe",
      "target_pose": {
        "position": {"x": float, "y": float, "z": float},
        "orientation": {"x": float, "y": float, "z": float, "w": float}
      },
      "confidence": float,
      "evidence": {
        "image": "<base64>",
        "timestamp": "..."
      }
    }
  ]
}
```

所有 target_pose 可直接用于导航模块。
