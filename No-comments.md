# No comments：审查并去除注释

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/no-comments/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/no-comments/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: no-comments
description: 启动 Comment Sicko，修复接受的发现，并为注释声称的约束提出可执行机制。
disable-model-invocation: true
```

启动 Comment Sicko，处理接受的发现，尊重其独立新视角。

## 范围

使用调用方指定文件或差异；否则使用相对基准分支的当前差异，包括工作树，默认基准为 `main`。

## 步骤

1. 通过 `Task` 启动 `subagent_type: "comment-sicko"`，传范围，按 **poteto-mode** 选择推理与速度，不重复它的规则。
2. 检查报告和差异。拒绝产品代码修改、越界、删除受例外保护的注释、错误 `MUST KILL` 理由，以及把有意保留代码本身视为罪证的标记。指出本仓库代码意外行为、要求改结构的标记仍应处理，不恢复对应注释。只有证明涉及无法改变的外部事实才允许保留。审查遗漏的范围内 lint、TypeScript 抑制注释；涉及正确性或安全的抑制仍属 `MUST KILL`。恢复删除必须有精确例外和范围内证据。证据薄弱的 `IMPORTANT`、`do not remove` 删除或保留，先对符号运行 `/how`、`/why`。删除理由有歧义，不恢复；保留理由被否定或仍有歧义，删除。报告被拒绝时回退，明确原因并重跑一次；第二次仍拒绝，报告未结并让 `/no-comments` 失败。
3. 接受的简单问题直接删除无效路径、参数，或使用真实 API。需要结构设计时，对接受问题集及周边代码运行一次 `/architect`，停在草图，留第 4 步实现。
4. 范围内实施最小根因修复，移除所有指出的绕过。根因越界时，只交付范围内最小修复，其余报告未结。**principle-fix-root-causes** 和 **principle-redesign-from-first-principles** 只指导意图，不授权扩范围，不修范围外实例，不添加症状保护。
5. `do not remove`、`do not change wording`、`talk to X before changing` 等约束注释，外部不可变事项可保留。提出范围内最低成本的类型、运行时、测试或 CI lint 机制，并等待交互批准；无人值守、评测必须已有调用方预先批准。获准就编码约束再删注释；否则删注释、报告约束未落实，并勾勒范围外工作。
6. 报告删除数、恢复注释、重跑、架构草图、修复、机制建议、已实现机制、未强制约束及其他未结工作。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
