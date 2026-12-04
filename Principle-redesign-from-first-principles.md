# 从第一性原理重新设计

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-redesign-from-first-principles/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-redesign-from-first-principles/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-redesign-from-first-principles
description: 把新需求整合到现有设计时使用。
disable-model-invocation: true
```

整合变化时，不要在旧设计上生硬拼接。假设新需求从开始就是基础前提，重新设计。

- 阅读所有受影响文件，理解现有设计。
- 问：“如果从零开始，并且一开始就有新需求，会构建什么？”
- 同步所有引用，包括类型、文档、示例、理由说明。
- 先考虑完整重设计，再分步交付。

这种方式能在修改现有设计时保留未来选择空间。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
