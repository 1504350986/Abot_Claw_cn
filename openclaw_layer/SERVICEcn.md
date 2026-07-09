# openclaw_layer\SERVICEcn.md

# SERVICE.md

ABotClaw 共享服务注册表。

本文件中的所有服务假定 OpenClaw 和机器人都可访问。
服务主机或端口变更时首先更新本文件。

## 共享服务主机

- `SERVICE_HOST=<SERVICE_HOST>`

## 服务表

| 服务 | 用途 | IP / 主机 | 端口 | Base URL | 主要端点 |
|---|---|---|---|---|---|
| SpatialMemory | 机器人记忆写入/查询/检索 | `<SERVICE_HOST>` | `8012` | `http://<SERVICE_HOST>:8012` | `/health`, `/query/*`, `/memory/*` |
| YOLO | 目标检测服务 | `<SERVICE_HOST>` | `8013` | `http://<SERVICE_HOST>:8013` | `/health`, `/detect` |
| VLAC | 任务进度/完成度 critic | `<SERVICE_HOST>` | `8014` | `http://<SERVICE_HOST>:8014` | `/health`, `/critic` |
| GraspAnything | 抓取提议/抓取检测服务 | `<SERVICE_HOST>` | `8015` | `http://<SERVICE_HOST>:8015` | `/health`, `/grasp/detect` |

## 注意事项

- 使用 `base64` 进行图像传输，除非服务明确说明使用其他格式。
- 对于长时间流，先调用 `/health`。
- 完整的请求/响应详情，查看各服务自己的 API / 智能体文档。
