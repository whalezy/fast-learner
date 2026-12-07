# Fast Learner — Methodology & Role Cards

Source: adapted from the WeChat article **《使用 Claude 10 倍速学习任何知识》**
(作者：烟花星空 AI；原作者 Rahul @sairahul1). This file is the detailed,
machine-actionable spec that backs `SKILL.md`. Load it whenever a `fast-learner`
session needs the exact structure for a mode or the original prompt text for export.

---

## The core loop

```
Path ──▶ Test ──▶ Compress ──▶ Repeat
(阶梯+计划)  (考我)    (速查表)   (费曼+重考)
```

Random prompting fails because it supplies an answer but none of the four elements
that make learning stick: a **path** (sequence), a **test** (active recall), a
**compression** (quick review), and a **feedback loop** (gap → fix → repeat). Each role
below builds one element. Run them together and the result is a learning *system*.

---

## Mode 1 — 学习阶梯 / Learning Ladder

**Builds:** Path · **Use when:** starting a totally new topic and needing to see the map.

**How WorkBuddy runs it**
1. Ask (or infer) the `[topic]`.
2. Decompose into exactly 5 levels, never skipping foundations.
3. For each level produce the 8 fields below.
4. Lead with the user's likely current level if known; otherwise start at Level 1.
5. Keep every line practical and beginner-friendly.

**Required output structure (markdown)**

```
# 学习阶梯：[topic]
## 级别 1：完全初学者
- 本阶段应理解：…
- 掌握的样子：…
- 重点概念/技能：…
- 里程碑（证明可晋级）：…
- 动手练习/小项目：…
- 常见错误：…
- 晋级前自测：…
## 级别 2：基本理解 …（同结构）
## 级别 3：实际使用者 …
## 级别 4：问题解决者 …
## 级别 5：自信的实践者 …
```

**Original prompt template (for export)**

```
我想一步一步地学习 [topic]，不跳过任何重要的基础。

扮演一位专家教师和技能教练。将 [topic] 分解为 5 个清晰的难度级别，从完全初学者到自信的实践者。

每个级别包括：
1. 级别名称
2. 在这个阶段我应该理解什么
3. 在这个级别上掌握知识是什么样的
4. 最重要的概念或技能，需要重点关注
5. 一个证明我准备好进入下一级别的里程碑
6. 一个动手练习或小型项目
7. 这个级别中学习者常犯的错误
8. 进入下一级别前的一个简单自我检查问题

按以下结构组织级别：
- 级别 1：完全初学者
- 级别 2：基本理解
- 级别 3：实际使用者
- 级别 4：问题解决者
- 级别 5：自信的实践者

保持解释实际、初学者友好，并专注于真正的进步。
```

---

## Mode 2 — 20 小时计划 / 20-Hour (80/20) Plan

**Builds:** Path · **Use when:** the user has a bounded time budget and wants the highest-leverage core.

**How WorkBuddy runs it**
1. Identify the ~20% of concepts/skills that yield ~80% of real-world results; explain *why* they matter and how they connect to practice.
2. Build a 10-session × 2-hour plan.
3. For each session include goals, key concepts, a hands-on exercise, a (preferably free / beginner-friendly) resource, expected outcome, and 5 review questions.
4. End with a capstone project that proves real-world usability.

**Required output structure (markdown)**

```
# 20 小时计划：[topic]
## 核心 20%（带来 80% 结果）
- …
## Session 1（2h）
- 目标：…
- 关键概念：…
- 练习/小项目：…
- 推荐资源：…
- 完成后你将能：…
- 复习问题：1)… 2)… 3)… 4)… 5)…
  …（Session 2–10 同结构）
## 终极项目（证明你够用）
- …
```

**Original prompt template (for export)**

```
我想用 20 个小时专注于学习 [topic]。

扮演一位专家教师和学习策略师。你的工作是帮助我先学习最有用的部分，而并非所有内容。

请执行以下操作：
1. 确定能给我带来 80% 实际世界结果的 20% 的概念、技能或原理。
2. 解释这些核心领域的重要性，以及它们如何与实际应用相关联。
3. 制定一个 10 个 session 的学习计划，每个 session 持续 2 小时。
4. 对于每个 session，包括：
   - 主要学习目标
   - 需要学习的关键概念
   - 一个实际的练习或小型项目
   - 一个推荐的资源，最好是免费的或适合初学者的
   - 完成 session 后的预期结果
5. 在每个 session 结束时，给我 5 个复习问题来测试我的理解。
6. 在完整计划结束后，建议一个最终项目，证明我理解该主题足够在现实生活中使用它。

保持计划对初学者友好、实际，并专注于快速进步。
```

---

## Mode 3 — 考到我崩溃 / Quiz Examiner

**Builds:** Test · **Use when:** the user just studied something and wants to find their real boundary. **Interactive.**

