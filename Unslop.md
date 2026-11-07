# Unslop：去除 AI 写作痕迹

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/unslop/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/unslop/SKILL.md) · 源码版本 `6b0300214a09` · [Issue #12](https://github.com/duo2530/plugins/issues/12)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: unslop
description: "去除任何文字中的 AI 写作痕迹。"
disable-model-invocation: true
```

编辑文字，去掉 AI 常见写法。扫描以下模式后改写，保留含义并匹配预期语气。

## 检测并修正的模式

规则编号是其他技能引用的稳定 ID。删除规则后保留编号空缺。

### 内容

3. **空泛的 -ing 短语。** 例如“highlighting...”“ensuring...”“reflecting...”“showcasing...”“fostering...”。删除，或用真实来源补充具体内容。
5. **模糊归因。** 例如“专家认为”“行业报告表明”“有批评者主张”。指出来源，或删除。

### 语言

7. **AI 偏好词汇。** Additionally、crucial、delve、enduring、enhance、fostering、garner、interplay、intricate、landscape（抽象用法）、pivotal、showcase、tapestry（抽象用法）、testament、underscore、vibrant。改成平实词语。
8. **花哨地表达“是”。** 例如“serves as”“stands as”“boasts”“features”。直接说“是”或“有”。
9. **“不只是 X，更是 Y”。** 直接陈述要点。
10. **强凑三项。** 不把观点硬凑成三组，有几项就写几项。
11. **轮换同义词。** 一段里交替用“主人公”“主角”“核心人物”“英雄”指同一个人。选一个，重复使用。
12. **虚假的范围。** X 与 Y 不在有意义的同一尺度上，却写“从 X 到 Y”。直接列主题。

### 风格

13. **过度使用长破折号。** 完全避免。仅使用句号或逗号，不用括号、短破折号或连字符替代。一个意思需要分隔时，就结束句子或使用逗号。
14. **过度使用冒号。** 列表或示例前可以用，不作句中连接器。例如“如果你来自传统自动化：不要注册事件处理器，而要描述条件”，冒号没有作用。去掉比较框架，让要点独立成立：“用自然语言描述调度器触发的条件最合适。”含义相同，无需依赖标点支撑。
15. **过度加粗。** 不给每个专有名词或缩写加粗。
16. **列表项里的行内标题。** 典型特征是粗体标签加冒号，然后重复标签：“**性能：** 性能得到提升……”。改为正文。粗体引导语以句号结束、点明条目，后面提供新信息则可以，例如“**TypeScript 中的模式。** 表定义在一个文件里。”
17. **标题式大小写。** 英文标题使用句首大写。
18. **装饰性表情。** 从标题和列表中删除。
19. **弯引号。** 使用直引号。

### 聊天表达痕迹

20. **聊天机器人套话。** “希望这有帮助！”“如果需要请告诉我”“当然！”“没问题！”“找到铁证了！”直接删除。
22. **奉承语气。** “好问题！”“你完全正确！”直接回应内容。

### 冗余

23. **空话短语。** “In order to”改为“To”，“Due to the fact that”改为“Because”，删除“It is important to note that”。
24. **过度保留语气。** “could potentially possibly be argued that it might”改为“may”。
25. **泛泛结论。** 例如“未来一片光明”。改为具体计划或事实。

### 术语

26. **抽象比喻名词。** Substrate（基础）、wedge、wedge in（添加）、vector（方式或方法）、locus、vantage、nexus、作为名词的 primitive、比喻用的 harness、如“API surface”中的 surface、bedrock、比喻用的 scaffolding、modality、paradigm、gold-plating（超出任务需要）、比喻用的 ratchet（改成实际机制名，或“只会收紧的限制”）、用 evacuate 表示移动代码（改为 move out）、endgame（最后阶段）、north star、flywheel。这些词看似技术化，通常都有更具体、更平实的替代词。使用具体词。

### 平实表达

27. **说它做什么，不说它给人的感觉。** “数据库触手可及”“读得懂的 SQL”“跟随模式的类型”只描述感觉。改为机制或数字：“`.toSQL()` 返回实际发送给数据库的字符串”“列重命名会导致构建失败”。问这句话让读者做什么或知道什么，再把答案写出来。如果无法改写为具体指令、事实或数字，就删掉。再检查：若这句话原封不动放到其他项目文档也成立，它没有说明本项目的特点，删掉。
28. **缩短或拆开密集句子。** 读者需要回头才能理解时，拆成两句或删除从句。一句一个意思。
29. **主动语态。** 优先使用。发现“is/are/was/were + 过去分词”时，写明执行者。例如“queries are validated”改为“the compiler validates queries”，“the file is parsed by the loader”改为“the loader parses the file”。仅在执行者未知或确实无关时使用被动语态。
30. **删除副词，或换更有力的动词。** “runs quickly”改为“is fast”或具体数字，“significantly improves”改为测得的变化量。副词在支撑弱动词时，说明动词选错了。
31. **优先使用平实词。** “utilize”“leverage”改为“use”，“facilitate”改为“help”，“numerous”改为“many”，“in the event that”改为“if”。花哨同义词很少更清楚。
32. **刻意雕琢的文风。** 有直白说法却使用比喻和修辞，例如格言“wire it or delete it”、为效果而写的片段句、拟人化代码“计划握着它”、比喻动词“搭车随行”“立足于”、固定框架套话。“值得拧的旋钮”改为“值得调整的参数”。直接表达本意。比喻名词见规则 26。
33. **过度压缩。** 省略冠词、没有动词的片段、符号语言和缩写，会迫使读者解码。例如“Parser rejects bad date → exit 2, no write”改为“解析器拒绝无效日期，以代码 2 退出，不写入任何内容”。使用有冠词和动词的完整句子，把箭头和缩写展开成文字。

<!-- navigation -->

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
