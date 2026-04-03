<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/logo-light.png">
  <img src="./.github/assets/logo-light.png" alt="fwt. skills logo" width="360">
</picture>
<br>
<br>

This repository contains installable agent skills built around the [free with tech](https://fwt.wtf) philosophy.

## Principles

- thinking and reflection should stay outside the platform
- tools should support a real job, not become the center of life
- attention should be protected from feeds, streaks, and reactive loops
- privacy, portability, and exit should stay visible in tool choices
- the goal is self-authorship, not a larger or more optimized stack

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

- [skills.sh docs](https://skills.sh/docs)
- [Codex guide](https://platform.openai.com/docs/guides/code-generation)
- [Claude Code skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
