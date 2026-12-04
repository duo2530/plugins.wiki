# 多阶段或多 PR 计划

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/multi-phase-plan.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责计划，不负责代码。计划是一份负责人逐项执行、操作者根据证据审计的清单。** 计划本身就是交付物，不要实施。

1. 变更只有一两个文件且方法明确时，跳过计划，说明后停止。
2. 写计划前，按 `playbooks/prototype.md` 通过原型解决未决问题。只就运行实验无法解决的产品或偏好选择询问操作者。
3. 编写计划文件。开头说明将发生什么变化、按落地顺序列出 PR 标识，并提供依赖图。依赖图说明哪些 PR 独立且从主干分支、哪些等待哪些，以及各自可修改的文件。然后每个 PR 一节。一个 PR 对应一个变更，并有自己的证据，遵循 **sequence-verifiable-units**。各节以复选框列出依赖、编辑文件、构建的单项变更、可见结果和验证。
4. 只有测试不足以证明正确。一个 PR 的单元、现场和性能复选框全部勾选，才算验证完成。每项现场检查都在真实界面上运行具体场景，明确通过条件。性能检查写明指标、探测方法、先测得的主干基准和失败阈值。改变交互的 PR 必须等操作者评审后再合并。
5. 返回计划路径后停止。只有操作者明确允许，才开始执行。

**回复：** 计划路径、PR 标识及依赖、需评审后才能合并的集合，以及仍未证明的事项。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
