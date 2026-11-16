# Sentry 错误历史

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/sentry.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/sentry.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 如何搜索

使用 Sentry MCP。

1. **确定范围。** 不知道项目标识和组织时调用：

   ```
   find_organizations
   find_projects
   ```

2. **搜索与目标有关的问题。**

   ```
   search_issues (natural language, e.g., "errors in PaymentService timeout", "unhandled exceptions in uploadFile")
   ```

   可用自然语言，例如 `errors in PaymentService timeout`、`unhandled exceptions in uploadFile`。从目标处理的异常类、函数或类名、检查的错误消息及文件路径构造查询。

3. **按版本和时间收窄。**

   ```
   search_issue_events (filter by release, time, environment, trace ID, tags)
   get_issue_tag_values (for an issue, see distribution across versions, users, environments)
   ```

   前者按发布版本、时间、环境、trace ID 和标签筛选事件，后者查看问题在版本、用户和环境间的分布。对候选问题检查首次和末次出现时间：消失时间是否吻合发布日期；检查受影响版本：哪些出现问题、哪个修复；检查频率轨迹：是否激增后解决。

4. **读取完整事件背景。**

   ```
   get_sentry_resource (pass a Sentry URL or type+ID)
   ```

   传入 Sentry URL 或类型加 ID。调用栈是否经过目标代码？标签和 breadcrumbs 是否匹配防御条件？

5. **查看目标附近发布的版本。**

   ```
   find_releases (around the commit date of the target)
   ```

   围绕目标提交日期查找，将发布版本与 PR 合并时间交叉核对。

6. **谨慎使用 Seer。**

   ```
   analyze_issue_with_seer
   ```

   Seer 的 AI 根因分析用于生成假设，视为推断而非权威。真实事件和调用栈才是一手证据。

## 返回内容

每个相关问题提供：

- ID 和标题。
- 项目与组织。
- 首次、末次出现时间。
- 事件数量，以及已知时的采样率。
- 受影响版本。
- 展示与目标相关性的代表性调用栈原文片段，不用摘要代替。
- 首次或末次时间与目标发布日期的相关性。
- 问题链接。
- 作者评论或解决说明。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
