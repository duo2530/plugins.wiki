# 证明有效

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-prove-it-works/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-prove-it-works/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-prove-it-works
description: 任务完成后、宣布完成前使用。直接检查真实产物，例如运行功能、读取实际值、检查差异，不依靠替代指标、自述或“编译通过”。
disable-model-invocation: true
```

直接检查真实对象，验证每项输出：运行功能、读取实际值、检查差异。文件修改时间、自述、缓存输出或“编译通过”等替代指标都不算。检查失败时，先怀疑观察方法，再怀疑系统。

能写脚本就写脚本。可以重新比较的确定性脚本优于一次性查看。把输出保留在人能看到的位置；只有之后必须审计过程时才提交它。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
