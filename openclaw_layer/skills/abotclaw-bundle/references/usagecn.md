# openclaw_layer/skills/abotclaw-bundle/references/usagecn.md

# 使用说明

典型示例：

```bash
python scripts/abotclaw-bundle.py my-skill
python scripts/abotclaw-bundle.py my-skill -o bundled.py
python scripts/abotclaw-bundle.py my-skill --call 'main()' -o bundled.py
```

预期行为：

1. 读取目标技能
2. 从 `deps.txt` 解析依赖图
3. 以依赖安全顺序内联所需代码
4. 输出一 个可运行文件

如果执行环境支持多个文件，打包是可选的而非强制的。
