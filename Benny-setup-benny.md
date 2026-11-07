# 设置 Benny

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/automations/benny/skills/setup-benny/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny/skills/setup-benny/SKILL.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

```yaml
name: setup-benny
description: 配置 Benny 并准备分流、复现自动化。安装 Benny，或修改 Slack、跟踪器、仓库、路由、控制、模型、预算时使用。
disable-model-invocation: true
```

Benny 是 pstack 中默认未启用的自动化包。插件清单只暴露常规技能根，本文件和两个操作文件不是斜杠技能。

用户让 Cursor 阅读 `FOR_AGENTS.md` 进入设置。引导先把整包复制到目标仓库，再直接读取 `.cursor/automations/benny/skills/setup-benny/SKILL.md`。需要外部配置和两个真实 Cursor 自动化。

用户未明确要求，不创建或更新自动化。秘密值不放插件文件、提示词或已提交配置。

## 1. 复制包并启用共享技能

询问 Benny 配置、调用内置 `/automate` 前先完成。询问运行自动化的仓库。源是包含 FOR_AGENTS.md 的目录，目标为 `<target-repository>/.cursor/automations/benny/`。

目标缺失则创建；所有源文件按相对路径复制；保留目标独有文件，不删除无关文件；用户配置、功能和路由映射留包外，绝不覆盖；源管理文件与目标不同则查看差异并合并，不丢本地修改，所有权不明先问；确认目标有入口、本设置、两个操作文件、引用和模板。从目标读本文件时视为已复制，但仍验证。

合并目标 `.cursor/settings.json`，目录缺失则创建：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

保留无关顶层项、其他插件；已有 plugins.pstack 只改 enabled。JSONC 保留注释与合法语法，编辑后校验。

重载项目或开根于目标的新代理，确认项目范围能解析 `how`、`why`、`tdd`、`unslop`、`principle-separate-before-serializing-shared-state`、`principle-minimize-reader-load`、`principle-guard-the-context-window`、`principle-sequence-verifiable-units`、`principle-fix-root-causes`、`principle-prove-it-works`。当前会话已加载或用户级插件不算，必须证明新代理从项目设置收到 pstack。项目插件不可用或依赖缺失就停并说明。

Benny 文件直接读取，不加入清单，不期待出现在斜杠列表。告诉用户启用前须提交设置、包及引用的无秘密配置，未要求不代提交。通过后，真实提示词只引用已提交稳定仓库相对路径，不嵌缓存路径、不复制正文。

## 2. 适配配置

读取复制的 `../../templates/configuration.example.yaml`、`../reproduce-and-fix-issues/references/feature-map.example.md`，在包外建用户副本，例如 `.cursor/benny/configuration.yaml`、`.cursor/benny/feature-map.md`、`.cursor/benny/routing.md` 或 `~/.config/benny/` 下对应文件。

每个允许复现的用户功能一节，只写用户视角，不固定实现细节和当前代码路径。不改示例，刷新仅经冲突审阅改源管理文件，不碰用户副本。

新检出需要读取时，优先同仓库已提交、无秘密文件；否则把所需值转述进提示词。只有内置 automate 确认文件已在运行仓库提交后才能引用。所有线上引用用稳定仓库相对路径，不用插件源或缓存。

## 3. 必需选择

询问或确认来源 Slack 频道、可选运维频道、仓库 URL 和默认分支、分流身份或 Slack 用户 ID、跟踪器类型团队项目标签接收状态、适配技能或 MCP 动作、可选路由路径、必需控制技能、必需用户功能映射、状态表情字符串、PR URL 格式、轮询努力预算，以及分流复现代码媒体各模型。

模型只用用户 Cursor 选择器或支持列表实际存在的标识，不猜、不沿用私有默认。来源频道、分流身份、仓库、跟踪适配器、控制技能、功能映射必须明确，否则设置失败。保存前用 **unslop** 处理名称、描述和提示词连接内容。

