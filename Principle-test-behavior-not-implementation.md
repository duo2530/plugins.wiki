# 测试行为，而非实现

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-test-behavior-not-implementation/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-test-behavior-not-implementation
description: 新增、修改或保留测试时使用。断言用户可观察结果，使行为损坏时失败、仅内部实现变化时仍通过。
disable-model-invocation: true
```

测试是一项主张，描述代码的使用者通过接口能观察到什么：返回值、错误、可以回读的状态，以及对外部系统的影响。私有辅助函数、内部调用顺序和中间数据属于实现。

用两种假想编辑判断每项测试：

- **破坏行为**，例如返回错误值、漏掉或重复执行副作用。如果测试仍通过，它就没有证明什么。常见原因包括断言过松、用被测代码计算期望值，或断言测试自身构造的数据。
- **改变内部实现**，但保持所有可观察结果。如果测试失败，它就绑定了实现。

保留能捕获第一种编辑、又能承受第二种编辑的测试。重写或删除其他测试。通过公开接口输入具体数据，并从需求推导期望值。外部服务收到什么属于行为，调用了哪个内部辅助函数则不是。“这绝不会发生”要配上它确实发生的测试用例。断言调用方用来分支判断的错误类型，不要断言错误消息。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
