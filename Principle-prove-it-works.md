# 证明有效

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-prove-it-works/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-prove-it-works/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-prove-it-works
description: 任务完成后、宣布完成前使用。直接检查真实产物，例如运行功能、读取实际值、检查差异，不依靠替代指标、自述或“编译通过”。
disable-model-invocation: true
```

直接检查真实成果，验证每个任务输出，不从替代指标、自述或“编译通过”推断。

**原因。** 未验证的正确性未知。修改时间、输出新鲜度、代理自述、缓存截图看似便宜，但错误推断的代价远大于直接检查。

检查真实对象：

- 直接确认进程存活，不从派生状态间接推断。
- 读取实际值，不读缓存或派生表示。
- 验证失败时，先怀疑观察方法，再怀疑系统。

## 尽可能将检查脚本化

最强证明是确定性、可重跑同一比较的脚本，而非看一眼。写脚本、运行、保留输出，让审阅者可重跑而非相信你的话。

让用户能看到产物。只有大规模移植、迁移等复杂工作需要日后审计时才提交记录，参见 **show-me-your-work**。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
