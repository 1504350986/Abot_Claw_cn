# robot_layer/arm_piper/system_logger/READMEcn.md

# 系统日志

统一状态记录和回放编排。

## 概述

系统日志提供：
- **统一状态记录** — 从所有机器人子系统（底座、机械臂、夹爪）记录
- **协调回放** — 同步向每个服务器发送命令
- **航点存储** — 基于阈值的高效过滤
- **工作空间边界监控** — 安全监控

## 架构

```
┌─────────────────────────────────────────────────────────────┐
│                      SystemLogger                            │
│  Records unified state from all backends at configurable Hz  │
│  Stores UnifiedWaypoint objects with base, arm, gripper data │
└─────────────────────────────────┬───────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────┐
│                   RewindOrchestrator                         │
│  Reads waypoints from SystemLogger                          │
│  Sends coordinated commands to backends during rewind       │
└─────────┬───────────────┬─────────────────┬─────────────────┘
          │               │                 │
          ▼               ▼                 ▼
    ┌───────────┐   ┌───────────┐    ┌────────────┐
    │ base      │   │ franka    │    │ gripper    │
    │ _server   │   │ _server   │    │ _server    │
    └───────────┘   └───────────┘    └────────────┘
```

## 包结构

```
system_logger/
├── system_logger/
│   ├── __init__.py           # 包导出
│   ├── config.py             # 配置数据类
│   ├── waypoint.py           # UnifiedWaypoint 数据类
│   ├── logger.py             # SystemLogger（状态记录）
│   └── rewind_orchestrator.py # RewindOrchestrator（协调回放）
├── setup.py
├── requirements.txt
└── README.md
```

## 安装

```bash
cd system_logger
pip install -e .
```

## 使用

### 记录状态

```python
from system_logger import SystemLogger, LoggerConfig

# 使用自定义配置创建日志器
config = LoggerConfig(
    record_interval=0.1,           # 10 Hz
    base_position_threshold=0.05,  # 5 cm
    arm_threshold=0.05,            # ~3 degrees
)
logger = SystemLogger(config)

# 开始记录（提供状态函数）
async def get_state():
    return {
        "base": {"pose": [x, y, theta]},
        "arm": {"q": [q0, q1, q2, q3, q4, q5, q6], "ee_pose": [...]},
        "gripper": {"position": 128, "position_mm": 40.0},
    }

await logger.start(get_state)

# ... 机器人运行 ...

# 获取记录的航点
waypoints = logger.get_waypoints()
print(f"Recorded {len(waypoints)} waypoints")

# 停止记录
await logger.stop()
```

### 协调回放

```python
from system_logger import RewindOrchestrator, RewindConfig

# 创建编排器
config = RewindConfig(
    settle_time=0.5,       # 每个航点等待 0.5s
    ...
)
orchestrator = RewindOrchestrator(config, backends)

# 从指定航点开始回放
await orchestrator.rewind(waypoints, start_index=0)
```
