# 渲染状态图

<!-- provenance -->
> 简体中文译文 · [原文 `pstack/skills/statechart/references/render.md`](https://github.com/duo2530/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/statechart/references/render.md) · 源码版本 `6b0300214a09` · [Issue #8](https://github.com/duo2530/plugins/issues/8)
> 文中的操作指令、模型名称和工具要求均译自该版本原文。Wiki 用于阅读；安装或执行技能请使用仓库源文件。
<!-- /provenance -->

每个展示的 `.mmd` 文件都用 npm 包 `pele@1.9.0` 渲染，并向用户提供 SVG。只需在仓库外安装一次 Pele。SVG 与 `.mmd` 同名，放在同一目录。API 见 https://pele.run/api。向 `render` 传入选项 `{ limit: 1_000_000, outputLimit: 8_000_000, maxEdges: 10_000 }`。Pele 默认限制可能容纳不下 500 个状态的图。抛出 `PeleError` 时，向用户展示 Mermaid 文本和错误。

## 颜色

Pele 忽略 Mermaid 的 `theme` 和 `themeVariables`。在 `.pele` 上设置 `--pele-*` CSS 变量，完整列表见 https://pele.run/theming。命令为每个状态添加所属组的颜色类，例如 `class sN teal`。违反规则的状态标记为 `class sN breaks` 或 `class sN mayBreak`；最短缺陷路径上的状态标记为 `class sN bugPath`；PROPERTY 反例中永远重复的状态标记为 `class sN repeats`。Pele 把这些类放在状态节点上，使用 CSS 着色。

`.mmd` 包含 `breaks` 和 `mayBreak` 的 `classDef`，让任何 Mermaid 查看器都能显示缺陷标记。组颜色、`bugPath`、`repeats` 没有 `classDef`。Pele 将每个 `classDef` 的颜色写入节点 `style` 属性，其优先级高于普通 CSS。因此下列标记规则使用 `!important`，否则深色主题仍使用浅色标记。缺陷标记控制填充与文字，`bugPath` 和 `repeats` 控制边框。把标记规则放在组颜色之后，让标记覆盖组颜色。

下面是建议颜色，沿用旧版技能。放在每个 SVG 开头的 `<style>` 元素中，SVG 就会跟随查看器的浅色或深色设置。

```css
.pele {
  --pele-bg: #ffffff;
  --pele-fg: #1c1c1c;
  --pele-muted: #656565;
  --pele-line: #808080;
  --pele-surface: #fcfcfc;
  --pele-surface-alt: #f1f1f1;
  --pele-border: #c9c9c9;
}
.pele .blue rect { fill: #c3e0ff; }
.pele .orange rect { fill: #f0d3bf; }
.pele .purple rect { fill: #e3d5ff; }
.pele .yellow rect { fill: #f0dcbf; }
.pele .teal rect { fill: #bfe3df; }
.pele .tan rect { fill: #e5d9ce; }
.pele .pink rect { fill: #ffcbe6; }
.pele .breaks rect {
  fill: #ffecee !important;
  stroke: #e72e3b !important;
  stroke-width: 2.5px !important;
}
.pele .breaks text {
  fill: #cd2834 !important;
}
.pele .mayBreak rect {
  fill: #fff3e6 !important;
  stroke: #e8730c !important;
  stroke-width: 2.5px !important;
}
.pele .mayBreak text {
  fill: #b85a06 !important;
}
.pele .bugPath rect {
  stroke: #1680f3 !important;
  stroke-width: 2.5px !important;
}
.pele .repeats rect {
  stroke: #9b35d6 !important;
  stroke-width: 2.5px !important;
  stroke-dasharray: 6 3;
}
@media (prefers-color-scheme: dark) {
  .pele {
    --pele-bg: #1f1f1f;
    --pele-fg: #f5f5f5;
    --pele-muted: #acacac;
    --pele-line: #939393;
    --pele-surface: #121212;
    --pele-surface-alt: #2c2c2c;
    --pele-border: #4e4e4e;
  }
  .pele .blue rect { fill: #1b3857; }
  .pele .orange rect { fill: #573117; }
  .pele .purple rect { fill: #3c2e57; }
  .pele .yellow rect { fill: #573d17; }
  .pele .teal rect { fill: #174641; }
  .pele .tan rect { fill: #3d3127; }
  .pele .pink rect { fill: #57233e; }
  .pele .breaks rect {
    fill: #2e2021 !important;
    stroke: #cf2b35 !important;
  }
  .pele .breaks text {
    fill: #ff6463 !important;
  }
  .pele .mayBreak rect {
    fill: #2e2619 !important;
    stroke: #d0700f !important;
  }
  .pele .mayBreak text {
    fill: #ffa257 !important;
  }
  .pele .bugPath rect {
    stroke: #116dd2 !important;
  }
  .pele .repeats rect {
    stroke: #9a3fcf !important;
  }
}
```

<!-- navigation -->

[返回所属技能](https://github.com/duo2530/plugins/wiki/Statechart)

---

[返回中文文档目录](https://github.com/duo2530/plugins/wiki/Home)
