# 让操作幂等

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-make-operations-idempotent/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-make-operations-idempotent/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-make-operations-idempotent
description: 设计会经历崩溃、重启、重试的命令、生命周期步骤或处理循环时使用。无论上次停在哪里，都收敛到同一终态。
disable-model-invocation: true
```

无论执行多少次、上次停在哪里，操作都应收敛到正确状态。每个修改状态的操作都要回答：“连续运行两次会怎样？上次中途崩溃会怎样？”

**原因。** 崩溃、重启和重试很常见。若残留状态会改变下一次结果，每次重启就成了调试。

**思路。** 步骤依据当前真实状态，而非上次执行的意图。读取现状，对比目标，只应用差异。重复执行发现已无差异，就不再做事。

执行留下的锁、临时文件、半写记录或已认领任务，必须能被下次识别为过期。判断依据应在上次可能停止的每个位置都成立，而非只在常见情况成立。无法判断的标记会让崩溃变成人工清理。例如先写临时路径再重命名，或按内容而非创建顺序比较产物。

**检查：**

1. 连续运行两次会怎样？
2. 上次在每个可能位置崩溃会怎样？
3. 重新执行是否收敛到同一终态？

若回答取决于遗留状态，就需要状态协调步骤。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
