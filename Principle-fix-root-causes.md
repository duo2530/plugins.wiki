# 修复根因

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-fix-root-causes/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-fix-root-causes/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-fix-root-causes
description: 调试时使用。追溯每个症状到系统最初出错的位置并在那里修复。只有处理的状态本身合法，保护检查才算修复。
disable-model-invocation: true
```

修复故障发生之处，而非它暴露的位置。根因是系统第一次做了不该做的事，或未处理本应处理的状态的位置。

- 先复现。不断问“为什么”，直到答案落到代码中的错误决策。卡住时，插桩并读取实际状态。
- 判断触发症状的状态是否合法。合法时，在代码出错处处理；如果它本不该存在，在那里加检查会掩盖缺陷，应查找是谁产生了它。保护检查、重试、吞掉错误、钳制数值和丢弃状态，都是常见的掩盖方式。
- 修复模式而非单个实例，找出所有存在相同故障的位置。
- 如果关键事实需要深入挖掘才能发现，提出一种廉价、始终启用的信号，让人第一眼就能看到。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
