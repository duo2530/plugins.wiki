# 基础思考

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-foundational-thinking/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-foundational-thinking/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-foundational-thinking
description: 写逻辑前使用：选择核心类型与数据结构，安排基础结构和功能的实现顺序，确认并发执行方共享什么。先把数据结构设计好。
disable-model-invocation: true
```

写逻辑前先确定数据形态。尽早定义核心类型，追踪每种访问模式，选择适合主要访问路径的结构。消除结构上的重复，而非每一行的重复。

在并发参与者之间共享状态前，先问另一参与者同时修改会怎样。答案不是“没有影响”时，就隔离。

先搭基础。删除死代码后，优先完成能帮助后续所有阶段的工作，例如 CI、测试和共享类型。提交保持小且单一目的。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
