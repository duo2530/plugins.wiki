# Statechart：状态图

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/statechart/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/statechart/SKILL.md) · 源码版本 `37d9c327ff9d` · [Issue #8](https://github.com/duo2530/plugins/issues/8)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: statechart
description: "用 TLC 检查 TLA+ 模型或检查 Lean 4 证明，并绘制 Mermaid。TLA+ 报告最短缺陷路径；Lean 4 报告平实英语的引理图、证明树、缺口、失败步骤、本机代码和自定义公理。用于 /statechart。"
disable-model-invocation: true
```

用操作者的语言，画出 TLA+ 系统如何在状态间转移，或 Lean 4 证明如何工作。

## 运行

`scripts/statechart` 通过 Node 22.18 至 22.x、Node 23.6 或更高版本、Bun 1.1.5 或更高版本、Deno 2.0 或更高版本运行 `scripts/statechart.ts`。原生 Windows 上，使用 Node 22.18 至 22.x 或 Node 23.6 及更高版本，执行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。首个位置参数选择 TLA+ 或 Lean 4 模式。两种模式的 `--out DIR` 都必须是新目录或空目录。

### TLA+ 模型

在仓库外的临时文件夹工作，编写 TLA+ 规约及配置，再运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

首次 TLA+ 运行使用 mise 安装 TLC 和 Java，需要联网。`--tactics` 仅适用于 `.lean`，传给 `.tla` 时退出码为 2。

### Lean 4 证明

针对固定到 Lean `v4.34.1` 的 `.lean` 文件，或没有 `lean-toolchain` 的独立 `.lean` 文件运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 接受完整声明名，或在 `FILE.lean` 中唯一的点分后缀。unsafe 声明和非定理定义以退出码 2 结束。
- `--out` 指向仓库外临时目录，避免图文件进入检出。不传时，输出位于 `FILE.lean` 旁的 `<short-theorem>-proof`。
- `--view FILE` 为 `lemmas.mmd`、`proof.mmd` 应用平实语言的视图模块。
- `--tactics` 在 `proof.mmd` 的框中显示原始 Lean 策略行。
- `--config` 仅适用于 TLA+，传给 `.lean` 时退出码为 2。
- 工具链查找顺序为 `LEAN_SYSROOT`，再从包根目录查找 `PATH` 中的 `lean`、`lake`，最后使用 mise 的 `http:lean` 安装固定版本 `v4.34.1`。解析到的每个二进制都必须报告 `v4.34.1`。其他固定版本或实际版本均以退出码 2 结束。
- 针对 Lake 包运行时，会就地调用 `lake setup-file`。该命令写入被 Git 忽略的 `.lake/` 目录；包内原本没有 `lake-manifest.json` 时，还可能创建它。先将 Lake 包复制到临时目录，避免 `.lake/` 进入检出。

## TLA+ 工作流

### 编写规约

- 把读者认可的每条规则写成 INVARIANT。规则可针对屏幕、结果、存储值或消息。模型没有变量表达某条规则时，添加变量。绝不削弱规则来让它成立。
- 将 `Next` 写成动作析取，例如 `YouPressPlay \/ YouPressStop`，否则 TLC 会把每步都命名为 `Next`。
- 没有后继动作的状态会违反 `NoDeadlock`，即使它是正确结束状态。如果已有 INVARIANT 或 PROPERTY 使用该名称，则规则命名为 `CHECK_DEADLOCK`。向 `Next` 添加仅在结束状态成立且不改变任何值的动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 中提供标签。

### 选择 TLA+ 图的表达方式

由你完成需要判断的部分：各状态和箭头的文字、阶段及颜色、标题，以及给读者的报告。写入视图模块，通过 `--view` 传入。

视图导出 `state(vars)`，用读者的语言表达状态。返回值决定图的形式：

- 字符串生成平面图：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组生成父子状态：`export const state = (v) => v.main.split(".");`
- 对象按键生成并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

标签描述读者能看到或关心的内容，例如“支付中”或“已持有租约，等待写入”，不要使用变量名。在 `vars` 中，TLA+ 序列是键从 1 开始的对象，因此 `v.pc[1]` 对应 `pc[1]`；集合是数组。

视图还可导出 `step(action, from, to)`，接收 TLC 动作名和动作前后的值，返回箭头标签。按用户观察到的事情写，例如“你按下播放”或“连接失败”，不要使用代码名或 TLA+ 动作名。在图中结果相同的两个动作应使用同一标签，以便合成一条箭头。

只在特定条件下能发生的步骤，标签末尾用方括号写条件，使用读者的语言，例如 `你按下播放 [文件加载期间]`。并行区域图会自动把其他区域的条件写在箭头上，例如 `[when Offline]`，使用的是区域标签文字。自己写的方括号会替代自动条件，可能让同一状态出发的两条箭头看起来相同。因此，并行区域图中不要手写针对其他区域的方括号条件。如果某个未在标签展示的值决定了后继状态，在标签中写出结果，例如“读取名单失败”。

视图还可导出：

- `group(vars)`：返回阶段名。图状态采用所属组颜色。如果同一图状态背后的多个模型状态分属不同组，则该状态不着色。
- `colors`：将组名映射为 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title`：在图顶部显示的标题字符串。

对每个模型状态，命令最多调用一次 `state()` 和 `group()`；每个步骤最多调用一次 `step()`。图和报告共用这些结果，因此函数必须只依赖自己的参数。

标签不变的步骤不会画出来。读者需要看到这种步骤时，拆分标签。

目标是约 20 条以内的箭头，过密的图难读。先让 `state()` 返回更粗粒度标签：行为相同的值合并，省去读者不需要的细节，例如返回后不改变任何结果的进行中调用。保留每个缺陷路径状态和每个标记。若合并使 `breaks` 变成 `mayBreak`，就隐藏了规则确实被违反的位置。不要合并违反不同规则的状态，否则读者无法分辨哪里违反哪条规则。若仍太密，让 `step()` 对不必展示的步骤返回 `null`，例如每个状态都有的重置，或含义与其他箭头重复的步骤。隐藏步骤必须遵守：

- 每个图状态仍可沿箭头从某个起始状态到达。
- 模型中有后继步骤的图状态，至少保留一条出边。
- 同一箭头代表的步骤，要么全隐藏，要么全保留。只隐藏部分会缩窄它的条件。
- 交付时说明隐藏了哪些步骤。

### 阅读 TLA+ 报告

- 违反规则的图状态具有 `breaks` 类；只有部分底层模型状态违反时，使用 `mayBreak`。图例说明各标记对应的规则。两条规则都违反时，会在一个标记上列出两者，因此交付时须说明各状态违反哪条规则。并行区域图中，若所有包含某区域状态的组合都可能违反规则，该区域状态会被标记。如果某组合可能违反规则，但组成状态都未标记，则为组合中的每个状态加标记。
- TLC 会继续探索违反规则后的状态，因此图中能看到缺陷之后发生什么。
- 由于继续探索缺陷之后的状态，无状态上限的模型可能永不结束。保持常量较小，或添加 CONSTRAINT。
- 使用 VIEW 或 SYMMETRY 时，TLC 把等价状态计为一个，图也只画这一个。箭头可能指向代表状态，而非该动作实际到达的状态，报告会说明。
- TLC 会检查超出 CONSTRAINT 或 ACTION_CONSTRAINT 的状态中的规则，但不会继续探索，也不检查该状态的死锁。如果某规则的最短路径止于这类状态，图会画出该状态，报告给出路径；其他超界状态不绘制。这类状态中的死锁不会显示。TLC 还会检查被 ACTION_CONSTRAINT 排除的步骤之后的规则，即使可从其他路径到达相同后继状态。如果最短反例以该步骤结束，图也会画出此步骤。
- 命令使用原配置、单个工作线程运行 TLC。发现规则被违反后，移除该规则并重跑，直至没有规则违反。首次违反之后，每次运行最多探索 100,000 个不同状态，避免大模型无休止运行。达到上限或出错停止时，报告在 `Rules not checked` 中列出未检查规则，图中不标记它们。未检查的规则可能成立，也可能违反。要检查它们，从配置移除已违反的规则，或缩小模型。上限机制会增加一个模块，改变 TLC 的变量顺序，因此 PROPERTY 可能产生与无上限运行不同的反例。
- `tlc.out` 是使用原配置时 TLC 的输出。图未显示某条违反规则的缺陷路径时，`tlc-RULE.out` 保存找到该反例的那次输出。TLC 重复首次警告时，直接运行 TLC 会打印两次，但 `tlc.out` 只出现一次，因为本命令读取的输出中没有第二份。这只发生在 Java 使用 `-XX:+UseParallelGC` 时；否则首次警告是建议启用此标志，只打印一次。

## Lean 4 工作流

一次运行只对 `FILE.lean` 做一次 elaboration（展开与类型检查），向 `--out` 最多写入四个文件：

- `lemmas.mmd` 绘制定理依赖 `flowchart TD`，最多 60 个节点。每个引理先显示文档字符串摘要，再显示短名；摘要按单词或分句边界截断。图例注明 `Arrows mean uses`（箭头表示使用）。实线边只跨越编译器辅助声明；点线 `via def` 边跨越用户定义、不透明声明或归纳定义；粗线追踪最短未证明路径。
- 定理包含策略步骤时，`proof.mmd` 绘制证明树 `flowchart TD`，最多 40 个块。框省略类型和绑定变量前导内容，并从嵌套分支中移除 `mp.` 等重复父前缀。标准 Lean 分支标签 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true`、`false` 会转换为平实英语。不传 `--tactics` 时，框不显示原始策略脚本，只显示主张、新增局部假设、调用的引理和结果：`Proven`（已证明）、`Unproven gap (sorry)`（未证明缺口）、`Failing step`（失败步骤）、`Open goal`（未解决目标）、`Depends on unproven gap`（依赖未证明缺口）。
- `report.md` 列出审计结论、最短未证明路径、完整公理列表、每个块未截断的假设、目标和策略脚本、引理陈述，以及限于目标定理的 Lean 诊断。
- `facts.json` 保存来自 `scripts/lean/Extract.lean` 的 `format: 1` JSON。

### 编写 Lean 4 视图

通过 `--view FILE` 模块设置平实语言的标题、主张摘要、分组名称和分支描述：

- `title` 是字符串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 返回平实语言字符串、`{ label, group?, hide? }`、用于隐藏无问题支撑引理的 `null`，或 `undefined`。
- `group(info)` 返回替代原始模块名的平实语言子图标题、`null` 或 `undefined`。
- `branch(info)` 为证明树节点返回平实语言字符串，或 `{ label, detail? }`。`info` 包含 `"root"`、`"root.0"` 等稳定 `id`，以及 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf`、`times`。当 `times > 1` 将不同目标的分支折叠时，`info.goal` 为 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)` 返回分裂分支边的平实语言标签，或 `undefined`。

编译器强制执行三条健全性规则：

- 视图绝不能隐藏目标定理、任何含 `sorry` 或失败步骤的节点、自定义公理、本机计算节点，或任何依赖未证明缺口或公理的引理。尝试隐藏时，命令以退出码 2 结束。
- 视图绝不能改变信任类别，或把未证明分支改成绿色。状态类、红色或琥珀色形状、粗边和信任标记始终由 Lean 事实决定。
- 视图隐藏无问题的支撑引理时，编译器跨该节点连接传递依赖边，保留全部公理，使 `checkAxioms` 仍与 `Lean.collectAxioms` 一致，并在图例及 `report.md` 记录隐藏数量。

### 退出码和信任边界

- `0` 表示证明闭合，最多只使用 `propext`、`Classical.choice`、`Quot.sound`。
- `1` 表示审计发现问题：`sorry`、目标定理中的失败步骤、未解决目标、未经检查的本机代码，例如 `native_decide`、`Lean.ofReduceBool`，或自定义公理。
- `2` 表示参数无效、`--view` 导出错误或违反健全性、不支持的 Lean 固定版本、带 `module` 头的文件、定理缺失或有歧义，或 `checkAxioms`、`checkTree` 不变量检查失败。
- `130`、`143` 表示 `SIGINT`、`SIGTERM` 停止运行、终止工作进程组，且不写入任何内容。

策略提取会对包代码执行 elaboration。因此 Lean 图用于解释证明，不能替代独立构建或公理验证关卡。

## 展示图

用 `mermaid` 代码块展示 TLA+ 的 `chart.mmd`；Lean 4 先展示 `lemmas.mmd`，再以 `proof.mmd` 作为可选的深入查看。

TLA+ 图的预算是 500 个状态，以原配置下 TLC 计数为准。超过 500 时，命令只画缺陷路径，没有规则被违反时不写 `chart.mmd`。仍逐项检查规则，`report.md` 给出状态数和各缺陷路径。缩小模型可画完整图。

操作者要求图片，或图太大不便阅读文本时，按 [references/render.md](https://github.com/duo2530/plugins/wiki/Statechart-render) 用 Pele 渲染。除非操作者要求，不用其他渲染器。

## 交付

向操作者提供每张图、对应 Mermaid 文本，以及将文件重新生成到新 `--out` 目录的命令。

- TLA+ 每个缺陷增加一行，包含规则、操作者能理解的规则描述，以及 `report.md` 中的编号路径。说明模型省略的内容和 `--view` 隐藏的步骤。
- Lean 4 先给平实语言的 `lemmas.mmd` 引理图，`proof.mmd` 作为可选深入查看。列出每条未证明路径和 `report.md` 的退出结论，注明 `--view` 隐藏的支撑引理。

TLA+ 模型描述代码时，将每条缺陷路径作为测试或现场复现，逐个动作在真实代码上重放。缺陷未出现时，先视为模型错误，直到证明并非如此。

<!-- navigation -->

## 配套文档

- [references/render.md](https://github.com/duo2530/plugins/wiki/Statechart-render)

[原文配套脚本目录](https://github.com/duo2530/plugins/tree/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/statechart/scripts)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
