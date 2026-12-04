# 编码前设计方案

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/04-design.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/04-design.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

困难设计只尝试一次，就容易锁定模型最先想到的结构。`/architect` 在实现前确定类型和边界，`/arena` 对同一任务说明做多次尝试并整合优点，`/interrogate` 让其他模型尝试破坏结果。任务需要扩大覆盖、而非综合设计方案时，`/swarm` 会并行分片或竞赛并汇总结果。

最常见的两个设计错误，是接受代理的首个方案，以及打磨未经代码检验的计划。本章处理这两点。用代码做规划：原型回答未决问题，README 或教程设定目标，书面计划最后再写。

![三个机器人在各自桌上绘制竞争的桥梁模型，上方标有 /architect、/arena 和 /interrogate；评审机器人拿着检查板审慎检查。](https://raw.githubusercontent.com/duo2530/plugins/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/images/design.jpg)

## 用 `/architect` 确定结构

```text
/architect 写代码前先设计导入流水线。我最关心调用方如何使用它。
```

[`/architect`](https://github.com/duo2530/plugins/wiki/Architect) 先追踪变更涉及的每个系统，再勾勒两种结构，每种都包括类型、签名和模块边界。它选择每份状态只有一个所有者、每项任务只有一种完成方式、调用方所需知识最少的方案。大型或有争议的设计，会运行 `/arena`，而非独自勾勒。想在写代码前看到方案，就在提示词中说明。

编码开始后，设计也可以改变。同类变通做法反复出现时，`/architect` 会重新设计，而非继续补丁式绕过。

## 用 `/arena` 并行尝试方案

```text
/arena 原样把我的提示词交给各候选。我想比较它们的提案和你的提案。
```

[`/arena`](https://github.com/duo2530/plugins/wiki/Arena) 是底层通用工具。N 个子代理并行处理相同的设计或代码任务，各自在独立工作树或目录写入。来自不同模型厂商的只读评审按标准给每个候选评分。没有可运行的其他厂商模型时，协调者跳过评审，自行选择基础方案。协调者完整阅读每个候选，选定基础，移植其他候选的最佳想法，再验证结果。

```mermaid
flowchart LR
    A[一个任务] --> B[配置的评审组合]
    B --> C[候选 1]
    B --> D[候选 2]
    B --> E[候选 N]
    C --> F[交叉评审]
    D --> F
    E --> F
    F --> G[选择基础方案]
    G --> H[整合最佳部分]
    H --> I[验证]
```

组合来自 [`/setup-pstack`](https://github.com/duo2530/plugins/wiki/Setup-pstack) 配置，也可按任务调整。决策重要时多要几个候选，不重要时减少：

```text
/arena 为此生成 5 个候选。缓存键格式以后改起来代价很高。
```

## 用 `/swarm` 覆盖分片和竞赛

```text
/swarm 根据各包的 check.sh 检查 packages/ 下每个包。每包一个工作者，一份报告。
```

[`/swarm`](https://github.com/duo2530/plugins/wiki/Swarm) 将 N 个工作者分发到独立片段、覆盖矩阵、连续检查关卡、探索分区，或预先声明的竞赛分支。每个工作者有自己的范围和检查，返回 `PASS`、`ISSUES` 或 `BLOCKED`。父代理等待完成后，返回一份紧凑报告，说明覆盖缺口和退出情况。

并行能够扩大覆盖或让独立检查竞速时，使用它。`/arena` 给所有工作者同一份设计或代码说明，选基础再整合优点；`/swarm` 覆盖不同片段，或按事先声明的规则组织竞赛，不执行选择基础方案并移植优点的过程。

## 用 `/interrogate` 尝试破坏方案

```text
/interrogate 审阅整个分支，保持审慎。除非是真实缺陷或回归，否则不要挑小毛病。
```

[`/interrogate`](https://github.com/duo2530/plugins/wiki/Interrogate) 将变更及意图交给配置模型上的对抗代理，每个代理通过运行真实代码尝试破坏它。不同代理会发现不同失败。只有重新运行命令能证明失败违背意图，发现才会保留。报告列出每个已验证问题及发现它的代理，再列各代理放弃了什么、为什么。它不应用任何修改。

也要阅读 Dropped 列表。你可以推翻结论。

## 做原型，不要空谈

不要直接接受首个设计。请求多个方案，根据可见证据选择：

```text
/poteto-mode 为新的下拉菜单制作几个原型。提供截图或视频，让我比较。
```

[原型流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-prototype)在临时目录构建可丢弃草图，把变体放到同一个切换器后，逐个操作并捕获截图或耗时。它也适用于行为和算法，不只适用于 UI。原型就是用代码规划，让代理通过实际运行回答自己的未决问题，而不是问你，同时为你没想到的方案留下空间。

真实设计也能这样做。结合 `/architect` 和原型，保留审阅关卡：

```text
/poteto-mode 需要为外部 webhook 限流。先 /architect，用原型回答未决问题。继续前让我审阅。
```

不要将对抗代理花在抽象计划上。`/interrogate` 会丢弃无法通过运行证明的发现，没有代码的计划几乎无从破坏。先用原型解决问题，再评审已构建的结果。

## 共享代码先写 README

其他代码会使用的包或 API，先写用户将阅读的文档：

```text
/poteto-mode 先写一份教程，展示我如何使用新的配置包。然后 /teach 解释它为什么比现有方案好。
```

先写教程能强制采用调用方视角：向假想用户描述 API，再反推实现。文档也成为代理检查自身工作的具体目标。文档本身重要时，点名 [`/technical-writing`](https://github.com/duo2530/plugins/wiki/Technical-writing)，让教程保持教程，不同时混进参考和解释文档。

## 设计确定后再写计划

pstack 特意不提供规划技能。确实需要书面计划时，等设计确定再请求：

```text
/poteto-mode 将这个设计转成计划。拆成小而可验证的 PR，每个都有自己的验证步骤。
```

[多阶段计划流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-multi-phase-plan)先通过原型解决剩余问题，再为每个 PR 写一节，每节都以证明变更有效结束。测试套件通过本身不算这种证明。计划是交付物，流程不会实施，只有你明确允许后才开始执行。

迁移任务在提示词中说明标准：

```text
/poteto-mode 规划 UI 库迁移到新样式系统。拆成小而可验证的 PR，每个都有视觉回归检查。结果必须与原版完全一致，包括缺陷。
```

“包括缺陷”防止迁移途中悄悄修复行为，否则无法比较新旧输出。跨多天的项目，可以暂时将计划提交到仓库，让其他代理看到进行中的工作。工作落地后删除计划。

## 一个任务值得做多少设计

是否每次修改都需要上述全部工作？不需要，多数修改都不需要。可以按下面的层次判断：

- 小而已完成、但不太放心的修改，只需 `/interrogate`。
- 跨函数边界或移动所有权的变更，值得用 `/architect`；设计大型或有争议时，它会调用 `/arena`。
- 命名、格式、算法等适合独立尝试的单项决策，直接用 `/arena`。
- 覆盖矩阵、一组并行检查，或预先声明分支的竞赛，用 `/swarm`。
- 布局、时序或方案等可以靠运行回答的问题，用原型，不要辩论。
- 有争议且难以撤销的设计，用 `/architect`，交付前再用 `/interrogate`。
- 涉及多个 PR 的工作，在设计确定后写计划。

`/poteto-mode` 已应用这些判断。跨边界工作会自行触发 `/architect`，因此通常只在希望比默认流程更多或更少审查时，才直接点名这些技能。

下一章：[实现与清理改动](https://github.com/duo2530/plugins/wiki/Guide-build-and-clean)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
