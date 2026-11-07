# pstack

我是 [poteto](https://x.com/poteto)。我不是总裁也不是 CEO，但我在 Meta、Netflix 和 Cursor 处理过数百万行代码。我也是 React 核心团队成员，参与构建和维护 React Compiler。

越来越多的人认为 AI 写出的垃圾代码太多了。我同意。我不想让我的团队像二十个垃圾代码艺术家一样交付东西。没有质量的吞吐量不是我想追求的目标。如果你想走得快，先往深里走。

**pstack 就是我的答案。** 这些就是我在 Cursor 每天用来交付高质量代码的同一套技能。它把 cursor 变成一个真正的工程团队。目标不是最大化代码行数，恰恰相反。pstack 帮你写得更少，但质量更高。

**pstack 给你无畏的并行能力。** 当你能深入一个 agent 并相信它会写出良好、可验证的代码时，你就能真正有信心地并行工作。用 `poteto-mode` 启动多个 agent，并相信它们会对自己的工作应用严格的工程原则。

**cursor 给你全世界最好的东西。** 每个前沿模型都有其优势和劣势。在 pstack 中可以使用任何模型。事实上，我的许多技能都使用多模型工作流，以利用每个模型的独特优势。

fork 它。改进它。让它成为你的。欢迎 PR！

## 安装

```bash
/add-plugin pstack
```

在 claude code 中：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

claude code 对第三方市场默认关闭自动更新，所以 pstack 会停留在你安装的版本。要开启自动更新，运行 `/plugin`，打开 **marketplaces** 标签页，选择 `cursor-plugins`，然后选择 **enable auto-update**。要手动更新一次，运行 `claude plugin update pstack@cursor-plugins`。

claude code 会给插件命令和 agent 加前缀，所以 `/poteto-mode` 是 `/pstack:poteto-mode`。[claude code 适配器](./docs/harness/claude-code.md) 映射了所有其他 cursor 名称。在 claude code 中，`/pstack:setup-pstack` 会把你的模型选择写入 `~/.claude/rules/pstack-models.md`，而需要 cursor 专有功能的步骤（例如 bugbot 或 automations）会被跳过，并附一行说明。

claude code 安装的是 pstack 的生成副本，包括本 readme 和指南，来自仓库根目录的 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack)。更改 pstack 后，从仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交结果。生成的副本过期时 CI 会失败。

## 开始使用

两步：

1. 运行 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)，选择一个推理预算，并选择你想使用的模型。
2. 每当你做任何需要严谨性的工作时，使用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。

第一次来？[pstack 指南](./docs/guide/README.md) 会带你完成第一个真实任务，从设置和提示词到验证和通宵运行。卡住了，或者不确定哪个技能适合？问 [`/poteto-help`](./skills/poteto-help/SKILL.md)。

就这样。其他技能是情境性的，mode 技能会在需要时为你使用它们。开箱即用时，mode 按模型优势拆分工作：代码委派（功能、重构、bug 修复、性能、爬坡）交给 grok，而最困难的更改、散文和判断交给 opus 5.5。默认面板是 opus 5.5 / grok。[`/setup-pstack`](./skills/setup-pstack/SKILL.md) 可以更改其中任何一项。

## 用法

在任务开始时使用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。它会读取你的请求，从一组 playbook 中选择，并在步骤需要时运行其他技能。

在你输入任务之前从 `/` 菜单中选择 `/poteto-mode`，这样 cursor 会把该技能附加到消息上。

### 直接用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)

这个技能是主要捷径。每当我需要 agent 做严谨的工程工作时，我都会用它。它附带二十三个 playbook：

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>二十三个 playbook</summary>

