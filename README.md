# today-habit-builder

```yaml
skill: habit-builder
repo: https://github.com/AlibabaDamo888/today-habit-builder
for: Today (todayai.cn) local skill
category: life
what: "用行为学方法设计一个具体习惯：极小起步版、时间地点与锚点、让好习惯更容易坏竞争更难、跟踪方式、以及预先写好的「漏了一天怎么办」。"
use_when:
  - "想开始/重启一个具体习惯"
  - "之前试过但坚持不下来"
  - "要帮孩子/父母设计一个小习惯"
not_for:
  - "替用户每日打卡或统计"
  - "戒断类医疗问题（成瘾）"
triggers:
  - "我想养成每天 X 的习惯"
  - "帮我设计一个习惯"
  - "老是坚持不下来怎么办"
skill_path: ~/.today/skills/user/habit-builder/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-habit-builder.git ~/.today/skills/user/habit-builder
commands:
  - "读 references/upstream-skill.md 的四要素与输出格式"
input: "想养成的习惯、为什么重要、过去失败在哪、什么时候想做、有什么已有固定动作"
output: "起步版习惯 → 锚点与时间地点 → 摩擦方案 → 跟踪卡 → 漏掉后的恢复规则"
runtime: "纯提示词"
upstream: https://github.com/mohitagw15856/pm-claude-skills
upstream_stars: "1,739"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)（2026-12-28：1,739 ★ · MIT）。

上游强调「漏了不是问题，漏了就放弃才是」。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-habit-builder.git ~/.today/skills/user/habit-builder
```

说清「之前是怎么断的」，恢复规则就能对症。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/habit-builder/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)

## 许可证

MIT，见 `LICENSE`。
