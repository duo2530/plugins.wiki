# TypeScript 最佳实践

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/typescript-best-practices/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/typescript-best-practices/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: typescript-best-practices
description: TypeScript 最佳实践。读取或编辑任何 .ts、.tsx 文件时使用。
paths:
- '**/*.ts'
- '**/*.tsx'
disable-model-invocation: true
```

先应用 **type-system-discipline**。

| 规则 | 要求 |
|---|---|
| 可辨识联合 | 用 `kind` 字面量区分变体，让不可能状态无法表达，不堆可选字段。 |
| 品牌类型 | 基础值加 `& { readonly __brand: "X" }` 防混用，边界只验证一次。品牌来自真实验证的类型守卫，例如 `input is AgentId`，不来自 `as`。 |
| 构造式建模 | 结构直接排除非法值：非空用 `[T, ...T[]]`，偶数长度用 `[T, T][]`，区间用 `start` 加 `duration`。不是运行时保护，也不是期待精化类型。 |
| 最简单的全定义类型 | 所有操作都有定义时保留 `T[]`。只有宽松类型迫使使用 `!`、强转或“不该发生”异常时，才加强为 `NonEmpty<T>`。 |
| `unknown` 优于 `any` | 外部数据用 `unknown`。 |
| 模式优于手写守卫 | 逐属性写守卫前，先用仓库运行时模式库，从模式推导类型，例如 `z.infer`。 |
| 不用 `as` 强转 | 每个 `as` 都可能是未来运行时崩溃。只有验证后才转换。 |
| 收窄优先级 | 可辨识字段 switch > `in` > `typeof`、`instanceof` > 自定义守卫 > `as`。 |
| 类型守卫 | 必须验证所声称性质。说谎的守卫比 `as` 更糟，名字会假装安全。命名 `isX`、`hasX`。 |
| 穷尽检查 | default 内联 `const _exhaustive: never = x;`，新增变体让编译失败。 |
| `satisfies` 优于 `as` | 验证值而不扩大字面量类型。 |
| 边界验证 | 数据进入时解析成命名领域类型。`Record<string, unknown>` 不论写法如何，都止于解析处，内部信任类型。参见 **boundary-discipline**。 |
| 模式派生类型 | 新建 interface 前先考虑 `Pick`、`Omit`、`Parameters`、`ReturnType`、`Awaited`、`typeof`。 |
| 对象参数 | 对象比位置参数更能自行说明含义；逐帧渲染、分词器、解析器等热点可跳过。 |
| 真实测试 | 能运行就不模拟。优先框架真实测试能力及泄漏、资源释放检查，在真实构建中验证 UI。仅无法本地运行的才模拟。 |
| 结构化遥测 | 用带充分上下文的结构化日志，能按 ID 调试。交付代码不保留 `console.log`。 |

示例见 `references/patterns.md`。

<!-- navigation -->

## 配套文档

- [references/patterns.md](https://github.com/duo2530/plugins/wiki/Typescript-best-practices-references-patterns)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
