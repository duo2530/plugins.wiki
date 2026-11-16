# Databricks 分析与系统表

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/databricks.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/databricks.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 来源包含什么

Databricks 提供产品分析、数据管道与仓库遥测，与 Datadog 互补。Datadog 是*基础设施和运行时*视角，Databricks 是*产品和数据*视角：用户做了什么、运行哪些实验、功能使用如何变化、阈值常量从何而来。

- **产品分析事件。** 原始表 `your_warehouse.events.analytics_track_event`，以及 `<your_analytics_db>.<schema>.<table>` 中按事件拆分、带类型且去重的 dbt 模型。行为包括功能调用、点击、接受或拒绝、提交、客户端报告错误。
- **用量和计费事件。** `your_warehouse.events.usage_event` / `<your_analytics_db>.<schema>.stg_usage_events`，以及 `your_warehouse.events.raw_model_event` / `<your_analytics_db>.<schema>.stg_raw_model_events`。适合调查成本或规模推动的决策。
- **实验和功能开关数据。** 曝光和结果表。**结构因公司而异**，先用 `SHOW TABLES` 探查，不假设表名。
- **系统表。** `system.query.history`、`system.compute.warehouses`、`system.billing.*`、`system.access.audit`。回答查询是否昂贵、运行频率、仓库负载何时突增。
- **dbt 血缘。** `<your_analytics_db>.<schema>` 中的模型揭示哪些管道依赖某表或字段。上游变化常促成下游代码修改。
- **Databricks Notebook。** 工程师在代码变更前写的探索分析。**SQL MCP 无法查询**，怀疑原因在 Notebook 中时记录缺口。

## 如何搜索

使用 Databricks SQL MCP，主要工具是 `execute_sql_read_only`。返回 `statement_id` 时，用 `poll_sql_result` 轮询，不要重新运行查询。

**查询前先了解结构。** 公司结构不同，先探查再信任表名：

```sql
SHOW TABLES IN <your_analytics_db>.<schema> LIKE '*<keyword>*';
DESCRIBE TABLE <your_analytics_db>.<schema>.stg_<event>;
```

**每次查询都限定时间。** 表很大，无约束扫描会超时。事件按 `_timestamp`、查询历史按 `start_time` 筛选，通常取发布日期前后各约 30 天，有充分理由才扩大。

**优先带类型的 dbt 模型，而非原始表。** `<your_analytics_db>.<schema>.<table>` 已去重、带类型并采用 liquid clustering；原始 `your_warehouse.events.analytics_track_event` 有重复和无类型 `properties_json`。模型名模式是 `stg_<source>_<event_name_with_underscores>`，`<source>` 为 `app`、`backend`、`website` 或 `cli`。仅凭模式无法确定时，使用 `SHOW TABLES` 确认。只有没有 dbt 模型，或需要刷新延迟内的最新事件时，才查原始表。

**带类型 dbt 模型的列约定**，了解后可减少一次 `DESCRIBE`：

- `_timestamp`、`_id`、`_auth_id`、`_request_id`、`event_name`：各模型的标准列。
- `properties_<name>`：带类型、下划线命名的事件属性，例如 `properties_entrypoint`、`properties_size_bytes`。
- `context_team_id`、`context_client_version`、`context_country`、`context_client_os`：已提取的客户端上下文。

### 常有价值的调查方式

选择符合目标的表和列组合：

1. **事件使用轨迹。** 在 PR 合并前后各 30 天，对相关 `stg_*` 模型按天计数。合并后一两天从零跃升为稳定流量，是功能随 PR 上线的较强间接证据；衰减到零可能意味着弃用或删除。
2. **保护或防御检查的来源。** 查看 PR 前 14 天相关 `properties_<name>` 的中位数、p99、最大值。p99 与代码阈值吻合，暗示数字来自数据。
3. **实验或开关。** 用 `SHOW TABLES ... LIKE '*experiment*'` 找曝光表，再统计 PR 日期附近相关 flag key 各变体曝光量。
4. **迁移、回填或性能重写的查询历史。** 对 `system.query.history` 使用 `statement_text ILIKE '%<table_or_symbol>%'` 和紧凑 `start_time` 窗口，按 `total_duration_ms` 排序，或聚合 `SUM(read_bytes)`、`COUNT(*)`，寻找可能促成改动的昂贵查询。
5. **dbt 血缘。** 目标读写 `<your_analytics_db>.<schema>` 模型时，其在本仓库的 Git 历史常有理由。交给 Git 调查代理，不自行跨来源追查。

## 有价值的证据

除上述模式外，还包括：

- 防御代码 PR 之后几天，某错误分类事件降到接近零，暗示该类错误被解决。
- 曝光表的记录在 PR 发布日期附近，以目标功能开关 key 记录 `shipped` 或 `concluded` 决策。

## 常见陷阱

- **有埋点不代表有因果。** 事件存在说明有人关心并记录，不证明目标代码因此存在。声称因果前，配合 Git 调查代理提供的 PR 或提交引用。
- **未察觉的埋点变化。** 事件数量阶跃可能只是开始记录新事件，不是用户行为变了。解释为功能上线前，检查同窗口埋点 PR。
- **结构漂移。** 今天的类型列在代码写入时可能不存在，旧数据属性可能只在原始 `properties_json` 中。
- **dbt 刷新延迟。** `<your_analytics_db>.<schema>.*` 定期重建，常为每小时或每天。查询最近几小时事件时，回退到 `your_warehouse.events.*`，按 `_id` 去重。
- **公司专属表。** 实验、开关、计费和用量表各不相同。不要从未确认存在的表报告结果，先 `SHOW TABLES`、`DESCRIBE TABLE`。
- **保留期断点。** 相关时间早于数据保留期或模型创建时，是缺口，不是空结果。明确说明，防止综合代理把“没有结果”当“没有活动”。
- **Notebook 不可查询。** SQL MCP 看不到 Notebook，怀疑理由在其中时返回缺口。

## 返回内容

每项相关发现提供：

- 类型：产品事件、实验曝光、用量或计费事件、系统表记录、dbt 模型。
- 完整限定表名和实际运行的精确查询。
- 时间窗口。
- 简短数字摘要，包括计数、分位数、首次和末次时间。**不要倾倒原始行。**
- 与目标发布日期的时间相关性，例如“首条记录 2024-08-15，PR #49074 于 2024-08-14 合并”。
- 相关性与强度：直接、间接或薄弱。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
