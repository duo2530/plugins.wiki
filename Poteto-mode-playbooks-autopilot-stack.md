# Autopilot-stack：自主构建但不合并

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/autopilot-stack.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

运行 Autopilot-full，但不合并。

1. **第 5 步改为验证后停止。** 每 PR 当前 SHA 已验证、CI 通过后交给操作者。交接后无其批准，任何人不得推送。每次循环提示都指定本文件，确保看见不合并规则。
2. **只有依赖另一 PR 时才堆叠。** 这是第 3 步唯一例外，按 `playbooks/opening-a-pr.md` 的 Size and stacks，以所依赖分支而非主干为基准。第 2 步变基相应改为各 PR 变基父分支、根 PR 变基主干。下层新 SHA 导致上层重新堆叠，`git patch-id` 不变的仍可保留验证结论。

**回复：** 列各 PR 与结论，不列合并结果。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
