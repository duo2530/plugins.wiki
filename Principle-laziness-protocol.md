# 最小改动原则

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-laziness-protocol/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-laziness-protocol/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-laziness-protocol
description: 重构、控制改动规模，或想添加抽象、层次、信号传递时使用。优先删除，用解决问题所需的最小改动。
disable-model-invocation: true
```

- **集中决策。** 同一个选择不要在多处重复。集中到一个权威来源，通过简单标志传递结果。
- **缩小差异。** 采用解决问题所需的最小改动。更少代码胜过“优雅”的样板。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
