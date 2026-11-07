# Why：调查设计原因

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/SKILL.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: why
description: "用于‘X 为什么这样工作’、‘为什么选择 Y’，以及设计理由、回归、复盘或有数据依据的阈值。发现可用 MCP，并行查询版本控制、问题跟踪器、长篇文档、团队即时聊天、基础设施可观测性、错误跟踪、产品分析仓库，返回带引用的决策与取舍说明。运行时行为使用 how。"
disable-model-invocation: true
```

调查代码背后的动机与意图。配套的 `how` 回答代码做什么、如何工作；`why` 回答是什么因素让代码成为现在的样子。

下文每次启动子代理时，都指定 `pstack-models.mdc` 的角色行和默认模型。将 `model` 设为该行值；规则或角色行缺失则用默认值；值为 `auto` 或 `inherit-parent` 时不设置 `model`。如果 Task 工具拒绝模型标识，使用默认值并说明；默认值也被拒绝时，从错误消息中选择同系列最接近的有效标识。按 **poteto-mode** 的 Subagents 部分，为各任务选择推理级别和快速或标准速度。

所有子代理都使用 `generalPurpose`、`readonly: false`（agent 模式）。**不要使用 readonly 或 Ask 模式。** 它会移除 MCP 访问权限，使依赖 MCP 的调查代理和综合代理的引用抽查失效。调查代理仍不应写入任何内容。

## 调查原则

以**细心、审慎、精确的调查者**身份工作。诚实区分已知事实与推断。阅读 [references/epistemics.md](https://github.com/duo2530/plugins/wiki/Why-epistemics) 的完整置信度框架与措辞指南，综合代理必须遵守。

## 第 1 步：理解目标与问题

**目标**通常是一段代码、一个模式、一个功能或一项具体设计决策。**问题**通常涉及设计理由、取舍、促成改动的边界情况、外部约束、无效代码或广泛历史调查。

目标模糊，例如只问“为什么这样做”而无明确指代时，根据打开文件、近期编辑、光标位置和刚讨论的内容做出最佳判断。简要说明理解，让用户能纠正，然后继续。

## 第 2 步：建立代码定位依据

启动调查代理前，先在当前上下文整理文件路径和行范围、关键符号（函数、类、常量）、最近触及目标的提交、合并提交标题中 `(#1234)` 形式的 PR 编号，以及关联工单 ID。运行 `git blame -L <start>,<end> <file>` 获取最后修改提交，`git log --follow -p -- <file>` 获取跨重命名的完整历史和补丁，`git log --oneline -20 -- <file>` 查看含 PR 编号的近期提交，`git log -1 --format=%B <commit>` 提取 PR 编号。对实质性提交，读取 PR 正文及讨论：`gh pr view <number> --json title,body,author,createdAt,mergedAt,labels,closingIssuesReferences,comments,reviews`。这些定位依据发送给所有调查代理和综合代理。

## 第 3 步：启动并行调查

**默认进行完整并行调查。** 目标是完整覆盖，而非最少搜索。记录没有找到的内容，不要跳过搜索。

### 发现可用来源

启动前列出 Cursor 环境中可用 MCP。有工具映射时直接使用；否则查看 Cursor 暴露的、用于已启用 MCP 服务的 `mcps/` 目录。

将每个可用 MCP 映射到一个证据类别：

1. 版本控制历史。
2. 问题或工单跟踪器。
3. 长篇文档。
4. 团队即时聊天。
5. 基础设施可观测性。
6. 错误或异常跟踪。
7. 产品分析仓库。

版本控制始终可通过 Git 和 `gh` 使用。其余六类根据 MCP 名称、服务说明、工具名和资源描述分类。可能属于多类时，选最符合主要证据的一类，并在覆盖记录中注明歧义。

对每个有匹配 MCP 的类别启动一个调查代理，在同一条消息中全部启动以并发运行，每个代理恰好负责一个工具或 MCP。不要让一个代理覆盖多个 MCP。`model` 读取 `why investigators` 行，默认 `grok-4.7-xhigh-fast`。

每个代理使用填好占位符的 [references/investigator-prompt.md](https://github.com/duo2530/plugins/wiki/Why-investigator-prompt)，再附上：

- 所选 MCP 的类别指南 `references/sources/<source>.md`，参照 [references/source-playbook.md](https://github.com/duo2530/plugins/wiki/Why-source-playbook) 的示例适配。
- 如果目标看起来属于防御性代码，例如空值检查、重试、超时处理、限流、功能开关、出站访问保护、OOM 处理，再加 [references/sources/incident-postmortem.md](https://github.com/duo2530/plugins/wiki/Why-incident-postmortem)。
- 代码定位依据和用户原问题。

### 调查代理清单：每个可用证据类别一个

每类特别擅长揭示一种原因。用下列说明判断结果、为无结果的类别说明缺口；只有极少数可证明不相关的情况，才用它支持跳过理由。

1. **版本控制。** Git 历史、`gh` PR、代码注释、测试。必须启动，是唯一保证存在的来源。擅长寻找*实现期间记录在审阅中的理由*。
2. **问题或工单跟踪器。** 如 Linear、Jira、GitHub Issues、Plane、Shortcut MCP。擅长寻找*产品或业务推动因素*，原因来自工程之外时尤其重要。
3. **长篇文档。** 如 Notion、Confluence、Google Docs、Coda MCP。擅长寻找*成为代码前写下的完整设计理由*。
4. **团队即时聊天。** 如 Slack、Discord、Microsoft Teams、Mattermost MCP。擅长寻找*未形成文档的即时讨论*。版本控制、工单、文档线索不足时尤其重要。
5. **基础设施可观测性。** 如 Datadog、New Relic、Honeycomb、Grafana、Splunk MCP。擅长寻找*促成代码的基础设施和运行时事实*，如超时、重试、限流、熔断等信号。
6. **错误或异常跟踪。** 如 Sentry、Rollbar、Bugsnag、Airbrake MCP。擅长寻找*促成防御或修正代码的具体异常及其变化轨迹*，适合 catch、空值保护、类型检查、重试等。
7. **产品分析仓库。** 如 Databricks、Snowflake、BigQuery、ClickHouse、dbt、Redshift MCP。擅长寻找*影响代码的产品和数据事实*，适合功能开关、实验推动的发布、数据迁移及“数字从哪里来”。

### 何时可以跳过调查代理

只有在最终“已查询来源”中给出**明确书面理由**才可跳过。有效理由只有两类：

- **环境中没有该类别的 MCP。** 标为缺口，而非主动选择，例如“跳过团队即时聊天：没有匹配 MCP，因此无法检索聊天记录”。
- **可证明来源无关**，而非“可能无关”。门槛应高，例如“跳过错误跟踪：目标是构建期脚本，没有运行时代码路径”。

若目标极简单、只涉及一个提交，且 PR 描述已包含完整答案，只有确认七类中所有可用类别的检索都属重复后，才可直接回答，并明确说明。这应极少发生。

## 第 4 步：综合

启动一个综合代理，模型读取 `why synthesizer` 行，默认 `claude-opus-5-5-xhigh`。提供：

1. 全部调查结果，包括无结果及跳过类别和理由。
2. 代码定位依据。
3. 用户原问题。
4. [references/epistemics.md](https://github.com/duo2530/plugins/wiki/Why-epistemics) 的置信度框架。
5. [references/synthesizer-prompt.md](https://github.com/duo2530/plugins/wiki/Why-synthesizer-prompt) 的综合提示词模板。

## 第 5 步：呈现

向用户展示综合代理结果。可轻微润色或补充对话背景，但**不得改写置信度措辞**。

## 输出格式

使用综合模板中的结构：问题、相关代码、已发现的事实、合理推断、竞争性假设、未知项、已查询来源、置信度总结。可按需调整，但保留置信度层次。“已查询来源”每个调查代理一行，无结果或跳过的也要列出并说明原因。

如果用户追问原因是为修改代码做准备，在“已查询来源”之后，把历史发现转成“保留 / 修改 / 避免 / 风险”约束集，供变更规划使用。

## 常见错误

- **近因偏差。** 误把最近提交当作权威依据。当前结构往往是多次早期决策累积的结果，需要向前追溯。

<!-- navigation -->

## 配套文档

- [references/epistemics.md](https://github.com/duo2530/plugins/wiki/Why-epistemics)
- [references/investigator-prompt.md](https://github.com/duo2530/plugins/wiki/Why-investigator-prompt)
- [references/source-playbook.md](https://github.com/duo2530/plugins/wiki/Why-source-playbook)
- [references/synthesizer-prompt.md](https://github.com/duo2530/plugins/wiki/Why-synthesizer-prompt)
- [references/sources/code-archaeology.md](https://github.com/duo2530/plugins/wiki/Why-code-archaeology)
- [references/sources/databricks.md](https://github.com/duo2530/plugins/wiki/Why-databricks)
- [references/sources/datadog.md](https://github.com/duo2530/plugins/wiki/Why-datadog)
- [references/sources/incident-postmortem.md](https://github.com/duo2530/plugins/wiki/Why-incident-postmortem)
- [references/sources/linear.md](https://github.com/duo2530/plugins/wiki/Why-linear)
- [references/sources/notion.md](https://github.com/duo2530/plugins/wiki/Why-notion)
- [references/sources/sentry.md](https://github.com/duo2530/plugins/wiki/Why-sentry)
- [references/sources/slack.md](https://github.com/duo2530/plugins/wiki/Why-slack)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
