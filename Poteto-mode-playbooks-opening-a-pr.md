# 创建 PR

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/opening-a-pr.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

在每个其他流程结束时调用。

从主干创建的 Git 工作树中工作，不混入无关改动。通过变基整理成小而可落地的提交。提交前对差异运行 `cursor-team-kit` 的 `/deslop`。

标题为 `type(scope): subject`，如果某个真实符号承载了本次变化，就在标题中点名。正文是一份一分钟可读完、少于 40 行的简报。依次使用以下 `##` 标题，省略空章节：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写评审者本来会追问的被否决方案）、`## Blast Radius`、`## Verification`。

后续依赖 PR 按基准分支堆叠。通过本次运行的 PR 工具，以 `draft: false` 创建可供评审的 PR。没有此工具时，使用不带 `--draft` 的 `gh pr create`；Origin CLI 能解析仓库时，也可用 `origin pr create --status open`。创建 PR 不会启动跟进流程。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
