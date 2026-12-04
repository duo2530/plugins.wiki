# 先造工具

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-build-the-lever/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-build-the-lever/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-build-the-lever
description: 用于编辑、迁移、分析、检查等非简单工作，不限于批量任务。构建执行或证明工作的 codemod、脚本、生成器或子代理共用技能，让审阅者可重新运行。
disable-model-invocation: true
```

只要工作并非简单，就构建执行工作的工具，例如 codemod、脚本、生成器或可重跑的检查。不要手工完成。判断标准是是否简单，而非是否重复。只有一两处明显编辑时才跳过工具。

- 手工完成第一个单元，再构建工具，并在该单元上重跑来证明工具正确。保证重跑安全。
- 确定性工具优于并行分发。确需分发时，把操作方法、验证约定和边界写成一份技能，由受委派者阅读且不得编辑。
- 应用本原则必须产生文件。差异中没有脚本、codemod、生成器或供受委派者使用的技能，就不算应用。如果工作会延续到本会话之后，就提交该文件。
- 构建能完成或证明工作的最小脚本，不要构建框架。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
