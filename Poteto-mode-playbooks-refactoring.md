# 重构

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/refactoring.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/refactoring.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你负责行为约定。结构改变，行为不变。** 新行为走 Feature，纠错走 Bug fix。

发现缺功能或真缺陷就拆出去，先按固定约定交结构修改。重设计须明确命名并转 Feature；大型跨领域重构走 figure-it-out，本流程用于聚焦至中等规模。

1. 先追踪受影响子系统，理解行为约定，结构变化前写刻画测试、快照、等价工具固定当前行为。无覆盖先补，类型与 lint 不算固定行为。
2. 按 principle-model-the-domain 指出缺少结构。现有清楚局部的朴素代码保留，新结构应删除分支或非法状态，不只加间接层。
3. 命名目标模块、类型、调用图，按基础思考和第一性原理。跨函数边界先 architect 确定结构。
4. 先删死代码、单调用方包装、冗余验证、孤立引用，再加结构。仅交目标必需最小改动，“可能有用”的清理回退。
5. 小步保持行为测试通过。API 变更同轮迁完全部调用方并删旧 API，不留兼容桥和双路径。重命名对实际文件抽查，字符串、文字、反向引用容易漏。配置 refactoring 模型，默认 claude-opus-5-5-xhigh-fast，给路径、名称、行为范围委派，推理级别按 Subagents。
6. 真实产物证明不变，不只编译。较大变更用输出比较脚本、基线回放、匹配控制界面冒烟。
7. 成功标准是读者负担降低，哪里都未降低就回退。
8. 小而有序提交：删减、结构、后续清理，各步验证通过再下一项，Opening a PR。

**回复：** 结构变化、固定的行为检查、等价证明、阅读负担变化、交付与回退，不含新行为。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
