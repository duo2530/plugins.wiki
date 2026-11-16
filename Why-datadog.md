# Datadog 遥测

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/datadog.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/datadog.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 来源包含什么

Datadog 保存运行时记录，即生产环境实际发生的事情，而非计划或讨论。

- **指标。** 团队设置的计数器、仪表值和直方图。指标存在本身说明有人认为这个数字值得观察。
- **监控与告警。** 团队认为足以叫醒值班人的条件。对 `rate_limit_hit > 10/min` 告警，直接说明团队关注该阈值。
- **仪表板。** 团队为子系统挑选的重要观察视图。
- **APM 跟踪与 span。** 请求级运行时数据，适合调查慢和超时原因。
- **日志。** 大量事件记录，常包含促成防御性代码的错误条件。
- **事故。** 正式事故记录、时间线和关联复盘。
- **Notebook。** 团队探索调查，常包含假设和分析。

## 如何搜索

使用 Datadog MCP，先广后窄。

1. **确定所属服务。**

   ```
   search_datadog_services (filter by name or team)
   search_datadog_service_dependencies (see upstream/downstream)
   ```

   按名称或团队筛选服务，检查上下游依赖。

2. **优先查仪表板和监控。**

   ```
   search_datadog_dashboards (query: feature name, service name, symbol)
   search_datadog_monitors   (same queries)
   ```

   用功能名、服务名、符号查询。覆盖目标时记录查询和阈值。阈值常能回答“为什么限制为 N”。

3. **查看目标附近的指标。**

   ```
   search_datadog_metrics (by name pattern, e.g., the feature or symbol)
   get_datadog_metric_context (metadata: description, units, tags)
   get_datadog_metric (timeseries; "was there a spike around the PR date?")
   ```

   按功能或符号模式搜索，读取描述、单位、标签，查看时间序列中 PR 日期附近是否突增。指标轨迹与代码加入或修改时间吻合，是较强支持证据，例如“`payment_timeout` 在 2023-11-03 激增，重试逻辑在 2023-11-06 合并”。

4. **收窄日志，不倾倒原文。**

   ```
   search_datadog_logs (raw log patterns near the target, set use_log_patterns=true)
   analyze_datadog_logs (SQL-style aggregations, only when you need counts)
   ```

   在目标附近查原始日志模式，设置 `use_log_patterns=true`；仅需要计数时用 SQL 风格聚合。以符号、错误字符串或功能名搜索，**强烈优先限定时间**，例如改动前后各 30 天。

5. **APM span 和跟踪。**

   ```
   aggregate_spans    (stats: "how often does this endpoint fail?")
   search_datadog_spans (inspect individual spans)
   get_datadog_trace  (a specific trace ID)
   ```

   分别用于端点失败频率等统计、检查单个 span、读取具体 trace ID。适合超时、重试、慢路径和跨服务行为。

6. **事故。**

   ```
   search_datadog_incidents (by title, team, date range)
   get_datadog_incident     (full detail for a specific incident)
   ```

   按标题、团队、日期范围搜索并读取详情。目标是防御性代码时，搜索加入时间附近的事故。时间线写明“为 X 添加防御检查”的记录接近直接证据。

## 有价值的证据

- 监控查询和阈值对应代码约束，例如代码限制为 100，监控在每分钟超过 100 次请求时告警。
- 目标作者创建的仪表板，其图表对应代码测量或防范的内容。
- 合并前生产指标突增，之后稳定。
- 事故记录引用目标代码、相同符号或错误字符串。
- 改动前时间窗口的日志显示防御代码本应阻止的具体错误模式。

## 常见陷阱

- **相关不等于因果。** PR 前突增、后稳定只是线索，其他改动可能同期发布，检查相邻 PR。
- **过度解释图表。** 图表反映制作者视角。“重试成功率”说明团队关注此指标，不证明它是某行代码存在的原因。
- **遥测消失。** 指标可能改名、删除或保留期短。找不到历史窗口属于缺口，不是空结果。
- **大量噪声。** 按服务、标签、时间积极收窄。用 `analyze_datadog_logs` 聚合，不倾倒原始日志。
- **记录不等于成因。** 测量说明有人关注，不证明代码因此加入，须对照提交和 PR 日期。

## 返回内容

每个相关条目提供：

- 类型：仪表板、监控、指标、日志模式、跟踪、事故或 Notebook。
- 标题或名称。
- 链接或标识，例如仪表板 ID、监控 ID、指标名、事故 ID。
- 所属人或作者，以及创建和修改日期。
- 与问题相关的具体条件、查询或引用，尽可能逐字提供。
- 相关性：对目标原因有什么暗示，关联有多强。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
