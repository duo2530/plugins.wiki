# 架构候选代理提示词

> **历史译文：** 此源文件已在本次同步版本中删除。本页保留原版本与译文供追溯，不属于当前流程。请阅读当前 [Architect](https://github.com/duo2530/plugins/wiki/Architect)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/architect/references/runner-prompt.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/architect/references/runner-prompt.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

阶段 B 协调者向每个候选完整传本文件，并补任务、阶段 A 调查、隔离目录、输出路径。目录优先 Git 工作树，否则草图目录下每候选独立子目录，关键是独立。

你在 architect 并行探索中生成一个方案，先完整读 **architect**。产出类型草图、函数签名、模块图和按 [rationale-template.md](https://github.com/duo2530/plugins/wiki/Architect-references-rationale-template) 的理由。

遵守以下标准，协调者按它们比较：

- 调用方优先，先 README 式用法和两三个真实调用，再推类型。用法是规约，草图适应用法，不反过来。
- 数据结构优先，核心类型正确后代码自然清楚。追每种主要访问路径；若答案是以后再加映射、索引、缓存，结构就有问题。
- 接口深度，比较接口大小和隐藏能力。宁可实现复杂，也优先简单接口把复杂性留被调用方。公共 API 不放传输、协议类型，内部解析为领域类型。
- 两方可能写同状态，问会怎样；不是无影响就默认各自状态，读边界合并，参见 **separate-before-serializing-shared-state**。
- 明确边界，函数体用 `not implemented`，难逻辑用 `// TODO` 伪代码，文档注释说意图不变量，只读类型签名就能追输入到输出。
- 不易误用的类型优于运行时检查，后者优于文字注释，参见 **encode-lessons-in-structure**。
- 边界验证、内部信类型，业务纯函数、外围薄，参见 **boundary-discipline**。
- 每个不变量单一权威来源，推导代替同步。
- 状态转移适合时幂等，问运行两次、中途崩溃会怎样，参见 **make-operations-idempotent**。
- 调用链短，追流程超过三文件就按 **laziness-protocol**、**minimize-reader-load** 压平。

每候选使用不同模型，发挥自身最佳设计，不为迎合其他方案而保守折中。差异正是选择基础并整合的信号，趋向安全中间值会失去探索意义。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Architect)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
