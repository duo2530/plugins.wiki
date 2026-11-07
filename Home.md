# pstack 中文文档

本 Wiki 提供 pstack 的简体中文译文。下列 12 个翻译 Issue 对应的 28 份源文档已翻译并校对，包括主文、直接配套参考文档和提示词。

本批译文对应源码版本 `6b0300214a09fd6029cfb7077043125758cd1fd2`（2026-11-08 核对）。每页标注原文路径和 Issue。模型名、命令、参数、路径和结构标签保留原文；英文写作规范中的英文词例保留，解释翻译为中文。未列入本批范围的指南、技能、脚本和其他文档链接指向固定版本原文。

## 主文档

| Issue | 中文文档 | 内容 |
|---|---|---|
| [#1](https://github.com/duo2530/plugins/issues/1) | [README](https://github.com/duo2530/plugins/wiki/README) | pstack 介绍、安装、用法、技能索引与原则 |
| [#3](https://github.com/duo2530/plugins/issues/3) | [Why](https://github.com/duo2530/plugins/wiki/Why) | 设计原因调查与证据置信度 |
| [#4](https://github.com/duo2530/plugins/issues/4) | [TDD](https://github.com/duo2530/plugins/wiki/TDD) | 先失败后通过的缺陷回归验证 |
| [#5](https://github.com/duo2530/plugins/issues/5) | [Recall](https://github.com/duo2530/plugins/wiki/Recall) | 恢复近期工作上下文 |
| [#6](https://github.com/duo2530/plugins/issues/6) | [Sharpen](https://github.com/duo2530/plugins/wiki/Sharpen) | 深化任务提示词 |
| [#7](https://github.com/duo2530/plugins/issues/7) | [Show-me-your-work](https://github.com/duo2530/plugins/wiki/Show-me-your-work) | 可审阅的决策记录 |
| [#8](https://github.com/duo2530/plugins/issues/8) | [Statechart](https://github.com/duo2530/plugins/wiki/Statechart) | TLA+ 模型检查与 Mermaid 状态图 |
| [#9](https://github.com/duo2530/plugins/issues/9) | [Swarm](https://github.com/duo2530/plugins/wiki/Swarm) | 并行执行与汇总 |
| [#10](https://github.com/duo2530/plugins/issues/10) | [Teach](https://github.com/duo2530/plugins/wiki/Teach) | 结合 how 与 why 讲清原理 |
| [#11](https://github.com/duo2530/plugins/issues/11) | [Technical-writing](https://github.com/duo2530/plugins/wiki/Technical-writing) | 分层技术写作标准 |
| [#12](https://github.com/duo2530/plugins/issues/12) | [Unslop](https://github.com/duo2530/plugins/wiki/Unslop) | 去除 AI 写作痕迹 |
| [#13](https://github.com/duo2530/plugins/issues/13) | [Create-verification-skill](https://github.com/duo2530/plugins/wiki/Create-verification-skill) | 生成项目内验证技能与功能映射 |

## 配套参考文档

### Why 调查指南与提示词

- [epistemics.md](https://github.com/duo2530/plugins/wiki/Why-epistemics)
- [investigator-prompt.md](https://github.com/duo2530/plugins/wiki/Why-investigator-prompt)
- [source-playbook.md](https://github.com/duo2530/plugins/wiki/Why-source-playbook)
- [synthesizer-prompt.md](https://github.com/duo2530/plugins/wiki/Why-synthesizer-prompt)
- [sources/code-archaeology.md](https://github.com/duo2530/plugins/wiki/Why-code-archaeology)
- [sources/databricks.md](https://github.com/duo2530/plugins/wiki/Why-databricks)
- [sources/datadog.md](https://github.com/duo2530/plugins/wiki/Why-datadog)
- [sources/incident-postmortem.md](https://github.com/duo2530/plugins/wiki/Why-incident-postmortem)
- [sources/linear.md](https://github.com/duo2530/plugins/wiki/Why-linear)
- [sources/notion.md](https://github.com/duo2530/plugins/wiki/Why-notion)
- [sources/sentry.md](https://github.com/duo2530/plugins/wiki/Why-sentry)
- [sources/slack.md](https://github.com/duo2530/plugins/wiki/Why-slack)

### Statechart 渲染

- [render.md](https://github.com/duo2530/plugins/wiki/Statechart-render)

### 验证技能示例

- [feature-map-example/README.md](https://github.com/duo2530/plugins/wiki/Create-verification-feature-map)
- [feature-map-example/create-note.md](https://github.com/duo2530/plugins/wiki/Create-verification-create-note)
- [feature-map-example/search.md](https://github.com/duo2530/plugins/wiki/Create-verification-search)

## 已有 How 译文

以下页面沿用本次工作前的译文，未计入上述 28 份文档：

- [How 主文](https://github.com/duo2530/plugins/wiki/how%E2%80%90SKILL.md)
- [解释代理提示词](https://github.com/duo2530/plugins/wiki/how%E2%80%90references%E2%80%90explainer%E2%80%90prompt.md)
- [探索代理提示词](https://github.com/duo2530/plugins/wiki/how%E2%80%90references%E2%80%90explorer%E2%80%90prompt.md)

## 维护译文

更新时对照各页固定源码版本检查差异，同步正文与配套文件，复核代码块和链接，再更新版本标注。页面中的第一人称观点属于原作者。原项目采用 MIT 许可证，见 [原项目说明](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/README.md#license)。
