# Show me your work：记录决策过程

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/show-me-your-work/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/show-me-your-work/SKILL.md) · 源码版本 `6b0300214a09` · [Issue #7](https://github.com/duo2530/plugins/issues/7)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: show-me-your-work
description: "为长时间或无人值守的工作保留可审阅的决策记录：每项决策在 TSV 中占一行，记录做了什么、原因、证据和结果。默认只留本地；审阅者需要依靠记录信任结果时再提交。用于 /show-me-your-work、自主或多阶段执行，以及用户离开后回来审阅的工作。"
disable-model-invocation: true
```

只保留一份权威日志。

## 格式

单个 TSV 文件，每项决策一行。单元格保持单行。证据是引用位置，不是长篇说明。

复制 `references/decision-log-template.tsv` 的表头以创建新日志。列如下：

- **ts。** ISO8601 时间戳。
- **phase。** 阶段或工作线。
- **decision。** 选择或执行的内容，一行。
- **why。** 用平实语言说明原因。由某项原则驱动时，直说原因，不用术语标签代替。
- **evidence。** 能证明决策的链接或路径，例如提交 SHA、PR 编号、`file:line`，或产物、跟踪记录、截图路径。不得写成段落。
- **result。** 结果或条件状态，例如 `tests green`、`reverted`、`pixel-diff 0`、`INCONCLUSIVE`、`open`。

下面的示例使用日常语言，让审阅者一眼读懂：

```tsv
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	frame	先统计工作量，约 100 个组件、75 小时	长时间执行前先了解规模	commit 3a9f1c2	发现开始前需处理的 5 件事
2026-05-24T09:40:00Z	harness	修改前对旧版本截图	比较新旧版本，发现视觉变化	scripts/snapshot.sh, baseline/	保存了 120 张基准截图
2026-05-24T11:15:00Z	widget	迁移组件样式，保持外观不变	控制改动范围，保持结果一致	commit 7c21e0a, pixel-diff 0	外观一致，测试通过
2026-05-24T12:30:00Z	widget	丢弃助手的工作，因为截图为空白	检查实际文件，不轻信摘要	worktree reset	已回退，并收紧下一次的指令
```

## 写入一行

像向同事讲述工作那样写。用日常语言和具体动作，不用 AI 套话或抽象术语。**unslop** 也适用于日志文本。

使用辅助脚本 `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`。它填写 `ts`，首次使用时写入表头，移除多余制表符和换行，并给以 `=`、`+`、`-` 或 `@` 开头的单元格加上单引号前缀。也可以用 `printf` 追加行，但生成内容或用户文本中出现这些字节时同样需要处理。

记录决策点和检查点，而非每个动作。例如选择分支方案、完成单元及验证结果、转向或回退及其触发因素、发现阻塞、修复检查关卡。循环执行时每次迭代一行。跳过琐碎或显而易见的动作。

一次执行指一个代理会话，包含后续轮次和该会话的摘要。接续任务、更换代理或新聊天都算新执行。已有日志上追加时，本次执行的首行使用 `start` 阶段；另一次执行写入 `start` 后，本次执行重新写入的首行也使用 `start`。因此，后续轮次返回日志前，先读末尾几行，确认是否有其他执行写入。`start` 行写明此前不属于本次执行的行的 `ts` 范围，证据列标识本次执行，例如代理 ID。`start` 不得用于其他用途。

## 存放位置

默认日志是工作产物，不提交。放在工作目录的 `decisions.tsv`；多个任务并行时，放在 `.audit/<task-slug>.tsv`，并排除在 Git 之外。

只有工作规模大到审阅者需要过程记录才能信任结果时，才提交日志。

## 规则

- 只追加。错误决策用新行更正并取代，不编辑或删除历史。
- 优先使用已提交脚本生成的证据，而非手工临时操作。参见 **encode-lessons-in-structure** 原则技能。

## 对照会话记录审计日志

执行结束、交付前，检查日志是否属实。读取当前工作区 `agent-transcripts/` 下的本次会话记录，具体路径由系统提示指定。不要跨 `~/.cursor/projects/*/` 搜索，那会读取无关私密聊天。逐行对照实际发生的事情。本次执行的每段记录始于自己的 `start` 行，或在自己创建日志时始于首行，止于其他执行的下一条 `start`：

- 检查每行是否对应真实决策或动作。
- 检查证据是否可访问，且能证明该行主张。
- 对工作有影响但未记录的方案选择、转向或放弃做法属于遗漏，应补记。

更正日志，不要改写故事。审计也不能修改或删除已有行，即使它是编造的。某行没有对应真实决策或动作，或主张、证据有误时，追加一行，用实际发生的事情和可访问的证据更正。审计不检查本次执行范围之外的行；但若本次工作发现其他行有误，同样追加更正。

## 跨模型审阅过程记录

交付前，启动与执行工作所用模型不同系列的子代理。自查不能替代。子代理阅读审计记录和本次会话，指出用户应关注的内容。目的不是重做任务，而是寻找不理想或有风险的地方。按 **poteto-mode** 的 Subagents 部分选择推理级别和快速或标准速度。

- 证据薄弱或缺失的决策。
- 跳过的验证，或声称验证但会话中没有证明。
- 回看时显得有风险的选择，例如过早决策、范围膨胀或掩盖症状。
- 用户粗读时容易漏掉的缺口。

只要本次执行生成了过程记录，每次回复都以 `Attention` 小节结束。先独占一行写审阅者模型（`reviewed by <model>`），再列出各项提醒，指向具体行或时刻。可以写“无提醒”，但不能只报模型名称。

## 审阅记录

从上到下阅读，打开证据并抽查。GitHub 把已提交 TSV 渲染成表格。终端中使用 `column -s$'\t' -t decisions.tsv` 查看。

## 与其他技能组合

其他技能把审计记录交由本技能处理，不另造格式。按名称引用本技能，让它负责格式，不重复列定义。

<!-- navigation -->

## 配套文件

- [decision-log-template.tsv](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/show-me-your-work/references/decision-log-template.tsv)
- [log.sh](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/show-me-your-work/scripts/log.sh)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
