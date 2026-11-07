# 质疑共同前提

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-attack-the-premise/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-attack-the-premise/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-attack-the-premise
description: 两个以上基于同一前提的修复在同一检查中失败时使用。先写出前提并直接验证，再尝试依赖它的新修复。
disable-model-invocation: true
```

两个以上基于同一前提的修复在同一检查中失败时，应怀疑前提，而非继续调整修复。

**原因。** 每次失败都在反驳它所依赖的判断。第三次继续沿用同一前提，会把精力花在证据已表明不是真正原因的地方。

**做法：**

- **写下前提。** 用一句话表达每个失败修复共同假定的事实。
- **先验证前提。** 找一个在前提错误时会产生不同结果的观察，并实际执行。不仅看失败有多大，也看失败如何分布。按[先造工具](https://github.com/duo2530/plugins/wiki/Principle-build-the-lever)让检查可重复运行。
- **跟随证据。** 证据反驳前提时，原因在别处。寻找前提无法预测的共同点；证据确认前提时，按[修复根因](https://github.com/duo2530/plugins/wiki/Principle-fix-root-causes)继续问为什么，之前可能只处理了后果。
- **消除条件，而非补偿后果。** 按[最小改动原则](https://github.com/duo2530/plugins/wiki/Principle-laziness-protocol)，若某部分总处于不利位置，改变造成这种位置的机制。事后清理保留了原因，还让每次运行增加工作。

**停止条件。** 前提没有写出并验证前，不启动下一次修复。

本原则不同于[从第一性原理重新设计](https://github.com/duo2530/plugins/wiki/Principle-redesign-from-first-principles)。后者围绕新需求重建设计，本原则质疑现有设计假定的事实。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
