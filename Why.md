# Why：调查设计原因

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/why/SKILL.md) · 源码版本 `37d9c327ff9d` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: why
description: "用于‘X 为什么这样工作’、‘为什么选择 Y’，以及设计理由、回归、复盘或有数据依据的阈值。发现可用 MCP，并行查询版本控制、问题跟踪器、长篇文档、团队即时聊天、基础设施可观测性、错误跟踪、产品分析仓库，返回带引用的决策与取舍说明。运行时行为使用 how。"
disable-model-invocation: true
```

从历史记录回答，而不是从代码推测：阅读引入目标的提交及 PR 讨论，以及之后每次变更的记录；如果这些线索不足，再查其他来源。引用作者写下的内容，把自己的推断明确标为推断，并说明记录没有回答哪些问题。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
