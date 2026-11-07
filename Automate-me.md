# Automate me：生成个人工作模式

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/automate-me/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/automate-me/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: automate-me
description: 用于 automate me、创建或更新个人 -mode 技能、把偏好或工作习惯固化为技能。通过 create-skill 与 unslop 起草或修订个人模式，可从近期会话补充新证据。
disable-model-invocation: true
```

引导用户把工作习惯变成代理可遵循的 `-mode` 技能，例如 `jay-mode`、`priya-mode`。顺序协调历史挖掘、Cursor 内置 `create-skill` 编写，以及 **unslop** 文字处理，不替代它们。

## 流程

### 0. 检查已有技能

递归搜索 `.cursor/skills/**/*-mode/SKILL.md` 和 `~/.cursor/skills/*-mode/SKILL.md`，匹配用户标识。也可能放在 `.cursor/skills/<handle>/` 个人分类目录。已有时，用 `AskQuestion` 确认更新还是重建；用户已明确要求更新则不用再问。重复运行默认更新，重建少见，应先问理由。

更新时，第 1 步只查技能最后修改以来的历史，日期由 `git log -1 --format=%cI <path>` 获取；第 2 步问变化和遗漏；第 4 步原位修改，保留未被否定的章节，有新证据才修，只有新规则才加章节。

### 1. 挖掘历史

先定位系统提示指定的当前工作区 `agent-transcripts/`。只用该路径，不跨 `~/.cursor/projects/*/` 读取其他项目私密聊天。

调查近期反复模式，可按最近 2–4 周分为三片并行处理，使各片有足够材料。按 **poteto-mode** 选择推理与速度。各子代理只读父代理提供范围，返回模式与证据引用：

- 回复长度、语气、格式和要求讲简单些的纠正。
- 子代理、模型、专用流程、并行等委派习惯。
- 完成定义、单测或现场复现、审阅等验证要求。
- 代码与文字风格、原则、lint 和格式工具。
- 工作树、提交、PR、审阅合并流程。
- 任务中修技能、建议新技能等偏好。

跨片核对后再提升为规则。两片以上出现可信度高，孤立信号弱，通常丢弃。

### 2. 直接询问

历史无法覆盖尚未出现的意图。用结构化多选 `AskQuestion`，不要让用户从零输入。每轮一两个问题、各 4–6 个选项，类别题 `allow_multiple: true`。先问最关注领域，再按选择细问，最后一个自由文本问题补遗漏。不要一次抛二十题。

### 3. 归类

按适用情况归为回复风格、自主性、先理解、子代理、代码与文字纪律、审阅验证、流程、技能习惯等章节。不适用的不加。

读取 **poteto-mode** 参考粒度，不复制内容，用户规则不等于作者规则。

### 4. 起草

用内置 `create-skill`：

- 已有技能保留分类位置。仓库已有个人分类时，新技能放 `.cursor/skills/<handle>/<handle>-mode/SKILL.md`；否则默认 `.cursor/skills/<handle>-mode/SKILL.md`。用户想个人安装时放 `~/.cursor/skills/<handle>-mode/`。
- 标识用名字或用户选择的标识。
- `description` 由姓名、`/<handle>-mode`、按其风格工作等触发，不用写代码、审 PR 等泛词。
- 遵循 `create-skill` 的 YAML 规则，描述为一个标量；需要时加引号，或 `description: >-` 配缩进行。
- 默认 `disable-model-invocation: true`；仅用户明确要求每轮自动应用才取消。

### 5. 迭代文字

逐行应用 **unslop** 和 `create-skill` 写作指南。展示草稿并收反馈，可多轮迭代。严格精简，模式技能不是手册。

### 6. 交付

从 main 建工作树，提交并开 PR，不直接推 main。

## 约束

- 不对单次会话过拟合。一次偏好后来被否定属于噪声，多次出现才固化。
- 不炫技。不重述其他技能、不造比喻、不写诗意文字，保持可执行。
- 依赖技能及其他位置原则只引用路径，不粘贴全文。
- 只保留具体且非默认的规则。“清楚沟通”不值得独立章节；短段落、比较用表格、真正并列才列项目等才是具体规则。
- 指令用“用户”而非作者姓名。
- 不强求对称，无流程规则就没有流程节。

## 评估

个人模式属主观产物，不适合 create-skill 式基准测试循环。和用户确认像不像其风格、有无遗漏后交付。只有实际发现触发不准，才跑描述优化。

## 不适用

- 任务专用技能：直接 `create-skill`，无需挖历史。
- 单一狭窄工作流，例如提交信息写法：常规技能即可，不是模式。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
