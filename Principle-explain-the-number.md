# 解释测量数字

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-explain-the-number/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-explain-the-number/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-explain-the-number
description: 在测量前，以及信任、报告或根据测得的加速、回退、吞吐量、延迟、评测结果行动前使用。找出瓶颈，并排除测到了别的工作。
disable-model-invocation: true
```

- **运行前写出决策。** 明确什么结果会改变决策，以及噪声下限。运行间波动大于效果时停止。
- **追问为什么不能再好一倍。** 用运行期间的性能分析或系统计数器找出限制结果的资源或代码路径，例如 CPU 核、锁、磁盘、网络或负载生成器，再对应到源码。只看代码猜测不算瓶颈。说不清为何不能好一倍，就不知道测到了什么。
- **列出数字可能测到的其他内容，逐项用证据排除。** 常见因素是错误、跳过或缓存的工作、从未执行的代码、未调优的一方、噪声，以及对端到端结果无足轻重的局部。
- **数字与证据一起保存。** 笔记或链接产物中保留运行次数、波动范围和瓶颈。

性能数字按 [benchmark-checklist](https://github.com/duo2530/plugins/wiki/Benchmark-checklist) 完整检查。评测结果也要问：每次都完成任务了吗？差距在多次试验和不同模型上成立吗？场景重要吗？

下列情况说明跳过了本原则：运行前未定义能改变决策的结果；数字没有运行次数、范围或瓶颈；节省时间超过被修改部分原本耗时。

本原则不同于[证明有效](https://github.com/duo2530/plugins/wiki/Principle-prove-it-works)，后者确认产物真实。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
