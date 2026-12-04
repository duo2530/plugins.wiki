# 安装与模型配置

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/01-setup.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/01-setup.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

本章介绍安装插件、选择 pstack 使用的模型，并运行第一个任务。配置过程是一条命令加一段简短对话。

## 安装插件

在 Cursor 聊天中运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

Claude Code 中先运行 `/plugin marketplace add cursor/plugins`，再运行 `/plugin install pstack@cursor-plugins`。Claude Code 为插件命令添加前缀，因此本指南中的每条命令在那里都要加 `pstack:`，例如 `/pstack:setup-pstack`。该命令将模型规则写入 `~/.claude/rules/pstack-models.md`。其他差异见 [Claude Code 适配说明](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/harness/claude-code.md)。

## 选择模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](https://github.com/duo2530/plugins/wiki/Setup-pstack) 会检测你有权访问的模型，询问推理预算，展示各角色，包括代码执行代理、判断和评审组合，并询问你的选择。回答问题后，它会写入 `~/.cursor/rules/pstack-models.mdc`，这是一份供所有 pstack 技能读取的小规则文件。

默认配置等同 `large` 预算。代码、文字和判断由 `xhigh` 推理级别的 Opus 5.5 执行，评审组合和 swarm 工作者使用 `high`。任何角色都不超过 `xhigh`。评审组合之外，只有你为任务指定 Fable 5.2，或同一任务说明下的两次 Opus 5.5 运行都未通过检查，才会使用 Fable 5.2。`medium` 将各角色降低一级，`small` 降低两级，两者都会减少 token 消耗。

只覆盖你在意的设置。规则中没有对应行的角色，沿用技能默认值。恢复默认值时，删除该角色行。重跑 `/setup-pstack` 会保留模型与默认值不同的角色。默认值变更后，旧规则仍会固定旧值，直到你再次运行 `/setup-pstack`。重跑会替换它识别出的旧默认值，说明替换了哪些值，并保留其他选择。要解除它无法识别的固定值，先删除对应角色行或整个文件。

如果使用 Auto 会怎样？将角色设为 `inherit-parent` 或 `auto`，pstack 就省略子代理的 `model` 字段，让它继承父聊天模型。这两个值含义相同，都不是模型标识。评审角色的值是列表，每项启动一个子代理，因此列表长度决定评审组合大小。配置流程还会设置 `swarm workers`，作为每个 `/swarm` 工作者的默认模型，除非竞赛为各分支分别指定模型。

## 接受或跳过验证技能建议

配置结束时，`/setup-pstack` 会寻找项目中证明应用行为的方法，包括 `verify-*` 技能或现有验证工具。两者都没有时，只提议一次通过 [`/create-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-verification-skill) 生成。

同意后，它会写入 `.cursor/skills/verify-<app>/`，这是教代理像用户一样操作应用的项目内技能。交付前，会先证明该技能确实能运行。拒绝后，配置继续。你随时可以自行运行 `/create-verification-skill`。详见[验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship#%E5%88%9B%E5%BB%BA%E9%A1%B9%E7%9B%AE%E9%AA%8C%E8%AF%81%E6%8A%80%E8%83%BD)。

初次使用 pstack，建议接受。能检查自身工作的代理，会持续推进到检查通过；不能检查的代理，会把每个结果交给你手工验证。在本指南介绍的所有内容中，验证技能带来的收益最大。

随后，如果项目还没有形式化验证技能，配置流程会提议一次通过 [`/create-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-formal-verification-skill) 生成。测试检查的是有人想到并写下的用例，形式化验证技能则在声明范围内的所有情况中，检查代码的一项关键性质，例如“同一任务绝不会同时执行两次”。代码涉及并发、重试、状态机或解析器，且缺陷代价高、测试难以触达破坏性质的情况时，建议接受。否则可以拒绝，情况变化后再运行。详见[验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship#%E7%94%A8%E5%BD%A2%E5%BC%8F%E5%8C%96%E9%AA%8C%E8%AF%81%E6%8A%80%E8%83%BD%E8%AF%81%E6%98%8E%E6%80%A7%E8%B4%A8)。

配置后新建聊天，模型规则作用于新会话。

## 控制成本

pstack 的子代理和评审组合会额外消耗 token，这是严谨工作的成本。减少消耗的方法：

- 重跑 `/setup-pstack`，选择更小推理预算或更便宜模型。主聊天用强模型、代码角色用更便宜且更快的模型，是一种合理分工。
- 将角色设为 `auto` 或 `inherit-parent`，使用聊天自身的模型。
- 缩短评审组合列表，每项都会运行一个子代理。
- 只在需要严谨工作的任务中使用 `/poteto-mode`，小而明确的编辑不需要。

## 运行第一个任务

选择一个真实但规模小的任务，像向同事说明一样描述：

```text
/poteto-mode 为这条命令添加 --json 参数。文本输出必须逐字节保持一致。验证两种形式。
```

观察待办列表。最前面的条目是匹配流程的原始步骤。这个提示词匹配功能流程。

之后可以正常跟进。要让 `/poteto-mode` 在整个聊天持续生效，从 `/` 菜单选择它时，按 Option+Enter（Mac）或 Alt+Enter（Windows），而非 Enter。这会启用[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，退出前每轮都保留在上下文中。自定义模式可用于 Agents Window 和 CLI。普通 Enter 只将技能附加到一条消息，随聊天推进会逐渐淡出。

下一章：[用 Poteto 模式组织任务](https://github.com/duo2530/plugins/wiki/Guide-poteto-mode)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
