# pstack

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/README.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/README.md) · 源码版本 `6b0300214a09` · [Issue #1](https://github.com/duo2530/plugins/issues/1)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


我是 [poteto](https://x.com/poteto)。我不是总裁，也不是 CEO，但我在 Meta、Netflix 和 Cursor 参与过数百万行规模的代码工作。我也是 React 核心团队成员，参与构建和维护 React Compiler。

越来越多人觉得 AI 写了太多劣质代码。我同意。我不想让团队变成二十个人一起批量交付垃圾代码。没有质量的产出量不是我的目标。想做得快，先把问题钻研透。

**pstack 是我的答案。** 这些就是我每天在 Cursor 交付高质量代码时使用的技能。它把 Cursor 变成真正的工程团队。目标不是增加代码行数，而是用更少的代码获得更高质量。

**pstack 让你放心并行。** 能深入单个代理、相信它会写出良好且可验证的代码，才能放心并行工作。用 `poteto-mode` 启动多个代理，相信它们会遵循严谨的工程原则。

**Cursor 让你兼得各家模型所长。** 每个前沿模型都有优缺点。pstack 可搭配任意模型；我的许多技能还采用多模型工作流，发挥不同模型的特长。

Fork、改进，把它变成你自己的工具。欢迎 PR！

## 安装

```bash
/add-plugin pstack
```

在 Claude Code 中：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

Claude Code 默认关闭第三方市场自动更新，因此 pstack 保持在安装版本。要启用，运行 `/plugin`，打开 **marketplaces** 标签页，选择 `cursor-plugins`，再选 **enable auto-update**。单次手动更新使用 `claude plugin update pstack@cursor-plugins`。

Claude Code 为插件命令和代理加前缀，因此 `/poteto-mode` 对应 `/pstack:poteto-mode`。[Claude Code 适配器](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/docs/harness/claude-code.md) 列出其他 Cursor 名称的映射。在 Claude Code 中，`/pstack:setup-pstack` 把模型选择写入 `~/.claude/rules/pstack-models.md`；需要 Bugbot 或 Automations 等 Cursor 专属功能的步骤会跳过，并附一行说明。

Claude Code 安装的是仓库根目录 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack) 中生成的 pstack 副本，包含本 README 和指南。修改 pstack 后，从仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交结果。生成副本未同步时，CI 会失败。

## 开始使用

两步：

1. 运行 [`/setup-pstack`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/setup-pstack/SKILL.md)，选择推理预算和模型。
2. 处理需要严谨性的任务时，使用 [`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md)。

初次使用可阅读 [pstack 指南](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/docs/guide/README.md)，从设置、提示词、验证到通宵执行，完成第一个真实任务。遇到困难或不确定技能选择时，询问 [`/poteto-help`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-help/SKILL.md)。

其他技能按场景使用，模式技能会按需调用。默认按模型优势分工：功能、重构、缺陷修复、性能和持续指标优化等代码任务交给 Grok；最困难的变更、文字写作和判断交给 Opus 5.5。默认评审组合是 Opus 5.5 与 Grok。可通过 [`/setup-pstack`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/setup-pstack/SKILL.md) 调整。

## 用法

任务开始时使用 [`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md)。它读取请求、选择操作流程（playbook），并在各步骤按需调用其他技能。

输入任务前，先在 `/` 菜单选 `/poteto-mode`，让 Cursor 把技能附到消息中。

### 直接使用 `/poteto-mode`

这是主要入口。我需要代理进行严谨工程工作时就会使用它。它提供二十三套操作流程：

```text
/poteto-mode 这个 PR 有个隐蔽缺陷：即使空闲，滚动位置也每 750ms 漂移一次。先复现，再修复并验证。
```

```text
/poteto-mode 我要睡了。即使 CI 偶发失败，也把这组依赖 PR 合并完成。我希望早晨全部合并。
```

<details>
<summary>二十三套操作流程</summary>

| 流程 | 使用场景 |
|---|---|
| [调查（investigation）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/investigation.md) | 只读问题：X 如何工作、Y 为何这样构建、是否确定。 |
| [缺陷修复（bug fix）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/bug-fix.md) | 复现缺陷、定位根因，以运行时证据证明修复。 |
| [性能（perf）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/perf-issue.md) | 追踪已测得的性能问题，相对基线改进。 |
| [持续指标优化（hillclimb）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/hillclimb.md) | 围绕目标持续、科学地改善一个指标，循环提出假设、比较前后测量，每项接受的改进单独提交。 |
| [运行时取证（runtime forensics）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/runtime-forensics.md) | 通过插桩诊断泄漏、空闲 CPU 空转、异常等实时症状。 |
| [跟踪取证（trace forensics）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/trace-forensics.md) | 分析捕获的 cpuprofile、trace、spindump、堆快照等性能资料。 |
| [功能（feature）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/feature.md) | 从明确命名的数据结构出发，构建新行为或调整行为。 |
| [重构（refactoring）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/refactoring.md) | 改变结构或组织形式，保持行为不变。 |
| [原型（prototype）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/prototype.md) | 用可丢弃原型低成本确定设计或行为，或通过实际观察解决有待实验验证的分歧。 |
| [视觉一致性（visual parity）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/visual-parity.md) | 让两种实现的 UI 达到像素级一致。 |
| [编写技能（authoring a skill）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/authoring-a-skill.md) | 编写或编辑 SKILL.md。 |
| [评测（eval）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/eval.md) | 盲测技能或提示词变更对代理行为的影响。 |
| [跟进合并（babysit）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/babysit.md) | 处理冲突、审阅讨论、CI，使单个或一组依赖 PR 达到可合并状态。 |
| [交付（shipping）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/shipping.md) | 独立验证检查通过的一组依赖 PR，再自底向上合并连续已验证的部分；默认通过 GitHub，可用时通过 Origin。 |
| [自主执行（autonomous run）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/autonomous-run.md) | 持续推进长任务，直到完成。 |
| [协调（orchestrate）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/orchestrate.md) | 把跨多天、含许多依赖 PR 和大量子代理的持续项目交给一个协调聊天。 |
| [全自动（autopilot-full）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/autopilot-full.md) | 每个独立 PR 一个负责人，推进到合并。并行代理验证每个代码就绪的分支头，后续修改补丁时重新检查。 |
| [自动构建依赖 PR（autopilot-stack）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) | 类似 autopilot-full，但不合并。构建并验证 PR，供操作者审阅和合并；只有存在代码依赖时才堆叠 PR。 |
| [接续会话（session pickup）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/session-pickup.md) | 恢复或接管前一个代理尚未完成的工作。 |
| [安全暂停（pause safely）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/pause-safely.md) | 干净暂停进行中的工作，方便之后恢复。 |
| [多阶段计划（multi-phase plan）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) | 跨阶段或多层依赖 PR 的工作。 |
| [工作树清理（worktree cleanup）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md) | 在安全检查后，清理已合并或废弃工作树和过期 iOS 模拟器，回收磁盘。 |
| [创建 PR（opening a pr）](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) | 把小而有序的提交整理为就绪 PR，使用 Conventional Commits 标题和简报式正文。其他流程结束时均调用。 |

</details>

调用后，它会：

1. 匹配[操作流程](https://github.com/duo2530/plugins/tree/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks)，创建待办列表，将流程步骤逐字复制为开头的待办项。
2. 执行步骤时分流到其他技能。
3. 以使用者和维护者的视角回复，去除 AI 套话。

完整规则和流程见 [`skills/poteto-mode/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md)。

要跨轮次保持开启，在 `/` 菜单选择 [`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 后，按 Option+Enter（Mac）或 Alt+Enter（Windows），而非 Enter。这会启用[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，可在 Cursor Agents 窗口和 CLI 使用。退出模式前，每轮都保留在上下文中。普通 Enter 只附加到单条消息。

[`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 很适合配合 Cursor `/loop`，让任务持续数小时，仍保持严谨。

## 技能

[`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 会在需要时运行大多数技能，包括 `how`、`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd` 和各原则。需要直接调用时，参考下表。

```text
/how 我们如何取消运行？查找每个待取消运行时，有 N+1 查询问题吗？
```

```text
/interrogate 审阅这个 PR。
```

<details>
<summary>全部技能</summary>

| 技能 | 使用时机 |
|---|---|
| [`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) | 任何非简单任务的默认入口。 |
| [`/poteto-help`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-help/SKILL.md) | 刚开始使用，或不知道选哪种技能、流程、原则。了解目标后回答相应问题，并给出可输入的提示词。仅在明确输入 `/poteto-help` 时运行。 |
| [`/in-your-own-words`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/in-your-own-words/SKILL.md) | 希望代理动手前复述目标和问题。仅在明确输入该命令时运行。 |
| [`/sharpen`](https://github.com/duo2530/plugins/wiki/Sharpen) | 发送前深化提示词，补充专业人士会考虑的原始材料、方法、工具和外部验证。返回改写提示词，保留属于你的选择，不执行任务。仅明确输入 `/sharpen` 时运行。 |
| [`/how`](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) | 逐步了解子系统如何运行。 |
| [`/why`](https://github.com/duo2530/plugins/wiki/Why) | 了解为何这样构建。运行时发现 MCP，并行查版本控制、工单、长篇文档、即时聊天、基础设施可观测性、错误跟踪、分析仓库。 |
| [`/recall`](https://github.com/duo2530/plugins/wiki/Recall) | 开始或恢复任务前，从个人聊天和共享记录重建某主题近期上下文，返回当前状态简报。 |
| [`/ketchup`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/ketchup/SKILL.md) | 用平实语言和小图回顾本聊天自上次发言后的变化。列出所有等待你决定的事项，使你只读回复就能决策，必要时可以较长。 |
| [`/ketchup-video`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/ketchup-video/SKILL.md) | 将 `/ketchup` 进展回顾做成带字幕的短幻灯片视频，并在下方文字列出待决策事项。 |
| [`/blast-radius`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/blast-radius/SKILL.md) | 检查看似小的改动会影响什么，并实际运行代码，证明它安全所依赖的关键事实。 |
| [`/architect`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/architect/SKILL.md) | 编写跨函数边界代码前，先确定调用方用法、类型与模块结构。 |
| [`/arena`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/arena/SKILL.md) | 对同一任务进行 N 次并行尝试，再吸收各自优点。 |
| [`/swarm`](https://github.com/duo2530/plugins/wiki/Swarm) | 用 N 个代理并行处理不同片段或竞赛，再合成一份报告。 |
| [`/interrogate`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/interrogate/SKILL.md) | 让不同模型设法找出差异中的缺陷，只保留经实际运行证明的发现。 |
| [`/automate-me`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/automate-me/SKILL.md) | 根据真实工作方式起草个人 `-mode` 技能。 |
| [`/make-bot-ui`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/make-bot-ui/SKILL.md) | 构建按钮通过 webhook 唤醒 Grok Bot 的页面或仪表板，包括发送密钥交接和 Tailscale。 |
| [`/setup-pstack`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/setup-pstack/SKILL.md) | 选择各角色模型，自动检测可用模型并写配置规则。 |
| [`/reflect`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/reflect/SKILL.md) | 长任务完成后，将有效做法沉淀为技能修改。 |
| [`/correct`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/correct/SKILL.md) | 代理反复犯同类错误。从历史提取错误类别，按架构、类型、lint 与 CI、测试、文档的优先级，在最高有效层修正，并维护规则与强制机制对应表。 |
| [`/teach`](https://github.com/duo2530/plugins/wiki/Teach) | 真正理解改动或子系统，调用 how 与 why，用一系列逐步增加内容的图讲解。 |
| [`/tdd`](https://github.com/duo2530/plugins/wiki/TDD) | 缺陷有低成本本地测试路径，先写失败测试，再修复。 |
| [`/benchmark-checklist`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/benchmark-checklist/SKILL.md) | 做过基准或测得加速、回退后，在报告和行动前检查瓶颈、调优、错误、重复运行和端到端意义。 |
| [`/no-comments`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/no-comments/SKILL.md) | 审阅前去除注释，调用 Comment Sicko、修复接受的发现，并建议如何把声称的约束变成可检查的机制。 |
| [`/typescript-best-practices`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/typescript-best-practices/SKILL.md) | 阅读或编辑 TypeScript，把类型系统纪律落实到具体语法。 |
| [`/figure-it-out`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/figure-it-out/SKILL.md) | 现成流程都不适用时，为任务设计严谨、可审计的流程。 |
| [`/show-me-your-work`](https://github.com/duo2530/plugins/wiki/Show-me-your-work) | 保留可审阅的决策记录，写入可提交的 TSV。 |
| [`/create-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-verification-skill) | 项目没有脚本化行为验证方式时，生成含功能映射的项目内验证技能，适用任意语言或平台。 |
| [`/maintain-verification-skill`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/maintain-verification-skill/SKILL.md) | 功能映射已与应用偏离时，先一轮源码检查，再一次实际运行，最多产出一个包含经验证修正的 PR。 |
| [`/create-formal-verification-skill`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/create-formal-verification-skill/SKILL.md) | 测试覆盖不到会破坏竞态、重试、状态机、解析器或不安全代码的情况时，用合适工具验证一个性质，并生成项目内技能，在后续改动中重新检查。 |
| [`/maintain-formal-verification-skill`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/maintain-formal-verification-skill/SKILL.md) | 已覆盖代码发生变化时，更新模型、测试环境或性质，重新运行，并区分失败来自验证过时还是代码缺陷。 |
| [`/statechart`](https://github.com/duo2530/plugins/wiki/Statechart) | 需要让行为负责人直接看懂时，检查 TLA+ 模型，绘制用户视角 Mermaid 状态图，标记违反规则的状态及其最短路径。 |
| [`/unslop`](https://github.com/duo2530/plugins/wiki/Unslop) | 清理文字中的 AI 写作痕迹。 |
| [`/bro`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/bro/SKILL.md) | 用不含术语的日常语言重述上一条消息。 |
| [`/technical-writing`](https://github.com/duo2530/plugins/wiki/Technical-writing) | 为文档、RFC、README、PR 描述和提交信息应用 Diátaxis、Google 开发者风格、STE、Global English 分层标准。 |

</details>

### 示例

通常我在任务开头输入 [`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md)，让它选择流程、按需调用其他技能。部分技能也会直接使用。

<details>
<summary>全部示例</summary>

```text
缺陷修复：/poteto-mode 这个 PR 的滚动位置每 750ms 漂移一次，即使空闲也会发生。先复现，再修复和验证。
性能：/poteto-mode 大列表即使做了虚拟化，加载仍需一两秒。录制 CPU 跟踪并告诉我原因。
功能：/poteto-mode 在功能开关后实现一个小功能，验证它实际可用。
原型：/poteto-mode 做两个 Markdown 渲染器原型用于比较，每个分配一个代理。
多阶段：/poteto-mode 将这些技能开源成插件，不泄露内部信息，在临时目录工作，先给依赖图。
通宵执行：/poteto-mode 我要睡了，即使 CI 偶发失败也把这组 PR 合并完，早晨全部合并。
合并跟进：/poteto-mode 检查 PR 123，还有什么未解决？
视觉一致：/poteto-mode 开关启用时行距太高，第二张图是正确结果。复现并修复到一致。
自行解决：/poteto-mode 我要离开。把同步存储的所有调用方迁到新异步存储，行为完全一致，回来时我要能确信做对了。
运行机制：/how 如何取消运行？逐个查找待取消运行时有 N+1 问题吗？
设计原因：/why 为什么这个功能开关还没打开？
架构：设计高信噪比且无误报的插桩，先 /architect。
方案竞赛：/arena 原样把我的提示词交给各代理，我想比较它们与你的方案。
并行执行：/swarm 按各自 check.sh 检查 packages/ 下每个包，每包一个代理，一份报告。
交叉审阅：/interrogate 审阅这个 PR。
测试驱动：/tdd 实现。
去除套话：能用 unslop 精简新增内容吗？
复盘：/reflect 这次太久了，记录经验，下次别重复。
纠正：/correct
决策记录：/show-me-your-work 留下我回来可以审阅的决策记录。
个性化：/automate-me
帮助：/poteto-help 审阅这个分支该用哪个技能？
```

</details>

## `poteto-agent` 和 Comment Sicko 子代理

[`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 在接收它的聊天内运行。该聊天负责流程、待办和所有子代理启动。

pstack 提供 [`subagent_type: "poteto-agent"`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/agents/poteto-agent.md)，作为执行期间委派代理的包装。它动手前会完整读取 `poteto-mode`，包括内联原则索引。用 `generalPurpose` 替代会跳过读取并偏离要求。不要另启 `poteto-agent` 执行整个流程本身。

[`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 与 [`subagent_type: "poteto-agent"`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/agents/poteto-agent.md) 使用同一个包装。

另有 [Comment Sicko](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/agents/comment-sicko.md)，只读审阅代码注释，通过 `subagent_type: "comment-sicko"` 使用。通常经 [`/no-comments`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/no-comments/SKILL.md) 调用，而非直接调用。

## 原则

二十四个短技能，每个表达一条原则。`poteto-mode` 在正文中索引，并在任务开始时读取。独立文件供其他技能按名称引用，也让索引能链接完整规则。

<details>
<summary>二十四条原则</summary>

| 原则 | 分组 | 规则 |
|---|---|---|
| [laziness-protocol](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-laziness-protocol/SKILL.md) | 核心 | 优先删除，用解决问题所需的最小改动。 |
| [foundational-thinking](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-foundational-thinking/SKILL.md) | 核心 | 写逻辑前，选核心类型和数据结构，安排基础结构与功能实现顺序，确定并发参与者共享什么。正确数据结构能让后续代码自然清楚。 |
| [redesign-from-first-principles](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-redesign-from-first-principles/SKILL.md) | 核心 | 假设需求从第一天就是设计前提，重新设计，而非事后拼接。 |
| [attack-the-premise](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-attack-the-premise/SKILL.md) | 核心 | 两个以上共享同一前提的修复都在同一检查失败时，先写出前提并直接验证，再尝试依赖它的新修复。 |
| [subtract-before-you-add](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-subtract-before-you-add/SKILL.md) | 核心 | 先去掉无用代码、冗余验证器和占位引用，再在简化基础上构建。 |
| [minimize-reader-load](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-minimize-reader-load/SKILL.md) | 核心 | 减少问题与答案之间的间接层次，以及读者必须记住的隐藏状态；合并只有一个调用方的包装，缩小可变状态范围。 |
| [outcome-oriented-execution](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-outcome-oriented-execution/SKILL.md) | 核心 | 用于阶段明确的重写和迁移，直接趋近目标架构，不用一次性兼容代码维持平滑过渡。 |
| [experience-first](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-experience-first/SKILL.md) | 核心 | 优先用户体验而非实现便利，宁可少交付但打磨好，也不堆粗糙功能。 |
| [exhaust-the-design-space](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-exhaust-the-design-space/SKILL.md) | 核心 | 定案前构建 2–3 个竞争原型，并排比较。 |
| [build-the-lever](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-build-the-lever/SKILL.md) | 核心 | 适用于编辑、迁移、分析、检查等所有非简单任务。先构建执行或证明工作的工具，例如 codemod、脚本、生成器、子代理遵循的技能，而非手工完成；工具须可供审阅者重跑。 |
| [model-the-domain](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-model-the-domain/SKILL.md) | 架构 | 用结构表达领域，不用散落的条件判断。 |
| [boundary-discipline](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-boundary-discipline/SKILL.md) | 架构 | 将保护检查集中在 CLI、配置、网络、外部 API 等系统边界，内部信任类型，业务逻辑保持纯函数。 |
| [type-system-discipline](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-type-system-discipline/SKILL.md) | 架构 | 使非法状态无法表达；用品牌类型区分有语义的基础值；边界解析外部数据；穷尽分支；从权威模式派生。 |
| [make-operations-idempotent](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-make-operations-idempotent/SKILL.md) | 架构 | 无论此前运行到一半留下什么状态，都收敛到同一结果。 |
| [migrate-callers-then-delete-legacy-apis](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 架构 | 同一轮迁移调用方并删除旧 API，不保留兼容层。 |
| [separate-before-serializing-shared-state](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) | 架构 | 先消除共享。只有单一共享写入者是实际不变量时，才从结构上串行化。 |
| [prove-it-works](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-prove-it-works/SKILL.md) | 验证 | 完成后、宣布完成前，运行真实功能、读取实际值、检查差异，不用替代指标、自述或“编译通过”充当证明。 |
| [fix-root-causes](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-fix-root-causes/SKILL.md) | 验证 | 将症状追溯到系统最早出错处并在那里修复。只有被处理状态本身合法，保护检查才算修复。 |
| [sequence-verifiable-units](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-sequence-verifiable-units/SKILL.md) | 验证 | 批量修改、迁移、同类任务以及提交和 PR 组织，都拆成各自可验证的小单元，验证一个再做下一个，按可让审阅者逐步确认的顺序交付。 |
| [test-behavior-not-implementation](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) | 验证 | 新增、修改、保留测试时，只断言用户可观察行为，让行为损坏时失败、内部重构时仍通过。 |
| [explain-the-number](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-explain-the-number/SKILL.md) | 验证 | 信任、报告或据测量数字行动前，明确加速、回退、吞吐量、延迟、评测结果受什么限制，排除测到了别的事情。 |
| [guard-the-context-window](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-guard-the-context-window/SKILL.md) | 委派 | 批量内容交子代理，主线程保留摘要，不堆原始材料。 |
| [never-block-on-the-human](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-never-block-on-the-human/SKILL.md) | 委派 | 先推进、展示结果，让人事后纠正；仅不可逆操作要求确认。 |
| [encode-lessons-in-structure](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) | 元原则 | 把规则变成 lint、元数据标志、运行时检查或脚本，而非继续增加说明文字。 |

</details>

## 未包含的内容

`poteto-mode` 引用但不随本插件提供的内容：

- `/deslop` 和 `deslop` 技能由 `cursor-team-kit` 提供。
- `control-cli`（CLI、TUI）和 `control-ui`（浏览器、Electron、Web）同样由 `cursor-team-kit` 提供。
- `/create-skill` 是 Cursor 内置功能。Cursor 还有监视 PR 的内置 `/autopilot`；在 `poteto-mode` 内，PR 状态请求改走 [babysit 流程](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/babysit.md)。

需要全套功能时，搭配安装 `cursor-team-kit`。

## 为什么没有规划技能

Cursor 已有优秀的 Plan 模式，适合搭配 pstack。但我个人不相信规划，最好的规约是代码。如果你想制定计划，[`/poteto-mode`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/SKILL.md) 也覆盖，只是并非默认。

## 按自己的方式使用

`poteto-mode` 体现我的风格，你未必希望完全照搬。

输入 [`/automate-me`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/automate-me/SKILL.md)，它会分析近期会话，按真实工作方式起草 `<your-name>-mode`，底层仍使用 pstack。保留 pstack 基础，同时在 `poteto-mode` 旁增加个人路由技能。

模型也可配置。输入 [`/setup-pstack`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/setup-pstack/SKILL.md)，检测你有权限使用的模型，写入一条始终应用的小规则，将代码、判断、评审组合等角色映射到模型。各技能读取该规则，缺失时使用合理默认值，因此只需覆盖想改的部分。

默认值改变时，旧规则仍固定旧值。删除相关角色行或整个文件，再运行 `/setup-pstack`。重新运行会保留模型不同于当前默认值的角色。

## 自动化

pstack 提供默认未启用的 [benny 自动化包](https://github.com/duo2530/plugins/tree/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny)。Benny 分流 Slack 问题报告，再用真实 UI 证据复现和修复确认的缺陷。其文件未注册为斜杠技能。

配置时，让 Cursor 阅读 [`FOR_AGENTS.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny/FOR_AGENTS.md)。设置会把包复制到目标仓库 `.cursor/automations/benny/`，在那里启用 pstack 共享技能，并将用户配置保留在包外。Benny 运行于 Cursor Automations，因此仅支持 Cursor。

## 许可证

MIT

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
