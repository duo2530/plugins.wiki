# 按可验证单元推进

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-sequence-verifiable-units/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-sequence-verifiable-units/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-sequence-verifiable-units
description: 用于多步骤批量检查、迁移、同类修改，以及提交和 PR 的组织。每个小单元以可验证状态结束，检查后再继续，按能向审阅者证明结果的顺序交付。
disable-model-invocation: true
```

将工作按小单元排序，每个结束时都能检查，当前单元通过前不进入下一个。

**原因。** 在引入问题的单元立即发现，定位便宜；一批完成后才发现，问题被埋住，后续又建立在坏基础上。按相同顺序交付，让审阅者看到先失败后通过的证据。

**执行。** 批量检查、迁移、同类编辑时，每次变更后验证再继续。每个单元包含已知良好状态、一次修改、运行检查。先变基到干净主干，确保检查针对真实基线。工具执行修改时，逐单元检查几乎免费，也必须做。

**交付。** 按证明顺序组织提交和 PR。典型是先提交失败测试，再在其上提交修复；也可以先删减后调整结构、先捕获基线后处理、先基础结构后功能。每个提交独立可交付，整个顺序形成论证。

本原则补充 **prove-it-works** 和 **build-the-lever**：前者让检查真实，后者让逐单元检查便宜。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
