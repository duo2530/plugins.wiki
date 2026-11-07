# 创建 PR

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/opening-a-pr.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

其他流程结束时调用。

**工作树。** 从 main 建 Git 工作树，子代理继承。同分支多个 Task 各用独立工作树，或其间 `git fetch && git reset --hard origin/<branch>`。无关脏改先提补丁，在新工作树应用；混乱工作树从 main 重置，以最小改动重做。

**提交。** 经常提交，开 PR 前变基成小而有序单元，每个都可交付、能解释推理。刚完成提交内修正用 amend，可分离就新提交。正文不重复标题。

**写作。** 提交前 cursor-team-kit 的 `/deslop`，审阅前 `/no-comments`。标题、描述、提交正文用 `/technical-writing`，除 Diátaxis 外全部应用，STE 要求动作同词、保留冠词、能用简单动词就不用 -ing，再 `/unslop`。

**标题。** Conventional Commits `type(scope): subject`，无句号。type 可 feat、fix、docs、refactor、test、chore、perf；scope 为领域。主题简短、祈使、必要时具体符号，例如 `fix(pstack): retarget opening-a-pr babysit trigger`。

**描述。** 一分钟简报，不是实验笔记。为已有差异的审阅者说明原因、排除范围、风险、证据。短句少标识，不堆文字。会成为 squash 正文，控制约四十行。按顺序用 H2，空节删：

- `## Why`：问题方案，一到三句，不加 SHA、变基谱系、“基于 main”前言。
- `## What changed`：一到三条，必要才点符号路径，重命名与改目标写清两端。
- `## Scope`：必需，一到三项覆盖和明确不做内容，不列符号路径、不逐文件讲解。
- `## Tradeoffs`：只有审阅者会追问的真实替代选择。
- `## Blast Radius`：一两句受影响对象及为何安全或有风险，main 失败时说明放任代价。
- `## Verification`：一到三条真实运行路径和结果。性能一个带单位 `before → after` 主数字，详情链接，不贴样本方法、并行记录、指标表。

章节后可附支持主张的截图视频。完整 SHA、代理记录、工具纠正长文、逐文件清单、CLEAN 结论放链接产物。

**平台。** 首次操作前确定并沿用。默认 gh，Origin 可用且解析仓库则 origin pr，否则记录回退，不要求 gt。

**内置工具。** 会话有 PR 工具时，创建、编辑、改 base、标 ready 必须用它，不用 CLI，避免丢失其跟踪信息。其余操作或无工具时用选定平台。

**规模与依赖。** 五个窄 PR 优于一个大项。根对主干，子分支精确基于父 tip，PR base 指父分支；父合并后按 Shipping 第 4 步移子到主干。无内置工具时，用 `origin pr create --status open --base <parent-branch>`、`gh pr create --base <parent-branch>` 创建，`origin pr edit <pr> --base <parent-branch>`、`gh pr edit <pr> --base <parent-branch>` 调整。独立任务才从主干分，实质依赖工作前先变基主干。

**就绪。** 每个 PR 都开 ready，不开草稿。工具可能默认草稿，显式 `draft: false`；Origin `--status open`，gh 不加 `--draft`。仍是草稿则用工具或 `origin pr ready <number>`、`gh pr ready <number>` 改。提状态前 `origin pr view <number>` 或 `gh pr view <number>` 回读。

**跟进。** 开 PR 不启动 babysit，贴 URL 后继续构建，阶段或整组完成、用户要求才另开跟进。每新 PR 都跟会拖慢构建，后续推送又重跑检查。反馈偏离目标时反对。

子代理开 PR 后做 deslop、no-comments、贴 URL，返回父代理，不跟进；Autopilot 负责人例外，其任务说明本身就是跟进授权。代码就绪后启动循环、报告可合并，不必等整组建好。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
