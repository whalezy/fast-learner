# Fast Learner

A reusable [WorkBuddy](https://www.workbuddy.cn) skill that turns the assistant into a
structured learning system — a teacher, examiner, resource curator and study partner —
instead of a one-off answer machine.

Built on the **Path → Test → Compress → Repeat** loop, it fixes the reason casual AI
prompting feels productive but does not stick.

## Related article

[分享一个快速学习 skill](docs/share-fast-learner.md) — 这篇技能推介与实战复盘（中文，含配图），记录了 fast-learner 的来历和用它 20 小时从零学石油工程的全过程。原文见 [微信公众号](https://mp.weixin.qq.com/s/3ufpUmleFMODyx8ltwmDjQ)。

## The six modes

| Element | Mode | What it does |
| --- | --- | --- |
| Path | 学习阶梯 / Learning Ladder | Decompose any topic into 5 levels, locate your current level |
| Path | 20 小时计划 / 20-Hour Plan | Find the core 20%, build a 10-session × 2-hour plan |
| Test | 考到我崩溃 / Quiz Examiner | 10 escalating questions, one at a time, scored 0–10 with gap analysis |
| Compress | 一页速查表 / One-Page Cheat Sheet | Condense a topic into one scannable page |
| Setup | 噪声中的信号 / Signal in Noise | Curate the 5 essential resources, once up front |
| Repeat | 费曼循环 / Feynman Loop | Explain to a 12-year-old, find gaps, re-study, simplify, repeat |

Full role cards, required output structures and orchestration rules live in
[`references/methodology.md`](references/methodology.md).

## Install

Copy this directory into your user-level skills folder:

```bash
# Windows
xcopy /E fast-learner "%USERPROFILE%\.workbuddy\skills\fast-learner\"

# macOS / Linux
cp -r fast-learner ~/.workbuddy/skills/
```

Resulting layout:

```
~/.workbuddy/skills/fast-learner/
├── SKILL.md
└── references/
    └── methodology.md
```

Restart the session (or reload skills) and the skill is ready.

## Usage

Just ask in natural language, e.g.:

- `用 fast-learner 学相对渗透率`
- `帮我做一份 X 的学习阶梯`
- `给我 X 的 20 小时计划`
- `考我 X，考到我崩溃`
- `把 X 压成一页速查表`
- `用费曼循环带我搞懂 X`

With no explicit mode, the default chain runs:
Signal in Noise (optional, once) → Learning Ladder → 20-Hour Plan →
per-session study → Quiz Examiner → One-Page Cheat Sheet → Feynman Loop for weak spots.

Quiz Examiner and Feynman Loop are interactive by design: one question at a time,
wait for your answer, then score and explain. A quiz always closes with a final score,
strongest/weakest areas, a short review plan and 5 challenge questions.

## Files

- `SKILL.md` — entry point: overview, mode summaries, default workflow, interaction rules
- `references/methodology.md` — detailed role cards and original prompt templates
# Fast Learner

A reusable [WorkBuddy](https://www.workbuddy.cn) skill that turns the assistant into a
structured learning system — a teacher, examiner, resource curator and study partner —
instead of a one-off answer machine.

Built on the **Path → Test → Compress → Repeat** loop, it fixes the reason casual AI
prompting feels productive but does not stick.

## The six modes

| Element | Mode | What it does |
| --- | --- | --- |
| Path | 学习阶梯 / Learning Ladder | Decompose any topic into 5 levels, locate your current level |
| Path | 20 小时计划 / 20-Hour Plan | Find the core 20%, build a 10-session × 2-hour plan |
| Test | 考到我崩溃 / Quiz Examiner | 10 escalating questions, one at a time, scored 0–10 with gap analysis |
| Compress | 一页速查表 / One-Page Cheat Sheet | Condense a topic into one scannable page |
| Setup | 噪声中的信号 / Signal in Noise | Curate the 5 essential resources, once up front |
| Repeat | 费曼循环 / Feynman Loop | Explain to a 12-year-old, find gaps, re-study, simplify, repeat |

Full role cards, required output structures and orchestration rules live in
[`references/methodology.md`](references/methodology.md).

## Install

Copy this directory into your user-level skills folder:

```bash
# Windows
xcopy /E fast-learner "%USERPROFILE%\.workbuddy\skills\fast-learner\"

# macOS / Linux
cp -r fast-learner ~/.workbuddy/skills/
```

Resulting layout:

```
~/.workbuddy/skills/fast-learner/
├── SKILL.md
└── references/
    └── methodology.md
```

Restart the session (or reload skills) and the skill is ready.

## Usage

Just ask in natural language, e.g.:

- `用 fast-learner 学相对渗透率`
- `帮我做一份 X 的学习阶梯`
- `给我 X 的 20 小时计划`
- `考我 X，考到我崩溃`
- `把 X 压成一页速查表`
- `用费曼循环带我搞懂 X`

With no explicit mode, the default chain runs:
Signal in Noise (optional, once) → Learning Ladder → 20-Hour Plan →
per-session study → Quiz Examiner → One-Page Cheat Sheet → Feynman Loop for weak spots.

Quiz Examiner and Feynman Loop are interactive by design: one question at a time,
wait for your answer, then score and explain. A quiz always closes with a final score,
strongest/weakest areas, a short review plan and 5 challenge questions.

## Files

- `SKILL.md` — entry point: overview, mode summaries, default workflow, interaction rules
- `references/methodology.md` — detailed role cards and original prompt templates
