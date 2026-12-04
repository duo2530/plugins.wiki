# 通宵自主执行与并行项目

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/07-overnight.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/07-overnight.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

前面章节最终带来的收益，就是能放心把困难任务交给代理自主处理。安全依靠可检查的完成条件、隔离工作树或云代理，以及第二天可审计的决策日志。

![她在门口挥手道晚安，机器人继续运转工厂；BUILD LOOP ACTIVE 标志下，一个机器人正在更新 DECISION LOG 看板。](https://raw.githubusercontent.com/duo2530/plugins/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/images/overnight.jpg)

## 先建立信任，再开启循环

不可信的循环只会更快产出未经验证的工作，每次迭代都会扩大混乱。让它独立运行前，核对四项条件：

- 你亲自完成过任务，或看代理做过一次，知道合格结果是什么。
- 代理拥有你自己会用的工具和信号：验证技能、性能剖析器、日志。
- 每个阶段都能证明自身工作，未达标准时能停止整条流程。
- 你读过几份会话记录，已把重复失败转为工具、技能或检查。

四项都成立后才让循环自主运行；此前应在你观察下执行。

## 通宵任务约定

好的交接包含目标、完成条件、权限和退出方式，无需很长：

```text
/poteto-mode 我要睡了。从 <base> 创建全新工作树，将所有调用方迁移到新解析器。
完成标准是旧调用方为零、全部解析器测试数据通过、旧 API 已删除。
保留决策日志。提交前不要问我。
/loop 直到完成。如果几小时后确实卡住，停止并说明原因。
```

逐行看它们的作用：

- “我要睡了”是会话覆盖，代理不再反复询问，而是持续推进。
- “完成标准是……”将目标变成每轮都能运行的检查。
- “从 `<base>` 创建全新工作树”避免与其他正在进行的工作冲突。
- “提交前不要问我”提前回答本可能阻塞代理的权限问题。
- `/loop` 是 Cursor 内置唤醒机制，不是 pstack 技能。[自主执行流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-autonomous-run)用它通过事件或心跳重新检查完成条件。
- 退出方式允许它在确实走入死路时停止并说明，胜过八小时不断重新解释目标。

因为这项工作要在你离开后才审阅，`/poteto-mode` 会将它转交 [`/figure-it-out`](https://github.com/duo2530/plugins/wiki/Figure-it-out)，在写代码前设计阶段并安排决策日志。

主动停止时，告诉代理暂停，或说明你即将离线、重启 Cursor。[安全暂停流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-pause-safely)会完成或回退当前步骤，提交进行中的检查点，并写恢复说明。新聊天通过会话接续流程读取说明后接手。“继续”绝不触发暂停。

## 循环整晚做什么

```mermaid
flowchart TD
    A[检查完成条件] --> B[作出证据支持的最小改动]
    B --> C[对真实产物验证]
    C --> D{取得进展？}
    D -->|是| E[提交]
    D -->|否| F[丢弃]
    E --> G[记录一行决策]
    F --> G
    G --> A
```

每轮一次改动、一次检查、一行日志。无帮助的修改丢弃，不留在结果中。停滞意味着换方向，不是停止；完成条件也不能悄悄放宽以宣布胜利。

## 第二天审计

[`/show-me-your-work`](https://github.com/duo2530/plugins/wiki/Show-me-your-work) 让运行可供审阅。每行记录时间、阶段、决策、原因、证据位置和结果，写入 `decisions.tsv`；多次运行共享目录时使用 `.audit/<task-slug>.tsv`。默认留本地。工作足够复杂、评审者需要过程记录才能信任结果时再提交。

回来后要求以评审形式回顾：

```text
/show-me-your-work 帮我回顾昨晚你做了什么
```

技能返回摘要前，会启动不同模型系列的审阅者阅读日志和会话记录，回复以 Attention 小节结束，列出值得你审查的事项。先读该节，再看它指向的日志行。你审计的是决策，无需重读整晚内容。

只需快速状态而非审计时，在执行工作的聊天运行 [`/ketchup`](https://github.com/duo2530/plugins/wiki/Ketchup)。它只读，用通俗语言说明你上次消息后的变化，并附工作产生的截图和小图。然后列出等你决定的合并、批准或方案选择，给出推荐、证据和风险，让你只读回复就能决定。

## 一晚有多个任务时

上述约定将一个任务推进到一个完成条件。有时需要处理独立变更队列或整个项目，两套流程和一个技能可以扩大同样的可信工作方式。

[Autopilot-full](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-autopilot-full) 将独立 PR 队列推进到合并。每个 PR 有一个负责人代理，负责从实现到合并，但不能凭自己的结论合并。全新验证者组成的 swarm 检查负责人的代码就绪分支头。后续变基或小修只需一个新验证者；新行为或大量新差异才重新运行完整 swarm。只有覆盖实际待合并补丁的干净结论才授权合并：

```text
/poteto-mode 对这个队列全自动执行。各项独立。我希望早晨全部合并。
```

[Autopilot-stack](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-autopilot-stack) 类似 Autopilot-full，但不合并。早晨得到附验证结论的 PR，由你审阅并合并。只有依赖另一 PR 的变更才堆叠。希望合并前亲自查看时，选它：

```text
/poteto-mode 自动完成这五项变更，但不要合并。我早晨来合并。
```

跨多个包迁移等完整项目，没有专用流程。`/poteto-mode` 将大型或跨领域工作交给 [`/figure-it-out`](https://github.com/duo2530/plugins/wiki/Figure-it-out)，由它设计一次严谨执行：

```text
/poteto-mode 将每个包迁移到新存储。负责到底，直到每个包转换并合并。我每天查看两次。
```

## 并行运行多个项目

[Cursor Project](https://cursor.com/blog/projects) 为协调代理提供持久会话。协调者不写代码，只指挥子代理，默认在云端执行，所以笔记本合上后工作仍继续。向协调者发提示词时以 `/poteto-mode` 开头，它启动的子代理就会遵循流程。每个代理都先读 [`worker.md`](https://github.com/duo2530/plugins/wiki/Poteto-mode-worker)，遵守启动说明标准，自行决定可撤销选择，并创建可供评审的 PR。

一些有用习惯：

- 每组工作建独立 Project，例如功能、迁移、性能改进、技术债清理，可同时运行多个。
- 将相关聊天拖入 Project，包括已结束的聊天，它们会成为内部每个代理的上下文。
- 每个 PR 合并前交给验证 swarm，用 Autopilot-stack 或 Autopilot-full 推进队列。
- 要求协调者给出数据支撑的计划，先通过原型回答未决问题，再询问你。

一条提示词可覆盖从研究到执行的整个 Project：

```text
/poteto-mode 重构这个仓库，让架构更适合代理工作。用 /correct 和 /architect 分析过去提交及评审评论，找出代理最常犯的错误。用 /recall 获取旧聊天上下文。通过原型回答未决问题，不要问我。给出真实数据支撑的计划。我批准后，再用 autopilot-stack 或 autopilot-full 执行，并问我选哪种。
```

## 让循环自行启动

前面的循环仍需要你启动，定时或事件驱动自动化可以省去这一步。软件维护适合拆成报告分流、复现、修复、验证。两条规则让这条流程可信：

- 每个阶段都能停止流程。分流可判断为预期行为，复现可确认无法复现，修复者可判断风险太高。这些结果都有效，能避免问题进入撤销成本更高的下一阶段。
- 每个阶段都交接证据。复现附错误状态的截图和视频，修复附前后证明。这样人在读代码前就能判断是否修对问题。

pstack 为 Slack 问题报告提供默认休眠的[自动化包](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/automations/benny/README.md)。一个自动化分流每份报告，另一个复现已确认缺陷，并可能准备小型修复草稿。让代理阅读 [`FOR_AGENTS.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/automations/benny/FOR_AGENTS.md)，说明目标仓库即可配置。

**误区：** 时长不是完成条件。“处理四小时”没有给代理可检查的目标，早晨得到的可能只是四小时忙碌。给 `/loop` 一个能够通过或失败的判断条件。

下一章：[用工程原则引导代理](https://github.com/duo2530/plugins/wiki/Guide-principles)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
