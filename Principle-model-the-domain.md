# 建立领域模型

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-model-the-domain/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-model-the-domain/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-model-the-domain
description: 编写有状态逻辑，或代码大量分支、跨文件重复假定数据结构时使用。
disable-model-invocation: true
```

将领域编码进数据结构，不要散落在条件判断中。正确结构能使非法状态无法表达，并删掉分支。

用状态机替代散落的布尔值或阶段检查，用带类型的模型替代松散参数，用映射、注册表或可辨识联合替代跨文件分支，用 reducer 替代临时拼凑的修改；访问模式需要时，采用索引、队列或规范化集合。

不要强行抽象。结构清楚、局部且不太会扩展时，保留朴素代码。增加间接层却没有减少分支或非法状态的抽象应当受到怀疑。

遗漏本原则的迹象：一个功能让 if/else 链又多一条分支，或增加第二个必须与第一个保持同步的布尔值。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
