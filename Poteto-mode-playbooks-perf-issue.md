# 性能问题

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/perf-issue.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/perf-issue.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责测量、计划、审阅和数字验证。每项修复对应测量，不以读源码替代。**

1. 匹配控制技能捕获基线分析，用 **benchmark-checklist** 审核基线及之后每个数字。
2. 追踪代码以建立假设，未实际运行不宣称性能上限。按最低成本顺序尝试：不做无人使用结果的工作；做但不重复；少做；晚做；在用户不注意时做；并发做；更便宜地做。前项达目标就停。
3. 从分析资料规划，跨函数先 architect，用配置 perf-issue 模型，默认 `claude-opus-5-5-xhigh-fast`，委派实现、按 Subagents 选推理级别，审差异并捕获修改后分析。逐尝试验证再下一项。
4. 解析比较产物，例如 JSON 转 SQLite 后差异查询。无法确定或界面不匹配不算通过，明确指出。
5. PR 引用测量。
6. Opening a PR。

持续优化单指标用 `playbooks/hillclimb.md`。

**回复：** 基线、修改后、差值、产物路径。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