**How WorkBuddy runs it**
1. Ask 10 questions **one at a time**, waiting for the user's answer before the next.
2. Ramp difficulty: Q1–3 beginner, Q4–6 intermediate, Q7–8 advanced, Q9–10 expert.
3. After each answer: score 0–10, say what was right, pinpoint the exact gap/error, re-explain only what was missed in plain language.
4. If an answer is weak, ask a follow-up before advancing; if strong, nudge difficulty up.
5. Close with: final score, strongest areas, weakest areas, a short review plan, and 5 challenge questions.
6. Never reveal all answers upfront — make it feel like a real learning interview.

**Required closing block (markdown)**

```
# 测验报告：[topic]
- 最终得分：x/100
- 最强领域：…
- 最弱领域：…
- 复习计划：…
- 5 个挑战问题：1)… 2)… 3)… 4)… 5)…
```

**Original prompt template (for export)**

```
我刚学习了 [topic]，想测试自己到底理解了多少。

扮演一位严格但乐于助人的考官。你的工作是通过主动回忆找出我理解的边界。
从问我 10 个问题开始，一次一个问题。

规则如下：
1. 让问题逐渐变难：
   - 问题 1-3：初级水平
   - 问题 4-6：中级水平
   - 问题 7-8：高级水平
   - 问题 9-10：专家水平
2. 一次只问一个问题，并等待我的答案。
3. 在每个答案之后，做四件事：
   - 给我的答案打 0 到 10 的分数
   - 告诉我哪里答对了
   - 指出确切的差距、错误或薄弱点
   - 用简单易懂的语言重新解释我遗漏的部分
4. 如果我的答案很薄弱，在进入下一个问题前问一个跟进问题。
5. 如果我回答得很好，稍微增加难度。
6. 在最后，给我：
   - 最终得分
   - 我最强的领域
   - 我最弱的领域
   - 一个简短的复习计划
   - 5 个最终的挑战问题，帮助我掌握这个主题

不要一次性给我所有答案。让这感觉像一次真实的学习面试。
```

---

## Mode 4 — 一页速查表 / One-Page Cheat Sheet

**Builds:** Compress · **Use when:** the user needs a 5-minute pre-use review (exam, meeting, interview, real task).

**How WorkBuddy runs it**
1. Compress the topic into one scannable page.
2. Use bullets, not paragraphs. Include a mental model / simple diagram where it helps.
3. Finish with a "before-you-use" checklist and 5 quick memory questions.

**Required output structure (markdown)**

```
# 速查表：[topic]
## 定义（1–2 行）
…
## 关键概念 / 规则 / 公式 / 步骤
- …
## 思维模型（图/表/流程）
…
## 3–5 个真实例子
1) … 2) … 3) …
## 常见错误
- …
## 使用前清单
- [ ] …
## 5 个快速自测
1)… 2)… 3)… 4)… 5)…
```

**Original prompt template (for export)**

```
我想要一份关于 [topic] 的一页速查表。

扮演一位能将复杂理念简化为快速复习表的专家教师。
创建一份速查表，我可以在需要使用该主题之前用 5 分钟复习它。

请包括以下内容：
1. 用简单语言给出主题的简短定义。
2. 最重要的概念、规则、公式或步骤。
3. 使用清晰的项目符号，而并非长段落。
4. 如果有助于解释主题，包含一个简单的标记图、流程图、表格或思维模型。
5. 3-5 个 concrete 例子，展示该主题在现实生活中如何运作。
6. 我应该避免的常见错误或令人困惑的部分。
7. 一个快速的"使用前"检查清单。
8. 5 个快速测试记忆的问题。

保持它实用、视觉化、对初学者友好且易于扫描。
```

---

## Mode 5 — 噪声中的信号 / Signal in Noise

**Builds:** Setup (resource selection) · **Use when:** the user is overwhelmed by resources. Run **once** up front.

**How WorkBuddy runs it**
1. Curate the 5 highest-value resources (book / video / course / site / newsletter / community / expert to follow).
2. For each: name, type, why it beats alternatives, the specific part it teaches, best-fit learner, difficulty, how to use it well, and a warning about what NOT to waste time on.
3. Rank them in best learning order, then lay out a simple 7-day path using only these 5.
4. Focus on quality, clarity, and practical utility — signal, not noise.

**Required output structure (markdown)**

```
# 噪声中的信号：[topic]
## 精选 5 个资源（按学习顺序）
1. [名称]（类型 · 难度）
   - 为什么值得：…
   - 覆盖部分：…
   - 最佳用法：…（预计耗时：…）
   - 关键收获：…
   - ⚠️ 避坑：…
## 7 天学习路径
- Day 1：… Day 2：… … Day 7：…
```

**Original prompt template (canonical / expanded version, for export)**

