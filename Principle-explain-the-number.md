# 解释测量数字

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-explain-the-number/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-explain-the-number/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-explain-the-number
description: 在测量前，以及信任、报告或根据测得的加速、回退、吞吐量、延迟、评测结果行动前使用。找出瓶颈，并排除测到了别的工作。
disable-model-invocation: true
```

- **运行前写下决策。** 说明什么结果会改变决策，以及噪声下限。运行间波动大于效果时停止。
- **问“为什么不能翻倍？”** 根据运行期间采集的性能剖析或计数器，指出限制结果的资源或代码路径。仅凭阅读代码作出的猜测不算限制因素。
- **列出这个数字还可能测到了什么。** 例如错误、跳过或缓存的工作、从未执行的代码、未调优的一方、噪声，或小到无关紧要的一部分。逐项用证据排除。
- **报告数字时一并保留运行次数、波动范围和限制因素。**

性能数字要运行 [benchmark-checklist](https://github.com/duo2530/plugins/wiki/Benchmark-checklist) 技能。评测结果则要检查：每次运行是否完成了任务、差异是否跨重复实验和模型仍成立，以及场景是否重要。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