| playbook | 用于 |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | 只读问题。x 是如何工作的，y 为什么这样构建，我们确定吗。 |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | 复现缺陷，找到根因，并用运行时证据修复。 |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | 追踪测量到的缓慢并基于基线改进。 |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | 针对目标对某一指标进行持续、科学的改进，循环假设并进行前后测量，每个被接受的胜利对应一次提交。 |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | 从插桩诊断实时症状（泄漏、空闲 CPU 空转、故障）。 |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | 诊断捕获的性能分析产物（cpuprofile、trace、spindump、堆快照）。 |
| [feature](./skills/poteto-mode/playbooks/feature.md) | 从命名的数据形状构建新行为或更改行为。 |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | 保持行为不变的结构或形状更改。 |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | 一次性草图，以低成本做出设计或行为决策，或通过观察解决经验性分歧。 |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | 两个实现之间的像素级精确 UI 等价。 |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | 编写或编辑 SKILL.md。 |
| [eval](./skills/poteto-mode/playbooks/eval.md) | 盲测技能或提示词更改如何影响 agent 行为。 |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | 推动 PR 或堆栈达到可合并状态：冲突、审查线程、CI。 |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | 独立验证绿色堆栈，然后默认通过 github 或可用时通过 origin 自下而上落地连续已验证的运行。 |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | 不停顿地驱动长期任务完成。 |
| [orchestrate](./skills/poteto-mode/playbooks/orchestrate.md) | 交给一个协调聊天室的常设项目：多天、许多堆叠 PR、子 agent 舰队。 |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | 以每个 PR 一个负责人运行独立 PR 直到合并。一个 swarm 验证每个代码就绪的 head，补丁的每次后续更改都会得到新的检查。 |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | 没有合并的 autopilot-full。构建并验证 PR 供操作员审查和落地，仅在其构建于其上的 PR 上堆叠 PR。 |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | 恢复或接管先前 agent 进行中的工作。 |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | 干净地暂停进行中的工作，以便以后恢复。 |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | 跨阶段或堆叠 PR 的工作。 |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | 通过修剪已合并或废弃的 worktree 和过期的 ios 模拟器来回收磁盘，有安全门控。 |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | 从小的有序提交打开一个就绪的 PR，带有 conventional commits 标题和简报式正文。在每个其他 playbook 的末尾调用。 |

</details>



调用时它会：

1. 将你的任务匹配到一个 [playbook](./skills/poteto-mode/playbooks/)，并打开一个 todo 列表，其第一项是其步骤，逐字复制。
2. 在步骤触发时路由到其他技能。
3. 写出为消费者和维护者框架的非 slop 回复。

完整规则和 playbook 位于 [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md)。

