# 事故与复盘背景

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/incident-postmortem.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/incident-postmortem.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

- **Linear。** 查找带 `incident`、`sev-*`、`postmortem-action-item`、`reliability` 标签的工单。
- **Slack。** 搜索目标代码加入日期附近的 `#sev-*` 和 `#incident-*` 频道。
- **Git。** 提交消息如“fix for incident”“add defensive check”，或“revert”之后跟着“re-apply with...”，都是强线索。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
