# Poteto 帮助

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-help/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-help/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: poteto-help
description: 指导用户配置 pstack、使用 /poteto-mode，并为任务选择技能、操作流程或原则。输入 /poteto-help 加问题使用。
disable-model-invocation: true
```

回答 pstack 问题，给出可发送提示词，链接答案来源。帮助问题不直接启动工作，因为实际运行花费 token，应让用户发送提示词。

“用 pstack 修复此缺陷”等明确工作请求不是帮助题。读取 [`poteto-mode`](https://github.com/duo2530/plugins/wiki/Poteto-mode) 执行，只需提一次自定义模式可持续启用。

本文件只做导航，细节以目标文件为准，引用前读取；冲突时信目标文件。安装路径用户可能打不开，应提供公共副本：`https://github.com/cursor/plugins/blob/main/pstack/` 加文件路径。

## 判断需求

从消息与对话推断。具体问题直接进入对应节。仍不清楚时，只问一个多选，选项为：完成设置、用 `/poteto-mode` 开始、按场景选技能、修正异常执行、个性化。只回答选中部分。

仅在影响答案时检查并说明：

- 无 `~/.cursor/rules/pstack-models.mdc` 表示未配置，各角色用默认。
- 无 `verify-*` 或应用操作工具，意味着没有脚本化验证路径，证明改动时介绍 `/create-verification-skill`。
- 无形式化验证技能，意味着未检查测试外性质，涉及竞态、不变量或罕见情况时介绍 `/create-formal-verification-skill`。已有但覆盖代码在同步提交后变化时，介绍 `/maintain-formal-verification-skill`。

模型规则缺失且用户新手、关心设置成本或答案依赖模型时，一次询问现在配置还是稍后，每聊天最多一次；需求也模糊时一起问。现在则给 `/setup-pstack` 并回答原问题；稍后则回答并说明运行配置前保持默认。

## 设置