要让 [`/poteto-mode`](./skills/poteto-mode/SKILL.md) 跨轮次保持开启，从 `/` 菜单中选择它并按 option+enter（mac）或 alt+enter（windows）而不是 enter。这会使其成为 [自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，cursor 会在 agents 窗口和 cli 中提供。它会留在上下文中每一轮，直到你退出该模式。普通 enter 仅将其附加到一条消息。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 与 cursor 的 `/loop` 命令配合得非常好。你可以让 cursor 工作很多小时而不牺牲严谨性。

## 技能

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 在步骤需要时为你运行其中大部分（`how`、`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd` 以及各项原则）。下表供你直接使用某个技能时参考：

```
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
/interrogate review this pr.
```

<details>
<summary>所有技能</summary>

| 技能 | 使用时机 |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | 任何非平凡任务的默认入口点。 |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | 你是 pstack 新手，或不确定哪个技能、playbook 或原则适合。找出你想做什么，回答那部分，并给你一个可输入的提示词。仅在你输入 `/poteto-help` 时运行。 |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | 你希望 agent 在开始前复述你的目标和问题。仅在你输入 `/in-your-own-words` 时运行。 |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 你希望在发送前让提示词更深，而不是更大：顶级专业人士会做但你未要求的事、他们会使用的原材料、他们的方法和工具，以及一个外部检查以确保结果正确。交回重写的提示词并保留你的选择开放。不执行任务。仅在你输入 `/sharpen` 时运行。 |
| [`/how`](./skills/how/SKILL.md) | 你想要一个子系统如何工作的走查。 |
| [`/why`](./skills/why/SKILL.md) | 你想知道为什么某事物这样构建。在运行时发现可用的 MCP，并并行查询每个证据类别（源代码控制、问题跟踪器、长文档、实时聊天、基础设施可观测性、错误跟踪、分析仓库）。 |
| [`/recall`](./skills/recall/SKILL.md) | 你正在开始或恢复工作，并希望从你自己的聊天历史和共享记录中重建关于某主题的近期上下文，以紧凑的当前状态简报交回。 |
| [`/ketchup`](./skills/ketchup/SKILL.md) | 你希望了解此聊天自你上条消息以来发生了什么变化，用平实的语言和小型可视化呈现，每个等待你的项目都被列出且仅从回复中即可决定，即使这会使回复很长。 |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | 你希望 `/ketchup` 的追赶内容作为幻灯片短字幕视频，等待你的调用作为其下方文本。 |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | 你有一个看似很小的更改，想知道它还可能破坏什么，并通过运行代码而非断言来证明其安全的那一个事实。 |
| [`/architect`](./skills/architect/SKILL.md) | 你即将编写跨越函数边界的代码，并希望先确定调用者的用法、类型和模块形状。 |
| [`/arena`](./skills/arena/SKILL.md) | 你想要对同一件事进行 N 次并行尝试，然后抓取每个的最佳部分。 |
| [`/swarm`](./skills/swarm/SKILL.md) | 你想要 N 个并行工作者跨越不同切片或竞赛，然后一份聚合报告。 |
| [`/interrogate`](./skills/interrogate/SKILL.md) | 你有一个 diff，并希望不同模型尝试破坏它，只保留运行证明的发现。 |
| [`/automate-me`](./skills/automate-me/SKILL.md) | 你想要自己的 `-mode` 技能，根据你实际的工作方式起草。 |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.md) | 你想要一个页面或仪表板，其按钮通过 webhook 唤醒 Grok Bot，包括发送者密钥交接和 Tailscale。 |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | 你想选择 pstack 每个角色使用的模型。检测你的模型并写入配置规则。 |
| [`/reflect`](./skills/reflect/SKILL.md) | 一个长期任务落地了，你想把配方捕获为技能编辑。 |
| [`/correct`](./skills/correct/SKILL.md) | 你一直因同样的错误纠正 agent。从历史中挖掘错误类别，在有效的最高层级（架构，然后类型、lint 和 CI，然后测试，文档最后）修复每个，并维护一张将每条规则与其执行者配对的表。 |
| [`/teach`](./skills/teach/SKILL.md) | 你想真正理解一个更改或子系统，而不仅仅是得到摘要。运行 how + why 并编织一个平实的解释，逐图构建。 |
| [`/tdd`](./skills/tdd/SKILL.md) | 你正在修复一个 bug 且有便宜的本地测试路径。先写失败的测试，然后修复。 |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | 你运行了基准测试或测量了加速或回归。在报告或行动之前审查数字（限制器、调优、错误、重复运行、端到端相关性）。 |
| [`/no-comments`](./skills/no-comments/SKILL.md) | 在审查前剥离注释；生成 Comment Sicko，修复被接受的发现，为声称的约束提供编码。 |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | 你正在阅读或编辑 typescript。将类型系统纪律原则建立在语法中。 |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | 没有捆绑的 playbook 适合。为任务设计一个严谨、可审计的 playbook。 |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | 你想要可审查的决策轨迹。将决策记录到可提交的 tsv。 |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | 你的项目没有脚本化的方式来证明应用行为。生成一个项目本地的 verify 技能，带有功能映射，适用于任何语言或平台。 |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | 你的 verify 技能的功能映射已与应用漂移。源波 + 一次实时通过，最多一个经证明修正的 PR。 |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | 测试无法触及破坏竞态、重试、状态机、解析器或不安全代码的情况。用合适的工具验证一个属性，并生成一个项目本地技能以在每次更改时重新检查。 |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | 你的形式化验证覆盖的代码自上次检查以来已更改。更新模型、harness 或属性以匹配代码，重新运行，并说明每个失败是验证漂移还是代码中的 bug。 |
| [`/statechart`](./skills/statechart/SKILL.md) | 拥有行为的人需要看到它，而不是读规范。检查 TLA+ 模型，将用户看到的内容绘制为 mermaid 状态图，标记每个违反规则的状态，并给出到达每个状态的最短路径。 |
| [`/unslop`](./skills/unslop/SKILL.md) | 你正在清理写作。移除 AI 痕迹。 |
| [`/bro`](./skills/bro/SKILL.md) | 你希望将最后一条消息用平实的人类语言重述，不用术语。 |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | 分层文档标准（Diátaxis + Google 开发者风格 + STE + 全球英语），用于文档、RFC、readme、PR 描述、提交消息。 |

