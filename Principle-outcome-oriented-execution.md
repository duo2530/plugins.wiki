# 面向结果执行

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-outcome-oriented-execution/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-outcome-oriented-execution/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-outcome-oriented-execution
description: 有明确阶段边界的计划重写和迁移时使用。收敛到目标架构，不用一次性兼容代码维持平滑过渡。
disable-model-invocation: true
```

优化目标是预期、可验证的终态，而非每个中间状态都平稳。

**原因。** 强求中间每步完整稳定，常产生后来变成长久负担的临时兼容代码。应趋近目标架构，在明确验证边界证明正确性。

**核心规则：**

- 终态完整性优先于过渡稳定性。
- 经过计划、范围受控且可逆的中间破坏可以接受。

**约束：**

- 仅用于阶段边界明确的计划重写和迁移。
- 事先说明哪里允许暂时失效。
- 迁移期间对正在修改的部分保留有效检查。
- 计划完成时执行完整静态及运行时验证。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
