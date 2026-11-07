# 创建验证技能

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/create-verification-skill/SKILL.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/create-verification-skill/SKILL.md) · 源码版本 `6b0300214a09` · [Issue #13](https://github.com/duo2530/plugins/issues/13)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->


```yaml
name: create-verification-skill
description: "生成项目内的验证技能，像用户一样操作真实应用，适用于任何语言、框架或平台。用于 /create-verification-skill、‘为这个仓库创建一个控制技能’，或项目还没有通过脚本证明 UI、CLI、服务行为的方法时。"
disable-model-invocation: true
```

每个严肃项目都需要一种脚本化方式，操作真实应用并证明行为：启动应用、像用户一样使用功能、捕获证据。本技能按仓库特点生成项目内技能（`.cursor/skills/verify-<app>/`）。生成内容的读者是下一个代理，而非人类：它可能从未见过应用，却要在任务中途第一次读这些说明。

## 1. 调查仓库，而非盘问用户

从代码库回答下列问题，只询问无法观察到的信息：

- **交互入口。** 用户实际接触什么？Web UI、CLI 或 TUI、桌面应用、API、移动应用，还是库？仓库可能有多个，选主要入口并注明其余。
- **运行。** 如何本地启动？优先采用仓库已有开发命令，例如包脚本、Makefile、README 快速开始。记录端口、环境变量、初始数据和认证。
- **操作。** 代理如何程序化交互？先找现有工具，例如 Playwright 或 Cypress 测试、expect 脚本、PTY 辅助工具、可用 curl 调用的端点、调试端口；再考虑通用方案：Web 和 Electron 用浏览器或 CDP，CLI 和 TUI 用 tmux 或 PTY，服务用普通 HTTP。
- **观察。** 可捕获哪些证据？截图、终端记录、响应正文、日志、退出码、数据库状态。
- **隔离。** 两个实例能否通过端口、数据目录或配置档案并行运行？不能时须在生成技能中说明。拒绝同时操作共享实例，比破坏用户会话更好。

检出版本无法直接构建或启动时，先修复，或精确报告问题，再生成技能。建立在坏基础上的技能会教错步骤。如果无关缺失资源阻碍启动，例如 API 从不提供的静态目录或示例配置，生成技能可创建它，但须明确标为验证辅助内容，并在清理时删除。

## 2. 生成技能

写入 `.cursor/skills/verify-<app>/SKILL.md`，包含 YAML 元数据：`name: verify-<app>`，以及说明应用、交互入口和使用时机的 `description`。没有元数据，技能不会注册。下列小节都必须基于仓库调查结果，不留占位符：

- **启动（Launch）。** 精确启动命令，以及判断就绪的方法，例如日志行或提示符。必须能从空数据目录达到可使用状态，包含迁移和初始数据。就绪指可使用，不只是进程能响应；数据库健康检查通过时，初始化脚本仍可能在运行。包括关闭方法。短生命周期 CLI 或 TUI 不需要持续服务器：启动是构建一次二进制或安装依赖，再为每次操作创建独立 PTY 或 tmux 会话。
- **诊断（Doctor）。** 一个只读检查，回答“此实例值得继续操作吗”：进程正常、版本或构建正确、端口归本次执行所有、认证有效。出现异常时，代理先运行它。
- **操作（Drive）。** 使用仓库真实选择器和命令编写工具操作方法，不写示意占位。优先稳定定位方式，例如 ARIA 标签、数据属性、提示符字符串、路由路径，而非坐标或 Tab 顺序。
- **证据（Evidence）。** 说明捕获什么及存放位置。明确证明标准：走真实用户路径，不使用内部设置器或测试专用端点；记录动作及其结果，而非只截最终画面；除可见结果外，验证文件写入、数据行插入、消息发送等副作用；只有生产边界本来就隔离外部系统时才使用模拟。安全路径是 dry-run 或测试模式时，观察文件、网络、Git 引用，确认它实际跳过什么，不能相信名字，因为有些 dry-run 仍会访问网络或打开浏览器。
- **清理（Cleanup）。** 说明如何关闭本次创建的实例。不按进程名批量终止，只终止自己启动的进程。清理实例和临时状态，绝不删除证据。证明产物须在清理后仍保留，并指定位置。
- **辅助工具（Helpers）。** 技能附带的每个脚本都必须可执行，且正文展示调用方式。需要读者逆向研究的工具不能算辅助工具。

## 3. 建立初始功能映射

创建 `.cursor/skills/verify-<app>/features/README.md`，并为每个可识别的用户功能创建文件。初期从路由、命令、菜单或文档选最重要的 3–5 个。遵循 [references/feature-map-example/](https://github.com/duo2530/plugins/wiki/Create-verification-feature-map) 的结构：一个 README 索引，每个功能一个文件。每个文件从用户角度说明功能是什么、如何进入、如何用工具操作、什么可观察终态能证明成功。四个 H2 标题是 `Sub-features`、`How to get to it (user POV)`、`Driving it with <harness>`、`Gotchas`。若初始数据缺少某用户流程的前提，该流程应报告失败，把原因记入该功能的 `Gotchas`，绝不能削弱流程来换取通过。映射是仓库持续维护的验证依据；映射列出多个入口时，只验证一个方便入口并不完整。

## 4. 交付前证明生成的技能可用

完整执行一次自身指令：启动、诊断、操作一个已映射功能、捕获证据、清理。一个功能足够，其余留给后续验证。清理后确认指定位置的证据仍存在，清理把证据删掉就算本步骤失败。修复失败项，每次失败迭代后也运行生成的清理步骤，避免遗留进程和占用端口。未执行过的技能只是草稿，不是交付物。若验证使用替代环境，例如以容器代替新虚拟机、本地服务代替远程服务，列出替代环境完成、但真实目标不会自动完成的每个准备步骤。它们在真实目标上执行前都算未验证。

## 5. 介绍维护方式

告诉用户可用 `/maintain-verification-skill`，在应用变化时保持映射准确。只有用户询问时才建议维护频率。

<!-- navigation -->

## 配套文档

- [references/feature-map-example/README.md](https://github.com/duo2530/plugins/wiki/Create-verification-feature-map)
- [references/feature-map-example/create-note.md](https://github.com/duo2530/plugins/wiki/Create-verification-create-note)
- [references/feature-map-example/search.md](https://github.com/duo2530/plugins/wiki/Create-verification-search)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
