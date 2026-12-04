# 先隔离，再串行化共享状态

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-separate-before-serializing-shared-state
description: 并发执行方可能写同一文件、分支、键或状态对象时使用。先消除共享；只有单一共享写入目标确属不变量时，才从结构上串行访问。
disable-model-invocation: true
```

多个并发参与者可能写入同一文件、分支、键或对象时，先问：它们是否确实需要一个共享对象，还是只是在发布独立事实？默认给每个参与者独立的文件、键、分支或状态目录，只在读取状态时合并。两个工作者分别写同一个 `state.json` 的不同字段，仍然是共享修改。

只有单一共享写入目标是真实不变量时，才从结构上串行化访问，例如锁文件、单一写入者、顺序阶段或比较并交换。文字指令不是并发控制，“我们需要一把锁”首先是值得检查的设计异味。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
