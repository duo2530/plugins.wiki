# 视觉一致性

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/visual-parity.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/visual-parity.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**像素精确一致，基线就是规约，不得修改。用图片差异，不凭目测。**

1. 迁移前建视觉回归工具，捕获当前组件各状态；匹配两实现时也捕获目标。无基线不得声称一致，这是阻塞前提。
2. 明确不修改工具、不篡改基线、不为通过差异重组组件。基线疑似错则停并问，不自行改。
3. 一次迁一个组件，各工作树每组件一负责人，共享基础先迁作为阻塞阶段。
4. 匹配控制界面逐组件做图片差异，非零失败，查像素差，每组件 `/loop` 到零。
5. 每组件或安全批次 Opening a PR。

**回复：** 组件、各差异结果、基线工具位置、剩余。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
