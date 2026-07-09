# service_layer/READMEcn.md

# 服务概览

本目录包含 ABot-Claw 使用的核心服务模块。
使用本页作为可用服务的索引，包括其用途和源代码仓库。

## 服务列表

| 服务 | 目录 | 核心能力 | 入口点 |
| ------------- | ------------------------ | --------------------------------------------------------------------- | ----------- |
| YOLO | `Services/YOLO` | 目标检测 + 基于深度的距离估算 | `main.py` |
| GraspAnything | `Services/GraspAnything` | 抓取导向检测和抓取相关推理 | `main.py` |
| VLAC | `Services/VLAC` | Vision-Language-Action critic 推理（进度/完成度评分） | `main.py` |
| SpatialMemory | `Services/SpatialMemory` | 统一空间记忆（对象/地点/语义/关键帧记忆） | `main.py` |

## 服务详情

### 1) YOLO

- 目录：`Services/YOLO`
- 用途：基于 YOLO 的目标检测，结合 D435i 深度数据进行物体距离估算。
- 典型用例：在线感知、物体定位，以及用于抓取/导航的检测输入。
- 来源：[https://github.com/killnice/yolov5-D435i.git](https://github.com/killnice/yolov5-D435i.git)

### 2) GraspAnything

- 目录：`Services/GraspAnything`
- 用途：提供抓取任务相关的检测和推理能力。
- 典型用例：候选目标选择和机器人操作的前置抓取感知。
- 来源：[https://github.com/graspnet/anygrasp_sdk.git](https://github.com/graspnet/anygrasp_sdk.git)

### 3) VLAC

- 目录：`Services/VLAC`
- 用途：提供 Vision-Language-Action critic 能力，用于任务进度评估、完成度判断和轨迹质量评分。
- 典型用例：强化学习奖励估算、任务执行监控和轨迹数据筛选。
- 来源：[https://github.com/InternRobotics/VLAC.git](https://github.com/InternRobotics/VLAC.git)

### 4) SpatialMemory

- 目录：`Services/SpatialMemory`
- 用途：统一记忆服务，支持对象记忆、地点记忆、语义帧记忆和关键帧记忆，提供查询 API。
- 典型用例：机器人长期记忆、目标回忆/定位和任务上下文检索。