1. 聊天 `/add-plugin pstack`，或侧边栏 Customize 安装。
2. [`/setup-pstack`](https://github.com/duo2530/plugins/wiki/Setup-pstack) 选预算与角色模型，写对新聊天生效的规则。项目尚无验证和形式化验证技能时，各提议生成一次。
3. 用 `/poteto-mode`、目标、能通过或失败的完成检查开始真实任务。

安装本身不改变行为，须调用技能。只有 `/setup-pstack` 会按自然语言自动加载。详见 [README](https://github.com/duo2530/plugins/wiki/README)、[指南第 1 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/01-setup.md)。按 [提示词指南](https://github.com/duo2530/plugins/wiki/Poteto-help-references-prompting) 帮用户组织首次任务。

成本来自额外子代理与评审组合。重跑配置可选更小预算、便宜模型；`auto`、`inherit-parent` 用聊天模型，聊天用 Auto 或便宜模型时可省 token。评审列表每项一个子代理，缩短即减少。严谨任务才用模式。

pstack 为 Cursor 构建，也可在 Claude Code 用 `/plugin marketplace add cursor/plugins`、`/plugin install pstack@cursor-plugins` 安装，命令加 `pstack:`，例如 `/pstack:poteto-mode`。[适配器](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/harness/claude-code.md) 说明名称映射，Bugbot、Automations 等专属步骤跳过并说明。其他工具可读取 Agent Skills 格式。但大多数工作流技能，包括 `/poteto-mode`、`/how` 和 `/teach`，会启动 Cursor 子代理，其中部分按角色选模型；Custom Modes 和 `/loop` 也是 Cursor 功能，因此这些部分在其他工具中未必可用。

## 开始任务

`/poteto-mode` 匹配流程、把步骤复制到待办并按需调用技能。好提示词写目标和完成判断，不手列技能顺序，以免删减、重排流程。帮助写之前读 [prompting.md](https://github.com/duo2530/plugins/wiki/Poteto-help-references-prompting)，示例见[指南第 2 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/02-poteto-mode.md)。

- Enter 只把技能附到一条消息，随后会淡出上下文。
- Mac Option+Enter、Windows Alt+Enter，或技能项 Use as Mode，启用 Custom Mode，每轮保留直到退出，又不影响普通聊天。
- Cursor 文档明确 Agents Window 与 CLI 支持 Custom Mode，其他位置每任务重新调用。

相关问题链接 [Cursor 技能文档](https://cursor.com/docs/skills)。中途说“new task”会重新匹配流程。模式步骤已使用 `poteto-agent`，自己的子代理也想同风格，可使用 `subagent_type: "poteto-agent"`。

## 选择技能

默认 `/poteto-mode`，按步骤调用多数技能。用户想比默认流程更多或更少某种工作时，再直接指定技能；推荐前读源文件，只给一个示例。

| 需求 | 技能 |
|---|---|
| 严谨完成非简单任务 | [`/poteto-mode`](https://github.com/duo2530/plugins/wiki/Poteto-mode) |
| 动手前复述目标与问题 | [`/in-your-own-words`](https://github.com/duo2530/plugins/wiki/In-your-own-words) |
| 发送前深化提示词，补专业方法、原始材料、外部验证，不执行任务 | [`/sharpen`](https://github.com/duo2530/plugins/wiki/Sharpen) |
| 当前运行机制或代码归属 | [`/how`](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) |
| 设计原因或数字来源 | [`/why`](https://github.com/duo2530/plugins/wiki/Why) |
| 平实理解改动或子系统 | [`/teach`](https://github.com/duo2530/plugins/wiki/Teach) |
| 回顾某主题近期个人工作 | [`/recall`](https://github.com/duo2530/plugins/wiki/Recall) |
| 回顾本聊天变化，列出能独立决策的用户待办 | [`/ketchup`](https://github.com/duo2530/plugins/wiki/Ketchup) |
| 用带字幕短视频回顾，文字列待决策事项 | [`/ketchup-video`](https://github.com/duo2530/plugins/wiki/Ketchup-video) |
| 检查差异之外的破坏 | [`/blast-radius`](https://github.com/duo2530/plugins/wiki/Blast-radius) |
| 学习所构建事物的专业术语，借用相邻领域词汇，核实每个来源，并重写描述 | [`/reframe`](https://github.com/duo2530/plugins/wiki/Reframe) |
| 跨函数编码前确定类型、模块 | [`/architect`](https://github.com/duo2530/plugins/wiki/Architect) |
| 多个同题尝试择优整合 | [`/arena`](https://github.com/duo2530/plugins/wiki/Arena) |
| 云代理分片检查或竞赛 | [`/swarm`](https://github.com/duo2530/plugins/wiki/Swarm) |
| 不同模型尝试破坏差异 | [`/interrogate`](https://github.com/duo2530/plugins/wiki/Interrogate) |
| 低成本测试的缺陷先测后修 | [`/tdd`](https://github.com/duo2530/plugins/wiki/TDD) |
| .ts、.tsx 规范 | [`/typescript-best-practices`](https://github.com/duo2530/plugins/wiki/Typescript-best-practices) |
| 用独立审阅者检查注释 | [`/no-comments`](https://github.com/duo2530/plugins/wiki/No-comments) |
| 去 AI 套话 | [`/unslop`](https://github.com/duo2530/plugins/wiki/Unslop) |
| 文档、RFC、README、PR、提交写作标准 | [`/technical-writing`](https://github.com/duo2530/plugins/wiki/Technical-writing) |
| 平实重述上一回复 | [`/bro`](https://github.com/duo2530/plugins/wiki/Bro) |
| 创建真实应用操作验证 | [`/create-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-verification-skill) |
| 同步验证技能与功能映射 | [`/maintain-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-verification-skill) |
| 形式化验证测试难触达性质 | [`/create-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-formal-verification-skill) |
| 代码变化后维护形式化验证，区分过时与缺陷 | [`/maintain-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-formal-verification-skill) |
| 以 Mermaid 展示 TLA+ 模型或 Lean 4 证明，以及到每处规则违反或未证明缺口的最短路径 | [`/statechart`](https://github.com/duo2530/plugins/wiki/Statechart) |
| 审核性能数字 | [`/benchmark-checklist`](https://github.com/duo2530/plugins/wiki/Benchmark-checklist) |
| 大型跨领域或暂离后审阅任务 | [`/figure-it-out`](https://github.com/duo2530/plugins/wiki/Figure-it-out) |
| 记录决策过程供审阅 | [`/show-me-your-work`](https://github.com/duo2530/plugins/wiki/Show-me-your-work) |
| 配模型、预算 | [`/setup-pstack`](https://github.com/duo2530/plugins/wiki/Setup-pstack) |
| 按个人习惯生成模式 | [`/automate-me`](https://github.com/duo2530/plugins/wiki/Automate-me) |
| 把经验转为技能改动 | [`/reflect`](https://github.com/duo2530/plugins/wiki/Reflect) |
| 审查面向代理的文字，将可执行规则转为代码和检查，通过盲法消融删减其余内容 | [`/no-prose`](https://github.com/duo2530/plugins/wiki/No-prose) |
| 防止反复犯错 | [`/correct`](https://github.com/duo2530/plugins/wiki/Correct) |
| webhook 唤醒 Grok Bot 的页面 | [`/make-bot-ui`](https://github.com/duo2530/plugins/wiki/Make-bot-ui) |
| pstack 导航帮助 | `/poteto-help` |

同级目录有表中未列技能时，读其元数据按描述分流。`principle-*` 见原则部分。

相近选择：how 讲机制、why 讲理由、teach 调一者或两者教学；arena 同题整合、swarm 分片或竞赛后汇总；interrogate 查差异，blast-radius 查外部影响并证明关键安全事实；recall 跨近期聊天，ketchup 仅本聊天，指定旧聊天用 Session pickup；figure-it-out 设计一次严谨执行，Autonomous run 推单任务到完成。

`/correct` 从反复出现的代理错误入手，将修复编码进结构。`/no-prose` 自上而下审查现有文档、规则和技能，删除未通过盲法消融的文字。

非 pstack 内容：`/deslop`、`control-cli`、`control-ui` 在 cursor-team-kit；`/loop`、`/create-skill` 为内置。pstack 无 `/orchestrate` 技能；菜单若有该命令，来自别的插件。

## 流程与原则

流程是模式内的步骤列表，不是技能，没有斜杠命令。描述任务即可选择，也可用“babysit this pr”“check on pr 123”选择 Babysit，仅到可合并，不默认合并；“land the stack”选 Shipping；“take over this branch”选 Session pickup；“pause safely”选 Pause safely；“full autopilot on this queue”选全自动，“autopilot, don't merge”选只构建；“run the eval playbook”选 Eval。

未开启模式时，相同短语可能调用 Cursor 自身技能。完整清单见 [`poteto-mode`](https://github.com/duo2530/plugins/wiki/Poteto-mode)，PR 相关见[指南第 6 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/06-verify-and-ship.md)。

pstack 无规划技能，可配合 Plan Mode。跨阶段或依赖 PR 的计划使用 [Multi-phase plan](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-multi-phase-plan)，只写计划、不实现。设计问题先用 Prototype 或 architect 在代码中确定。

原则是单规则技能，模式会读并引用，用户通常按名称引导，例如“apply prove it works，展示真实结果”。也可输入 `/principle-<name>` 按需加载。[指南第 8 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/08-principles.md) 有清单。

## 修正异常执行

| 症状 | 处理 |
|---|---|
| 几轮后模式失效 | Enter 只附一轮，改 Custom Mode 或每任务重新调用。 |
| 新问题被当成旧任务下一步 | 说 new task，或说明本轮不用模式。 |
| 模型配置无效 | 规则只作用新聊天，重新开。 |
| 花费超预期 | 参考设置节成本说明。 |
| 技能没自动加载 | 只有 setup 自动按自然语言加载，其他须直接调用或由模式分流，模式不调用全部技能。 |
| 并行覆盖文件 | 独立工作树，或各自机器的云代理。 |
| 通宵忙却无成果 | loop 需要可通过或失败的检查，不是时长，见[第 7 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/07-overnight.md)。 |
| 以构建通过宣称成功 | 要真实命令、流程、存储值、性能资料，应用 prove-it-works。 |

偏离时用 [提示词指南](https://github.com/duo2530/plugins/wiki/Poteto-help-references-prompting) 的短句纠偏；更多见[第 10 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/10-recipes-and-pitfalls.md)。

## 个性化

`/automate-me` 从个人历史生成模式；`/reflect` 提炼本轮经验，由用户批准修改；`/poteto-mode write a skill for <workflow>` 走编写流程，评测流程盲测改动。失效技能单独 PR 修，不混进功能。详见[第 9 页](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/09-make-it-yours.md)。

## 回复

先答问题，最多一个代码块示例，可从 [recipes.md](https://github.com/duo2530/plugins/wiki/Poteto-help-references-recipes) 适配，再附来源。用户未要求全图时保持短。

<!-- navigation -->

## 配套文档

- [references/prompting.md](https://github.com/duo2530/plugins/wiki/Poteto-help-references-prompting)
- [references/recipes.md](https://github.com/duo2530/plugins/wiki/Poteto-help-references-recipes)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