## 4. 集成能力

分流需要读来源频道线程、线程回复、媒体附件元数据与下载，以及跟踪器搜索读取创建更新。复现需要读来源线程、线程回复、可选运维发帖编辑、仓库历史、草稿 PR 创建和控制适配技能。

优先 Cursor Slack 动作。可选 `BENNY_SLACK_BOT_TOKEN` 仅补单状态编辑或附件下载等窄缺口，存秘密管理器或环境，不放 YAML。不用未文档化端点。

## 5. 路由映射

需要转路由或提醒负责人时，复制 `../triage-issue-reports/references/routing.example.md` 到包外，用公开或组织内部值替换占位。提醒默认关，只允许已配置功能负责人或强证据指向的回归作者。未配置路由则可分类，但不猜目的地或负责人。

## 6. 控制适配器

读 `../reproduce-and-fix-issues/references/control-adapter.md` 和完成的映射，确认启动应用、真实 UI 导航全部映射功能、按声明动作操作状态、不强制结果地检查、截图、启停录屏、清理进程临时数据。缺能力则复现自动化保持关闭，不得假称复现。

## 7. 准备自动化

询问首次创建还是配置已有。两种都以复制包 `../../FOR_AGENTS.md` 为主要意图来源，理解双触发、工具、指令、结果和共享规则。

### 首次创建

一次一个。先读对应复制模板作为辅助，结合入口和完成配置写完整自然语言请求；提示每次读取精确已提交操作文件，稳定相对路径、不复制正文。读取并遵循内置 **automate**，让它发现 Slack、仓库、集成，确认包与配置同仓库已提交，展示草稿表、获批、询问就绪并打开编辑器。一个编辑器交接完成后再下一个。

分流意图必须包含：名 `benny-triage`；每次读 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`；来源新顶层报告触发；读触发线程、只在线程回复；配置跟踪集成；分类、证据、原因、查重，仅清晰新缺陷建单；结尾配置的 `[benny:bug]`、`[benny:performance]`、`[benny:other]` 之一和可选 URL；不发来源根帖。

完成分流交接后，复现意图包含：名 `benny-reproduce`；每次读 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`；同来源新顶层报告触发；配置仓库分支；线程读写；PR、跟踪、控制、功能映射要求，未确认合格已提交文件时转述用户路径状态；先等可信标记；真实 UI 两次确切复现并取证；已有修复只验证；确认后才可选有界修复，证明检查通过后草稿 PR；不发来源根帖。

不重复 automate 负责的发现、完整性、认证、草稿审阅、批准、就绪、编辑器交接。

### 已有自动化

内置 automate 只创建，不用它搜索、检查、更新已有项。完成配置路由控制功能验证后，给用户编辑清单。

分流更新名称描述、直接读取操作文件指令、触发频道、线程读回复、跟踪集成、转述分流规则与标记。复现更新名称描述、直接读操作文件、同触发频道、仓库分支、线程读回复、PR 动作、跟踪控制功能要求、标记等待证据验证有界修复规则。让用户在各自 Automations 编辑器更新，不创建替代或重复。

### 创建边界

绝不直接调用自动化后端服务工具，不用携带草稿字段的浏览器 URL，不构造 Cursor 协议深链。新建只经内置 automate 审阅后的编辑器交接。编辑器保存后线程安全测试通过前，两项都不启用。

## 8. 测试线程安全

用测试频道或无害报告。先确认设置、包、引用的无秘密配置均已提交到自动化检出分支，两个提示都指向精确操作文件。任一失败就停，说明仍不能启用。

验证七项：分流保存根 `thread_ts` 并恰好一个回复；包含一个配置标记；复现只信配置身份；坐标始终不变；无来源根消息；子代理无法 Slack 写；坐标缺失、父消息删除、预检失败时，无消息也无工单。全部通过才启用正常流量。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
