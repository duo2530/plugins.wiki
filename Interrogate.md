# Interrogate：对抗审阅

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/interrogate/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/interrogate/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: interrogate
description: 用于 interrogate、对抗审阅、多模型审阅、挑战方案、代码压力检查、寻找盲点。让对手尝试破坏变更或设计，只保留实际运行证明的发现。
disable-model-invocation: true
```

让对手设法破坏变更或设计。只有运行证明的发现才保留。报告发现，不实施修复。

## 界定

使用用户指定范围；否则从当前分支与基准分支的合并基点，一直到工作树差异。根据用户消息、提交和 PR 描述，用 **in-your-own-words** 重述意图。不明确时询问用户。

## 并行分发

执行 **arena** 阶段 A 第 3、4 步和阶段 B，但作四处调整：读取 `interrogate reviewers` 而非 `arena runners`；把范围内未提交修改复制进每个工作树；对手使用 `generalPurpose`；任务与理由要求替换为范围、意图及以下说明：

> 尝试破坏此变更。每项发现必须以真实代码运行证明，例如失败测试、复现脚本、显示错误行为的命令输出。设计或计划要运行原型或探查当前代码树。复现保留在自己的工作树。每项报告标题、精确命令、实际输出和意图要求的输出。没运行的内容不报告，包括风格、命名、结构，以及只有未来变更才可能触发的风险。没有发现也是有效结果。

## 验证

按 arena 阶段 F 重跑每项命令。输出展示失败、且失败违背意图时才保留，其余丢弃。相同根因合并。

跳过 arena 阶段 C、D、E。各对手寻找不同失败，因此保留所有经验证发现，不选择某一个代理的整份列表。

## 输出

- **意图。** 重述目标。
- **发现。** 每项命令、输出、如何违背意图，以及发现它的对手。没有保留项时写“没有经验证的发现”。
- **丢弃。** 每个对手被丢弃的发现数量及原因。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
