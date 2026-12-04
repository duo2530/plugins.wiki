# 用 Poteto 模式组织任务

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/docs/guide/02-poteto-mode.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/02-poteto-mode.md) · 源码版本 `37d9c327ff9d`
> 本文译自固定版本；命令、参数和路径保持原样，自然语言提示词及图中文字译为中文。
<!-- /provenance -->

`/poteto-mode` 是主要入口。你提供目标，它从二十二套流程中选择一套，将步骤复制进待办列表，并按步骤需要调用其他技能。本章介绍好提示词应包含什么，以及实际需要写多短。

![调度员拨动控制杆，将轨道车上的机器人引向亮着灯的入口；上方的 /poteto-mode 看板列出缺陷修复、功能和调查。](https://raw.githubusercontent.com/duo2530/plugins/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/docs/guide/images/router.jpg)

## 提示词会经历什么

```mermaid
flowchart TD
    A[你的提示词] --> B[poteto-mode]
    B --> C[阅读原则章节]
    C --> D{匹配任务}
    D -->|只读问题| E[调查]
    D -->|缺陷| F[缺陷修复]
    D -->|新行为| G[功能]
    D -->|仅调整结构| H[重构]
    D -->|测得的性能问题| I[性能问题]
    D -->|大型工作或无匹配| J[figure-it-out]
    E --> K[验证并报告]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

图中展示常见路径。其他流程包括持续优化单一指标、诊断运行时症状和已捕获的跟踪资料、原型、视觉一致性、编写与评测技能、自主执行、创建 PR、将单个或一组依赖 PR 推进到可合并、合并已验证的依赖 PR、自动推进 PR 队列或依赖链、接续会话、安全暂停、多阶段计划和工作树清理。完整集合见[操作流程目录](https://github.com/duo2530/plugins/tree/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks)。

## 说明目标，无需规定整套程序

不必写规约。说清问题或期望，再补充能帮助代理节省时间的已知信息：

```text
/poteto-mode 重试后用户会收到两条通知。先复现，再修复并验证。
```

这是缺陷修复提示词。“先复现”是一项真实约束，流程会遵守它。观察待办列表填入缺陷修复步骤。

## 提示词应包含什么

有用的提示词最多包含五项，每项一句即可：

- **目标。** 说清问题或期望。
- **完成检查。** 必须能通过或失败。“改得更好”“处理一个小时”都不是检查。
- **想看到的证明。** 要求真实命令输出、操作流程视频、存储值，或修改前后的数字。
- **已知信息。** 症状、复现步骤、日志行或链接，都能省去搜索。
- **真实约束。** “先复现”“先不要改代码”“零行为变化”“继续前让我审阅”，都会改变代理的行动。

包含五项的例子：

```text
/poteto-mode 昨天部署后，CSV 导出会漏掉最后一行。失败任务 ID 是 4812。先复现，再修复。完成标准是包含 6 万行的测试数据每行都能导出。展示修改前后的行数。
```

两项内容值得先不写：

- **具体方法。** 说清要实现什么，给代理空间寻找更好的路径。技能清单同理，参见本章末尾的误区。
- **起初对原因的猜测。** 先入为主的猜测会把搜索限制到你指定的方向。先让代理复述问题，再分享推测。

报告很乱，例如长讨论或模糊缺陷时，先要求复述：

```text
/poteto-mode 阅读这段讨论，用自己的话和通俗语言复述根本问题。先不要改代码。
```

误读会在尚未写代码时暴露。此时纠正只需一条消息，而不是付出一次错误修复的代价。只需要复述、不执行流程时，运行 [`/in-your-own-words`](https://github.com/duo2530/plugins/wiki/In-your-own-words)，它会复述理解到的用户目标和待解决问题。

不确定提示词方向是否正确时，发送前先运行 [`/sharpen`](https://github.com/duo2530/plugins/wiki/Sharpen)：

```text
/sharpen 为 v2 配置格式编写迁移指南。
```

代理会指出顶尖专业人士会补充哪些你没有要求的工作、会使用哪些最原始材料、方法和工具，以及除了你和代理自身，还有什么能证明结果正确。然后把这些要求写进重写后的提示词，使其更深入而非更冗长。新提示词要求代理先为实验能解决的选择制作原型，再根据观察推荐方案，将产品和偏好选择留给你。它不执行任务。读完重写内容后，再发送，例如加上 `/poteto-mode`。

无法准确说清想做什么时，先将自己的描述和文件交给 [`/reframe`](https://github.com/duo2530/plugins/wiki/Reframe)：

```text
/reframe 设置页有些字段立即保存，有些只有提交后才保存，用户经常丢失编辑。
```

代理会给出 8 至 12 个专业术语，按对构建结果的影响排序。每个术语都对应描述中的某部分、一个确实使用该术语且链接已核实的项目，以及掌握术语后可以怎样向代理提要求。它还从两三个相邻领域借用词汇，这些领域曾以不同名称解决同类问题，并说明类比在哪里失效。最后用新词重写描述。你可以发送新描述，或继续用 `/sharpen` 改写。

## 跟进可以很短

对话已有上下文时，提示词可以极短，以下都足够：

```text
/poteto-mode 执行吧
```

```text
继续
```

```text
持续推进直到完成
```

简短仍有效，因为流程提供结构，自定义模式使 `/poteto-mode` 每轮都留在上下文中。[安装与模型配置](https://github.com/duo2530/plugins/wiki/Guide-setup#%E8%BF%90%E8%A1%8C%E7%AC%AC%E4%B8%80%E4%B8%AA%E4%BB%BB%E5%8A%A1)介绍如何开启。你的话传递意图，技能保证严谨程度。

## 切换任务时说“new task”

长聊天会积累上个任务的上下文。更换主题时明确说明：

```text
/poteto-mode new task。查清缓存项为什么在退出登录后仍存在。先不要改代码。
```

“new task”让 `/poteto-mode` 重新匹配，而非继续旧流程。“先不要改代码”将任务限定为调查。没有这两句，执行到功能流程中途的模式容易把问题当成下一步功能工作。

## 为并行工作提供独立机器

多个代理在同一电脑操作一个仓库，会争用工作树、端口和构建输出。最清楚的隔离方式是[云子代理](https://cursor.com/docs/subagents#cloud-subagents)。每个代理有独立虚拟机和分支，可以安装依赖、运行应用和录制结果视频，不影响你的电脑。任务前输入 `/in-cloud`，或让父聊天将工作交给云子代理。

必须在本地工作时，提前要求独立工作树：

```text
/poteto-mode new task。从 <base> 创建分支和全新工作树，再将解析器修改移植到那里。
```

每个任务有独立分支和工作树，就不会互相覆盖文件。工作树消耗磁盘和机器资源，因此笔记本通常只能同时运行少量任务。[创建 PR 流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-opening-a-pr)本就要求代码修改从工作树执行，所以通常只在特定基准或位置重要时才需要说明。

工作树会积累。磁盘不足时可以问：

```text
/poteto-mode 什么占用了我的磁盘？清理可以安全删除的工作树。
```

[工作树清理流程](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-worktree-cleanup)会根据合并状态、未提交工作和仍在使用它的聊天分类。只删除证据表明可以清理的内容；存在未提交工作时暂停，让你决定。

## 让任务继续运行

离开前说明完成标准即可：

```text
/poteto-mode 我要离开一会儿。持续推进，直到迁移检查报告旧调用方为零。记录你的决策。
```

之后才会审阅的工作会转给 [`/figure-it-out`](https://github.com/duo2530/plugins/wiki/Figure-it-out)，由它设计运行阶段，并用 [`/show-me-your-work`](https://github.com/duo2530/plugins/wiki/Show-me-your-work)保留决策记录。完整通宵约定见[通宵自主执行与并行项目](https://github.com/duo2530/plugins/wiki/Guide-overnight)。

**误区：** 不要在提示词中枚举技能，例如“先 /architect，再 /arena，再 /interrogate”。流程已安排顺序，手写清单常会调整或漏掉本应保留的步骤。只有想覆盖某项具体选择时才点名技能。

完整分流规则见 [`poteto-mode`](https://github.com/duo2530/plugins/wiki/Poteto-mode) 本身。

下一章：[修改前理解代码](https://github.com/duo2530/plugins/wiki/Guide-understand)。

<!-- navigation -->

---

[使用指南目录](https://github.com/duo2530/plugins/wiki/Guide) · [中文文档首页](https://github.com/duo2530/plugins/wiki/Home)
