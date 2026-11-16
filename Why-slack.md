# Slack 讨论

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/slack.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/slack.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 如何搜索

不同 Slack MCP 工具有差异。先确认可用 MCP 并查看工具结构，可能需要 `mcp_auth`。认证失败就停止并报告缺口。

1. **限定作者。** 搜索 PR 作者在合并日期附近的消息，能大幅缩小范围，常能找到关键线索。
3. **搜索 PR URL。** Slack 审阅和讨论常附 PR 链接，搜索完整 URL 或 `/pull/<number>`。
4. **搜索错误字符串。** 代码处理具体错误时，搜索错误文字，常能找到事故讨论。

## 常见陷阱

- **历史频道限制。** 保留策略可能删除早期消息。某日期之前始终查不到时，注明保留期限断点。
- **未搜索的私信。** 许多决策在无法检索的私信发生，这是已知限制。
- **把玩笑当决策。** Slack 语气随意，“哈哈直接做吧”即使出现在提交前，也不算决策，要找认真讨论。
- **单条消息缺少背景。** 脱离讨论串会改变含义，始终读取完整线程。
- **认证失败。** MCP 未认证就停止，不编造发现，报告 Slack 不可检索。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
