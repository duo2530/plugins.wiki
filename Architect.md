# Architect：先设计结构

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/architect/SKILL.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/architect/SKILL.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: architect
description: 编码前勾勒类型、签名和模块结构，并在实现过程中持续参与。用于 /architect、‘设计这个’，或直接编码容易锁定错误结构的非简单任务。
disable-model-invocation: true
```

用 `not implemented` 函数体和伪代码勾勒类型、函数签名、类结构及模块边界。综合多个模型的视角，再按选定草图补齐代码。

## 开始

先创建待办列表，每阶段一项：

1. 理解问题。
2. 绘制草图。
3. 达成一致。
4. 实现。
5. 必要时推倒重来。

## 阶段 A：理解问题

为新代码涉及的每个系统建立真实理解。追踪相关子系统，并为每个子系统写出架构解释。只报文件名不算完成调查。如果设计改变职责归属或分层，还要对现有结构运行 **why**，让历史理由成为约束，而非猜测。

只有真正从零开始、没有周边系统需要集成时才跳过阶段 A。

## 阶段 B：绘制草图

将设计草图任务和阶段 A 的调查产物交给 **arena**，每个候选代理使用 `references/runner-prompt.md`。

使用 `pstack-models.mdc` 的 `architect runners` 行，而非 `arena runners`。规则或该行缺失时，用 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast` 和 `gemini-4-carbon-high`。别名与被拒绝模型按 **arena** 阶段 A 的规则处理。

设计至少两次。即使首个方案看似足够，综合前也必须得到两个结构不同的候选方案。这是 **exhaust-the-design-space** 的具体应用，比较完整结构，而非同一结构里的局部修补。

综合前，用 [references/design-red-flags.md](https://github.com/duo2530/plugins/wiki/Architect-references-design-red-flags) 检查每个候选。假设下一位贡献者是只看已打开文件、复制最近示例、选择能编译的最短路径的代理。优先采用局部看起来正确、放到整个仓库也正确的设计。

比较可行候选的接口深度。优先用更小、更简单的公共接口隐藏更多复杂性。集中能力而非散布到多层，也可让调用链更短。

Arena 返回一个综合设计包，其综合决策填入理由文档的“Synthesis decision”部分。

## 阶段 C：达成一致，可选

默认直接按综合设计实现，不设人工检查点。

调用者明确要求 `/architect with checkpoint`、实现前停下展示等时，才展示综合设计并等待批准。

无论是否设检查点，综合设计都可作为独立提交交付，对应 **foundational-thinking** 的基础结构优先。按 **outcome-oriented-execution**，补齐实现期间可接受经过计划、范围明确的暂时失效。实现前需要对抗审查时，对草图运行 **interrogate**。

用户在检查点或事后反对结构时，把反馈当作阶段 A 的新证据。重新调查并重跑阶段 B，再继续编码。

## 阶段 D：按草图实现

以代码替换 `not implemented` 函数体，以逻辑替换伪代码。综合草图就是约定，偏离它应明确提出，不能默默消化。函数需要草图未预计的参数时，判断是草图错误、遗漏需求，还是实现超出范围。

## 阶段 E：架构错误时推倒重来

实现持续遇到草图无法容纳的阻力时，丢弃草图。按 **redesign-from-first-principles** 和 **fix-root-causes**，不要在错误设计上拼补丁。

判断依据是反复出现的模式，而非单个例外：

- 无关代码反复出现同样的绕过方案。
- 多个无关边界情况都需要特殊分支。
- 类型依赖 `any`、强制转换，或实际总有值却被声明为可选的字段才能编译。
- 草图说状态不共享，实现却反复要求加锁。
- 调用方必须知道抽象内部规则才能使用。
- 阶段 D 出现两个以上相同形式、彼此独立的偏离。

合理判断。几个边界情况不足以否定架构；有些问题本来复杂，数据复杂不等于设计复杂。

推倒重来时：

1. 追踪已构建部分。
2. 按第一性原理，假设新约束从第一天就存在，重新设计。
3. 按 **subtract-before-you-add** 先减后加，新草图在增长前应比旧草图小。
4. 返回阶段 B，重新运行 arena。

## 输出

先写调用方用法，再推导类型草图。小改动用一个包含新类型和签名的文件，大任务用模块图加类型定义。理由按 `references/rationale-template.md` 同时交付，包含用法草图和综合决策。

<!-- navigation -->

## 配套文档

- [references/design-red-flags.md](https://github.com/duo2530/plugins/wiki/Architect-references-design-red-flags)
- [references/rationale-template.md](https://github.com/duo2530/plugins/wiki/Architect-references-rationale-template)
- [references/runner-prompt.md](https://github.com/duo2530/plugins/wiki/Architect-references-runner-prompt)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
