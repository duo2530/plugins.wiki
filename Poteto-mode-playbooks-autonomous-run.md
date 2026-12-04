# 自主执行

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/autonomous-run.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/autonomous-run.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责退出条件。先定义完成，再不停推进到它。**

1. 首次迭代前，把退出写成可检查条件，例如测试通过、复现已修、N 个 PR 全合并、像素差零。
2. 用 Cursor 内置 `/loop` 选择唤醒方式。CI、合并、引用推进等事件用监视子代理，长周期心跳备用；无事件则按值得重查的时间设固定心跳。按 Subagents 选推理级别。
3. 每次按证据做最小修改，按条件验证，有进展提交，无用全部撤销。“可能有帮助”的额外保险也撤销。按 **sequence-verifiable-units** 逐单元验证，不留到最后。
4. 支持目标的途中发现由你处理，包括坏技能、相关缺陷、不稳定验证、审阅噪声、工具故障、无人跟进项、可修偏差。通过 poteto-mode 处理，范围外修复独立 PR。不把可逆任务留用户、不用 AskQuestion。仅不可逆动作、实验无法解决的真实产品偏好、真正死路才升级。始终回到主条件。
5. 每迭代用 **show-me-your-work** 记录变化和完成条件是否推进。
6. 条件满足才结束。平台期不是结束，调整方案继续；真正死路则说明，不空转，不降低条件宣称成功。

**回复：** 退出条件、迭代数、交付与撤销内容、最终条件状态。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
