# 路由映射示例

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/automations/benny/skills/triage-issue-reports/references/routing.example.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/automations/benny/skills/triage-issue-reports/references/routing.example.md) · 源码版本 `6b0300214a09`
> 操作指令和工具要求译自该版本原文。示例代码、配置键及代码块内注释保留原文；实际执行请使用仓库源文件。
<!-- /provenance -->

复制到 `.cursor/automations/benny/` 外，例如 `.cursor/benny/routing.md`，替换全部占位，`routing.map_path` 指副本。包刷新不得覆盖。

分流技能把它当数据。路由需要报告或原因调查证据，关键词匹配不够。

```yaml
routes:
  - name: "billing-example"
    match:
      product_areas:
        - "billing-area-placeholder"
      code_paths:
        - "billing-code-path-placeholder"
      error_signatures:
        - "billing-error-placeholder"
    destination:
      slack_channel: "billing-channel-placeholder"
      tracker_team: "billing-team-placeholder"
    owners:
      - "billing-owner-placeholder"
    allow_feature_owner_ping: false

  - name: "desktop-example"
    match:
      product_areas:
        - "desktop-area-placeholder"
      code_paths:
        - "desktop-code-path-placeholder"
      error_signatures:
        - "desktop-error-placeholder"
    destination:
      slack_channel: "desktop-channel-placeholder"
      tracker_team: "desktop-team-placeholder"
    owners:
      - "desktop-owner-placeholder"
    allow_feature_owner_ping: false

fallback:
  destination: ""
  owners: []
  allow_feature_owner_ping: false

ping_policy:
  default: "off"
  allow:
    - "configured-feature-owner"
    - "confirmed-regression-author"
  deny:
    - "broad-on-call-group"
    - "unverified-owner"
```

## 规则

- 除某团队承接全部未匹配报告，否则 fallback.destination 留空。
- 使用稳定产品领域、路径、错误特征。
- 公开副本不包含私密数据，不把真实用户频道 ID 粘进公开示例。
- 目标团队同意前，不启用负责人提醒。
- 转路由只是告诉报告者去哪里，自动化不跨频道发帖。

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Benny-triage-issue-reports)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
