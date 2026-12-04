# 修改前理解代码

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/03-understand.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/03-understand.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

编辑不了解的代码容易引入隐蔽回归，代理和人都一样。代理通常以两种方式失败：误解你的需求，或缺少正确完成工作的上下文。[提示词应包含什么](https://github.com/duo2530/plugins/wiki/Guide-poteto-mode#%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%BA%94%E5%8C%85%E5%90%AB%E4%BB%80%E4%B9%88)处理前者，本章处理后者。

pstack 提供四个入口。`/how` 解释代码现在做什么，`/why` 挖掘设计成这样的原因，`/teach` 将两者整合成一个解释，`/recall` 重建你近期围绕某主题的个人上下文。它们都会要求代理用你能核对的语言解释。即使代理比你更熟悉代码，也能据此监督它。

![侦探用放大镜研究机器蓝图，机器人取来卷宗；身后的证据板在 /how 和 /why 下连接线索。](https://raw.githubusercontent.com/duo2530/plugins/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/images/understanding.jpg)

## 从只读调查开始

原因不明时，先要发现，不要修复：

```text
/poteto-mode 调查后台任务为何每隔几小时就超时。说明已知事实、使用了什么数据，以及最有可能的假设。先不要改代码。
```

“先不要改代码”将任务转入[调查流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-investigation)。它会追踪代码，涉及动机时加入 `/why`，返回带引用的解释。选择题则返回建议和取舍表。“使用了什么数据”让代理区分证据和猜测。发现指向某项修复后，再以新任务开始修复。

## 用 `/how` 追踪行为

```text
/how 通知如何去重？查询订阅者时存在 N+1 问题吗？
```

直接问你实际关心的问题。[`/how`](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md) 阅读代码，以资深工程师带你熟悉子系统的深度作答，包括运行时流程、关键类型和不明显的细节。它启动一个只读子代理，完成代码探索和解释撰写。

## 用 `/why` 追查历史

```text
/why 为什么重试上限设为五次？理由现在还成立吗？
```

[`/why`](https://github.com/duo2530/plugins/wiki/Why) 从记录回答，而非从代码推断。它阅读引入代码的提交和 PR 讨论，以及后续每次修改；这些线索不足时再查其他来源。回答引用作者的原话，将代理自身的推断明确标出，并说明记录没有回答什么。“没有人记录原因”本身也是答案。

两者很适合组合。怀疑历史能解释混乱时，可以说“先 why，再 how”。

## 用 `/teach` 真正理解

```text
/teach 解释这个 PR 如何改变重试。说服我它修复了根因，而不只是症状。
```

摘要不足以帮助理解时，使用 [`/teach`](https://github.com/duo2530/plugins/wiki/Teach)。它运行 `/how` 和 `/why`，小改动可能只运行其一，再将发现编织成平实解释，一张图接一张图逐步展开。“说服我”值得复用，它让解释成为可以检验的论证，而非泛泛介绍。

也可以用来追问代理自己的选择：

```text
/teach 为什么你这样实现，而不是用队列？做了什么取舍，为什么？
```

教学对代理和你都有帮助。必须解释工作的代理，需要阅读代码并为每项主张提供证据，不能只自信陈述后继续推进。

## 用 `/recall` 重建个人上下文

```text
/recall 帮我回顾上周的导出工作进展
```

[`/recall`](https://github.com/duo2530/plugins/wiki/Recall) 挖掘你近期的聊天和共享记录，包括问题、先前修复及仍在发生的错误，返回当前状态和下一步的简报。旧聊天包含新代理缺少的上下文，因此重新处理旧主题前，先加载这些信息，再交给它新输入：

```text
/recall 昨天我在虚拟化列表上的工作，然后阅读这份缺陷报告。
```

恢复某一个指定聊天时，使用下面的会话接续流程，不用 `/recall`。

## 用会话接续接手已有工作

另一个代理，或上周的你，留下未完成分支时：

```text
/poteto-mode 接手这个分支。阅读决策记录，查清已经完成什么，再继续。不要重做已完成工作。
```

[会话接续流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-session-pickup)将已有记录视为权威输入，重建分支状态和决策，指出恢复位置，并围绕原目标验证继承的主张，不从头重新推导全部内容。

**误区：** 不要因为“代理反正会读代码”就跳过本章技能。没有建立经过追踪的系统模型就开始编辑，常会在第一个看似合理的位置修症状。先运行 `/how`，比处理第二个缺陷更便宜。

下一章：[编码前设计方案](https://github.com/duo2530/plugins/wiki/Guide-design)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
