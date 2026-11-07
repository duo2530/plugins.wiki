# 搜索笔记

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/create-verification-skill/references/feature-map-example/search.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/create-verification-skill/references/feature-map-example/search.md) · 源码版本 `6b0300214a09` · [Issue #13](https://github.com/duo2530/plugins/issues/13)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

用户可按标题或正文查找笔记、查看匹配笔记，并区分没有匹配与搜索不可用。

## Sub-features

- `search-open`：从每个支持的浏览器入口打开搜索。
- `search-match`：返回标题和正文匹配，不修改笔记数据。
- `search-open-result`：在编辑器打开结果。
- `search-empty`：无匹配时显示完整空状态。
- `search-clear`：清除查询，恢复最近笔记视图。
- `search-cli`：从终端返回同样的匹配笔记。

## How to get to it (user POV)

- 选择浏览器工具栏的 `Search` 按钮。
- 焦点不在可编辑字段时，在浏览器按 `/`。
- 在终端运行 `notes search <query>`。

## Driving it with control-notes

Preconditions:

- Notes 在 `http://127.0.0.1:4173` 正常运行。
- 临时数据目录包含 `Quarterly plan` 笔记，正文为 `Draft budget`。
- `control-notes doctor` 报告预期 URL 和数据目录。

- **工具栏入口。** 选择 `Search`。运行 `control-notes browser click --role button --name "Search"`。出现 `Search notes` 对话框，焦点在搜索框。
- **键盘入口。** 关闭对话框，聚焦页面，按 `/`。运行 `control-notes browser press --key "/"`。出现同一对话框，页面不插入斜杠。
- **标题匹配。** 输入 `quarterly`。运行 `control-notes browser fill --role searchbox --name "Search notes" --value "quarterly"`。`Search results` 列表包含 `Quarterly plan`，不包含 `Grocery list`。
- **正文匹配。** 改查 `budget`。运行 `control-notes browser fill --role searchbox --name "Search notes" --value "budget"`。仍显示 `Quarterly plan`，并包含正文匹配摘录。
- **打开结果。** 选择 `Quarterly plan`。运行 `control-notes browser click --role link --name "Quarterly plan"`。对话框关闭，编辑器标题为 `Quarterly plan`。
- **空状态。** 重新打开搜索，输入 `volcano`。运行 `control-notes browser fill --role searchbox --name "Search notes" --value "volcano"`。搜索完成后显示 `No matching notes` 状态。
- **清除查询。** 选择 `Clear search`。运行 `control-notes browser click --role button --name "Clear search"`。搜索框为空，`Recent notes` 区域替代结果列表。
- **CLI 匹配。** 在终端搜索。运行 `control-notes cli -- notes search "quarterly" --format json`。退出码为 `0`，标准输出包含一个标题为 `Quarterly plan` 的对象。
- **CLI 无匹配。** 搜索不存在的值。运行 `control-notes cli -- notes search "volcano" --format json`。退出码为 `0`，标准输出为 `[]`。
- **证明。** 捕获有匹配结果的状态。运行 `control-notes browser snapshot --aria --path artifacts/search/results.aria.txt` 和 `control-notes browser screenshot --path artifacts/search/results.png`。两个产物都能识别 Notes、查询词和 `Quarterly plan`。

## Gotchas

- 编辑器或搜索框有焦点时按 `/` 会输入文字，不会打开搜索。
- 结果在短暂防抖后更新。等待结果列表或空状态，不用固定时长睡眠。
- 除非启用 `Include archived`，否则排除归档笔记。
- CLI 默认输出供人阅读的文字。稳定断言使用 `--format json`。
- 打开结果会改变浏览器状态。验证另一个查询前重新打开搜索。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Create-verification-skill)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
