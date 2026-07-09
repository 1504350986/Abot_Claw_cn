# service_layer/GraspAnything/grasp_detection/READMEcn.md

# AnyGrasp 检测演示

本演示展示 AnyGrasp 检测 SDK 的用法。请注意，`gsnet.so`、`lib_cxx.so` 和许可证文件是执行所必需的，两个二进制文件有不同的 Python 版本。

## 说明

1. 根据您的 Python 版本将 `gsnet.*.so` 和 `lib_cxx.*.so` 复制到此文件夹（支持 Python>=3.6,<=3.9）。例如，如果您使用 Python 3.6，可以执行：

```bash
    cp gsnet_versions/gsnet.cpython-36m-x86_64-linux-gnu.so gsnet.so
    cp ../license_registration/lib_cxx_versions/lib_cxx.cpython-36m-x86_64-linux-gnu.so lib_cxx.so
```

2. 解压您的许可证并将文件夹放在此处为 `license`。如果您尚未申请许可证，请参阅 [license_registration/README.md](../license_registration/README.md)。

3. 将模型权重放在 ``log/`` 下。

## 执行

运行您的代码，如 `demo.py` 或任何使用 `gsnet.so` 的应用程序。更多详情请参阅 `demo.py`。

```bash
    sh demo.sh
```
