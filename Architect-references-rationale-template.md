# 设计理由模板

> **历史译文：** 此源文件已在本次同步版本中删除。本页保留原版本与译文供追溯，不属于当前流程。请阅读当前 [Architect](https://github.com/duo2530/plugins/wiki/Architect)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/architect/references/rationale-template.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/architect/references/rationale-template.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

与类型草图一同交付，一页，标题用句首大写，不用套话，把斜体说明替换成实际内容。

## 问题

*一段说明目标，以及现有系统或约束为何让结构选择不明显。[阶段 A](https://github.com/duo2530/plugins/wiki/Architect) 发现的互操作类型、不能破坏的调用方、跨边界不变量等约束在此说明，让读者看到同样前提。*

## 用法，调用方视角

*先于类型草图写。展示消费方 README 或快速入门，以及两三个真实调用位置：导入什么、调用什么、返回什么。下方结构由此推导，两者必须一致；不一致时改草图适应使用，而非反过来。调用体验就是规约，类型为它服务。*

## 结构

*推荐架构，先数据结构，再签名间数据流。指出关键决定、类型编码的不变量、验证位置、有意不做内容。明确评价接口深度：隐藏什么、调用方仍需知道什么、为何没有超出必要大小。决策引用原则，例如 `per boundary-discipline`，不复述原则。*

## 综合决策

*由 [arena](https://github.com/duo2530/plugins/wiki/Arena) 填，记录选哪个候选作基础、理由、其他方案吸收哪些、拒绝哪些及原因。*

## 接受的取舍

*每项一条：“接受 X，换取 Y”。包括未来读者可能误以为疏漏的地方，以及看似过早优化或过早简化的选择。*

## 考虑过的替代方案

*必需。至少一个具体不同结构，附落选原因。按接口深度而非仅实现简单程度判断，指出暴露与隐藏的复杂性。确有竞争时列两三个；约束已决定答案时一个即可，说“这是唯一可行结构，因为……”。不列同结构的小变体。这里讲所选设计内部考虑的替代，不是其他候选代理。*

## 开放问题与风险

*用户需参与的问题，以及实现前值得提示的风险，写成问题而非断言，让用户回答能直接解决。*

## 下一实现步骤

*一句话说明综合后，或选择检查点并获准后，首先实现什么。原文此处称 Phase D sign-off，按实际检查点理解。*

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Architect)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
