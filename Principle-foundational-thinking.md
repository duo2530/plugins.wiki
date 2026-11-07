# 基础思考

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-foundational-thinking/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-foundational-thinking/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-foundational-thinking
description: 写逻辑前使用：选择核心类型与数据结构，安排基础结构和功能的实现顺序，确认并发执行方共享什么。先把数据结构设计好。
disable-model-invocation: true
```

**结构决策**保留未来选择空间，**代码决策**维护简单性。

**数据结构优先。** 写逻辑前先确定数据形态，尽早定义核心类型，追踪访问模式，选择符合主要路径的结构。

代码层面消除结构重复，而非消灭每一行相似代码。类型和数据模型应统一，三条相似语句仍比过早抽象好。明确优于巧妙，测试行为和边界，不看行数。

**并发推论。** 共享状态前，问其他执行方同时修改会怎样。答案若不是“无事发生”，就隔离。

**基础结构优先。** 对后续所有阶段都有益的东西先做，例如 CI、lint、测试设施和共享类型。先准备再做功能，先写测试再修复，提交保持小而单一。

每个增量应交付一个完整抽象，或深化已有抽象，不要让新能力变成散落在调用方的特殊协调逻辑。

先减后建：先去掉无用代码，再铺设基础。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
