# 验证结果与交付 PR

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/06-verify-and-ship.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/06-verify-and-ship.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

“编译通过”不是证据。[证明有效原则](https://github.com/duo2530/plugins/wiki/Principle-prove-it-works)要求代理在报告成功前检查真实产物，你要做的是让“真实产物”具备可检查性。本章介绍完成条件、测量数字核实、为应用生成验证技能、形式化验证测试难以覆盖的性质，以及创建 PR 并推进到合并。

验证是多数代理工作中最慢的一步，因为这一步通常需要等待人。让代理能自行验证，你就不再是瓶颈。跳过验证，只会让更多代理产出更多未经检查、等你评审的工作。

![原型飞机飞过真实测试航线，一人用秒表计时，机器人录像并核对清单；终端显示 verify: pass、evidence: captured。](https://raw.githubusercontent.com/duo2530/plugins/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/images/verification.jpg)

## 提前说明完成条件

在首条提示词写清完成意味着什么，用合适的日常措辞即可：

```text
/poteto-mode 为这条命令添加 JSON 输出。文本输出逐字节不变，JSON 能被解析，两种形式都在示例项目上运行。给我证据。
```

代理现在有三个可以运行的检查，而非需要迎合的感觉。回复应包含精确命令和输出。某项检查未能运行时，合格回复应说明“无法下结论”。没有证据却很自信，是警示信号。

检查与变更应匹配：

- CLI 修改运行真实命令。
- UI 修改在运行中的应用里走完改变的流程。需要与参考逐像素一致时，[视觉一致性流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-visual-parity)对照冻结基准比较截图，不凭肉眼判断。
- 解析器或迁移重放已保存输入。
- 性能修改比较前后剖析资料。
- 存储修改回读写入值。

要求提供你能亲自检查的证据产物：先失败后通过的测试、前后对比视频、跟踪资料或截图。修复已合并时，要求在 main 上重跑同一检查。产物优于看似合理的解释，因为无需重放整次运行就能质疑它。

小差异但不完全放心时，运行 [`/blast-radius`](https://github.com/duo2530/plugins/wiki/Blast-radius) 查找它可能破坏的其他地方。它会找出让变更安全的关键事实，并通过运行代码证明，而非靠论述辩护。

## 用 `/benchmark-checklist` 核实测量数字

前后对比数字最容易无意中出错。热缓存、一方使用调试构建，或工作根本没在计时区间执行，都能产生令人信服的加速结果。报告数字或据此行动前，输入：

```text
/benchmark-checklist 导出加速结果写进 PR 前，先核实它
```

[`/benchmark-checklist`](https://github.com/duo2530/plugins/wiki/Benchmark-checklist) 提出七个问题，每个都要真实运行的证据：

1. 什么限制了这个数字，为什么不能翻倍？
2. 每一方是否都像生产环境一样调优？
3. 结果是否突破磁盘带宽、核数等物理限制？
4. 是否有错误或错误输出？
5. 交替重复运行时能否复现，是否报告中位数和范围？
6. 在用户等待的端到端路径上是否有意义？
7. 工作是否真的在计时区域内执行？

结论为更快、更慢、没有可测差异，或无法下结论，并附运行次数、范围和限制因素。无法指出限制因素，或一方未调优时，会明确说无法下结论。`/poteto-mode` 已在性能问题和持续指标优化流程内部运行此清单；在流程之外自行测量，或别人提供的数字好得可疑时，再直接调用。这是[解释数字原则](https://github.com/duo2530/plugins/wiki/Principle-explain-the-number)的实际操作形式。

## 创建项目验证技能

前面 UI 检查背后有个真实前提：代理需要一种脚本化方法操作应用。项目已有就直接使用，没有则运行：

```text
/create-verification-skill
```

[`/create-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-verification-skill) 调查仓库，而非逐项询问你。它查清用户操作什么、应用如何本地启动、什么工具能驱动它（优先现有验证工具，否则用浏览器和 CDP、PTY 或普通 HTTP）、什么证据证明行为，以及两个实例能否并行。只向你询问代码无法回答的问题。

它写入 `.cursor/skills/verify-<app>/`。这份面向代理的说明包含精确命名的 Launch、Doctor、Drive、Evidence、Cleanup 章节；带脚本时增加 Helpers；还在 `features/` 下建立功能映射，索引应用行为及证明各功能有效的结果。原技能提供[完整功能映射示例](https://github.com/duo2530/plugins/wiki/Create-verification-feature-map)，包括 README 索引和每功能一文件，各自使用四个必需 H2。交付前，生成器完整证明一次：启动、环境诊断、操作一个功能、捕获证据、清理，再确认清理后证据仍保留。证明失败，就不要使用输出。

之后，“在应用里验证”成为任何代理在本仓库都能执行的步骤，无需再次讨论设置。想要特定形式证据时，提示词中点名：

```text
/poteto-mode 实现批量归档操作。用 /verify-<app> 验证改动，提供视频和截图作为证明。
```

```text
/poteto-mode 用 /verify-<app> 复现这个问题。如果 main 上也能复现，就修复并提供视频证据。
```

验证技能有效后，便可用 [`/swarm`](https://github.com/duo2530/plugins/wiki/Swarm) 按功能映射条目分发完整检查并汇总结果。多个验证代理也能使用足够大样本确认性能收益，或在 PR 交付前对应用进行模糊测试以查找回归。

把验证技能当基础设施，提交到仓库，让团队每个人和每个代理用同样方式操作应用。再应用[先造工具原则](https://github.com/duo2530/plugins/wiki/Principle-build-the-lever)。代理不断编写一次性脚本操作应用时，要求提供小型控制 CLI，由技能调用。这样减少 token 消耗，且每次运行都可重现。适合代理使用的 CLI 有以下特点：

- 少量可组合、每条都完成实质工作的命令，而非大量薄包装。
- 破坏性操作提供 `--dry-run`。
- 子命令逐步揭示功能，而非一次展示全部。
- 错误信息说明应改用什么做法。
- 丰富的 `--help`。
- JSON 等机器可读输出。

同时让开发环境可重现：种子数据、测试用户，以及每次以同样方式启动环境的一条命令。

## 保持验证技能准确

应用会变化，功能映射会过期。至少每天运行一次，最好通过定时自动化，无需人记住：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-verification-skill) 审查生成的技能：先为每个功能并行启动一个只读源码调查者，再实际操作一遍所有映射功能。结局严格为三种之一。`clean` 表示覆盖完整、无须交付；`changed` 表示一个包含已证明修订的 PR，范围仅限验证技能目录；`blocked` 指明阻塞。它绝不编辑产品代码。现场运行发现产品回归时，会报告回归，而非修改文档掩盖问题。

## 用形式化验证技能证明性质

验证技能证明走过的路径。有些缺陷藏在无人走过的路径上，例如两次重试重叠、锁在写入中途过期、状态变化乱序到达。测试很少触达这些情况。这类缺陷代价高的代码，运行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-formal-verification-skill) 从代码选择目标：代码作出的一项承诺，一旦失效会伤害用户，且测试难以触达破坏它的情况。它选最有价值的目标，而非最容易验证的目标。也可点名范围或缺陷：

```text
/create-formal-verification-skill 任务租约和重试逻辑。同一任务绝不能同时执行两次。
```

问题决定工具。事件是否可能以错误顺序发生，适合对小型设计模型使用模型检查器，任何语言都默认采用 TLA+。代码是否对所有输入行为正确，适合直接检查代码的验证器。语言没有适用验证器时，代理会说明，并用生成输入测试真实代码，不手写函数模型代替。所有规模都必须成立的性质可能需要证明。代理会解释工具选择及原因。

它验证一个性质，并展示在故意破坏的代码变体上该性质会失败，因为从未见过失败的检查无法证明什么。当前代码已违反性质时，会用代码自身术语给出简短步骤序列作为反例。性质保持原样，发现仍作为发现保留。除非你要求，否则不改产品代码。

它会生成项目内技能，说明后续变更是否触及已验证代码、如何用一条命令运行检查，以及如何区分真实缺陷和建模错误。交付前，生成器按技能执行一次临时破坏性质的改动，检查必须捕获它。交付说明验证了什么、工具和边界、检查发现以及未覆盖内容。通过只覆盖模型或声明边界，不代表整个系统。

技能还记录每项检查覆盖哪些代码，以及上次与代码一致的提交。跳过技能的合并和重构，可能使检查仍对已经不存在的代码描述报告通过。之后运行 [`/maintain-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-formal-verification-skill)。它按代码更新验证、重跑、展示更新后的检查仍能失败，并区分失败源于验证漂移还是代码缺陷。

## 用状态图展示行为

模型术语的反例可以说服你，但负责行为的产品经理或设计师需要自己的语言。运行：

```text
/statechart 用户离线编辑笔记时看到的行为
```

[`/statechart`](https://github.com/duo2530/plugins/wiki/Statechart) 从 TLA+ 模型生成用户可见行为的 Mermaid 状态图，让图与已检查模型保持一致。读者的规则，例如“离线时绝不显示已同步”，会成为不变量。图标出每个违反规则的状态，报告用读者的语言给出最短路径。交付前，代理在真实代码中复现每条缺陷路径，防止将建模错误当成缺陷交给读者。它还可以将 Lean 4 证明编译为引理依赖流程图和证明树，标记未证明缺口、失败步骤、本机代码和自定义公理。

## 创建 PR

```text
/poteto-mode 创建 PR。提交保持小而有序，描述中附证据。
```

[创建 PR 流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-opening-a-pr)在工作树中操作，通过变基整理为小而可落地的提交，清理差异，以一分钟可读的简报作正文，并创建可供评审的 PR。后续工作按依赖堆叠，比不断膨胀一个分支更好。

## 用 Babysit 推进到可合并

PR 打开后立刻开始积累阻塞：检查失败、评审评论、主干变化。将这些变化交给 [Babysit 流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-babysit)：

```text
/poteto-mode 跟进这个 PR，让检查全部通过。
```

Babysit 通过随包 GitHub 监视器，或可用的 Origin CLI 跟踪 PR，按冲突、评审讨论、CI 的顺序处理阻塞。它绝不变基或强制推送。遇到冲突或基准过期，会指出需要变基的分支并交回。评论分流保持审慎，因为人和机器人都会把真实发现与噪声混在一起。真实发现会修复，噪声会在讨论中附反证后驳回。只需状态时，缩小请求，Babysit 就只回答而不启动循环：

```text
/poteto-mode 检查 PR 123，还有什么未结事项？
```

Babysit 在可合并时停止。即使全部检查通过也绝不合并，因为合并是另一项决策。

## 用 Shipping 合并依赖 PR

检查通过不等于安全。准备好合并时明确说明：

```text
/poteto-mode 合并这组依赖 PR。
```

[Shipping 流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-shipping)启用任何合并机制前，先独立验证每个 PR。每 PR 一个全新代理，现场证明行为；判断变更的代理绝不是原作者。然后只从底部开始合并连续验证通过的部分，每次一个 PR。默认通过 GitHub，Origin CLI 可用时也可使用。报告首个中断验证链的 PR。已验证 PR 位于未验证 PR 上方时仍须等待，否则合并会连同下面的缺口一起带入。

下一章：[通宵自主执行与并行项目](https://github.com/duo2530/plugins/wiki/Guide-overnight)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
