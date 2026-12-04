# 让操作幂等

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-make-operations-idempotent/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-make-operations-idempotent/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-make-operations-idempotent
description: 设计会经历崩溃、重启、重试的命令、生命周期步骤或处理循环时使用。无论上次停在哪里，都收敛到同一终态。
disable-model-invocation: true
```

让每项状态变更操作无论运行多少次、上一次在哪停止，都收敛到正确状态。

根据现有状态决定每一步，而非根据上次运行原本想做什么。读取当前状态，与目标比较，只应用差异。

每次运行遗留的东西，如锁、临时文件、写到一半的记录或已领取的任务，都必须让下次运行能根据证据识别其是否过期。不管上次停在哪，这些证据都应成立。先写到临时路径，再重命名到目标位置。

检查方式：运行两次会怎样？上次若在任何可能的位置崩溃，会怎样？如果答案取决于遗留内容，就添加状态协调步骤。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
