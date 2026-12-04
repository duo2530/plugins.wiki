# 分析已捕获的跟踪资料

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/trace-forensics.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/trace-forensics.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**根据产物负责诊断。** 不同于实时插桩，此处已有固定数据，不重跑。cpuprofile、`.json.gz` 用 DevTools 或解析器，spindump 用文本，堆快照用对应工具。

1. 识别格式正确加载，大产物交子代理、主线程留发现，推理级别按 Subagents。
2. 先转为可查询结构，例如 SQLite 每样本、帧、节点一行，再阅读。
3. 查耗时最多的帧并沿调用树到热点；泄漏沿保留链到 GC 根；spindump 查占 CPU 或阻塞线程与等待原因。
4. 用产物自身符号映射文件、符号、行。无源码映射还不算诊断，解析符号，或说明产物不含。
5. 有前后配对则比较确认，否则标为资料最支持的假设，不称确认根因。
6. 返回有引用诊断，未要求不修，已知原因后转 Bug fix、Perf issue。检查点 `throughput checkpoint: n/a, read-only forensics`。

**回复：** 产物格式、提炼发现、源码、路径、是否配对确认。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
