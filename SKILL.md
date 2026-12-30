---
name: waza-ui
description: "做有明确审美主张的界面：先锁方向再动手，以真实渲染截图为准做视觉打磨，不许一眼 AI 默认风。用户说「帮我做个页面」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, WebSearch"
---

# waza-ui（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要做页面、组件、排版
- **用**：要对界面做视觉提升
- **用**：想避免千篇一律的 AI 风
- **不用**：后端逻辑
- **不用**：数据管线

## 怎么做

1. 先定方向：参考什么、不要什么，一句话说清。
2. 定版式、字号、配色、留白；给关键数值。
3. 实现后截图核对（没有截图工具就说明只做了静态检查）。
4. 按审美清单自查：层级、对齐、溢出、响应式。

## 规则

- 先锁方向再写代码。
- 必须看过真实渲染结果才算完成；没看就说没看。
- 不用默认审美模板凑数。
