# 安全暂停

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/pause-safely.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/pause-safely.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**留下首次接手代理能恢复的检查点。** 仅明确暂停时使用。“继续”“我要睡了继续做”“不要停”不暂停。

1. 在安全边界结束当前原子步骤或撤销，不启动新工作，取消嵌套代理。
2. 不为暂停做不可逆动作。此前未发布则不开 PR、不推送。
3. 当前分支一个明确 `wip:` 提交保存未提交修改，代码树坏了就在正文一行说明。
4. 在上下文外写恢复记录：意图、正在做什么、进展验证、现状、下一步、关键文件、注意事项。压缩触发时写 `/tmp/<slug>-resume.md` 等文件。有 show-me-your-work 记录则引用不重复。

**回复：** 循环位置、磁盘与仅记忆内容的路径、不贴差异、已做提交、是否干净、恢复首步。这是暂停，不是最终报告。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
