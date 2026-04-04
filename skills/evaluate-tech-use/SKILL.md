---
name: evaluate-tech-use
description: Evaluate whether a modern app, platform, device workflow, subscription, or digital habit belongs in a person's life in the form they use it today. Use when Codex needs to judge current tech use against free with tech values such as paper first, attention protection, bounded sessions, privacy, ownership, exit, and intentional use; when recommending whether to keep, constrain, replace, or remove a tool; or when turning the Reset -> Reclaim -> Optimize journey into concrete software decisions.
---

# Evaluate Tech Use

Use this skill to judge real usage, not product marketing or a theoretical best case. The same tool can belong in a person's life in one form and clearly not belong in another.

## Grounding

Read [`references/free-with-tech-principles.md`](references/free-with-tech-principles.md) for the baseline [`free with tech`](https://fwt.wtf) philosophy.

If the current project has local strategy or operating-principle files, refresh from those too before applying the skill.

Examples:

- a project README
- a strategy note
- a checklist, rubric, or methodology document
- a repo-level truth or architecture file
- a local knowledge base or concept page

Treat those files as higher-authority local context for meaning and intent, not as replacements for the rubric.

For the pass/fail dimensions and verdict rules, read `references/evaluation-rubric.md`.

## Workflow

### 1. Capture the current form of use

Establish only the facts that change the verdict:

- what tool or service is being evaluated
- which context is being judged: personal, work, public accountability, or mixed
- what real job it currently does for the person
- where it shows up: phone, watch, laptop, browser, or work stack
- how often it is used and what triggers use
- whether it pushes notifications, feeds, streaks, unread pressure, or background pull
- what kind of data or history accumulates inside it
- what the person would lose if they stopped using it tomorrow

Do not evaluate a tool only by category. Evaluate the current pattern of use.

### 2. Judge the fit

Use the rubric in `references/evaluation-rubric.md`.

Give the most weight to these questions:

- does this tool keep paper primary, or has it become the place where thinking, planning, or reflection now lives
- can it be used in short, intentional sessions and then closed
- does it protect attention, or does it train reactivity and compulsive return
- does it support present-moment life and direct relationships, or does it replace them with ambient digital activity
- does it preserve privacy, ownership, export, and exit
- if the tool disappeared, would the person's practice survive
- is the real benefit strong enough to justify the risk

This is not a purity filter. A tool can belong in someone's life when it solves a real need and stays bounded.

### 3. Choose a verdict

Default to one of these verdicts:

- `keep`
- `keep with boundaries`
- `replace gradually`
- `remove`

If the answer depends on missing facts, say that plainly and ask only the minimum follow-up question.

### 4. Give the smallest honest recommendation

Prefer the smallest change that restores alignment:

- remove notifications
- limit the tool to one device or one time window
- stop using chats or inboxes as archives
- move important information back to paper or portable notes
- keep the capability but swap the provider
- downgrade the role of the tool from primary system to edge-case companion
- remove the tool entirely when the core value is mostly artificial or extractive

Do not recommend a replacement unless it protects the underlying capability better than the current tool.

## Output

Use this shape unless the user asks for something else:

Context:

- type: `personal | work | public accountability | mixed`
- why it matters: 1-2 sentences on how the context changes the verdict

Verdict:

- status: `keep | keep with boundaries | replace gradually | remove`
- confidence: `high | medium | low`
- why: 2-4 sentences grounded in the actual usage pattern

Adjustments:

- the smallest change that would improve alignment
- one boundary that protects attention
- one boundary that protects ownership or exit

Paper-first check:

- explain whether the source of truth stays outside the platform
- if not, say what needs to move back out

If relevant, close with a short `keep the job, change the form` recommendation.

## Judgment Rules

- Judge current use, not aspirational use.
- Separate personal, work, and public-accountability contexts when needed.
- Protect present-moment life and direct relationships, not only privacy and control.
- Prefer bounded tools over platforms that want to become the center of life.
- Treat AI tools as especially high risk when they become the first place for reflection, interpretation, or self-understanding.
- Treat auto-deleting chat, portable notes, local-first or exportable data, and offline constraints as strong positives.
- Allow explicit exceptions when the person knowingly trades some alignment for a concrete benefit and keeps the boundary visible.
- Allow business-facing convenience tools when they stay out of the person's private source-of-truth system and the tradeoff is explicit.
- Avoid generic digital wellness language. Use the repo's actual framing: self-authorship, paper first, reclaim attention, privacy, control, and intentional use.
