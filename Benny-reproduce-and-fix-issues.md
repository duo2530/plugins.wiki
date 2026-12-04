# Benny：复现与修复问题

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/automations/benny/skills/reproduce-and-fix-issues/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: reproduce-and-fix-issues
description: 通过配置的应用控制适配器复现已分流 Slack 缺陷，验证已有修复，仅在前后证据齐全后尝试有界修复并创建草稿 PR。仅由已配置的 Benny 复现自动化调用。
disable-model-invocation: true
```

等待来源线程的可信分流标记，经真实 UI 复现确切症状。已有修复则验证它，只有确认复现后才尝试有界修复。加载外部 Benny 配置，配置、必需动作、控制适配器、完整功能映射任一缺失，停止执行。

## 强制安全规则

- 工作前固定来源频道和根线程坐标。不发来源频道根消息，每次来源回复前预检父消息。
- 只有协调者发 Slack。分析代理只读，只返回发现或媒体说明。
- 修复代理只有在环境可证明排除 Slack 凭据和全部写动作时才能改代码，否则协调者改。每份子任务明确禁止 `SendSlackMessage`、`PostToSlack`、`chat.postMessage` 及所有 Slack 写入。不提供 token、发帖说明、发帖坐标、外部报告权限；需要写权限才能运行的子代理不启动。
- 工具机器人是证据来源，除非人明确委派，不拥有修复。
- 区分正确与错误的确切症状必须经真实 UI 独立出现两次。状态检查只确认，不注入或强制症状。
- 未确认复现不编写修复。已有 PR 或提交改为验证，不在其上另写竞争修复。
- PR 链接用 `github.com`。截图录屏、日志、token 不入版本控制。
- 委派遵循 `principle-guard-the-context-window`；复现、修复、验证遵循逐单元验证、修根因、证明有效。

## 1. 固定坐标

清单或委派前，触发频道须等于配置；`SOURCE_THREAD_TS` 优先 `trigger.thread_ts`，否则 `trigger.ts`，必须非空。保存不可变 `SOURCE_CHANNEL_ID`、`SOURCE_THREAD_TS`，读线程确认根坐标，取得永久链接。不替换成回复、运维或状态消息时间戳。

每次来源发帖前按固定坐标读取，确认父消息存在、未删除、仍在原频道，只用 `channel=SOURCE_CHANNEL_ID`、`thread_ts=SOURCE_THREAD_TS` 发送，回读确认是回复。任一失败不发，不到根部或备用频道重试。

## 2. 等待分流约定

在配置预算内静默等待，只接受作者匹配 `slack.triage_identity_user_id`、位于 SOURCE_THREAD_TS 下、恰含一个配置标记的回复：

```text
[benny:bug]
[benny:bug] tracker=https://tracker.example/issue/123
[benny:performance]
[benny:performance] tracker=https://tracker.example/issue/123
[benny:other]
```

仅 bug、performance 继续，收集可选 tracker URL。other、缺结论、不可信作者、标记冲突、超时，静默停止。此机制替代私有机器人身份和自由文本匹配。

## 3. 所有权与已有修复关卡

开始前重新读线程。人明确认领修复、给具体实施计划、要求其他代理实现或开 PR 时停止。机器人总结证据、查日志工单、诊断解释调查复现、未承诺实施的假设，都不等于拥有修复。按请求动作判断，不因机器人在场就停。

线程、工单、历史、PR 搜索发现可能解决报告的开放 PR 或合并提交时，改走 `references/verify-existing-fix.md`。没有提交或 PR 的声称不算产物。人已认领但无产物时停止，不与其竞赛。

## 4. 可选运维线程

配置 `slack.operations_channel_id` 时，协调者可在那里建一个根状态消息，这是唯一允许的根帖。坐标存为 `OPERATIONS_CHANNEL_ID`、`OPERATIONS_THREAD_TS`，不混淆来源。

状态使用配置的 Unicode 字符串，保持简短：复现中、未能复现、阻塞、已复现、验证已有修复、尝试有界修复、已开草稿 PR、修复未交付。

优先 Cursor Slack 动作。用户为编辑单个状态消息等窄缺口配置时，才用 `BENNY_SLACK_BOT_TOKEN`，不向子代理暴露。未配运维频道就写运行输出，不改发来源根帖。

## 5. 检查控制适配器

读 `references/control-adapter.md` 和 `control.feature_map_path`，调用 `control.skill_name`。先读匹配功能，缺对应章节则阻塞，不猜路径选择器。

必须具备启动正确应用测试环境、导航映射功能状态、点击输入键盘滚动拖动缩放导航等真实交互、只读查状态、截图、启停录屏、清理进程会话配置临时数据七项能力。缺任一则标阻塞并停止。截图、单测、改状态、读源码都不等于 UI 复现。

## 6. 研究报告

读完整线程和工单，收集确切路径、预期实际、分叉状态、频率、版本环境平台、附件错误、候选代码区域。看截图视频，可让只读代理调查历史、测试想法、影响范围、媒体，各窄问题并禁止 Slack 写。在仓库中追踪该动作，用 pstack 的 **why** 查回归和防御代码历史，提出竞争假设及区分证据。

## 7. 复现

经适配器启动。操作前确认应用、工作区、账户、数据集、功能状态，依赖稳定标识，不只看窗口顺序或熟悉标题。

真实 UI 走报告路径。先定义正确和错误终态，到达分叉点观察错误；重置足够状态让第二次独立，再同路径观察同错误；可能时核对真实状态值。预期对话框、加载、准备步骤不是缺陷，要捕获区分正确错误的终态。

预算内无法复现，清楚报告 `Could not reproduce`；环境缺能力则 `Blocked` 并说明。

## 8. 捕获与审阅证据

录完整路径、截错误终态、记确切步骤和状态，存配置临时产物目录。只读媒体审阅者回答“是否可见确切错误状态”。否或不确定，不算确认，补证据或标未复现。详细证据只进配置运维线程，来源更新简短。

## 9. 报告复现

先更新运维状态。未复现或阻塞不发来源线程，运维或运行输出说明。确认后预检，最多一次主动来源回复：已复现、可用时运维证据链接、最多三条发现、工单链接，默认不 @。附件只有 Slack 动作能保持同线程且保留策略允许才发。

等待配置的反对窗口。人指出环境或解释错误时，纠正一次；窗口结束且无有效反对前，不进入修复。

## 10. 已有修复

按 `references/verify-existing-fix.md`。必须真实 UI 各两次，证明基线有症状、补丁无症状。不改已有修复、不加竞争补丁、不另开替代 PR。

## 11. 有界修复资格

全部满足才尝试：普通确认复现；媒体确认错误终态；无已有修复；反对窗口无人认领；运行证据锁定根因；改动在预算与仓库范围；适配器能运行基线及补丁。否则保留复现报告停止，不开 PR。通过后运维标 `Attempting bounded fix`。

## 12. 定位并实施

协调者负责全部 Slack、最终差异审查、提交和 PR。只读代理可查源码历史、建议测试、映射影响、审差异媒体，不编辑、不外写、不报状态、不拥有修复。

只有工具隔离移除全部 Slack 凭据写动作，才委派窄代码修改；提示仍明确禁写，协调者审差异和验证测试。隔离不确定自己改。

运行证据确认机制、排除竞争假设后，再做最小合理根因修复。低成本测试时用 **tdd** 先失败测试；路径贵、模糊、集成过重跳过时说明。无关清理不纳入，超努力或风险预算就停。

## 13. 证明修复

保留原基线。补丁构建按同 UI 路径独立两次，证明错误消失、正确状态出现，录屏截图，并核对基线相同真实状态值。编译、单测、审查、看似合理差异不算修复后证据。

先定向测试，再冒烟影响范围，覆盖邻近状态、输入、权限、平台和失败路径。还有回归就不开 PR。

## 14. 草稿 PR

前后证明齐全才审无关变化与秘密、跑仓库要求检查、按流程组织小而有序提交、开草稿，绝不在本流程合并或部署。按跟踪器支持语法关联工单，公共 URL 通常 `https://github.com/{owner}/{repo}/pull/{number}`。正文含复现、根因、测试、前后证据、影响检查。PR 与 Slack 都经 **unslop**。

创建失败不宣称成功，分支提交写运行输出，运维标 `Fix did not land`。成功标 `Draft pull request opened`，运维线程简短链接回复，不再主动发来源回复或根帖。

## 15. 跟进清理

运维线程只监视一个配置窗口，依据已有证据答直接问题；具体纠正推翻环境时，修一次并重跑一次。避开人类协调闲聊，被要求停止就停。始终调用适配器清理，产物只按配置保留期限保存。

<!-- navigation -->

## 配套文档

- [references/control-adapter.md](https://github.com/duo2530/plugins/wiki/Benny-reproduce-and-fix-issues-references-control-adapter)
- [references/feature-map.example.md](https://github.com/duo2530/plugins/wiki/Benny-reproduce-and-fix-issues-references-feature-map.example)
- [references/verify-existing-fix.md](https://github.com/duo2530/plugins/wiki/Benny-reproduce-and-fix-issues-references-verify-existing-fix)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
