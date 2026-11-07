# 减少读者负担

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-minimize-reader-load/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-minimize-reader-load/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-minimize-reader-load
description: 审阅或整理难以追踪的代码时使用。减少问题与答案之间的层次及需要记忆的隐藏状态，合并单调用方包装并缩小可变范围。
disable-model-invocation: true
```

可维护性取决于读者理解代码的工作量。观察两个独立维度：**要追踪的层次**，即问题与答案之间的间接层；**要记住的状态**，即隐藏或可变上下文。行数、圈复杂度和“整洁架构”只是替代指标。50 个全局变量的平面文件可能与六层适配器一样难懂，两个维度都要控制。这是[保护上下文窗口](https://github.com/duo2530/plugins/wiki/Principle-guard-the-context-window)在人类阅读中的对应，工作记忆同样有限。

- **合并成本大于收益的层。** 单调用方包装、没有第二种实现的适配器、从未用到的预设间接层，都应内联。
- **相邻层必须改变抽象。** 重复同样方法和参数的透传层，增加负担却不压缩复杂性，应合并。
- **要求接口隐藏实质复杂性。** 宽大接口却隐藏很少细节，迫使读者同时学习接口和实现。
- **缩小状态范围。** 优先纯函数与返回值，其次局部变量、字段、模块状态，最后全局。能推导就不维护同步副本。
- **边界处定义不变量。** 不让每个消费方重复，读者只需学一次。
- 增加一层或一份状态前，问它是否至少等量减少了别处负担。

**检查。** 新读者能否在 30 秒内回答“X 从哪来”“什么能改变 X”？不能就减少层次或状态。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
