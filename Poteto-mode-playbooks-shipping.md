# Shipping：验证后合并

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/playbooks/shipping.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/playbooks/shipping.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

**你对合并成果负责。每 PR 独立验证，只合并从根开始连续通过的部分，合并过程中不要任意改动依赖链。**

1. **先确定平台，再逐 PR 独立验证。** 默认 `gh`，Origin 可用且可解析仓库时统一 `origin pr`，否则记录回退，不要求 Graphite（`gt`）。每 PR 一个未参与编写的 Cursor 云代理，使用匹配的控制技能，例如 cursor-team-kit 的 `control-ui`、`control-cli`，按用户方式比较父版本和当前分支头，在 PR 发布 `PASS`、`PASS+NOTES`、`FAIL`。作者只会核查自己意图，不算独立结论；CI 与机器人批准也未实际模拟用户，不算。
2. **只合并从底部连续验证通过的部分。** 从最低未合并 PR 往上，遇首个无 PASS、PASS+NOTES 就停，之前构成可合并连续段，顶部是上限。上方虽验证但下方未验证，仍要等。若分支既不含也不需要下方代码，可移主干独立交付，但必须重新验证，因为旧结论包含主干没有的下层代码。
3. **确认结论仍对应代码。** 变基链会改变上层 SHA，却未必使检查失败。旧结论与当前分支头先比较 `git patch-id`。只有测试、文档、lint 配置变化时，若该验证线在两 SHA 构建结果除噪声外相同，可保留结果。噪声指同一旧 SHA 连构两次也有的差异，或内嵌提交 SHA。逐类说明文件，供复核。变化自身仍须新检查和审阅，旧结论没见过它。开发服务器等无构建产物的验证线无法证明相同，必须重跑；其他偏离同样重新验证。
4. **自底向上，每次一个。** 合并连续段最低未合并项，用 `origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。Origin 普通命令也会合并目标以下全部；GitHub 若 base 仍是父分支，就合进父分支而非主干。用 `origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName` 回读，命令成功可能只排队，启用自动合并也不等于已合并。真正交付须 merged 且 base 是主干。仅结论覆盖当前分支头时启用 `--auto`，否则它可能自动合并未验证的新 SHA。合并后，把以已合并分支为 base 的下一 PR 改到主干，用 `origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`，将补丁移至合并结果并 `--force-with-lease` 推送。结论覆盖补丁而非提交，按第 3 步决定是否保留，检查通过且结论有效后才合并。
5. **合并期间不扰动依赖链。** 仅允许第 4 步移动下一 PR，因为平台合并的是当时分支和基准内容，不管结论。GitHub 在 `/loop` 下使用 `scripts/watch-pr/watch-pr --queued-stack`，直到监视器在上限报告 `COMPLETE`。用 `--stack-prs` 按自底向上顺序传入本轮 PR 编号，每次重启监视器都传入相同列表。Origin 每次 `origin pr checks <pr> --watch` 返回，就 `origin pr view <pr> --checks` 回读，到上限已合并。父项合并后 base 自动移主干是预期，不修它。停滞先查原因再改。
6. **到上限即停。** 扩展段必须回第 1 步获取新结论。

**回复：** 验证段与上限、每 PR 结论及验证者、实际合并及确认方式、下个缺口需要什么。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
