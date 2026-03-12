# FAQ

## General

**What is RoundTable Framework?**
A `.claude/` configuration template that transforms Claude Code into a multi-team engineering organization with defined roles, policies, logging, and quality gates.

**Do I need to pay for this?**
No. RoundTable is free and open-source (MIT License). You do need a Claude API key to use Claude Code.

**Which Claude models does this work with?**
Any model supported by Claude Code. Optimized for Claude Opus and Sonnet.

**Can I use this with other AI assistants?**
No. RoundTable is designed specifically for Claude Code.

## Setup

**Where do I put the `.claude/` folder?**
At the root of your project directory.

**What is ProjectEnvironment.md?**
A registry of your active projects with paths and mode settings.

**Centralized vs Decentralized mode?**
- Centralized: planning docs and source code share the same root
- Decentralized: planning hub and source code are separate

**Do I need all 6 teams?**
No. Most projects start with Overseer + one sub-team.

## Usage

**How do I switch teams?**
Use `/Overseer`, `/Monolith`, `/Syndicate`, `/Arcade`, `/Cipher`, or `/Medica`.

**What is the Chief Manager?**
The user (you). Highest authority role. You can rename it.

**Can I create my own Skills?**
Yes. Create `.claude/skills/[name]/SKILL.md`.

**What does /compact-resume do?**
Restores persona state after `/compact` compresses context.

## Customization

**Can I rename team members?**
Yes. Edit Team Roster files.

**Can I add new teams?**
Yes. Create a new roster file + add routing rules in CLAUDE.md.

**How do I update to a new version?**
`/template-check` then `/template-diff` then `/template-apply`.

## Still have questions?

- [Open a Question Issue](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/issues/new?template=question.md)
- [Start a Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions)
