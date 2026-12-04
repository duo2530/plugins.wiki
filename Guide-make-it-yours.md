# 个性化模式与技能维护

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/09-make-it-yours.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/09-make-it-yours.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

poteto-mode 体现一个人的风格，但底层流程、分流和模型角色同样可以适配你的风格。本章介绍生成个人模式、保存会话经验、修整仓库以消除重复错误、删减面向代理的文字、编写聚焦的技能，以及在信任技能变更前先评测它。

从比你预想更小的范围开始。第一天不需要很多技能，甚至不需要整个插件。用朴素语言提出请求，观察代理在哪里失败，相同失败出现两次后，再增加技能或检查。

## 用 `/automate-me` 生成个人模式

```text
/automate-me
```

无需自行描述风格，[`/automate-me`](https://github.com/duo2530/plugins/wiki/Automate-me) 会从历史中读取。它挖掘当前工作区近期会话记录中反复出现的偏好，包括回复、委派、验证、代码、文字和流程，再询问哪些模式确实代表你。它通过 Cursor 内置 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，用 [`/unslop`](https://github.com/duo2530/plugins/wiki/Unslop) 清理草稿，并从工作树创建 PR，让你像其他变更一样评审。

习惯变化时再次运行：

```text
/automate-me 根据上次编辑后发生的一切，更新我的模式技能
```

更新模式只挖掘技能上次变化以来的历史。保留你未反对的规则，根据新证据修订其他规则，只为新出现的模式增加章节。

## 用 `/reflect` 保存会话经验

某项任务带来值得保留的经验，结束后立即运行：

```text
/reflect 这次耗时太久。记录学到的经验，避免下次重蹈覆辙。
```

[`/reflect`](https://github.com/duo2530/plugins/wiki/Reflect) 阅读会话记录，只保留能改变未来代理工作的经验，将提案分成 `Accepted`、`Rejected`、`Backlog`。修改技能前会等待你批准。只有会改变未来决策的提案才值得批准。一次奇怪会话只是个案，不是规则。

## 用 `/correct` 修整工作环境

反复纠正代理的同一种错误时，修复应该落到仓库，而非下一条提示词。按约束力度排序：

1. 通过架构或更好的数据结构，让错误不可能发生。
2. 用类型、lint 或 CI 检查阻止错误，错误信息应说明修复方法。
3. 用测试捕获错误。
4. 写成文档或代理规则。代理跳过规则时不会有检查失败，所以这是最后手段。

人工评审不在清单里。如果评审者必须在每个 PR 中抓同一个错误，这正是需要解决的问题。[`/correct`](https://github.com/duo2530/plugins/wiki/Correct) 会完成这项工作：

```text
/correct 代理总是直接调用数据库客户端，而不是通过 repository 层
```

它阅读近期提交、回退、评审评论和解释变通方案的注释，将错误分组。某类错误出现两次后才计入。它优先修复最常见类别，每类一个提交，采用有效的最高层方案，并证明每项新检查会在过去的真实错误上失败。它还在代理指令文件维护一张表，将每条规则与强制执行机制配对，没有执行机制的规则就会暴露为重复问题。回复列出各类别及证据、所选层次，以及更高层为何不适用。

不带参数运行时，它自行从历史发现类别。`/reflect` 与 `/correct` 分工不同：前者从一次会话改进技能，后者改变仓库，让某类错误不再出现。修复需要新边界时，可搭配 `/architect`。[并行运行多个项目](https://github.com/duo2530/plugins/wiki/Guide-overnight#%E5%B9%B6%E8%A1%8C%E8%BF%90%E8%A1%8C%E5%A4%9A%E4%B8%AA%E9%A1%B9%E7%9B%AE)提供跨整个仓库同时使用两者的提示词。

## 用 `/no-prose` 删减面向代理的文字

```text
/no-prose
```

[`/no-prose`](https://github.com/duo2530/plugins/wiki/No-prose) 审查范围内面向代理的非结构化 Markdown，包括 `AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**` 和架构文档。它将可机械执行的主张编码为代码、类型、lint 或测试，删除代码或现有检查已保证的内容。还有文字剩余时，按[评测流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-eval)运行三组盲法消融，删除未达到预先登记保留标准的文字。

`/correct` 从反复出现的代理错误入手，将修复编码进结构；`/no-prose` 自上而下审查现有文档、规则和技能，删除未通过盲法消融的文字。

## 编写聚焦的技能

已经明确要保存什么工作流时：

```text
/poteto-mode 为本仓库验证数据库迁移编写一个技能
```

写技能会匹配[编写或修改技能流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-authoring-a-skill)。该流程调用 Cursor 内置 `create-skill`，校验 frontmatter 和链接，再通过创建 PR 流程交付。面向代理的文字比面向人的文字要求更高，因为一句无益的话可能成为未来代理遵从的指令。让流程保证质量，不要直接自由编写 `SKILL.md`。

两种特殊技能有专用生成器。必须操作应用并证明行为的技能，属于验证技能，应使用 [`/create-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-verification-skill) 和 [`/maintain-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-verification-skill)。通过模型检查器、证明或其他验证器检查代码性质的技能，属于形式化验证技能，应使用 [`/create-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Create-formal-verification-skill) 和 [`/maintain-formal-verification-skill`](https://github.com/duo2530/plugins/wiki/Maintain-formal-verification-skill)。两类详见[验证结果与交付 PR](https://github.com/duo2530/plugins/wiki/Guide-verify-and-ship#%E7%94%A8%E5%BD%A2%E5%BC%8F%E5%8C%96%E9%AA%8C%E8%AF%81%E6%8A%80%E8%83%BD%E8%AF%81%E6%98%8E%E6%80%A7%E8%B4%A8)。

## 用 `/technical-writing` 按标准写文档

交付的文字不只技能，还包括文档、RFC、README、PR 描述和提交信息：

```text
/technical-writing 评审 README 的改动
```

[`/technical-writing`](https://github.com/duo2530/plugins/wiki/Technical-writing) 应用分层写作标准，目标是让疲惫的工程师也能一遍读懂。先选择文档类型：教程、操作指南、参考或解释；再逐句处理：谁做什么、一句一个想法、无歧义。可用它评审你或代理刚写的内容，也可在请求文档时提前点名。

## 对技能变更做盲测

技能编辑影响未来每次会话，应把它当实验检验。采用别人的技能也一样。保留前，先检查它是否改善你自己的工作。

```text
/poteto-mode 对这个技能变更运行评测流程。两个变体用同一任务，候选保持盲态。
```

技能反复失效且你已明确期望时，将修改和评测放到同一任务：

```text
/poteto-mode 更新评审技能，让它能指出遗漏的迁移，并评测改动。
```

提前要求评测，能检验编辑是否确实有效。根据单次糟糕会话写出的修复容易过拟合；多次编辑后技能会漂移。评测能在交付前捕获漂移。

[评测流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-eval)针对观察者效应设计：知道正在被评测的代理，行为会改变。因此候选在已清理的目录中接收看起来真实的任务，不看到 “eval”“candidate” 等词，也不知道其他候选存在。同一评审者按中性标签给所有输出评分。是否遵从技能链，根据候选实际打开的文件判断，不信自述。

接受结论前，自己完整阅读每份输出。你与评审不同意时，先怀疑评分标准，再怀疑自己的判断。

## 用 `/make-bot-ui` 构建机器人界面

一项按场景使用的技能面向 Grok Bot 用户。[`/make-bot-ui`](https://github.com/duo2530/plugins/wiki/Make-bot-ui) 构建一个小页面，按钮通过 webhook 例程唤醒机器人。例如滑动浏览评审队列，每次滑动请求机器人处理对应条目。你机器上的服务器持有 webhook 发送者密钥，因此密钥不会进入浏览器或聊天。技能也说明如何通过 Tailscale 暴露页面。

**误区：** 不要在任务中途因为技能失效而直接修改它。单独开 PR 修复，同时继续当前任务。混在功能工作中交付的技能修改，既难以被评审发现，也无法评测。

下一章：[常用提示词与常见误区](https://github.com/duo2530/plugins/wiki/Guide-recipes-and-pitfalls)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
