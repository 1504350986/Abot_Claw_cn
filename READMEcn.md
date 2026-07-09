# READMEcn.md

<div align="center">

<h1>🦞 ABot-Claw: 持久化、协作化、自我进化机器人智能体基础框架</h1>

<p align="center">
  <b>AMAP CV Lab</b>
</p>

<p align="center">
  <a href="https://github.com/amap-cvlab/ABot-Claw"><img src="https://img.shields.io/static/v1?label=论文&message=技术报告&color=red&logo=arxiv"></a>
  <a href="https://github.com/amap-cvlab/ABot-Claw"><img src="https://img.shields.io/badge/项目-官网-blue"></a>
    <a href="https://huggingface.co/acvlab"><img src="https://img.shields.io/static/v1?label=%F0%9F%A4%97%20模型&message=HuggingFace&color=orange"></a>
</p>

</div>

> **ABot-Claw** 是一个基于 OpenClaw 构建的新一代具身 AI 框架，通过 **VLAC (Vision-Language-Action-Critic)** 闭环机制统一了 VLN、VLA 和 WAM 模型，实现实时任务监控和自适应能力。通过在设备间共享以视觉、语义和几何为中心的多模态记忆，并借助集中式控制，打破了单任务机器人的孤岛效应，打造了一个强健、协作、弹性可扩展的 **多智能体系统**。

---

## ✨ 核心特性

### 🧠 1. VLAC: 任务进度反馈机制

引入 **VLAC (Vision-Language-Action-Critic)** 闭环反馈机制实现动态任务控制。

- **实时评估:** 智能体评估任务完成情况和执行进度。
- **自适应调整:** 当出现偏差时，VLAC 提供反馈并触发策略更新，提升长时距任务的成功率和鲁棒性。

### 🔗 2. 端到端闭环交互

支持 **VLA (Vision-Language-Action)** 和 **WAM (World Action Model)** 实现全周期自主。

- **无缝集成:** 紧密对齐感知与动作，精准执行自然语言指令。
- **高自主性:** 无需人工干预即可端到端执行复杂多步骤任务。

### 👥 3. 多机器人协作与弹性架构

通过共享"大脑"实现去中心化协作。

- **统一决策:** 所有机器人共享一个 Agent 运行时，实现状态同步和联合推理。
- **热插拔支持:** 机器人可随时加入或替换，不中断任务流程。

### 📸 4. 视觉中心记忆机制

提供统一的 **记忆系统** 实现持久化知识存储。

- **集成结构:** 融合几何地图（用于定位）和语义地图/图像特征-GPS（用于理解）。
- **长上下文理解:** 保留并检索关键视觉历史，克服遮挡和延迟反馈问题。

---

## 🏗️ 系统架构

ABot-Claw 采用分层微服务架构，确保高内聚低耦合：

1. **基础设施层:**
   - **GPU 服务器:** 托管高性能计算模型，包括 Yolo、Depth、VLA、Grasp Anything、VLN 和 WAM。
   - **机器人与相机:** 物理终端，包括 Dog、G1、PiPer 及各种相机设备。
2. **运行时核心 (Agent Runtime):**
   - **网关:** 处理 CLI/Web UI 和渠道（Telegram、DingTalk、飞书）的消息路由。
   - **Agent 循环:** 包含 Context、Tools 和 Skills 的核心智能循环。
   - **调度器与设备:** 管理任务调度（心跳/定时）和本地设备交互（文件系统、Shell、浏览器）。
3. **记忆与知识:**
   - **视觉中心记忆:** 顶层中央存储库，存储几何地图、语义地图和图像特征索引，供全局访问。

---

## 🚀 快速开始

### 服务器端

请参阅各服务的安装说明。

### OpenClaw 端

1. 运行多机器人任务前配置 OpenClaw 工作空间：

```bash
# 将 AbotClaw 工作空间文件合并到现有 OpenClaw 配置
./setup.sh

# 或重建 OpenClaw 工作空间，然后应用 AbotClaw 文件
./setup.sh --fresh
```

