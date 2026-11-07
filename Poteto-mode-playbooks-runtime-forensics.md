# 运行时取证

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/runtime-forensics.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/runtime-forensics.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**在真实进程插桩，负责诊断，不凭源码猜。交付有引用诊断，不修复。**

1. 通过控制技能捕获真实信号：空转 CPU 分析、泄漏堆快照、视觉异常 CDP 跟踪。
2. 大产物交子代理解析，按 Subagents 选推理速度，主线程只留关键证据：热点函数、泄漏对象到 GC 根的保留链、无输入仍触发循环。
3. 相信前先证明机制。运行进程用 CDP eval 插桩，或不重载地临时修改，低成本确认。
4. 对应源码文件、符号、分配或调度行。
5. 检查点 `throughput checkpoint: n/a, read-only forensics`。

**回复：** 信号、提炼发现、机制证明、源码、产物路径。未要求不修，已知原因后转 Bug fix 或 Perf。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
