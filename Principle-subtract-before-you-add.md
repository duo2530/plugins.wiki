# 先减后加

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-subtract-before-you-add/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-subtract-before-you-add/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-subtract-before-you-add
description: 安排新增、重构或重写顺序时使用。先删除无用代码、冗余验证器和占位引用，再在简化基础上构建。
disable-model-invocation: true
```

系统演进时，先去复杂度，再构建。默认先删减。

持续投入简化：以同样或更小的公共接口，留下更简单、能力更强的设计。

- 先删除，再建设。
- 先删减，再打磨，缩到最小后再投资质量。
- 按已观察的用法设计，不为猜测的边界情况设计。
- 不添加规约未要求的猜测性验证器、解析器或保护逻辑。
- 简化提示词，删除重复指令和过度模板。
- 引用文件没有独有内容时删除，不留下占位。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
