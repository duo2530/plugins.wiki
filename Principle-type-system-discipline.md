# 类型系统纪律

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-type-system-discipline/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-type-system-discipline/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-type-system-discipline
description: 设计类型、审阅函数签名，或编写任何静态类型语言代码时使用。让非法状态无法表达，为语义基础值添加品牌类型，边界解析数据，穷尽变体，并从权威模式派生。
disable-model-invocation: true
```

让编译器拒绝不可能的状态、语义不匹配的基础类型值和未处理的变体。

- **为有语义的基础类型建立品牌类型。** 两个参数基础类型相同但含义不同时，为它们各自定义类型，只在创建时验证一次。
- **外部数据在解析前没有类型保证。** JSON、RPC 载荷、CLI 参数、配置、环境变量和数据库行，都在边界经过返回带类型模型的解析函数。
- **从权威模式派生类型。** 模式文件负责定义结构时，从中派生类型，不要手写平行版本。

TypeScript 语法参见 **typescript-best-practices** 技能。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
