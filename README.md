<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/logo-light.png">
  <img src="./.github/assets/logo-light.png" alt="fwt. skills logo" width="360">
</picture>
<br>
<br>

This repository contains installable agent skills aligned with the [free with tech](https://fwt.wtf) worldview.

The skills here should stay narrow and operational. They are not meant to become the place where philosophy, reflection, or source-of-truth thinking lives.

When a project has its own intent files, strategy docs, or operating principles, the skills should refresh from that local context first.

## Philosophy Model

- `free with tech` is the umbrella
- `Paper First Life` is the `what`: paper first, technology second
- `Journal Companions` is the `how`: digital tools can help, but should stay secondary
- the goal is self-authorship, presence, and real life with technology in its proper place

## Principles

- thinking and reflection should stay outside the platform
- tools should support a real job, not become the center of life
- attention should be protected from feeds, streaks, and reactive loops
- real relationships and present-moment life should not be replaced by ambient digital activity
- privacy, portability, and exit should stay visible in tool choices
- the right answer is often bounded compromise, not purity or a larger stack

## Available Skills

- `evaluate-tech-use`: decide whether a modern app, platform, device workflow, subscription, or digital habit still belongs in someone's life as currently used

## Install

Use [skills.sh](https://skills.sh).

Prerequisite:

- `npx` must be available in your terminal

List available skills:

```bash
npx skills add freewithtech/skills --list
```

Install `evaluate-tech-use` for both Codex and Claude Code:

```bash
npx skills add freewithtech/skills \
  --skill evaluate-tech-use \
  --agent codex \
  --agent claude-code
```

## References

- [Codex skills docs](https://developers.openai.com/codex/skills)
- [Claude Code skills docs](https://code.claude.com/docs/en/skills)
- [skills.sh docs](https://skills.sh/docs)
