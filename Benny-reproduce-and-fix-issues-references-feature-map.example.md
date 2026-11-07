# 功能映射示例

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/automations/benny/skills/reproduce-and-fix-issues/references/feature-map.example.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny/skills/reproduce-and-fix-issues/references/feature-map.example.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

映射 Benny 可复现的每个用户功能，操作前先读对应节。只写用户视角，内部实现与当前路径在运行时调查，不在此固定。

复制到包外，例如 `.cursor/benny/feature-map.md`，`control.feature_map_path` 指副本，刷新不得覆盖。

## 每功能模板

### `<feature name>`

`<one-line user-visible purpose>`

#### 用户如何进入

- 点击路径：`<screen> -> <menu, tab, or panel> -> <control>`。
- 快捷键：`<shortcut or none>`。

#### 控制适配器如何操作

- `<adapter action>` 配 `<inputs>`，应出现 `<visible result>`。
- 重置：`<how the adapter returns to a fresh state>`。

#### 稳定选择器

- `<role and accessible name>`。
- `<ARIA relationship>`。
- `<data-component or purpose-named data attribute>`。

不用生成 CSS、StyleX、动态哈希、子项序号或脆弱 DOM 位置。

#### 操作状态

- 默认、悬停、键盘焦点可见、激活、禁用。
- 加载、空、错误。
- 选中、打开、展开。
- `<relevant feature-specific variants>`。

标明不适用项。

#### 前提与准备

- 认证 `<account state>`。
- 数据 `<fixture>`。
- 权限 `<role>`。
- 开关 `<flag or none>`。
- 服务 `<required availability>`。

#### 证据与交叉核对

- 截图 `<app identity, feature, and discriminating state>`。
- 视频 `<entry path, interaction, and final state>`。
- 只读核对 `<read-only state or value that confirms the UI>`。

#### 注意事项

- `<known dead end or wrong surface>`。
- `<safe environment translation>`。

## 虚构示例

以下属于虚构任务应用，仅示例，不是 Benny 必需功能。

### 登录

允许用户进入应用。

#### 用户如何进入

打开应用选 `Sign in`，无快捷键。

#### 适配器操作

`open_app`、`click Sign in`、`fill credentials`、`click Continue` 应进入条目列表。退出并清临时会话重置。

#### 稳定选择器

按钮 `Sign in`、文本框 `Email`、`Password`、`data-component="sign-in-form"`。

#### 状态

默认、键盘焦点、提交中、禁用、加载、错误。

#### 前提

临时账户、可用认证服务。

#### 证据

从入口录到列表，只读查会话。

#### 注意

营销页不是目标界面，认证服务缺失是阻塞。

### 列表与详情

浏览条目并打开一个。

#### 用户如何进入

`Items` 标签，选一行。

#### 适配器操作

`select_tab Items`、`click <fixture item>` 应打开详情。关闭详情清选择重置。

#### 稳定选择器

名为 Items 的标签列表、测试数据命名行、`data-component="item-detail"`。

#### 状态

加载、空、错误、选中、打开、展开。

#### 前提

命名测试条目、读取权限、条目服务。

#### 证据

展示选中与匹配详情标题，核对 selected-item ID。

#### 注意

搜索结果可能相似但路径不同。

### 编辑器

创建或编辑条目。

#### 用户如何进入

详情选 Edit，或列表 New item。

#### 适配器操作

`click Edit`、`fill <field>`、`click Save` 应更新详情，恢复数据重置。

#### 稳定选择器

按钮 Edit、New item、Save，表单 Item editor，标签关联字段。

#### 状态

默认、键盘焦点、已修改、验证中、禁用、保存中、错误、成功。

#### 前提

可编辑测试数据、写权限、保存服务。

#### 证据

字段修改到详情更新全过程，只读核对存储值。

#### 注意

不注入表单状态，只读详情字段不是编辑器。

### 设置

改变个人偏好。

#### 用户如何进入

Profile 菜单选 Settings。

#### 适配器操作

`open_menu Profile`、`click Settings`、`toggle <preference>` 应更新控件，恢复初始偏好重置。

#### 稳定选择器

Profile 按钮、Settings 菜单项区域、按用途命名的偏好属性。

#### 状态

关闭、打开、选中、键盘焦点、禁用、加载、错误。

#### 前提

已登录测试账户、已知偏好、偏好服务。

#### 证据

菜单路径与最终控件，只读核对偏好值。

#### 注意

OS 设置属于另一界面。

## 完整性

- 每个可复现用户功能都有一节，写用户路径、适配动作、重置。
- 选择器仅用角色名称、ARIA、稳定组件标识、用途属性，不用生成类或位置。
- 覆盖相关交互、加载、空、错误、选中、展开。
- 认证、数据、权限、开关、服务明确。
- 截图、视频、底层核对要求明确。
- 列出错误界面、死路、安全环境替代。
- 实现细节保留为运行时调查。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Benny-reproduce-and-fix-issues)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
