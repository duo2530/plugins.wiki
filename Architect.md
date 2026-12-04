# Architect：先设计结构

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/architect/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/architect/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: architect
description: "先勾勒类型、函数签名和模块结构，再持续参与实现。适用于 /architect、“为此设计架构”、“设计这个”，或直接编码会锁定错误结构的非简单工作。"
disable-model-invocation: true
```

写代码前，追踪变更涉及的每个系统，再勾勒两种不同的结构，包括类型、函数签名和模块边界。选择这样的方案：每份状态只有一个所有者，每项任务只有一种完成方式，调用方需要了解的信息最少。如果变通做法反复出现，就重新设计。

对于大型或有争议的设计，运行 **arena** 技能，不要只靠自己勾勒方案。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
