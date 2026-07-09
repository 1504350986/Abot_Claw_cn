# openclaw_layer/skills/abotclaw-bundle/SKILLcn.md

---
name: abotclaw-bundle
description: 将 AbotClaw 机器人技能及其依赖打包为单个可执行 Python 文件或便携式提交产物。当为接受单个文件执行的执行环境准备机器人代码时使用；当扁平化依赖链时；当打包技能用于部署或审查时使用。
---

# AbotClaw 打包

当运行时或审查流程受益于单文件提交时，将机器人技能代码打包为单个便携式产物。

## 用例

- 接受单个脚本的执行端点
- 单个机器人任务的部署交接
- 将运行代码的精确版本用于审查/审计
- 扁平化 `deps.txt` 风格的依赖链

## 预期技能布局

```text
skill-name/
├── SKILL.md
└── scripts/
    ├── main.py
    └── deps.txt
```

## 工作流程

1. 读取 `scripts/deps.txt`（如果存在）递归读取。
2. 连接前解析依赖顺序。
3. 保持导入和辅助定义去重。
4. 确保最终脚本有一个清晰的入口点。
5. 偏好可预测输出而非巧妙重写。

## 重要规则

只打包目标任务实际需要的依赖。不要仅仅因为存在就拖入半个工作空间。

实现细节参见 `references/usage.md`。
