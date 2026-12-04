# How：理解运行机制

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/how/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/how/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: how
description: 用于‘X 如何工作’、修改前的代码走读，以及放置、职责、分层问题，例如‘放哪儿’、‘哪个包负责’、‘层次对吗’。解释子系统架构、运行流程和上手所需的理解；动机问题使用 why。
disable-model-invocation: true
```

探索代码库，回答“X 如何工作”的问题。

范围不明确时，说明自己的理解并开始探索。用户可以纠正方向。

## 1. 解释

启动一个 Task 子代理，设置 `subagent_type: generalPurpose` 和 `readonly: true`，一次完成探索与解释。向其提供用户的问题及以下任务说明：

> 你正在为资深工程师撰写架构说明。探索代码库，写出一份说明，让不熟悉这部分系统的资深工程师读完后能形成扎实的理解。他们应当充分理解架构，能够有把握地开始在其中工作。你对代码库拥有只读访问权限。

## 2. 呈现

呈现子代理的输出。可以为清晰表达或结合对话背景作轻微编辑，不要大幅改写。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
