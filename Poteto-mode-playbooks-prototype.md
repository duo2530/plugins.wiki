# 原型

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/prototype.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/prototype.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责设计决定。原型是可丢弃的实验工具，正式实现走 Feature。**

本流程反转最小改动与验证标准：速度胜打磨，不要求生产代码质量、不做规划。严谨体现在低成本选对设计，可提出用户未要求的变体，丢弃重试。

1. 明确原型要决定的布局、交互、密度或事实性的行为、时序、方法。没有待决定问题就转 Feature。
2. 设计空间开放时搜索先例，整理主题、配色、布局参考，让用户选方向再构建；已定则跳过。
3. 独立临时目录，不混生产源码。视觉用原生 HTML/CSS/JS 或最轻可渲染栈、CDN、热重载；行为时序用最小脚本。无生产框架、测试、抽象。
4. 多方案放同一切换器，按钮或快捷键切换，各标名称，低成本充分探索设计空间。
5. 匹配界面验证。视觉逐项截图操作；行为时序直接记录时间、输出、渲染。此处观察就是测试，不写断言。
6. 展示方案、取舍、推荐。交付决定与丢弃式产物，不是可上线代码；选中方向交 Feature，或 architect 定结构，再正式实现。

**回复：** 变体、截图或实际输出时序证据、取舍、推荐、临时路径，明确原型可丢弃。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
