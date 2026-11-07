# 接续会话

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/session-pickup.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/session-pickup.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**负责恢复点，读此前记录，不重做。**

1. 定位本工作区系统指定 agent-transcripts、云代理 URL 或推送分支，不跨 `~/.cursor/projects/*/`。先元数据概览、末尾消息，再倒查决策。长记录交代理解析，主线程留时间线，按 Subagents 选推理速度。
2. 重建分支工作树、已交付（git log、相对 base 的 git diff）、待办、决策。此前记录是权威输入，不重新推导。
3. 对比已做与待做、计划与交付，明确恢复点，不重复原复现或已完成工作。从零重验意味着错误地不信权威记录。
4. 剩余任务分流，决定继续、交付已完成建议、确认或推翻旧结论、复盘失败。本流程到此结束，后续由匹配流程负责。
5. 按 prove-it-works，在真实产物上对照原目标核实继承主张，自述通过不是证明。

**回复：** 前代理停处、继承与重做内容，理想无重做、恢复点和结果。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
