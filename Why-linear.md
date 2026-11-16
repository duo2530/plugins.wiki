# Linear 工单

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/linear.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/linear.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 来源包含什么

- 描述功能、缺陷及其动机的问题。
- 附在问题上的项目文档，常为 PRD 或规约。
- 父子问题关系，将总体计划关联到具体工单。
- 问题评论，包括澄清、范围变更和行动理由。
- 提示动机类型的标签，例如 `compliance`、`customer-request`、`perf`。
- 解释范围变化的状态更新。
- 附件和关联 GitHub PR。

产品和业务背景常在这里，例如“因为客户 X 要求”或“为第三季度合规计划”。

## 如何搜索

使用 Linear MCP。

1. **从关联工单开始。** 初始提交或 PR 引用了 `ENG-1234`、`[BUG-567]` 等 ID 时，先用 `get_issue` 获取，并阅读包含评论的完整内容。
2. **按关键词列出相关问题。** 用 `list_issues` 文本搜索功能名、关键符号或业务词，尝试多种表述。
3. **遍历问题树。** 找到子问题就读取父问题。子问题常是具体执行，父问题常包含原因。
4. **读取项目文档。** 问题属于项目时，用 `get_project` 检查附件文档。规约和理由通常在项目级文档中。
5. **检查标签和里程碑。** 标签提示动机类别，例如客户要求、事故跟进、合规；里程碑将工作关联期限，常能揭示动机。

## 有价值的证据

- 问题描述明确业务原因，例如“客户 Acme 的 SOC2 审计需要 X”。
- 评论记录决策，例如“选择 B，因为 A 需要修改计费服务”。
- 父问题体现总体计划，例如“第三季度企业就绪”或“减少支付失败”。
- 附带 PRD 或规约。
- `customer:acme`、`incident-followup`、`compliance`、`perf-regression` 等标签。

## 常见陷阱

- **范围漂移。** PR 引用的工单可能关闭后以新范围重开，必须读完整历史。
- **机械模板。** 必填“为什么”可能只是套话。“改善用户体验”通常不是实际答案。
- **过时工单。** 旧工单可能反映已变更计划，检查日期并对照代码发布日期。
- **重复工单链。** 沿重复关系找到权威工单。
- **私有工作区内容。** 无法访问时记为缺口，不猜测。

## 返回内容

每个相关工单提供：

- ID 和标题。
- 描述或评论中关于问题与动机的原文，不转述，综合代理需要准确引用。
- 标签、父问题、项目。
- 作者、创建和关闭日期。
- 可用时提供工单链接。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Why)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