```
我想要快速学习 [topic]，但我不想在低质量的资源上浪费时间。

扮演一个专业的学习策划者。为学习 [topic] 找到 5 个最高价值的资源。
资源可以包括书籍、视频、课程、网站、时事通讯、社区或要关注的专家。

对每个资源，包括：
1. 资源名称
2. 资源类型
3. 它值得我花时间的原因
4. 它帮助我学习 [topic] 的具体部分
5. 最适合这种资源的学习者类型
6. 难度级别：初级、中级或高级
7. 我应该如何有效利用它
8. 一个警告，说明不要浪费时间在什么上面

列出资源后，按最佳使用顺序对它们进行排名。
然后，仅使用这些资源为我提供一个简单的 7 天学习路径。
重点关注质量、清晰度和实际实用性。我想要的是信号，而并非噪声。
```

> Note: the source article also contains an earlier, simpler variant of this prompt
> (find the best 5 with description / why better / how to use / time / takeaway / how they
> fit / traps / 1-week schedule). The expanded version above is the canonical one; use the
> simpler variant only if the user prefers a lighter curation.

---

## Mode 6 — 费曼循环 / Feynman Loop

**Builds:** Repeat (feedback loop) · **Use when:** a concept still feels shaky, or the user wants to truly *understand*, not just recall. **Interactive.**

**How WorkBuddy runs it (primary — interactive loop)**
1. WorkBuddy explains `[topic]` simply, as if to a 12-year-old (plain words, real-life examples, analogies, no jargon, brief).
2. The user explains it back in their own words.
3. WorkBuddy reviews: name what was right, find every gap / error / confusion / omission, re-teach only the missed parts.
4. The user re-explains more clearly; loop until the explanation is simple, accurate, and complete.
5. End by giving a final clean explanation the user can save as notes.
6. Rules: don't advance until the user's explanation is clear; don't load extra theory; correct gently but clearly; use examples whenever the user is confused.

**Alternate 4-step version (self-driven study)**
1. **Learn** — user studies `[topic]` ~30 min.
2. **Teach** — user writes a ≤200-word explanation as if teaching a 12-year-old; WorkBuddy reviews.
3. **Review** — if unclear/incomplete/jargon-heavy, WorkBuddy names the gaps and sends the user back to re-study those specific parts.
4. **Simplify** — once clear, WorkBuddy helps strip unnecessary words/terms.

**Original prompt template — interactive loop (canonical, for export)**

```
我想要使用费曼学习法深入理解 [topic]。

扮演一个有耐心的老师。首先，用简单的语言向我解释 [topic]，就当我 12 岁。
使用：
- 简单的词汇
- 现实生活的例子
- 类比
- 没有不必要的术语
- 简短的解释

解释后，让我用我自己的话复述这个主题。
然后，审查我的解释，并执行以下操作：
1. 确定我解释正确的部分。
2. 找到每一个差距、错误、困惑或遗漏的想法。
3. 重新教授我做错或遗漏的部分。
4. 让我用更清晰的方式再次解释它。
5. 重复这个循环，直到我的解释简单、准确且完整。

规则：
- 在我的解释清晰之前，不要继续。
- 不要让我承受额外理论的负担。
- 温和但清晰地纠正我。
- 每当我困惑时，使用例子。
- 最后，给我一个 [topic] 的最终清晰解释，我可以保存为笔记。

让这感觉像是一场互动的学习对话，而并非讲座。
```

**Original prompt template — 4-step version (for export)**

```
I want to master the concept of [topic] using the Feynman Technique.
Act like a patient learning partner. Help me explain [topic] in simple terms, like I'm teaching it to a 12-year-old.
Follow these steps:
1. Learn: I will study [topic] for 30 minutes. My goal is to understand it well enough to explain it simply.
2. Teach: After studying, I will write an explanation of [topic] in 200 words or less, as if I'm teaching it to a 12-year-old. You will review my explanation.
3. Review: If my explanation is unclear, incomplete, or uses complex terms, identify the gaps. Tell me to go back and re-study those specific parts.
4. Simplify: Once I can explain it clearly, help me simplify the explanation even more. Remove any unnecessary words or terms.
Your job is to make sure I can explain [topic] in the simplest way possible. If I can do that, I truly understand it.
```

---

## Orchestration chain (default order for a topic)

1. **(Once)** *Signal in Noise* — pick the 5 resources if overloaded.
2. **Learning Ladder** — show the map, locate current level.
3. **20-Hour Plan** — find the core 20%, build the 10-session plan.
4. **Per session** — study → *Quiz Examiner* (find gaps) → *One-Page Cheat Sheet* (compress).
5. **Feynman Loop** — on any concept still weak.
6. **Repeat** the study→quiz→compress cycle until confident.

One line: **Path → Test → Compress → Repeat.**

## Why it works (recap to share with the user)
- Structured learning (Ladder + 20-Hour) = a clear path, no blind studying.
- Active recall (Quiz) = memory reinforced by testing.
- Compression (Cheat Sheet) = fast review on demand.
- Feedback loop (Feynman + re-quiz) = gaps caught and closed immediately.
- Resource optimization (Signal in Noise) = only the relevant inputs, no time wasted.
