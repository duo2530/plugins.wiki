# pstack 使用指南

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/README.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/README.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

使用 pstack 时，最好不要事无巨细地指挥代理。描述你想要什么，以及如何判断完成。`/poteto-mode` 会选择操作流程，按步骤需要调用其他技能，并展示证据。本指南通过贴近真实工作的提示词，教你养成这种用法。

你将学到：

1. [安装与模型配置](https://github.com/duo2530/plugins/wiki/Guide-setup)：安装插件，选择模型。
2. [用 Poteto 模式组织任务](https://github.com/duo2530/plugins/wiki/Guide-poteto-mode)：提供目标，观察它如何选择流程。
3. [修改前理解代码](https://github.com/duo2530/plugins/wiki/Guide-understand)：先做只读调查，再用 `/how`、`/why`、`/teach`、`/recall` 建立上下文，然后才编辑。
4. [编码前设计方案](https://github.com/duo2530/plugins/wiki/Guide-design)：在代码定型前，使用 `/architect`、`/arena`、`/swarm`、`/interrogate`、原型和计划。
5. [实现与清理改动](https://github.com/duo2530/plugins/wiki/Guide-build-and-clean)：实现类流程，以及 `/tdd`、`/unslop`、`/no-comments`。
6. [验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship)：在真实应用上证明行为，形式化验证测试难以覆盖的性质，用 `/benchmark-checklist` 核实数字，再创建聚焦的 PR 并推进到合并。
7. [通宵自主执行与并行项目](https://github.com/duo2530/plugins/wiki/Guide-overnight)：先建立信任，再启用循环；约定通宵任务，保留可审计的决策记录，并用 Project 和自动化扩展到多个代理。
8. [用工程原则引导代理](https://github.com/duo2530/plugins/wiki/Guide-principles)：在任务中途调整代理方向的 24 个原则名称。
9. [个性化模式与技能维护](https://github.com/duo2530/plugins/wiki/Guide-make-it-yours)：创建个人模式，用 `/correct` 消除重复错误，以及如何评测技能修改。
10. [常用提示词与常见误区](https://github.com/duo2530/plugins/wiki/Guide-recipes-and-pitfalls)：可直接改用的提示词和应避免的错误。

首次阅读按顺序进行。之后每章都可以独立查阅。

遇到困难或不知道选哪个技能时，输入 [`/poteto-help`](https://github.com/duo2530/plugins/wiki/Poteto-help)，附上问题：

```text
/poteto-help 我应该用哪个技能评审这个分支？
```

它会回答问题，给出可发送的提示词，并链接到答案所依据的技能或指南章节。它不会直接开始工作，因为运行 pstack 确实消耗 token。准备好后，再由你发送提示词。只有明确输入该命令时才会运行。

## 如果只记住一件事

用自己的话给代理一个目标，以及检查目标是否达成的方法：

```text
/poteto-mode 导出过程中如果发生重试，就会写入重复行。先复现，再修复并验证。
```

无需指定流程或罗列技能。“先复现”和可检查的结果，已经足够 `/poteto-mode` 判断方向。它会选择缺陷修复流程，将步骤复制进待办列表，并在各步骤调用合适技能。

下一章：[安装与模型配置](https://github.com/duo2530/plugins/wiki/Guide-setup)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
