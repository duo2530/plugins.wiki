# 缺陷修复

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/bug-fix.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/bug-fix.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责计划、审阅、验证，调查和实现可委派，仍由你主导。** 推理级别按 Subagents。

遵循科学方法，每行交付代码对应运行证据。“可能有效”的额外保险只是假设，不交付；假设被否定就撤销相关修改。只交付证据支持的最小变化。

1. 经匹配控制技能自行复现，即使调试协议说让用户复现也一样。只有控制界面确实无法触达，并已尽力操作到极限，给具体原因后才请用户。直接不复现则构造触发、收紧条件、插桩直到出现。
2. 二分原因。追踪受影响子系统、用 **why** 查回归历史，提出假设，每次选择排除最多可能性的分割，取得运行证据并淘汰。状态不明就加日志实际读，不猜。顽固调查用 `/loop`。进入第 3 步的 `architect` 或 `interrogate` 分发前，先运行确认剩余机制。
3. 规划修复，跨函数边界先 **architect**。用已配置 bug-fix 模型，默认 `claude-opus-5-5-xhigh-fast`，给明确范围委派。
4. 同一界面重跑原复现。无法确定、界面不匹配都不算通过，须指出。单测证明分支，不证明原缺陷消失。
5. Git 历史先失败复现，再修复。低成本本地测试用 **tdd**，昂贵、集成重、路径不明则跳过。体现逐单元验证，失败测试在下、修复在上。
6. Opening a PR。

**回复：** 故障、根因、修复、验证，原样附先失败后通过的输出。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
