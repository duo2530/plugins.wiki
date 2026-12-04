# 按可验证单元推进

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-sequence-verifiable-units/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-sequence-verifiable-units/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-sequence-verifiable-units
description: 用于多步骤批量检查、迁移、同类修改，以及提交和 PR 的组织。每个小单元以可验证状态结束，检查后再继续，按能向审阅者证明结果的顺序交付。
disable-model-invocation: true
```

把工作安排成小单元，每个单元结束时都处于可检查的状态。当前单元的检查未通过前，不推进下一单元。

批量修改、迁移或一连串类似编辑中，每个单元都形成闭环：已知良好状态、一次变更、运行检查、继续。即使用工具执行编辑，也要运行逐单元检查。

按能证明工作正确的顺序交付：先失败测试，再修复；先删减，再调整结构；先基准，再实验变更。每个提交都可独立落地。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
