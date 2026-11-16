# 配置 pstack

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/setup-pstack/SKILL.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/setup-pstack/SKILL.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: setup-pstack
description: 配置各角色模型及推理预算，检测可用模型，写入始终应用的规则覆盖技能默认值。用于 /setup-pstack、配置 pstack 模型或预算、调整模型选择。
```

写入 `~/.cursor/rules/pstack-models.mdc`，设置各角色模型。

## 步骤

### 1. 检测模型

枚举本会话可传给 `Task` 子代理的模型标识，这是可靠依据。Cursor 有列出用户权限模型的 API、CLI 时优先用它补全。完全无法检测时，请用户提供可用标识。不写未经确认的真实模型名。`inherit-parent`、`auto` 虽非检测到的标识，始终有效。

### 2. 加载现状

默认角色映射见第 5 步。已有 `~/.cursor/rules/pstack-models.mdc` 时，读取 `# budget` 和各角色值作为当前选择，否则从默认值开始。删除第 5 步未列出的退役角色，例如 `how explorer` 或 `why investigators`。

没有 `# defaults: 2` 行的规则来自旧版配置流程。旧流程为所有角色写入了配置行，因此其中一些是旧默认值，并非用户主动选择。匹配 `grok-*` 的标识视为旧标识。第 3 步前按以下规则替换：

- `feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb`、`reflect tooling` 或 `swarm workers` 中的旧标识，替换成第 5 步对应角色的默认值。
- `hardest tasks` 中的 `claude-opus-*` 值，替换成第 5 步对应角色的默认值。
- 组合角色（`arena runners`、`arena cross-judge pool`、`architect runners`、`interrogate reviewers`）的列表若恰好包含一个 `claude-opus-*` 和一个旧标识，无论顺序如何，都替换为第 5 步该角色的列表。其他列表中，每个旧标识替换为 `claude-opus-5-5-high-fast`。

其他所有值都视为用户选择并保留，包括其他角色中的旧标识，以及所有 `inherit-parent` 或 `auto` 值。告诉用户替换了哪些值。

### 3. 预算、映射、确认

**先问预算。** 优先 `AskQuestion`，使用以下精确标签。已有预算则说明，未配置时说明 large 等同技能默认：

- `unlimited — max reasoning`
- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**应用预算。** 从技能默认值构建表，重新运行时保留用户通过系列、列表或别名（`inherit-parent`、`auto`）改过的角色。模型系列按 **arena** 阶段 A 定义，Fable 是独立系列。每个角色的目标推理级别，由其默认级别按预算移动得出：`large` 保持原级别，`unlimited` 提高一级，`medium` 降低一级，`small` 降低两级。级别顺序是 `max` > `xhigh` > `high` > `medium` > `low`，到达两端就停留在该端。大多数默认值为 xhigh，预算标签表示这些默认值最终对应的级别。

将角色中所有真实模型标识的推理标记，包括组合列表项，都设为该角色的目标级别。推理标记在末尾，或末尾 `fast` 之前。结果不在检测集时，选择同系列不超过目标级别的最高可用标识；没有则标记该角色需要选择。别名不变。例如 `unlimited` 把 `claude-opus-5-5-xhigh` 变为 `claude-opus-5-5-max`，把 `claude-opus-5-5-high-fast` 变为 `claude-opus-5-5-xhigh-fast`，并保持 `claude-fable-5-2-max`。Gemini 最高为 high，因此 `unlimited` 下回退后仍为 `gemini-4-carbon-high`。`small` 把前两个 Opus 标识分别变为 `claude-opus-5-5-medium` 和 `claude-opus-5-5-low-fast`。Fable 5.2 和 Gemini 都没有 fast 标识，绝不能写出这样的标识。

**展示并确认。** 展示每个角色与模型，不可用真实标识标待选，并列第 2 步删除的行。用 `AskQuestion` 问接受还是改角色，提供检测模型及两别名；别名都使用父聊天模型，Auto 用户可保持 Auto。arena runners、architect runners、interrogate reviewers 是列表，每项包括别名各启动一个子代理，因此长度决定数量。`arena cross-judge pool` 也是列表，但只运行一个不同厂商的评审，按列表顺序尝试，按偏好排序。Fable 与其他 Claude 模型属于同一厂商。别名不评审。`swarm workers` 是每个执行代理默认值，除非竞赛逐分支指定。

### 4. 校验

写入的真实标识必须在检测集，别名始终有效。所选不可用就停止重新询问。

### 5. 写规则

文件含 `alwaysApply: true`、`# defaults: 2` 行、预算标签及该标签表示的推理级别、每角色一行，标签与 poteto-mode 一致。整文件覆盖保证重跑幂等。格式如下：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model`). Alias entries in a panel list still count toward its fan-out.
# defaults: 2
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh
bug-fix: claude-opus-5-5-xhigh
perf-issue: claude-opus-5-5-xhigh
hillclimb: claude-opus-5-5-xhigh
judgment and prose: claude-opus-5-5-xhigh
hardest tasks: claude-fable-5-2-max
reflect tooling: claude-opus-5-5-high-fast
reflect judgment, divergent, synthesizer: claude-opus-5-5-xhigh
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-carbon-high
arena cross-judge pool: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-carbon-high
swarm workers: claude-opus-5-5-high-fast
architect runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-carbon-high
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-carbon-high
```

### 6. 告知

说明规则已写入、对新会话生效，重跑可更新。

### 7. 可选验证技能

查项目有无 `verify-*` 或其他实际操作应用工具。没有时只提议一次，用 `/create-verification-skill` 生成项目内验证；同意后调用，按工作区、用户或插件安装位置解析。拒绝则继续，不施压。

### 8. 可选形式化验证

查项目有无针对代码运行模型检查器、证明或验证器的技能。没有时只提议一次，用 `/create-formal-verification-skill` 证明关键性质在声明范围内的所有情况成立，而非仅测试用例。答应则调用，拒绝则继续。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
