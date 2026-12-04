# Notes 验证映射

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/create-verification-skill/references/feature-map-example/README.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/create-verification-skill/references/feature-map-example/README.md) · 源码版本 `37d9c327ff9d` · [Issue #13](https://github.com/duo2530/plugins/issues/13)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

本目录是持续维护的 Notes 用户行为验证依据。操作应用前先读索引，再按对应功能文件执行。

## 基线前提

- 用临时数据目录在 `http://127.0.0.1:4173` 启动 Notes。
- 设置 `NOTES_DATA_DIR=/tmp/notes-verify-$RUN_ID`，避免并发执行共享状态。
- 预置标题为 `Quarterly plan` 和 `Grocery list` 的笔记。
- 将 `control-notes` 与 `notes` CLI 加入 `PATH`。
- 运行 `control-notes doctor`，要求 URL、数据目录和构建版本符合预期。
- 绝不操作并非由本次验证启动的实例。

## 操作约定

- 除非前提另有说明，每个流程都从基线状态开始。
- 优先使用 ARIA 角色与无障碍名称，而非 CSS 选择器或 DOM 位置。
- 所有命令按字面执行。引号内名称和标志保持不变。
- 浏览器操作使用 `control-notes browser`。
- 终端操作使用 `control-notes cli -- <command>`。
- 修改后恢复预置数据。清理时不得删除证明产物。

## 证明与跳过报告

- 捕获用户动作和结果，而非只捕获最终画面。
- UI 证据包括 ARIA 快照和截图，并能看出应用身份。
- CLI 证据包括命令、标准输出、标准错误和退出码。
- 修改证据包括通过第二个只读视图确认存储值。
- 每个产物记录功能 ID 与所用入口。
- 无法到达的路径，报告尝试过的命令及未满足的前提。
- 不得把跳过的入口说成已通过另一条路径验证。

## 功能条目约定

每个功能文件以 H1 标题和一段用户可见行为描述开头，之后恰好四个 H2，按如下顺序：

1. `Sub-features`：列出简短 ID，每项行为一行。
2. `How to get to it (user POV)`：列出每个用户入口。
3. `Driving it with <harness>`：从 `Preconditions:` 开始，用带标签的列表项将用户动作、精确命令和可观察结果配对。
4. `Gotchas`：列出可能浪费时间或导致验证无效的陷阱。

不要把实现细节写入映射。只写用户路径、稳定定位方式、必需状态、命令及可观察证明。

## 功能

- [创建笔记](https://github.com/duo2530/plugins/wiki/Create-verification-create-note)：覆盖浏览器与 CLI 创建、取消、持久化和清理。
- [搜索笔记](https://github.com/duo2530/plugins/wiki/Create-verification-search)：覆盖工具栏、键盘和 CLI 搜索，以及匹配、空结果和清空状态。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Create-verification-skill)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
