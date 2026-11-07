# Figure it out：设计适合任务的流程

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/figure-it-out/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/figure-it-out/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: figure-it-out
description: 无较窄流程适用时，为大型迁移、多部分变更或用户暂离后审阅的工作设计可审计流程。按任务调整严谨程度，循环验证假设并记录决策。用于 /figure-it-out 或 ‘figure it out’。
disable-model-invocation: true
```

任务不匹配现成流程，就设计一个。编码前先交付工作流本身：一组与任务匹配的阶段，采用科学方法，留下用户返回后可审计的决策记录。

## 开始

待办首项是读取 **poteto-mode** 的 Principles，再加入下列阶段。

## 阶段 A：界定

先调查，再承诺长时间执行。开始前必须能说明：

- 按 **prove-it-works**，把完成定义成可证伪的判定条件。
- 量化范围，包括大致单元数、工作量和已发现阻塞。
- 选择偏高的严谨程度。不可逆或影响广的决策要求更高，可逆低风险步骤较低。严谨体现在检查关卡和产物，不是“再努力些”。

长时间执行前展示界定和取舍。按 **never-block-on-the-human**，可逆工作继续推进，但数小时任务值得设一次检查点。

## 阶段 B：设计流程

拆成原子、可独立交付单元，先处理风险最高的未知项。按 **foundational-thinking**，基础与验证先于功能。

- 工作前先建验证工具，从修改前状态捕获基线，比较原值与新值。
- 难以回头的设计决策运行 **architect**，它会调用 **arena**。结构已明确的机械工作跳过；对已定设计重复竞赛属于过度工程，参见 **laziness-protocol**。
- 决定并行范围，只在相互独立的边界处分发，每方独立工作树或分支，参见 **separate-before-serializing-shared-state**。不要过度分发，按 **poteto-mode** 选择推理级别和速度。
- 写下阶段列表，供用户审阅。

随后实际执行，把具体步骤插到阶段 C 和 D 之间。每步遵守 C 的循环，并在完成时按 D 追加记录，不把全部日志留到最后。

## 阶段 C：循环执行

每单元都是实验：声明假设、最小修改、在真实产物上按完成条件测量；有进展保留，无进展回退。按 **sequence-verifiable-units**，每单元检查后再继续，不批到末尾。

- 检查实际产物，不信自述。过于轻易通过时，先怀疑观察方法。
- 委派工作配审阅者。执行代理钻检查漏洞时，重置成果并加强约定；检查本身错时，单独修检查，不绕过。
- 结论为 VERIFIED、NOT VERIFIED、INCONCLUSIVE。无法确定不算通过，不隐藏负面结果。

## 阶段 D：保留审计记录

使用 **show-me-your-work**。此类任务通常规模足以值得提交记录，便于 PR 审阅。过程记录与差异一起，让用户返回后能信任成果。

## 阶段 E：验证交付

在真实产品上检查阶段 A 的整体完成条件，不只检查工具。反复纠正的问题按 **encode-lessons-in-structure** 固化为关卡、lint、检查或脚本。

**回复：** 自行设计的流程、严谨程度及理由、决策记录路径、已验证事项和未结事项。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
