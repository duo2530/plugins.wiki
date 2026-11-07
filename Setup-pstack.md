# 配置 pstack

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/setup-pstack/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/setup-pstack/SKILL.md) · 源码版本 `6b0300214a09`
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

默认角色映射见第 5 步。已有规则时读 `# budget` 和角色值，否则用默认。第 5 步未列出的旧角色，例如 `how critics`，应删除。

### 3. 预算、映射、确认

**先问预算。** 优先 `AskQuestion`，使用以下精确标签。已有预算则说明，未配置时说明 large 等同技能默认：

- `unlimited — max reasoning`
- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**应用预算。** 从技能默认构建表，重跑保留用户改过系列、列表、别名的角色。四档把真实模型及评审列表的推理标记设为 max、xhigh、high、medium。标记在末尾或末尾 fast 之前，级别顺序 `max` > `xhigh` > `high` > `medium` > `low`。结果不在可用集，就选同系列不超过目标的最高级；没有则标待选。别名不变。例如 unlimited 把 `claude-opus-5-5-xhigh` 变为 `claude-opus-5-5-max`；Grok 最高 xhigh，保持 `grok-4.7-xhigh-fast`；large 保持默认；small 使用 `claude-opus-5-5-medium`、`grok-4.7-medium-fast`。

**展示并确认。** 展示每个角色与模型，不可用真实标识标待选，并列第 2 步删除的行。用 `AskQuestion` 问接受还是改角色，提供检测模型及两别名；别名都使用父聊天模型，Auto 用户可保持 Auto。arena runners、architect runners、interrogate reviewers 是列表，每项包括别名各启动一个子代理，因此长度决定数量。`arena cross-judge pool` 也是列表，但只运行一个不同系列评审，按顺序尝试，按偏好排序，别名不评审。`swarm workers` 是每个执行代理默认值，除非竞赛逐分支指定。

### 4. 校验

写入的真实标识必须在检测集，别名始终有效。所选不可用就停止重新询问。

### 5. 写规则

文件含 `alwaysApply: true`、预算标签与目标级别、每角色一行，标签与 poteto-mode 一致。整文件覆盖保证重跑幂等。格式如下：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model`). Alias entries in a panel list still count toward its fan-out.
# budget: large (xhigh)
feature, refactoring: grok-4.7-xhigh-fast
bug-fix: grok-4.7-xhigh-fast
perf-issue: grok-4.7-xhigh-fast
hillclimb: grok-4.7-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh
hardest tasks: claude-opus-5-5-xhigh
how explorer: grok-4.7-xhigh-fast
how explainer: claude-opus-5-5-xhigh
why investigators: grok-4.7-xhigh-fast
why synthesizer: claude-opus-5-5-xhigh
reflect tooling: grok-4.7-xhigh-fast
reflect judgment, divergent, synthesizer: claude-opus-5-5-xhigh
arena runners: claude-opus-5-5-xhigh, grok-4.7-xhigh-fast
arena cross-judge pool: claude-opus-5-5-xhigh, grok-4.7-xhigh-fast
swarm workers: grok-4.7-xhigh-fast
architect runners: claude-opus-5-5-xhigh, grok-4.7-xhigh-fast
interrogate reviewers: claude-opus-5-5-xhigh, grok-4.7-xhigh-fast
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
