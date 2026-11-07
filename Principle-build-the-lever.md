# 先造工具

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-build-the-lever/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-build-the-lever/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-build-the-lever
description: 用于编辑、迁移、分析、检查等非简单工作，不限于批量任务。构建执行或证明工作的 codemod、脚本、生成器或子代理共用技能，让审阅者可重新运行。
disable-model-invocation: true
```

工作不简单时，先构建完成它的工具，不要手工做完。

Codemod、生成器或脚本每次按同一方式工作，可重复运行。审阅者能阅读并重跑这一份产物来核验；手工修改只能重新做一遍来验证。确定性脚本把“相信我”变成“运行它”。

默认先造工具。只有一眼能判断的几处简单修改才跳过。

- 先手工完成一个单元，掌握方法，再写工具；用工具重做该单元并对比手工版本证明一致。让工具可安全重复执行。
- 修改用 codemod 或脚本；重复文件用生成器；分析可导出到 SQLite 查询；验证用可重跑检查。
- 确定性工具优于分发。如果一次就能处理所有单元，自己运行，不派代理手工做脚本能做的事。
- 分发给子代理时，把方法、验证约定和禁止修改范围写成统一技能，放在代理不可修改的位置，防止它们悄悄改变约定。
- 应用本原则必须产生文件。若声称应用，却没有 codemod、脚本、生成器或委派技能差异，就没有真正应用。
- 工作需要在会话后继续使用时，提交工具。

判断门槛是是否简单，不是是否重复。一次性任务若依赖工具才可核验，也值得写。按[最小改动原则](https://github.com/duo2530/plugins/wiki/Principle-laziness-protocol)，只写执行或证明任务的最小脚本，不建框架。

不同于[将经验固化到结构](https://github.com/duo2530/plugins/wiki/Principle-encode-lessons-in-structure)：后者把反复要求变成长期约束，本原则关注当前工作的效率和可审阅性。验证脚本参见[证明有效](https://github.com/duo2530/plugins/wiki/Principle-prove-it-works)。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
