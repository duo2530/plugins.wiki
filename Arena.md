# Arena：并行方案竞赛

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/arena/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/arena/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: arena
description: 对同一任务并行生成 N 个候选方案，选一个作为基础，再整合其他方案最强的部分。用于 /arena、‘arena this’，或单次尝试容易锁定错误结构的非简单产物。
disable-model-invocation: true
```

开始前创建待办列表，每阶段一项：界定、并行分发、交叉评审、选择、整合、验证。

## 阶段 A：界定

所有候选收到同一提示词，因此提示词就是约定。

1. 明确每个候选要产出什么。
2. 制定 3–6 项针对当前任务、具体可评分的成功标准。标准供阶段 D 选择使用，候选只看任务。
3. 从 `~/.cursor/rules/pstack-models.mdc` 的 `arena runners` 行选择候选，默认是 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。`auto`、`inherit-parent` 表示父模型，省略 `model` 并启动 `generalPurpose`。Task 拒绝标识时，使用同系列最近的有效标识，或取消席位，至少保留两个候选，并说明。系列按前缀划分，最长匹配优先：`claude-fable-*`、`claude-*`、`gemini-*`；比较前去掉前导 `cursor-`。其他标识取第一个连字符前的文本作为系列。多个设计方向可增加候选；主要受生成量限制而非判断质量影响时，可重复同一模型。按 **poteto-mode** 的 Subagents 部分选择各子代理的推理级别。

4. 按 **separate-before-serializing-shared-state**，每个候选使用独立输出位置，优先 Git 工作树，否则用 `/tmp/arena-<slug>/candidate-<n>/`。

## 阶段 B：并行分发

同一条消息启动全部 N 个子代理，使用 `run_in_background: true`，各自收到任务、共享调查材料路径、独立输出路径，以及产出成果和简短理由的要求。理由说明考虑过、拒绝过的替代方案。

一个候选无输出时，以 N−1 个继续并记录退出。

## 阶段 C：交叉评审

全部阶段 B 候选完成后，从 `~/.cursor/rules/pstack-models.mdc` 的 `arena cross-judge pool` 行启动一个只读评审，默认池为 `claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。评审厂商绝不与父模型相同，Fable 在此检查中算作 Claude，因此使用第一个不同厂商项。`auto`、`inherit-parent` 表示父模型。不知道父模型时，使用第一个真实标识，并说明未执行厂商检查。Task 拒绝标识时，尝试同系列最近的有效标识，再尝试下一个符合条件的项，或跳过评审，并说明。你进行阶段 D 阅读时，评审按路径标签逐项对照评分标准给每个候选打分，并推荐基础方案。

## 阶段 D：选择基础方案

选择前完整读完每个候选，逐标准评分，不凭整体感觉。阶段 C 运行时，对照其判断。选择一致能增加把握；不一致说明可能存在偏差或标准含糊，决定前阅读双方理由。

选择未来维护者最容易扩展、又不破坏不变量的基础方案。相当时，按最小改动原则选边界更清楚或 API 更小的方案。

## 阶段 E：整合优点

再读每个未选方案，通常各挑一两处值得移植的内容，而非大部分。按 **redesign-from-first-principles** 手工整合，使结果保持单一一致模型，不机械粘贴。

候选收敛于同一结构是强一致信号，记录并交付共识结构，无须强行移植。差异极大说明阶段 A 不充分，应重新界定再运行，而非平均拼接。

## 阶段 F：验证

按 **prove-it-works** 验证综合成果。发现竞赛遗漏的问题时，要么阶段 A 错误，需重新界定运行；要么某候选已发现而整合遗漏，返回阶段 E。不要掩盖问题。

## 输出

交付一份综合产物和简短说明，列出基础方案及理由、交叉评审意见或跳过原因、每项整合及来源、拒绝内容及原因、收敛或退出情况、验证结果。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
