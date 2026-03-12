# Troubleshooting

## Claude does not adopt the team structure

Claude responds normally without mentioning teams or RoundTable.

**Fix:** Ensure `.claude/CLAUDE.md` exists at project root. Launch Claude Code from that directory.

## Unit Undefined keeps appearing

Claude keeps showing the team selection prompt.

**Fix:** Use persona switch skill: `/Overseer`, `/Monolith`, etc.

## Claude loses persona after /compact

Claude reverts to default behavior after compacting.

**Fix:** Run `/compact-resume`.

## /template-check cannot reach remote repository

**Fix:** Check internet connection. Verify URL in `.claude/skills/template-check/SKILL.md`.

## RoundTable log files are too large

**Fix:** Rotation Policy handles this automatically at ~400 lines. Ask Claude to start a new volume if needed.

## Skills not working

**Fix:** Check `.claude/skills/[skill-name]/SKILL.md` exists and is not empty. Restart Claude Code.

## Still stuck?

- [Bug Report](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/issues/new?template=bug_report.md)
- [Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions)
