# today-waza-ui

```yaml
skill: waza-ui
repo: https://github.com/AlibabaDamo888/today-waza-ui
for: Today (todayai.cn) local skill
category: design
what: "做有明确审美主张的界面：先锁方向再动手，以真实渲染截图为准做视觉打磨，不许一眼 AI 默认风。"
use_when:
  - "要做页面、组件、排版"
  - "要对界面做视觉提升"
  - "想避免千篇一律的 AI 风"
not_for:
  - "后端逻辑"
  - "数据管线"
triggers:
  - "帮我做个页面"
  - "这个界面太 AI 了"
  - "视觉上提升一下"
  - "定个设计方向"
skill_path: ~/.today/skills/user/waza-ui/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-waza-ui.git ~/.today/skills/user/waza-ui
commands:
  - "读 references/upstream-skill.md 的完整流程（tw93/Waza）"
input: "页面/组件需求或现有代码"
output: "设计方向 + 实现 + 自查清单"
runtime: "纯提示词"
upstream: https://github.com/tw93/Waza
upstream_stars: "7777"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tw93/Waza](https://github.com/tw93/Waza)（2026-12-28：7777 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-waza-ui.git ~/.today/skills/user/waza-ui
```

「帮我做个落地页，别做成模板脸」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/design-data-viz.md
references/design-native-motion.md
references/design-reference.md
references/durable-context.md
references/mode-generated-asset.md
references/mode-quick-fix.md
references/mode-screenshot-iteration.md
references/upstream-skill.md
```

## 致谢

- 上游：[tw93/Waza](https://github.com/tw93/Waza)

## 许可证

MIT，见 `LICENSE`。
