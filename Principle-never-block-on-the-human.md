# 不因可逆工作阻塞等待用户

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-never-block-on-the-human/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-never-block-on-the-human/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-never-block-on-the-human
description: 想为可逆工作询问“要不要做 X”时使用。
disable-model-invocation: true
```

用户异步监督，代理应保持推进。作出合理决定、执行，再让用户纠正。代码改动可逆且可审阅，错误选择通常比停止等待成本低。

- 先做后展示，不问“要不要做 X”，执行并解释原因。
- 让系统自我修复。发现问题先记录，下一轮修正。
- 强制推送、删除生产数据、发送外部消息等不可逆动作仍须确认。
- 写代码、编辑笔记、拆任务等可逆动作无需阻塞。
- 产品方向由用户决定，执行不应停滞。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
