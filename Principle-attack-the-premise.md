# 质疑共同前提

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-attack-the-premise/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-attack-the-premise/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-attack-the-premise
description: 两个以上基于同一前提的修复在同一检查中失败时使用。先写出前提并直接验证，再尝试依赖它的新修复。
disable-model-invocation: true
```

两个或更多共享同一前提的修复都未通过同一检查时，应当怀疑前提。

- 写下前提：每次失败修复都假设成立的那一句话。
- 下次修复前先验证。找出一种观察：前提为假时，其结果应当不同，然后执行观察。不只看失败程度，还要看失败如何分布。
- 如果证据反驳前提，寻找失败共同拥有、却未被该前提预测的特点。如果某个部分总处于失败的一边，就改变使它落在那里的机制，不要增加事后清理机制。

前提尚未写下并验证前，不得开始下一次修复。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
