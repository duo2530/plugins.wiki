# 功能实现

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/feature.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/poteto-mode/playbooks/feature.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责设计、计划、审阅、验证，实现委派，仍由你主导。**

1. 追踪受影响的子系统。
2. **architect** 并行探索设计。
3. 写四项吞吐量检查点。不适用仍保留 `n/a: <reason>`：分发前的阻塞关卡；独立文件服务层次并行而共享写串行；共享可变状态先拆目标、确属不变量才串行；最小安全拆分，单代理最佳则说明。
4. 用配置 feature 模型，默认 `claude-opus-5-5-xhigh`，委派明确文件、数据结构与成功标准。写逻辑前按 **principle-model-the-domain** 选组织方式：状态机代替散布布尔值，表注册代替分支，类型模型代替重复假设。按 Subagents 选推理速度。错误处理、抽象、测试结构有多种合理设计时，经 **arena** 探索并交叉评审。此步强制，不得以理由跳过，最小改动原则也不覆盖，因为收益是实现与审阅分离。禁止再委派的子代理可直接负责差异并保持审阅分离，不等待嵌套代理说“待命”。注释按 Comments，精准修改；上游派生文件重新对照源。共享基础能力的改善同步所有消费方并分别验证。经常提交。
5. 在匹配界面验证。无法确定或错误界面不算通过，须指出。
6. 变基整理小而有序提交，后续按依赖堆叠。每单元构建、验证、提交后再继续。
7. 设计争议交付前 **interrogate**。
8. Opening a PR。

代码耦合的一个功能或迁移由单负责人掌控，内含检查点，阻塞阶段后才内部分发。父层分发只用于独立产物，如审计、跨系统调查、竞争实验。阶段边界重写检查点，换新负责人而非链式中断恢复。

**回复：** 构建内容、选择理由、检查点、待决策，设计对比用表。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