2. 在 `~/.openclaw/workspace/skills/ROBOT.md` 中更新机器人 fleet 端点：

- `PIPER_BASE_URL=http://<PIPER_HOST>:<PIPER_PORT>`
- `G1_BASE_URL=http://<G1_HOST>:<G1_PORT>`
- `GO2_BASE_URL=http://<GO2_HOST>:<GO2_PORT>`

示例：

```text
PIPER_BASE_URL=http://192.168.1.10:8880
G1_BASE_URL=http://192.168.1.20:8880
GO2_BASE_URL=http://192.168.1.30:8880
```

3. 在 `~/.openclaw/workspace/skills/SERVICE.md` 中更新共享服务主机：

- `SERVICE_HOST=<SERVICE_HOST>`

示例：

```text
SERVICE_HOST=192.168.1.100
```

服务 URL 推导如下：

- `http://<SERVICE_HOST>:8012` (SpatialMemory)
- `http://<SERVICE_HOST>:8013` (YOLO)
- `http://<SERVICE_HOST>:8014` (VLAC)
- `http://<SERVICE_HOST>:8015` (GraspAnything)

4. 在 `~/.openclaw/workspace/skills/MISSION.md` 中验证机器人类型路由规则：

- Piper: 固定基座操作任务
- Unitree G1: 人形交互/全身任务
- Unitree Go2: 移动、侦察和巡检任务

5. 重启 OpenClaw 网关：

```bash
openclaw gateway restart
```

### 机器人端

1. 安装 Python 依赖：

```bash
cd robot_layer/arm_piper/agent_server
pip3 install -r requirements.txt
```

2. 在 `robot_driver_ros` 中构建 ROS 驱动（下载对应机器人的 ROS 驱动）：

```bash
cd robot_driver_ros/src
git clone https://github.com/agilexrobotics/piper_ros.git
git clone https://github.com/realsenseai/realsense-ros.git -b ros1-legacy
# 安装对应驱动所需的依赖。

cd ../..
catkin_make
```

3. 在 `robot_layer/arm_piper/agent_server/robot_sdk/config.yaml` 中更新机器人主题和源路径：

```yaml
ros:
  image_topic: "/your_camera/color/image_raw"
  depth_topic: "/your_camera/aligned_depth_to_color/image_raw"
  camera_info_topic: "/your_camera/color/camera_info"
  joint_state_topic: "/your_joint_states_topic"
  end_pose_topic: "/your_end_pose_topic"

piper:
  setup_bash: "/absolute_path_to/robot_layer/arm_piper/agent_server/robot_driver_ros/devel/setup.bash"
```

> 请根据您的机器人配置修改 ROS 主题，并确保 `setup_bash` 指向本地的 `devel/setup.bash`。

4. 按顺序启动各组件：
   - 机械臂驱动
    ```bash
    cd robot_layer/arm_piper/agent_server/robot_driver_ros/src/piper_ros
    ./can_activate.sh

    cd ../..
    source devel/setup.bash

    roslaunch piper start_single_piper.launch can_port:=can0 auto_enable:=true
    ```
   - 相机驱动
    ```bash
    cd robot_layer/arm_piper/agent_server/robot_driver_ros
    source devel/setup.bash
    roslaunch realsense2_camera rs_rgbd.launch
    ```
   - 机械臂 MoveIt
    ```bash
    cd robot_layer/arm_piper/agent_server/robot_driver_ros
    source devel/setup.bash
    roslaunch piper_with_gripper_moveit demo.launch use_rviz:=false
    ```
5. 三个组件都运行后，启动机器人 Agent 服务：

```bash
cd robot_layer/arm_piper/agent_server
python3 server.py --port 8888
```

---

## 🙏 致谢

本项目基于以下开源项目构建。感谢这些团队的贡献：

- [Tidybot-Universe](https://github.com/TidyBot-Services/Tidybot-Universe.git)

我们同样衷心感谢 Deepblue College 在人形机器人部署方面提供的支持，提供了 Unitree G1-Romp Edu 机器人和 LinkerBot-O6 手系统。
