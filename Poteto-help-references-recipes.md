# 可复用提示词

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-help/references/recipes.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-help/references/recipes.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

替换真实路径、技能、完成检查，日常措辞即可。

## 理解

- `/poteto-mode 阅读 <thread>，用自己的话和日常语言复述本质问题。`
- `/in-your-own-words <long or messy ask>`
- `/sharpen <the prompt you're about to send>`
- `/reframe <用自己的话描述你正在构建什么>`
- `/poteto-mode 调查 <symptom> 原因，给已知事实、所用数据、最佳假设，先不改代码。`
- `用 /how 理解 <subsystem>，再 /why 查为何近期损坏。`
- `/recall 上周 <topic> 的工作，再读 <issue>。`
- `/teach 为什么这样实现而非 <other way>，做了什么取舍？`
- `/poteto-mode 接管本分支，读决策记录，确认已做并继续，不重做。`

## 构建

- 缺陷：`/poteto-mode <symptom>，先复现再修复验证。`
- 应用缺陷：`/poteto-mode 用 /verify-<app> 复现，main 也出现就修，给视频证明。`
- 低成本测试：`/poteto-mode 先复现 <bug>，有便宜测试路径就 /tdd，再修复重跑。`
- 功能：`/poteto-mode 添加 <behavior>，<current output> 逐字节不变，两者都验证。`
- 重构：`/poteto-mode 把 <code> 移到一模块，零行为变化，先记录输出再证明一致。`
- 性能：`/poteto-mode <operation> 在 <fixture> 上耗 <time>，追踪并修实测原因，给前后对比。`

## 设计与计划

- `/poteto-mode 为 <feature> 做几个原型，截图视频供比较。`
- `/poteto-mode 需要 <feature>，先 /architect，用原型解开放问题，继续前让我审阅。`
- `/poteto-mode 先写 <new package> 使用教程，再 /teach 为什么优于当前方案。`
- `请 /arena 为讨论和方案给第二意见。`
- `/poteto-mode 将设计转为小而可验证 PR 的计划，每项独立验证。`
- `/poteto-mode 计划 <library> 到 <target> 迁移，小而可验 PR，完全匹配原版，包括缺陷。`

## 审阅交付

- `/interrogate 审整个分支，保持审慎，先不改，无真实缺陷回归不挑小毛病。` 也读 Dropped。
- `/no-prose <目录或仓库>` 审查面向代理的 Markdown，将可执行规则转为代码和 lint，通过盲法消融删减其余内容。
- `/create-formal-verification-skill 证明 <module> 中 <property>，即使 <steps> 交错重试。` 之后相关合并重构运行 `/maintain-formal-verification-skill`。
- `/swarm 按检查脚本检查 <dir> 每包，每包一代理，一份报告。`
- `/poteto-mode 开 PR，小而有序提交，正文附证据。`
- `/poteto-mode 跟进本 PR 到检查通过。` 只问状态则 `/poteto-mode 检查 PR <number>，还有什么未结？`
- `/poteto-mode 合并这组依赖 PR。`

## 离开与回来

- `/poteto-mode 我要睡了，在 <base> 新工作树完成 <goal>，完成即 <checks>，留决策日志，提交前不用问，/loop 到完成，数小时真卡住则停并说明。`
- `/show-me-your-work 回顾昨晚做了什么。` 先读 Attention。
- `/ketchup` 回顾本聊天自上次消息后的变化与全部待决定。
- `/poteto-mode 对队列全自动执行，各项独立。`
- `/poteto-mode 自动构建这些变化，但不合并，由我来合。`
- `/reflect 沉淀经验，下次别重复。` 只批准会改变未来决策的修改。
- `/bro` 平实重述上条回复。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-help)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
