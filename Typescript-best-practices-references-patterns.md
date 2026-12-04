# TypeScript 模式示例

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/typescript-best-practices/references/patterns.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/typescript-best-practices/references/patterns.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

对应 SKILL.md 的规则，背后原则与语言无关，参见 **type-system-discipline**、**boundary-discipline**。示例代码及注释保留原文。

## 品牌类型

区分有语义基础值，防止混用，边界验证一次，后续信任类型。

```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* input is trusted */
}
```

沿用 `readonly __brand: 'X'`，不另造惯例。

## 可辨识联合

变体共用一个字面量辨识字段，各取值唯一，使不可能组合无法表达。

```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

选 `kind`、`type`、`tag` 中一个名称并统一。

## 构造式建模

由合法组成构造类型，而非靠运行时限制宽松类型。可变长元组表达非空：

```ts
type NonEmpty<T> = [T, ...T[]];

// Don't: T[] plus a length check every caller must repeat
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// Do: an empty value of the type can't exist
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

普通 T[] 到来时，守卫收窄一次，事实随类型传递：

```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

偶数长度表示为成对元素：

```ts
type Pairs<T> = [T, T][];
```

时间范围表示为起点加时长：

```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

durationMs 保持普通数值，只有原始数值可能误传到时长位置才加品牌，不机械加。先选排除错误状态的表示，再提供 `pairs.flat()`、`rangeEnd()` 等读取方式。

## 最简单的全定义类型

不必加强所有类型，每种操作对所有输入都有定义时保留 T[]：

```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

宽松类型迫使 `!`、`arr[0] as T`、“不应发生”异常等不实保证时，才加强：

```ts
// Don't: partiality smuggled past the compiler
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// Do: strengthen the input; the assertion disappears
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

返回值改成 `Session | undefined` 也是另一种全定义签名。

## unknown 优于 any

外部数据始终 unknown，先收窄再用。

```ts
// Don't
function handle(input: any) {
  return input.foo.bar;
}

// Do
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // narrowed; compiler verifies access
  }
}
```

外部来源包括 RPC、JSON.parse、postMessage、IPC、文件、环境变量和数据库。

## 模式优于手写守卫

逐属性验证前先找仓库运行时模式库与已有模式，用一份模式负责验证并推导类型，不同时维护会偏离的模式、重复 interface、守卫。

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

失败是正常分支时用 safeParse。其他库用对应推导工具，不为一个守卫新增依赖，优先代码库已信任的系统。

## 不用 as 强转

每个 as 都有运行时崩溃风险，只有类型系统已核实后才转。

```ts
import { z } from "zod";

// Don't
const user = data as User;

// Don't
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// Do
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

先有类型时，给验证器标注其证明的类型，使证明不足时编译拒绝。以下删 name 就无法赋值：

```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

移除已有 as 时，先查无法推断的原因：缺辨识字段则加联合；源类型过宽则收窄；边界无类型则按权威模式解析，仅缺模式才加；确实无法表达则品牌类型或 satisfies。

## 收窄顺序

从优先到最后手段：可辨识联合 switch/if 自动收窄；in 判断键所属变体；typeof/instanceof 处理基础值和实例；前三者不足用自定义守卫；最后验证后才 as。

```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

## 类型守卫

必须真的验证，虚假守卫比 as 更危险。能用辨识字段就优先。

```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

## 穷尽性

default 中将辨识后的值赋给 never 局部变量。有返回值用 return，无返回值用 void 风格。

```ts
// Value-returning switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// Void switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

## satisfies 优于 as

验证而不扩大字面量类型。

```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

## 边界验证

数据进入时验证一次，内部信任类型。协议格式如 proto、JSON-RPC 用 ignoreUnknownFields，避免向前兼容变化破坏旧客户端；持久 JSON 用带版本数据及 try/catch 解析；不在调用链深处重复验证。参见 boundary-discipline。

## 从模式派生

.proto、OpenAPI、GraphQL、数据库迁移已定义结构时，从生成类型派生，不重复定义。

```ts
// Don't. Duplicate shape, drifts when the schema changes.
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// Do. Derive from the generated schema type.
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

新 interface 前先考虑 Pick、Omit、Parameters、ReturnType、Awaited、typeof。

## 对象参数

```ts
// Don't. Swap two args, still compiles.
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// Do. Order-independent, self-documenting.
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

逐帧渲染、分词器、解析器等紧循环，分配成本重要时可跳过。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Typescript-best-practices)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
