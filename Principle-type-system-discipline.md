# 类型系统纪律

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-type-system-discipline/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-type-system-discipline/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-type-system-discipline
description: 设计类型、审阅函数签名，或编写任何静态类型语言代码时使用。让非法状态无法表达，为语义基础值添加品牌类型，边界解析数据，穷尽变体，并从权威模式派生。
disable-model-invocation: true
```

让编译器拒绝不可能状态、语义不匹配的基础值和未处理变体。优先通过定义消除错误和特殊情况，不要不断增加处理器。TypeScript 语法参见 `typescript-best-practices`。

- **为语义基础值添加品牌类型。** `UserId` 和 `OrderId` 底层都是字符串，却不应互换。各自定义类型，例如 TypeScript 品牌交叉类型或其他语言的 newtype。创建时验证一次，后续信任类型。两个参数基础类型相同而含义不同，就应区分。
- **外部数据解析前没有类型保证。** RPC、JSON、IPC、CLI 参数、配置、环境变量、数据库行都一样。每个边界应有解析函数，把非结构输入变为有类型模型。验证位置见 **boundary-discipline**。
- **从权威模式派生类型。** Protocol Buffer、OpenAPI、GraphQL、数据库迁移、设计令牌或其他文件拥有结构定义时，从它派生，不手工维护平行类型。参见 **encode-lessons-in-structure**。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
