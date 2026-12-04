# 用工程原则引导代理

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/08-principles.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/08-principles.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

pstack 将 24 条原则各自作为技能提供。每次多步骤任务开始时，`/poteto-mode` 阅读原则索引，应用任务触发的原则，并在回复中指出每条原则改变了哪项决策。

通常无需直接调用原则，而是用名称引导。每个名称指向代理已经读过的完整规则，所以一个短语比一段指令更能准确调整工作方向。

## 实际如何引导

代理准备在三个已有适配器上再加一个时：

```text
应用 subtract before you add。先删除过时适配器，再设计剩余部分。
```

代理因为构建通过而宣布成功时：

```text
应用 prove it works。运行真实导入流程，展示写入的记录。
```

两次并行尝试准备写入同一分支时：

```text
separate before serializing shared state。每次尝试分配独立工作树，不加锁。
```

短语有效，是因为对应规则具体。代理仍须在回复中说明规则改变了哪项决策。只引用原则、不说明决策，意味着只是点名，没有应用。

## 24 条原则简介

核心原则决定构建多少，以及何时重新思考设计：

- [Laziness Protocol：最小改动](https://github.com/duo2530/plugins/wiki/Principle-laziness-protocol)：优先删除，采用足以解决问题的最小变更。
- [Foundational Thinking：基础思考](https://github.com/duo2530/plugins/wiki/Principle-foundational-thinking)：写逻辑前选择核心数据结构。
- [Redesign from First Principles：从第一性原理重新设计](https://github.com/duo2530/plugins/wiki/Principle-redesign-from-first-principles)：整合新需求时，假设它从第一天就存在。
- [Attack the Premise：质疑前提](https://github.com/duo2530/plugins/wiki/Principle-attack-the-premise)：两个或更多修复失败时，写下共同前提，在下一次修复前直接验证。
- [Subtract Before You Add：先删减再增加](https://github.com/duo2530/plugins/wiki/Principle-subtract-before-you-add)：先移除无用内容，再在其上构建。
- [Minimize Reader Load：减轻读者负担](https://github.com/duo2530/plugins/wiki/Principle-minimize-reader-load)：减少读者需要追踪的层次和记住的隐藏状态。
- [Outcome-Oriented Execution：面向结果执行](https://github.com/duo2530/plugins/wiki/Principle-outcome-oriented-execution)：重写直接收敛到目标设计，不保留一次性兼容状态。
- [Experience First：体验优先](https://github.com/duo2530/plugins/wiki/Principle-experience-first)：用户结果优先于实现便利。
- [Exhaust the Design Space：充分探索设计空间](https://github.com/duo2530/plugins/wiki/Principle-exhaust-the-design-space)：没有先例时构建两三个竞争原型。
- [Build the Lever：先造工具](https://github.com/duo2530/plugins/wiki/Principle-build-the-lever)：编写执行或证明工作的脚本，让评审者重跑。代理不断手工重复某事时，让它写出自己希望拥有的工具或技能。脚本能每次以相同方式完成的步骤，就交给脚本，把代理留给判断。

架构原则决定状态、验证和兼容代码放在哪里：

- [Model the Domain：建模领域](https://github.com/duo2530/plugins/wiki/Principle-model-the-domain)：用一种结构表达重复规则，而非散落的条件判断。
- [Boundary Discipline：边界纪律](https://github.com/duo2530/plugins/wiki/Principle-boundary-discipline)：边界验证，内部信任类型。
- [Type System Discipline：类型系统纪律](https://github.com/duo2530/plugins/wiki/Principle-type-system-discipline)：让非法状态无法表达。
- [Make Operations Idempotent：保证操作幂等](https://github.com/duo2530/plugins/wiki/Principle-make-operations-idempotent)：让重试收敛到相同终态。
- [Migrate Callers Then Delete Legacy APIs：迁移调用方后删除旧 API](https://github.com/duo2530/plugins/wiki/Principle-migrate-callers-then-delete-legacy-apis)：同一轮迁移并删除。
- [Separate Before Serializing Shared State：先隔离再串行化共享状态](https://github.com/duo2530/plugins/wiki/Principle-separate-before-serializing-shared-state)：添加协调机制前，先移除共享。

验证原则定义什么算证明：

- [Prove It Works：证明有效](https://github.com/duo2530/plugins/wiki/Principle-prove-it-works)：验证真实产物，而非替代指标。
- [Fix Root Causes：修复根因](https://github.com/duo2530/plugins/wiki/Principle-fix-root-causes)：修改代码前先复现，并追踪到根因。
- [Sequence Work into Verifiable Units：按可验证单元推进](https://github.com/duo2530/plugins/wiki/Principle-sequence-verifiable-units)：每个小单元以检查结束，再开始下一个。
- [Test Behavior, Not Implementation：测试行为而非实现](https://github.com/duo2530/plugins/wiki/Principle-test-behavior-not-implementation)：断言代码使用者能观察的结果，让行为破坏时测试失败，内部变化时仍通过。
- [Explain the Number：解释数字](https://github.com/duo2530/plugins/wiki/Principle-explain-the-number)：信任或报告测量数字前，指出限制因素，并排除测到了其他事情。[`/benchmark-checklist`](https://github.com/duo2530/plugins/wiki/Benchmark-checklist) 将其落实为需要真实运行证据的七个问题。

委派原则使并行工作保持可控：

- [Guard the Context Window：保护上下文窗口](https://github.com/duo2530/plugins/wiki/Principle-guard-the-context-window)：大批量阅读交子代理，主聊天只留发现。
- [Never Block on the Human：不因可逆工作等待人](https://github.com/duo2530/plugins/wiki/Principle-never-block-on-the-human)：可逆工作先推进，再呈现结果。

最后是一条元原则：

- [Encode Lessons in Structure：将经验编码进结构](https://github.com/duo2530/plugins/wiki/Principle-encode-lessons-in-structure)：重复两次的建议，转成 lint、检查或脚本。[`/correct`](https://github.com/duo2530/plugins/wiki/Correct) 将它应用到整个仓库，详见[个性化模式与技能维护](https://github.com/duo2530/plugins/wiki/Guide-make-it-yours#%E7%94%A8-correct-%E4%BF%AE%E6%95%B4%E5%B7%A5%E4%BD%9C%E7%8E%AF%E5%A2%83)。

不必背清单。现在浏览一遍，之后发现代理正在做某个原则本可避免的事，再回来查。通过实际使用记住这些名称。

下一章：[个性化模式与技能维护](https://github.com/duo2530/plugins/wiki/Guide-make-it-yours)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
