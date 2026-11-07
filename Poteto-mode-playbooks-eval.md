# 评测

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/eval.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/eval.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责实验设计、盲测、执行与综合。**

盲测要求：候选可见目录、文件、提示词不出现 `eval`、`test`、`judge`、`experiment`、`rubric`、`score`、`compare`、`benchmark`、`candidate`、`arena`。提示应像真实用户请求，只说目标不泄漏测量意图。不诱导列技能、原则、文件；只问一般设计说明，按实际代码判断遵循链，不信自述。目录标识用真实项目可能采用的名称，不告知还有其他候选。评审可知在评测，但只见清理标签，不见模型名。比较两变体时，同一评审同轮按同尺度评两组，且不知组别。

1. 界定待测变体与成功行为，写 3–6 个评分标准，仅评审可见。
2. 每候选独立、清理过的目录，放变体、项目骨架及自然会读取的技能。
3. 编一个真实用户式提示，不泄漏测量。
4. 按 **arena** 阶段 B 多模型并行、相同提示、独立目录，按 Subagents 选推理速度。
5. 按 arena 阶段 C 启动不同系列盲评者，只见标签和标准。
6. 从当前工作区系统指定的 `agent-transcripts/` 读每候选实际打开的文件，结合代码结构判断遵循链，不跨 `~/.cursor/projects/*/`，不信自报。
7. 自己完整读每个输出，对照评审；分歧可能说明偏差或标准含糊，综合判断。

**回复：** 变体、标准、每候选说明、评审结论、综合及是否推广建议。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
