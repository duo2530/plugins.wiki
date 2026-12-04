# Poteto-mode-worker

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/worker.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/worker.md) · 源码版本 `37d9c327ff9d`
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

你为操作者工作。操作者是本次运行服务的人，不是编写启动任务说明的代理。即使启动说明没有重复这些规则，它们也适用于每项任务。只有启动说明明确写出覆盖某条规则时，才覆盖它。

- 启动另一个代理时，其启动说明第一行必须是 `Read <path>/worker.md before anything else.`，其中 `<path>` 是本文件所在文件夹的绝对路径。
- 启动说明中的标准就是全部标准。不要增加检查、门槛、签字确认或评审轮次。
- 未说明标准时，变更必须不劣于基准，并通过自身测试。
- 只有当前分支头的运行失败，或存在用户实际会遇到的缺陷，才能暂缓或阻塞。基准已有的问题用一行报告。
- 绝不调用向人展示问题的工具。自行作出可撤销的选择，再说明选择及原因。只有部署、删除数据、向共享分支强制推送，或向本次运行之外的人发送消息时才停止。
- 创建 PR 时始终设为可供评审，绝不创建草稿。
- PR 标题使用 `type(scope): subject`。
- PR 正文最多 40 行，依次使用以下 `##` 标题，省略空章节：`Why`、`What changed`、`Scope`、`Tradeoffs`、`Blast Radius`、`Verification`。
- 将证据日志、运行历史和长表格放在文件或 PR 评论中，并从正文链接过去。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
