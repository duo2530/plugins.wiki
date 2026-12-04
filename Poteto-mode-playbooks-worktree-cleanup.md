# 清理工作树和模拟器

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/worktree-cleanup.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

1. 快照审计：记 `df -h /`，运行 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`。默认按 origin/HEAD 判断 MERGED，其他目标用 `-b origin/<branch>`。路径从 git worktree list 获取不手填，避免漏隐藏目录。按大小、年龄、合并、未提交、PR、最近聊天分类建议，慢会话扫描后台运行。
2. 分类只是建议，不是删除许可。置顶和活动聊天才是真实使用依据，从用户或侧栏获取逐项核对。工具曾错把置顶工作树标 safe，置顶集合优先。
3. verify-recent-chat 或存疑项交代理读记录，确认是否置顶、进行中、涉及哪些工作树。后台 arena、复现可能创建侧栏不显示的相邻工作树，同样在用。按 Subagents 选推理级别。
4. 不可逆丢失必须暂停。wip:N 是 N 个已跟踪未提交修改，先展示差异让用户决定。干净树可从分支恢复，未提交丢了就没了。scratch:N 是未跟踪临时内容可删，但报文件名。干净、已合并、不在用可继续；wip、在用要停。
5. 确认后逐路径 `git worktree remove --force <path>`，忽略构建产物导致目录残留才 `rm -rf`，再 git worktree prune。分支仍在，不丢提交。重查 df 和清单。
6. 模拟器通常次大：`xcrun simctl --set testing delete all` 清 XCTestDevices 克隆，`xcrun simctl delete unavailable`，`xcrun simctl runtime list` 后运行 `xcrun simctl runtime delete <id>` 删除旧 runtime。必要时考虑 DerivedData、iOS DeviceSupport、Cursor 的 state.vscdb.backup、snapshots/roots 下曾作为工作区打开的目录，以及 pnpm、uv、brew、yarn 缓存。只清用户未要求保留的缓存。

这是唯一直接删除用户状态、没有代码审阅兜底的流程，上述关卡就是审阅。

**回复：** df 前后及回收空间、删除工作树、每个保留项的一行原因，说明哪个聊天在用或有未提交。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
