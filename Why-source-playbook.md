# 来源调查指南

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/source-playbook.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/source-playbook.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


Why 为每个可用证据类别启动一个调查代理，各自读取一份来源指南。下表提供常见 MCP 的具体示例，使用同类其他 MCP 时据此适配。

| 类别 | 指南 | 示例 MCP |
|---|---|---|
| 版本控制历史 | [code-archaeology.md](https://github.com/duo2530/plugins/wiki/Why-code-archaeology) | Git、`gh` |
| 问题或工单跟踪 | [linear.md](https://github.com/duo2530/plugins/wiki/Why-linear) | Linear，可适配 Jira、GitHub Issues、Plane、Shortcut |
| 长篇文档 | [notion.md](https://github.com/duo2530/plugins/wiki/Why-notion) | Notion，可适配 Confluence、Google Docs、Coda |
| 团队即时聊天 | [slack.md](https://github.com/duo2530/plugins/wiki/Why-slack) | Slack，可适配 Discord、Microsoft Teams、Mattermost |
| 基础设施可观测性 | [datadog.md](https://github.com/duo2530/plugins/wiki/Why-datadog) | Datadog，可适配 New Relic、Honeycomb、Grafana、Splunk |
| 错误或异常跟踪 | [sentry.md](https://github.com/duo2530/plugins/wiki/Why-sentry) | Sentry，可适配 Rollbar、Bugsnag、Airbrake |
| 产品分析仓库 | [databricks.md](https://github.com/duo2530/plugins/wiki/Why-databricks) | Databricks SQL，可适配 Snowflake、BigQuery、ClickHouse、dbt |

跨类别补充：

- [incident-postmortem.md](https://github.com/duo2530/plugins/wiki/Why-incident-postmortem)：目标是防御性代码时加上，包括空值检查、重试、超时、限流、功能开关、出站访问保护、OOM 处理。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
