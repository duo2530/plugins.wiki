# Reflect：把经验沉淀为技能修改

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/reflect/SKILL.md`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/reflect/SKILL.md) · 源码版本 `bf0c7cd80abd`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: reflect
description: 对当前会话并行启动三个审阅子代理，提炼可长期使用的经验，并将每项对应到已有技能的具体修改。用户说 reflect 时使用。
disable-model-invocation: true
```

从当前对话提取持久经验，转成技能修改。用户说 reflect 或 `/reflect` 时触发。对话简单、无关，或现有技能已覆盖且父代理正确遵循时跳过；一次性情况不算经验。

## 1. 定位当前会话记录

在系统提示指定的 `agent-transcripts/` 中找本对话，不跨 `~/.cursor/projects/*/`，避免读取其他工作区私密聊天。

```bash
ls -t <agent-transcripts>/*.jsonl <agent-transcripts>/*/*.jsonl <agent-transcripts>/*/subagents/*.jsonl 2>/dev/null | head -10
```

覆盖旧平面、当前嵌套、子代理三种布局。读取候选首行，选 `message.content[0].text` 含开场用户提示的文件；均不匹配则提供精简会话摘要。

## 2. 并行启动三名审阅代理

同消息三个 `Task`，`subagent_type: generalPurpose`、`readonly: false`。审阅需 MCP 查询会话引用的工单、聊天和遥测，readonly 会剥离权限。

各角色读取 `pstack-models.mdc`，缺规则或角色行用默认；`auto`、`inherit-parent` 省略 `model`。Task 拒绝标识则用默认并说明；默认也拒绝，选错误消息中同系列最接近有效标识。按 **poteto-mode** 选择推理和速度。

| 视角 | 角色行 | 默认模型 | 提示词 |
|---|---|---|---|
| 判断 | `reflect judgment, divergent, synthesizer` | `claude-opus-5-5-xhigh` | `references/judgment-reviewer.md` |
| 工具 | `reflect tooling` | `claude-opus-5-5-high-fast` | `references/tooling-reviewer.md` |
| 发散 | `reflect judgment, divergent, synthesizer` | `claude-opus-5-5-xhigh` | `references/divergent-reviewer.md` |

模板原样传入，仅替换指定位置的会话路径或摘要。结果直接在 Task 回复正文返回。

## 3. 综合

一个 `generalPurpose` Task，读取 `reflect judgment, divergent, synthesizer`，默认 `claude-opus-5-5-xhigh`，`readonly: false`，通过 MCP 抽查引用。原样传 `references/synthesizer.md`，指定处内联各审阅完整输出，返回 Accepted、Rejected、Backlog。

## 4. 检查能否结构化强制

Accepted 中适合由 lint、脚本、元数据标志、运行时检查更可靠实施的，移到 Backlog，参见 **encode-lessons-in-structure**。

## 5. 应用

展示完整 Accepted、Rejected、Backlog，明确批准后才应用 Accepted。用户可选子集并调整分流。技能影响组织未来所有代理，不自动应用。

Backlog 无需等待，提交到团队 devex 或待办跟踪器；仅 Accepted 等待批准。

不改 `plugins/cache/`。批准前展示目标 `.cursor/skills/<skill>/` 或 `~/.cursor/skills/<skill>/`；批准后复制技能目录再修改，不开 PR、不推送。

严格按获准条目的 Routing：一行规则、句子收紧、过时事实等小改由父代理做；新节、新模式表、约十行以上等实质修改，交 Cursor 内置 `create-skill`，执行草稿、测试、迭代；`tune description: <skill path>` 运行描述优化；`new skill via create-skill: <kebab-name>` 交其创建，不自行发明结构。

环境有 SKILL.md 校验器时，对所有修改技能运行后再宣布完成。

## 6. 用户总结

不用前言，简列已应用修改及路径、少见的新技能及路径、已提交 devex 的待办标题与标签、每项驳回及综合代理理由，各一行。

<!-- navigation -->

## 配套文档

- [references/divergent-reviewer.md](https://github.com/duo2530/plugins/wiki/Reflect-references-divergent-reviewer)
- [references/judgment-reviewer.md](https://github.com/duo2530/plugins/wiki/Reflect-references-judgment-reviewer)
- [references/synthesizer.md](https://github.com/duo2530/plugins/wiki/Reflect-references-synthesizer)
- [references/tooling-reviewer.md](https://github.com/duo2530/plugins/wiki/Reflect-references-tooling-reviewer)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
