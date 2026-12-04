# 配置 pstack

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/setup-pstack/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/setup-pstack/SKILL.md) · 源码版本 `37d9c327ff9d`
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

默认角色映射见第 5 步。已有 `~/.cursor/rules/pstack-models.mdc` 时，读取 `# budget` 和角色值作为当前选择，否则从默认值开始。删除第 5 步未列出的退役角色，例如 `hardest tasks`、`architect runners`、`reflect tooling`、`why investigators`。

旧默认值先使用了其他 Gemini 模型，后来又改为 `gemini-4-neon-high`。因此，不论规则版本如何，组合角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）中的 `gemini-4-neon-high`，以及不匹配 `gemini-4-neon-*` 的其他 `gemini-4-*` 项，均视为旧默认值，逐项替换为 `gemini-4-neon-xhigh`。其他级别的 Gemini 4 Neon 项是用户选择，予以保留。告诉用户替换了哪些项。

没有 `# defaults: 3` 行的规则来自旧版配置。旧配置会为每个角色写入一行，因此部分值只是旧默认值。第 3 步前执行以下替换：

- `arena cross-judge pool` 若恰好包含一个 `claude-fable-*`、一个 `claude-opus-*` 和一个 `gemini-*`，不论顺序，都改为第 5 步该角色的列表。Fable 和 Opus 属于同一厂商，因此 Fable 能参与评审的场景，Opus 也都能参与。
- 将 `# budget: unlimited` 改为 `large`，因为任何角色都不得超过 `xhigh`。
- 如果规则也没有 `# defaults: 2` 行，则将 `grok-*` 视为旧标识。`feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 或 `swarm workers` 中的旧标识改成第 5 步该角色默认值。组合角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）若恰好包含一个 `claude-opus-*` 和一个旧标识，不论顺序，都改成第 5 步该角色的列表。其他列表中，每个旧标识改为 `claude-opus-5-5-high-fast`。

其余值均视为用户选择并保留，包括其他角色中的旧标识，以及所有 `inherit-parent`、`auto` 值。告诉用户替换了哪些值。

### 3. 预算、映射、确认

**先问预算。** 优先 `AskQuestion`，使用以下精确标签。已有预算则说明，未配置时说明 large 等同技能默认：

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**应用预算。** 从技能默认值构建工作表，重跑时保留用户通过系列、列表或别名（`inherit-parent`、`auto`）更改过的角色。系列按 **arena** 阶段 A 定义，Fable 是独立系列。每个角色的目标推理级别，由其默认级别按预算移动得出。`large` 不变，`medium` 降一级，`small` 降两级，级别顺序为 `xhigh` > `high` > `medium` > `low`。任何角色不得超过 `xhigh`，到达最低级别就停留。多数默认值是 `xhigh`，预算标签对应它们移动后的级别。

把角色中每个真实模型标识，包括组合列表项的推理标记，设为该角色目标级别。标记在末尾或末尾 `fast` 之前。结果不在检测集时，选择同系列不超过目标级别的最高可用标识；没有则将角色标为需要选择。别名不变。例如 `medium` 将 `claude-opus-5-5-xhigh-fast` 改为 `claude-opus-5-5-high-fast`，将 `claude-opus-5-5-high-fast` 改为 `claude-opus-5-5-medium-fast`；`small` 分别改为 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 始终使用 `-fast` 标识，每个 Opus 5.5 值都以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast 标识，绝不能写出这样的标识。

Gemini 4 Neon 标识从 `low` 到 `xhigh`，没有 `max` 或 `fast`。它的席位默认使用最高级别 `gemini-4-neon-xhigh`。组合角色中的 Gemini 4 Neon 使用自己的目标级别，即 `xhigh` 按预算移动：`large` 保留 `gemini-4-neon-xhigh`，`medium` 写入 `gemini-4-neon-high`，`small` 写入 `gemini-4-neon-medium`。

**展示并确认。** 展示每个角色与模型，不可用真实标识标待选，并列第 2 步删除的行。用 `AskQuestion` 问接受还是改角色，提供检测到且不超过 `xhigh` 的模型及两别名；别名都使用父聊天模型，Auto 用户可保持 Auto。arena runners、interrogate reviewers 是列表，每项包括别名各启动一个子代理，因此长度决定数量。`arena cross-judge pool` 也是列表，但只运行一个不同厂商的评审，按列表顺序尝试，按偏好排序。Fable 与其他 Claude 模型属于同一厂商。别名不评审。`swarm workers` 是每个执行代理默认值，除非竞赛逐分支指定。

### 4. 校验

写入的真实标识必须在检测集且不超过 `xhigh`，别名始终有效。所选不可用就停止重新询问。

### 5. 写规则

文件含 `alwaysApply: true`、`# defaults: 3` 行、预算标签及该标签表示的推理级别、每角色一行，标签与 poteto-mode 一致。整文件覆盖保证重跑幂等。格式如下：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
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
