# Unslop：去除 AI 写作痕迹

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/unslop/SKILL.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/unslop/SKILL.md) · 源码版本 `37d9c327ff9d` · [Issue #12](https://github.com/duo2530/plugins/issues/12)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: unslop
description: "去除任何文字中的 AI 写作痕迹。"
disable-model-invocation: true
```

编辑文字，去除 AI 写作模式。扫描以下模式并重写，保留原意，符合预期语气。

规则编号是供其他技能引用的稳定标识。删除规则后保留编号空缺。

3. 不要添加没有新事实的尾随 "-ing" 短语，如 "highlighting..."、"ensuring..."。
5. 不用模糊归因，如“专家认为”。说出来源，否则删除。
7. 不用 AI 常见词：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。
8. 用 "is" 或 "has"，不用 "serves as"、"stands as"、"boasts"、"features"。
9. 不用“不只是 X，更是 Y”，直接说要点。
10. 不要硬凑三个观点。
11. 每个事物只用一个名称，重复也没关系。
12. 除非 X、Y 确实处于同一尺度上，否则不用“从 X 到 Y”。
13. 不用长破折号、短破折号或连字符充当破折号，也不要改用括号替代。用句号或逗号。
14. 冒号只放在列表或示例前，绝不放在句中连接分句。
15. 不要把每个专有名词或缩写都加粗。
16. 不用只是重复本行内容的粗体标签和冒号，如“**性能：** 性能提升了……”。以句号结尾且提供新信息的粗体引导语可以保留。
17. 英文标题使用句首大写。
18. 不用装饰性表情符号。
19. 使用直引号。
20. 不用聊天机器人套话，如“希望这有帮助”“如果需要，请告诉我”。
22. 不以赞美或附和开头，直接回应。
23. 删赘语。将 "in order to" 改为 "to"，删除 "it is important to note that"。
24. 最多保留一个限定词："may"。
25. 不用泛泛结论，陈述具体计划或事实。
26. 不用抽象隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel。改用具体词。
27. 说清作用，不描述感觉。给出机制或数字。如果一句话可以原封不动放进另一个项目的文档，就删除。
28. 每句一个想法。读者需要重读的句子要拆开。
29. 使用主动语态。除非执行者未知或不重要，否则明确执行者。
30. 删除副词，或改用更有力的动词。给出数字。
31. 使用朴素词，如用 "use"，不用 "utilize" 或 "leverage"。
32. 有字面表达时，不用隐喻、格言、代码拟人化或比喻性动词。
33. 写完整句子，保留冠词和动词。将箭头和缩写展开为文字。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
