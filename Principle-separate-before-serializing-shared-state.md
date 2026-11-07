# 先隔离，再串行化共享状态

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-separate-before-serializing-shared-state
description: 并发执行方可能写同一文件、分支、键或状态对象时使用。先消除共享；只有单一共享写入目标确属不变量时，才从结构上串行访问。
disable-model-invocation: true
```

并发执行方可能共享可变状态时，先问它们是否真的需要同一个可变对象。不需要就消除共享；确实需要时，通过锁文件、顺序阶段、独占所有权等结构强制串行。指令和惯例不是并发控制。

**原因。** 并发写共享状态造成偶发、难复现且调试昂贵的竞态。

**做法：**

1. **识别共享可变状态。** 例如双方读写同一文件、推送同一分支、共同定义和消费 API。
2. **默认消除共享写目标。** 判断需要一个权威对象，还是各自发布独立事实。给每方独立文件、键、分支或状态目录，只在读取、报告边界合并。两个代理把各自 `lastX` 写进一个 `state.json` 仍是共享修改；`indexer-state.json` 加 `metrics-state.json` 则不是。
3. **只有共享写目标确属不变量时，才从结构上串行化。** 使用锁文件、顺序阶段、单写入者或原子比较交换。把“需要锁”当成应检查的设计信号，而非默认答案。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
