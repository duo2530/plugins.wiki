# Bugbot 评论分流

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/poteto-mode/references/bugbot-triage.md`](https://github.com/duo2530/plugins/blob/37d9c327ff9dc3a3bb7cbbea3b2fe91895751c98/pstack/skills/poteto-mode/references/bugbot-triage.md) · 源码版本 `37d9c327ff9d`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

[Babysit](https://github.com/duo2530/plugins/wiki/Poteto-mode-playbooks-babysit) 处理 Bugbot 或自动审阅时使用。不是默认忽略，而是不把每条评论都当作必须改代码。

## 决策标准

- `fix`：合理指出正确性、安全、隐私、丢数据、认证、计费、迁移、幂等、竞态或实际交付行为问题。在最底层拥有代码的 PR 修复，回复 SHA 并解决线程。
- `dismiss`：符合已记录低风险噪声模式，且当前代码背景证明无需改。简短说明后解决线程。
- `ask`：新类型、高严重度、安全隐私数据相关、或含糊，问用户不猜。

不确定就问。跳过质量噪声成本低，漏掉数据安全缺陷不低。

## 新模式格式

```markdown
### <short pattern name>

- Confidence: candidate | recurring | strong
- Skip when: <conditions that must be true>
- Do not skip when: <risk boundaries>
- Example signal: <phrases or code context that identify the pattern>
- Source: <PR/comment URL or short historical note>
```

一两个例子用 candidate，多次真实驳回才 recurring；只有范围窄、反复验证、低风险才 strong。

## 可重复使用的候选模式

### 有意的 UI 或设计系统外观变化

- Confidence：candidate。
- 可跳：描述、截图、设计审阅、周边代码明确此视觉变化，评论只重述共享默认外观改变。
- 不可跳：无障碍、焦点可见、键盘、对比度，或并未有意改变的组件 API 约定。
- 信号：焦点框、按钮大小、间距、共享默认，负责人明确回复 intentional。

### 看不到的上层依赖用法

- Confidence：candidate。
- 可跳：称导出、组件、辅助文件未用，但平台 PR 列表、差异或上下文证实后续 PR 使用。
- 不可跳：不属依赖链、符号是公共 API、或上层用法不可核实。
- 信号：“Exported component is never used”，而确认 used upstack。

### 并行实现中的临时重复

- Confidence：candidate。
- 可跳：为保持新旧路径并行，有意少量重复，旧路径将删、替换或仍在验证。
- 不可跳：影响安全、计费、数据访问、API，或长期共享抽象明显降低风险。
- 信号：significant duplication、duplicated validation logic，负责人解释有意局部或即将删旧。

### 框架或组件不变量已覆盖

- Confidence：candidate。
- 可跳：共享组件、框架约定、类型不变量、权威来源已保证，当前差异或邻近可见。
- 不可跳：仅假定未强制、依赖时序、跨异步状态可能偏离。
- 信号：内浮层缺 max-height，但共享浮层已限视口；本地已验与传递值同一来源。

### 负责人明确延后清理

- Confidence：candidate。
- 可跳：负责人明确已知后续，当前未恶化，非高风险。
- 不可跳：无负责人意见、产品行为中高严重度、推迟会带入新回归。
- 信号：以后处理、最终会删。

### 机器人自行撤回或明确误报

- Confidence：recurring。
- 可跳：正文或后续机器人明确撤回、合规、误报，代理也可本地核实。
- 不可跳：高风险只有人一句无解释的 false positive。
- 信号：命名规则评论正文已说明文件合规。

## 默认询问

安全、隐私、认证、计费、保留期、训练数据、权限边界；高严重度；迁移、模式、幂等、并发、跨系统；以及不改产品意图就能明显降风险的小修，都不能因旧 PR 曾驳回类似评论而自动跳过。

历史上有人驳回过安全数据流评论，不等于团队通用跳过规则，属于负责人判断。

## 近期跟进经验候选

跟进中或结束后追加对团队有用但未成熟的模式，多 PR 证实后提升到上节。

### 手工重实现浏览器原生行为

- Confidence：candidate。
- 可跳：几乎永不。原生 sticky 改 JS 克隆、滚动定位改转发 wheel/touch、绘制遮挡改 mask/clip-path 时，机器人发现逻辑错一直相当可靠。
- 不可跳：wheel deltaMode、触摸平移、边缘滚动链、点击容差、遮罩命中与视觉不一致、observer 与 React 状态竞态，默认修。
- 信号：mask 不影响命中、浮层挡滚轮、忽略 deltaMode、React 更新前 observer 已执行。
- 来源：一个 sticky 遮挡 PR，六轮约十八项，全部修而非驳。

### 声称约定测试与文档偏离，先跑测试

- Confidence：candidate。
- 可跳：绝不跳验证，只需一个命令。PR 的测试用正则、快照固定协议或技能文字，评论称不匹配时，先在最新 SHA 跑。失败是实证，通过是驳回的具体反证。
- 不可跳：本项不是驳回模式，而是验证捷径。多轮后倾向驳回的启发式可能失效，因为早期修复正会修改被固定文字。
- 信号：声称遗漏 pre-fix wait，前轮改过对应文段，最新测试恰在该断言失败。
- 来源：八轮 Bugbot 的文案约定 PR，第七轮问题仍真实，即使前六轮均已解决。

### 同 PR 后续已修的过时安全意见

- Confidence：candidate。
- 可跳：评论称缺授权验证，但最新 SHA 已在后续加固加入确切关卡和测试。
- 不可跳：所指身份下辅助函数为空操作、保护晚于副作用、该身份覆盖缺失。
- 信号：HIGH 缺授权，但最新代码副作用前已有精确检查。
- 来源：webhook PR，加固提交晚于审阅。

### 扩大有意收窄的错误条件会掩盖真错

- Confidence：candidate。
- 可跳：要求把具体 errno、错误码、状态类放宽成兜底，而窄条件表达真实区别。例如 ENOENT 是未安装二进制，不同于命令运行失败；任意非零都重试备用，会把找不到内容、认证过期、网络等真实失败变成备用错误，隐藏原错。
- 不可跳：同类别遗漏，例如 EACCES 也代表二进制不可用、其他传输失败；未处理会丢数据留半状态；或重试幂等且原错仍展示。
- 信号：指责只有 ENOENT 才备用，即使另一工具可用，但此备用本为缺依赖而非操作失败。
- 来源：CLI 重命名 PR，备用只为缺二进制。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Poteto-mode)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
