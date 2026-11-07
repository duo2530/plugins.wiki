# How：理解运行机制

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/how/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/how/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: how
description: 用于‘X 如何工作’、修改前的代码走读，以及放置、职责、分层问题，例如‘放哪儿’、‘哪个包负责’、‘层次对吗’。解释子系统架构、运行流程和上手所需的理解；动机问题使用 why。
disable-model-invocation: true
```

调查代码库，回答运行机制问题。面向资深工程师初次接手子系统，解释到足以建立工作模型，不写成逐行源码注释。

所有 Task 子代理使用 `subagent_type: generalPurpose`、`readonly: true`。探索代理读取 `pstack-models.mdc` 的 `how explorer`，默认 `grok-4.7-xhigh-fast`；解释代理读取 `how explainer`，默认 `claude-opus-5-5-xhigh`。规则或该行缺失用默认，`auto`、`inherit-parent` 省略 `model`。Task 拒绝标识则用默认并说明；默认也拒绝，用错误消息中同系列最接近有效标识。按 **poteto-mode** 选择推理级别及快速或标准速度。

## 1. 判断复杂度

范围模糊时先说明理解，再探索，用户可纠正。

- **简单。** 单模块、小工具、具体函数等窄问题，不启动探索代理。直接一个解释代理同时调查和说明，使用 `references/explainer-prompt.md`，去掉探索结果部分，跳到第 4 步。
- **复杂。** 跨文件、服务的子系统，跨领域功能或完整架构概览，进入第 2 步。

难以判断时走简单路径。

## 2. 探索，仅复杂任务

拆成 2–4 个不同子系统角度，同一消息启动全部探索代理，各用填好对应角度的 `references/explorer-prompt.md`。

## 3. 综合，仅复杂任务

全部返回后，启动一个解释代理，传 `references/explainer-prompt.md` 及全部探索结果。

## 4. 呈现

展示解释代理结果。可轻微润色、补对话背景，不大幅重写。

## 输出

按解释模板使用概览、关键概念、运行机制、文件位置、注意事项，不适用的章节省略。

<!-- navigation -->

## 配套文档

- [references/explainer-prompt.md](https://github.com/duo2530/plugins/wiki/how%E2%80%90references%E2%80%90explainer%E2%80%90prompt.md)
- [references/explorer-prompt.md](https://github.com/duo2530/plugins/wiki/how%E2%80%90references%E2%80%90explorer%E2%80%90prompt.md)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
