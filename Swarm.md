# Swarm：并行执行与汇总

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/swarm/SKILL.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/swarm/SKILL.md) · 源码版本 `bf0c7cd80abd` · [Issue #9](https://github.com/duo2530/plugins/issues/9)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: swarm
description: "并行分发给 N 个执行代理，等待它们结束，再返回一份报告。用于 /swarm、‘swarm this’，以及并行覆盖、竞赛、连续关卡检查和探索。"
disable-model-invocation: true
```

## 开始

启动任何工作前，创建待办列表，每个阶段一项：

1. 界定任务。
2. 并行分发。
3. 汇总。
4. 报告。

## 阶段 A：界定任务

1. 说明完成条件，以及这组代理必须返回的产物或报告。
2. 选择组织方式：划分任务片段；让 N 个代理按同一任务说明竞赛；或混合使用。采用竞赛或混合方式时，启动前声明选择规则：`first pass`（第一个通过者）、`rank all`（全部排序）或 `best-of`（择优组合）。
3. 从 `~/.cursor/rules/pstack-models.mdc` 的 `swarm workers` 行选择模型。规则文件或该行缺失时，使用 `claude-opus-5-5-high-fast`。值为 `auto` 或 `inherit-parent` 时，省略 `model`，让代理使用父模型。如果 Task 工具拒绝某个模型标识，使用默认值并说明；默认值也被拒绝时，从错误消息中选择同系列最接近的有效标识。进行模型竞赛时，事先指出每个竞赛分支的模型。按 **poteto-mode** 的 Subagents 部分，为每个任务选择推理级别和快速或标准速度。
4. 需要写入时，为每个代理分配独立可写输出。验证或测量提交时，任务说明中必须包含精确 SHA；测量任务还必须说明方法，包括样本数、单个样本的含义和测量顺序。代理须在结果中记录 SHA 和方法。

## 阶段 B：并行分发

在同一条消息中启动全部 N 个代理，使用 `subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true`，以及第 3 步选定的模型。模型值为 `auto` 或 `inherit-parent` 时，不设置模型。仅在需要访问用户计算机上的资源时使用 `environment: "local"`。

需要从已推送的非默认分支开始时，传入 `cloud_base_branch`。

每份任务说明必须自足，包含目标、范围、确切片段或竞赛分支、验证方法和报告要求。报告用 `PASS`、`ISSUES` 或 `BLOCKED` 标记，并附证据。能证明缺陷的代理须报告 `ISSUES`，列出所有能证明的问题，而非只报告第一个。

如果一个代理中途退出，以 N−1 个代理继续，并注明。

## 阶段 C：汇总

读取最终结果。结果未记录任务说明要求的 SHA 和方法时，丢弃结果并重新启动该代理一次。第二次仍不符合时，记录覆盖缺口。缺口不算通过。覆盖型任务的每个必需片段都必须有结果；竞赛型任务按事先声明的 `first pass`、`rank all` 或 `best-of` 规则选择。不要粘贴代理的原始输出。

## 阶段 D：报告

在聊天中返回一份合并报告，包含结果表、每个问题的一句话说明、覆盖缺口或退出情况，以及采用过的竞赛规则。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