</details>



### 示例

大多数时候我在任务开始时输入 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)，让它路由到一个 playbook。其他技能在步骤需要时触发。有几个我会直接使用。


<details>
<summary>所有示例</summary>

```
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

## `poteto-agent` 和 Comment Sicko 子 agent

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 在接收它的聊天中运行。该聊天拥有 playbook、todo 列表和每个子 agent 生成。

pstack 还提供 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) 作为运行期间生成的委派者的包装器。它在做任何工作之前完整读取 `poteto-mode`，包括其内联原则索引。替换为 `generalPurpose` 会跳过该读取并漂移。不要生成 `poteto-agent` 来运行 playbook 本身。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 和 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) 通过同一包装器路由。

pstack 还提供 [Comment Sicko](./agents/comment-sicko.md)，一个只读评论审查器，可作为 `subagent_type: "comment-sicko"` 使用。通常通过 [`/no-comments`](./skills/no-comments/SKILL.md) 调用，而不是直接调用。

## 原则

二十四个短技能，每个一个原则。`poteto-mode` 内联索引它们，并在任务开始时读取该索引。独立文件的存在是为了让其他技能可以按名称引用原则，以及让索引可以指向每个的完整规则。

<details>
<summary>所有二十四个原则</summary>

| 原则 | 分组 | 规则 |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | 核心 | 偏向删除和解决问题的最小更改。 |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | 核心 | 在编写逻辑之前应用：选择核心类型和数据结构、安排脚手架与功能工作的顺序、询问并发参与者共享什么。把数据结构弄对，这样下游代码就变得显而易见。 |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | 核心 | 像需求从第一天就是基础假设一样重新设计，而不是将其螺栓固定上去。 |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | 核心 | 当两个或更多共享同一前提的修复在同一门控上失败时应用。写下前提并直接测试它，然后再写另一个假设它的修复。 |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | 核心 | 先移除死重、冗余验证器和存根引用，然后在更简单的基础上构建。 |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | 核心 | 计算问题与答案之间的层数，以及读者头脑中的隐藏状态；折叠单调用者包装器并缩小可变作用域。 |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | 核心 | 在具有明确阶段边界的计划重写和迁移期间应用。收敛到目标架构；不要用一次性兼容代码保留平滑的中间状态。 |
| [experience-first](./skills/principle-experience-first/SKILL.md) | 核心 | 选择用户愉悦而非实现便利；发布更少抛光的功能而非更多粗糙的功能。 |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | 核心 | 在提交之前构建 2-3 个竞争原型并并排比较。 |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | 核心 | 适用于任何非平凡工作，而不仅仅是批量工作：编辑、迁移、分析、检查。构建完成或证明它的工具（codemod、脚本、生成器，或你的子 agent 遵循的技能）而不是手工工作。工具是审查者可以重新运行的产物。 |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | 架构 | 在结构中编码领域，而不是分散的条件语句。 |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | 架构 | 将守卫集中在系统边界（CLI、配置、网络、外部 API）；信任内部类型并将业务逻辑保持在纯函数中。 |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | 架构 | 使非法状态不可表示，品牌化语义原语，在边界解析外部数据，穷尽变体，从权威模式派生。 |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | 架构 | 无论部分先前运行如何，收敛到相同的最终状态。 |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 架构 | 在同一波中迁移调用者并删除旧 API，而不是保留兼容层。 |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | 架构 | 首先消除共享；仅当一个共享写入者是真正的不变量时，才在结构上序列化。 |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | 验证 | 在完成任务后、宣布完成前应用。针对真实产物验证（运行功能、读取实际值、检查 diff），而不是代理、自我报告或“它编译了”。 |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | 验证 | 将每个症状追溯回系统第一次出错的地方并在那里修复。只有当守卫处理的状态是合法的时候，守卫才是修复。 |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | 验证 | 适用于多步骤工作（扫描、迁移、类似编辑的运行）以及你如何堆叠提交和 PR。将工作分解为小的单元，每个单元以可验证状态结束，在下一个之前检查每个，并安排交付顺序使序列向审查者证明自己。 |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | 验证 | 在你编写、更改或保留测试时应用。断言代码用户可观察到的内容，这样当该行为破坏时测试失败，而当仅内部更改时测试继续通过。 |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | 验证 | 在你信任、报告或行动于你测量的数字之前应用：加速、回归、吞吐量、延迟或评估结果。找出什么限制了它，并排除它测量了你认为的工作以外的东西。 |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | 委派 | 将批量路由到子 agent；将摘要保留在主线程中，而不是原始载荷。 |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | 委派 | 继续，呈现结果，让人类事后纠正；仅对不可逆操作保留确认。 |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | 元 | 将规则编码为 lint、元数据标志、运行时检查或脚本，而不是更多文本。 |

</details>

## 此处未发布的内容

`poteto-mode` 引用但不捆绑的一些内容：

- `/deslop` 和 `deslop` 技能在 `cursor-team-kit` 插件中发布。
- `control-cli`（用于 CLI 和 TUI）和 `control-ui`（用于浏览器、Electron、web）也在 `cursor-team-kit` 中发布。
- `/create-skill` 是 cursor 内置的。cursor 还发布了一个内置的 `/autopilot` 来监视 PR。在 `poteto-mode` 内部，PR 状态请求转到 [babysit playbook](./skills/poteto-mode/playbooks/babysit.md)。

如果你想要完整集合，请与 pstack 一起安装 `cursor-team-kit`。

## 为什么没有规划技能？

cursor 已经有一个很棒的 plan 模式，与 pstack 配合得很好。但就个人而言，我不相信规划。最好的规范是代码。如果你确实想制定计划，[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 涵盖了它，但这不是默认。

## 让它成为你的

`poteto-mode` 是我的风格。你可能不想要完全一样。

输入 [`/automate-me`](./skills/automate-me/SKILL.md)。它挖掘你最近的记录，根据你实际的工作方式起草一个 `<your-name>-mode` 技能，并在底层通过 pstack 路由。你保留 pstack 作为基础，并在 `poteto-mode` 旁边得到自己的路由技能。

模型也是可配置的。输入 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)。它检测你有权访问的模型，并写入一个小的始终应用的规则，将每个角色（代码、判断、审查面板）映射到一个模型。每个技能都会读取它，并在规则缺失时回退到合理的默认值，所以你只覆盖你想要的部分。

当默认值更改时，在更改之前写入的规则仍然固定旧默认值。删除那些角色行，或删除文件，然后再次运行 `/setup-pstack`。重新运行会保留任何模型与默认值不同的角色。

## 自动化

pstack 还提供一个休眠的 [benny 自动化包](./automations/benny/)。benny 分流 slack 问题报告，然后用真实 UI 证据复现和修复已确认的 bug。它的文件未注册为斜杠技能。

要设置它，将 cursor 指向 [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.md)。设置将包复制到目标仓库的 `.cursor/automations/benny/`，在那里启用 pstack 以共享技能，并将用户配置保持在复制的包之外。benny 在 cursor 自动化上运行，所以仅限 cursor。

## 许可证

MIT