---
name: how
description: "用于“X 是如何工作的”、更改某物之前的代码走查，以及放置 / 归属 / 分层问题（“这应该放在哪里”、“哪个包拥有这个”、“这是正确的层吗”）。解释子系统架构、运行时流程、入门心智模型。动机请使用 why。"
disable-model-invocation: true
---

# How

探索代码库以回答“X 是如何工作的？”这类问题。产出达到高级工程师刚入门某个子系统时所需水平的架构解释，足以建立可用的心智模型，但又不会详尽到读起来像带注释的源代码。

每次派生都是一个 Task 子代理，`subagent_type: generalPurpose` 且 `readonly: true`。探索者使用 `pstack-models.mdc` 规则中的 `how explorer` 行（默认 `grok-4.7-xhigh-fast`），每个解释者使用 `how explainer` 行（默认 `claude-opus-5-5-xhigh`）。将 `model` 设为该行的值，如果规则或该行缺失，则设为默认值。当值为 `auto` 或 `inherit-parent` 时，不要设置 `model`。如果 Task 工具拒绝某个 slug，请使用默认值并说明这一点。如果它拒绝默认值，请使用其错误消息中同一家族中最接近的有效 slug。根据 **poteto-mode** 技能的 Subagents 部分，为每项任务选择每个子代理的推理级别以及快速或标准速度。

## 1. 评估复杂度

如果范围含糊，请说明你的解释并开始探索。用户可以纠正方向。

- **简单**（单个模块、一个小工具、一个窄问题，例如“函数 X 是如何工作的”）：不使用探索者。派生一个解释者，在一趟中完成探索和解释，基于 `references/explainer-prompt.md` 构建，但不含探索者发现部分。转到第 4 步。
- **复杂**（跨多个文件或服务的子系统、横切功能、完整架构概览）：转到第 2 步。

存疑时，走简单路径。

## 2. 探索（仅复杂情况）

将问题分解为 2 到 4 个角度，每个角度都是该子系统的一个不同切片。在一条消息中派生所有探索者，每个都带有 `references/explorer-prompt.md` 并填入其角度。

## 3. 合成（仅复杂情况）

所有探索者返回后，派生一个解释者，带有 `references/explainer-prompt.md` 并填入每个探索者的发现。

## 4. 呈现

呈现解释者的输出。为了清晰或对话上下文而做的轻微编辑是可以的。不要大幅改写它。

## 输出格式

解释使用 `references/explainer-prompt.md` 中定义的章节，省略任何不适用的章节：Overview、Key Concepts、How It Works、Where Things Live、Gotchas。