# 边界纪律

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-boundary-discipline/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/principle-boundary-discipline/SKILL.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-boundary-discipline
description: 连接验证、错误处理或框架适配器时使用。把保护检查集中在 CLI、配置、网络、外部 API 等系统边界，内部信任类型，业务逻辑保持纯函数。
disable-model-invocation: true
```

在数据跨越系统边界时执行验证、收窄类型和错误处理，例如 CLI 参数、配置文件、外部 API 和网络。内部信任类型，不重复验证，不增加多余的 nil 检查。在边界将原始数据解析为领域类型，不让传输层和框架类型进入公开接口。业务逻辑放在无框架依赖的纯函数中，调用它们的外层保持轻薄。

问两个问题：这些数据此刻是否正在跨越边界？如果没有，验证就是多余的。这里是否可以提取成外层直接调用的纯函数？如果可以，就提取。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
