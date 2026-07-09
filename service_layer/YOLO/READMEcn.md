# service_layer/YOLO/READMEcn.md

# yolov5-D435i
使用 yolov5 和 realsense D435i

本仓库是 PyTorch YOLOv5 的修改版本 (https://github.com/ultralytics/yolov5)

将 D435 深度相机和 yolov5 结合到一起，在识别物体的同时，还能测到物体相对于相机的距离

## 硬件准备

D435i 是一个搭载 IMU（惯性测量单元，采用博世 BMI055）的深度相机。D435i 的 2000 万像素 RGB 摄像头和 3D 传感器可以 30 帧/秒的速度提供分辨率高达 1280 × 720，或者以 90 帧/秒的速度提供 848 × 480 的较低分辨率。该摄像头为全局快门，可以处理快速移动物体，室内室外皆可操作。深度距离在 0.1m~10m 之间。

计算机：Win10 或 Ubuntu，最好有 NVIDIA 显卡。

## 软件准备

使用 pip 安装所需的包，进入本工程目录下：

```bash
pip install -r requirements.txt
pip install pyrealsense2
```

## 程序运行

命令行 cd 进入工程文件夹下：

```bash
python main_debug.py
```

注意：第一次运行程序会从云端下载 yolov5 的 pt 文件，大约 140MB+
