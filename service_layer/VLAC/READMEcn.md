# service_layer/VLAC/READMEcn.md

# VLAC: 机器人真实世界强化学习的 Vision-Language-Action-Critic 模型

<div align="center">

[[论文]](https://arxiv.org/abs/2509.15937)
[[代码]](https://github.com/InternRobotics/VLAC)
[[模型-2b]](https://huggingface.co/InternRobotics/VLAC)
[[模型-8b]](https://huggingface.co/InternRobotics/VLAC-8b)

</div>

## 🚀 交互式演示与主页

<div align="center">

### [🎮 **尝试交互式演示与主页**](https://vlac.intern-ai.org.cn/)
> **在线演示现已推出，欢迎试用！**

</div>

## VLAC

VLAC 是一个通用成对 critic 和操作模型，专为真实世界机器人强化学习和数据 refinement 设计。

它提供基于图像和任务描述的任务进度预测和任务完成验证的强健评估能力。

VLAC 训练数据包括：3000h+ 人类自我中心数据、1200h+ 综合公开机器人操作数据、15h+ 自主收集的操作数据。

## 服务 API 说明

对于本仓库中的 FastAPI 服务实现（`main.py`）：

- critic API：`POST /critic`
- 您必须在同一请求体中一起发送 `image`（当前帧）和 `reference_image`（参考帧）
- 没有单独端点来上传或缓存参考图像

最小请求体：

```json
{
  "image": "<base64_or_url_or_path>",
  "reference_image": "<base64_or_url_or_path>",
  "task_description": "..."
}
```

### VLAC-8 现已推出 [[模型-8b]](https://huggingface.co/InternRobotics/VLAC-8b)

## ✨ 核心特性

• **成对比较机制** — 提升进度 dense critic 准确性，更好地识别状态变化，每步都可以是轨迹起点。

• **多模态能力** — 支持进度跟踪、任务完成判断、任务描述估计、视觉问答，甚至配备 VLA 能力的具身动作输出。

• **灵活的零样本和一样本** — 上下文能力，在不同实体、场景和任务间保持优异性能。

• **人类任务联觉** — 基于 ego4D 人类数据集，模型理解常见任务并为真实世界人类任务和具身任务构建联觉。

• **轨迹质量筛选** — VLAC 可以评估收集的轨迹并基于 VOC 值过滤低分轨迹，mask 负成对分数的动作，即低流畅度和质量的数据，提高模仿学习的效果和效率。

## 框架

*VLAC 模型在综合公开机器人操作数据集、人类演示数据、自主收集的操作数据和各种图像理解数据集的组合上训练。视频数据被处理成成对样本，以学习任意两帧之间的不同任务进度，并配合任务描述和任务完成评估实现任务进度理解和动作生成，如图左下角所示。如右图所示，模型展示了对训练数据集中未覆盖的新机器人、场景和任务的强泛化能力。它可以预测任务进度并区分失败动作或轨迹，为真实世界强化学习提供密集奖励反馈并为数据 refinement 提供指导。此外，模型可以直接执行操作任务，表现出处理不同场景的零样本能力。*

## 性能

模型性能和评估指标的详细信息请参阅[主页](https://vlac.intern-ai.org.cn/)。

## 🛠️ 安装

从源码安装：
```shell
git clone https://github.com/InternRobotics/VLAC.git
cd VLAC
pip install -e .
```

运行环境：

|              | 范围        | 推荐 | 备注                                     |
| ------------ |--------------| ----------- | ----------------------------------------- |
| python       | >=3.9        | 3.10        |                                           |
| cuda         |              | cuda12      | 如果使用 CPU、NPU、MPS 则无需安装 |
| torch        | >=2.0        |             |                                           |
| transformers | >=4.51       | 4.51.3      |                                           |
| peft | >=0.15.2       |      |                                           |
| ms-swift |        | 3.3      |                                           |

## 🚀 快速开始

```python
from evo_vlac import GAC_model
from evo_vlac.utils.video_tool import compress_video
import os

# 与 web 界面一致，视频输入可以评估价值和 critic 奖励。

# 分配本地模型路径
model_path="设置为您本地模型路径"
# 从 https://huggingface.co/InternRobotics/VLAC 下载模型

# 分配视频路径和任务描述
test_video='evo_vlac/examples/videos/pick-bowl-test.mp4'
ref_video='evo_vlac/examples/videos/pick-bowl-ref.mov'
task_description='把碗举起来然后放回白色储物盒里。'

# 初始化模型
Critic=GAC_model(tag='critic')
Critic.init_model(model_path=model_path,model_type='internvl2',device_map=f'cuda:0')
Critic.temperature=0.5
Critic.top_k=1
Critic.set_config()
Critic.set_system_prompt()

# 转换视频
test_video_compressed = os.path.join(os.path.dirname(test_video),"test.mp4")
_,output_fps=compress_video(test_video, test_video_compressed,fps=5)
reference_video_compressed = None
if ref_video:
    reference_video_compressed = os.path.join(os.path.dirname(ref_video),"ref.mp4")
    compress_video(ref_video, reference_video_compressed,fps=5)

# 生成 Critic 结果
result_path,value_list,critic_list,done_list = Critic.web_trajectory_critic(
    task_description=task_description,
    main_video_path=test_video_compressed,
    reference_video_path=reference_video_compressed,#如果为 None 则只使用 task_description 指示任务
    batch_num=5,#批次数
    ref_num=6,#参考视频中使用的图像数量
    think=False,#是否使用 CoT
    skip=5,#成对步长
    rich=False,#是否输出小数
    reverse_eval=False,#是否反转评估（用于 VROC 评估）
    output_path="results",
    fps=float(output_fps),
    frame_skip=True,#是否跳帧（如果为 false，每帧都会被评估，耗时更多）
    done_flag=False,#是否输出 done 值
    in_context_done=False,#是否使用参考视频生成 done 值
    done_threshold=0.9,#done 阈值
```
