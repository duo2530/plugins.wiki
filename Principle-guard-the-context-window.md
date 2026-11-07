# 保护上下文窗口

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-guard-the-context-window/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-guard-the-context-window/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-guard-the-context-window
description: 上下文变满、大输出、长文件、重复读取或规划并行分发时使用。批量材料交给子代理，主线程只留摘要。
disable-model-invocation: true
```

**原因。** 上下文溢出会降低推理质量、造成压缩失真，并让进度停止。

**做法：**

- **控制阶段大小和范围。** 限制每阶段文件数，设置轮次预算，并计入机制本身的开销。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
