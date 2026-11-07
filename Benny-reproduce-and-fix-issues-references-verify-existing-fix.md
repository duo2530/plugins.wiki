# 验证已有修复

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/automations/benny/skills/reproduce-and-fix-issues/references/verify-existing-fix.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny/skills/reproduce-and-fix-issues/references/verify-existing-fix.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

开放 PR 或合并提交可能修复报告时使用。已有产物拥有修复，只验证，不编辑、不写竞争补丁、不开另一 PR。

## 确认产物

须有针对症状的开放 PR、已合并 PR，或代码意图相符的合并提交。线程声称、工单状态、分支名、原因假设不够。多个优先线程或工单链接者，否则选最相关并说明。

## 保护工作树

用隔离工作树或干净检出，不覆盖用户修改。记录基线、补丁版本、公共 github.com URL、两次共用构建环境输入。

## 基线

开放 PR 用其 base；合并修复用能构建并代表旧行为的紧前版本。经适配器启动、确认环境、真实 UI 路径观察症状、重置再重复，保留录屏截图状态检查。未独立出现两次就没有基线，不宣称修复有效。

## 补丁

同环境数据运行修复，同行为两次，确认错误消失、预期出现，捕获修复后录屏截图及同项状态检查。编译测试不够，须运行中的应用。

## 结果

### Confirmed

基线两次错误、补丁两次解决。运维标已验证、链接产物，预检后一次简短来源回复含前后结果，不开 PR。

### Insufficient fix

两版本都存在症状。运维标复现但未修，链接并说明未解决，若本轮尚未用过确认复现回复则按正常规则发，不开竞争 PR。

### Inconclusive

基线不复现、补丁无法运行或证据不显示关键状态。不宣称成功，说明哪一半未测，只留运维或运行输出，除直接提问不发来源。

## 清理

停两构建，按策略清临时配置和媒体，恢复仓库原状态，不丢用户工作。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Benny-reproduce-and-fix-issues)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
