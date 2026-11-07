# 迁移调用方后删除旧 API

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: principle-migrate-callers-then-delete-legacy-apis
description: 引入新内部 API、旧调用方仍存在时使用。同一轮迁移调用方并删除旧 API，不保留兼容层。
disable-model-invocation: true
```

- 更新测试以断言新约定，删除只保护重构前实现细节的测试。

**适用条件：**

- 没有外部用户依赖向后兼容。
- 项目能承受协调完成的破坏性变更。
- 新 API 属于简化或重构计划。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
