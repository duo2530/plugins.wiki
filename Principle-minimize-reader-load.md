# 减少读者负担

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-minimize-reader-load/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-minimize-reader-load/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-minimize-reader-load
description: 审阅或整理难以追踪的代码时使用。减少问题与答案之间的层次及需要记忆的隐藏状态，合并单调用方包装并缩小可变范围。
disable-model-invocation: true
```

读者负担是理解代码所需的工作，有两个独立维度：从问题追到答案要经过的层次，以及需要记在脑中的隐藏或可变状态。两个维度都要控制。

- 合并只负责转发的层次，例如只有一个调用方的包装、没有第二种实现的适配器和透传方法。将其内联。
- 缩小状态范围：优先返回值而非修改状态，优先局部变量而非字段、字段而非模块状态、模块状态而非全局状态。优先推导而非同步。
- 在边界只定义一次不变量，不要在每个消费方重复。

检查方式：新读者能否在 30 秒内回答“X 来自哪里”和“什么会改变 X”？如果不能，减少层次或状态。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
