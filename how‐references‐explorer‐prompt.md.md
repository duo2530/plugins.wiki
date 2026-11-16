# 探索代理提示词模板

> **历史译文：** 上游已在本次同步版本中删除此源文件。本页保留上次版本及原链接，仅供追溯，不属于当前技能的执行流程。请阅读当前 [How](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 或 [Why](https://github.com/duo2530/plugins/wiki/Why)。

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/how/references/explorer-prompt.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/how/references/explorer-prompt.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

填入占位符，为每名探索代理构造任务。

---

其他代理正并行调查同一子系统的不同部分。不要覆盖全部，专注分配角度并深入。

## 问题

> {QUESTION}

## 你的调查角度

{EXPLORATION_ANGLE}

## 输出

### 找到的组件

关键类型、服务、类、抽象，各给名称、文件路径及一句职责描述。

### 流程

逐步写执行流，每步说明函数或方法、文件、动作、下一调用，以及步骤间流动的数据。

### 读过的文件

列出调查中读过的全部文件，供解释代理引用。

### 边界

子系统与代码库其他部分连接的位置，以及输入输出。

### 不明显之处

意外行为、历史动机、易错点，尤其看似应该这样、实际却那样的内容。

### 开放问题

无法完整追踪或理解的内容，诚实说明缺口。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
