# 代码考古：Git 与仓库内容

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/why/references/sources/code-archaeology.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/why/references/sources/code-archaeology.md) · 源码版本 `6b0300214a09` · [Issue #3](https://github.com/duo2530/plugins/issues/3)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

## 来源包含什么

- 提交历史：消息、日期、作者、差异。
- PR 描述、审阅评论、讨论串，通过 `gh` 获取。
- 行内代码注释、TODO、FIXME、弃用说明。
- 仓库保存的架构决策记录 ADR。
- 测试，其名称和断言常表达促成改动的边界情况。
- 同次提交修改的相关文件，可作为共同变更信号。
- 仓库中的 CHANGELOG 和发布说明。
- 提交消息和 PR 正文中的问题或工单 ID。

这是与代码直接关联、最完整也最可信的来源。凡进入仓库的内容，理应都能在这里找到。

## 如何搜索

扩展初始提交列表：

```bash
# 跨重命名追踪历史
git log --follow --oneline -- <file>

# Pickaxe：添加或删除指定原文的提交
git log -S '<exact_string_from_code>' -- <file>

# 按模式匹配
git log -G '<regex>' -- <file>

# 每行由谁在何时写入
git blame -L <start>,<end> <file>

# 单次提交的完整差异
git show <hash>

# 两个版本之间影响该文件的提交
git log <old>..<new> -p -- <file>
```

查找其他文档：

```bash
# ADR 常放在 docs/adr/ 等目录
rg -l -i 'architecture.decision' --glob '*.md'

# 目标附近的 TODO 与 FIXME
rg -n -C2 '(TODO|FIXME|HACK|XXX|NOTE)' <target_file>

# 相关测试
rg -l '<symbol>' --glob '*test*'
```

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
