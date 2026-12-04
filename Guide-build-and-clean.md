# 实现与清理改动

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/05-build-and-clean.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/05-build-and-clean.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

实现类流程遵循同一纪律：说出观察到的情况，让流程要求证据。本章介绍常见实现任务的提示词写法，以及让差异便于评审的清理习惯。

## 用已知事实向实现流程提要求

缺陷提示词说明症状，要求先复现：

```text
/poteto-mode 这条命令重试后会输出两条记录。先复现，再修复并验证。
```

功能提示词说明行为及必须不变的部分：

```text
/poteto-mode 添加 --json 参数。文本输出必须逐字节保持一致。验证两种形式。
```

重构提示词在结构移动前固定行为：

```text
/poteto-mode 将解析移入一个模块，零行为变化。先记录当前输出，再证明修改后没有变化。
```

性能提示词说明测量结果，而非印象：

```text
/poteto-mode 使用这份测试数据时启动耗时 1.8 秒。追踪、修复实测原因，展示前后对比。
```

这些请求分别转入[缺陷修复](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-bug-fix)、[功能](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-feature)、[重构](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-refactoring)、[性能问题](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-perf-issue)流程。流程会补上你没写出的步骤：修复前复现、实现前明确数据形态、调整结构前固定行为、优化前做性能剖析。

持续改善某个数字时，用[持续指标优化流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-hillclimb)。提供指标、目标和最少尝试次数，它会使用冻结的测量工具，每次围绕一个假设循环。保留有效改进，回退其余内容。

两个性能流程都会对数字运行 [`/benchmark-checklist`](https://github.com/duo2530/plugins/wiki/Benchmark-checklist)。性能问题流程核实基准及之后每个数字，持续指标优化流程在冻结测量工具前核实它。何时自行调用，见[验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship#%E7%94%A8-benchmark-checklist-%E6%A0%B8%E5%AE%9E%E6%B5%8B%E9%87%8F%E6%95%B0%E5%AD%97)。

有时只想先查原因。泄漏、空闲 CPU 空转、视觉异常等实时症状，使用[运行时取证流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-runtime-forensics)为运行中的进程插桩。已有性能剖析文件时，[跟踪取证流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-trace-forensics)读取资料，将热点栈帧映射到源码。两者都返回诊断，而非修复：

```text
/poteto-mode 这是启动缓慢时捕获的 cpuprofile。说明时间花在哪里、对应哪些源码行。先不修复。
```

## 用 `/tdd` 先写失败测试

缺陷有廉价本地测试路径时，提示词可以只有两个词：

```text
/tdd implement
```

有上下文时已经足够。[`/tdd`](https://github.com/duo2530/plugins/wiki/TDD)先写出因预期原因失败的最小测试，再修复并重跑。如果测试需要大规模搭建工具或脆弱的 mock，技能会说明，改用最接近的可执行检查。真实命令能提供更强证据时，不要强行写测试。

## 按名称加载 TypeScript 规则

[`typescript-best-practices`](https://github.com/duo2530/plugins/wiki/Typescript-best-practices) 将类型系统原则落实为可辨识联合、边界使用 `unknown`、穷尽变体、从模式派生类型等规则。它不会自行加载，任务涉及 `.ts` 或 `.tsx` 时，输入 `/typescript-best-practices`。

## 提交前清理

[创建 PR 流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-opening-a-pr)每次提交前对差异运行 `/deslop`，poteto-mode 则对 PR 描述和提交正文应用 [`/unslop`](https://github.com/duo2530/plugins/wiki/Unslop)。`/deslop` 来自 `cursor-team-kit`，不属于 pstack。未安装时，用日常语言提出相同目标：删除旁白式注释、无依据的保护检查、无用兼容路径和无关编辑。

文字清理时，向 `/unslop` 提供目标和额外规则：

```text
/unslop README 的改动，不要破折号
```

你会逐渐形成自己的简写。`unslop that, tighten it` 这类简短提示，也足以让技能理解意图。

## 用 `/no-comments` 清理注释

注释需要单独检查，而且不该由原作者检查。代理会像人一样维护自己写下的注释。因此评审前交给新的审阅者：

```text
/no-comments the diff
```

[`/no-comments`](https://github.com/duo2530/plugins/wiki/No-comments) 启动只读审阅者 [Comment Sicko](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/agents/comment-sicko.md)。保留清单很短：许可证头、公开 API 文档注释、解释代码无法表达内容的链接，以及无法改造的外部依赖强加的行为。其他注释都删除。自己代码中的意外行为没有这种豁免，相关注释会被转成重构标记，`/no-comments` 对接受的标记从根因修复。注释声称存在约束，例如“不得删除”时，技能会提议将约束编码为类型、测试或 lint。不论如何，注释都会移除。

分工要明确：`/deslop` 清理代码中的无用内容，`/unslop` 清理文字中的套话，`/no-comments` 将注释交给非原作者审阅。

**误区：** 清理不是可有可无的打磨。旁白式注释和多余防御代码会让评审者认为工作未完成，多余代码也容易藏住下一个缺陷。差异显得冗余时，在提交前说 `deslop it`，不要等评审指出。

下一章：[验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
