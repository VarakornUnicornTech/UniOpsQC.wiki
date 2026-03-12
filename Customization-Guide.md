# Customization Guide

## Rename Authority Title

Replace `Chief Manager Martin` in CLAUDE.md and all 8 policy files with your preferred title.

## Rename Team Members

Edit Team Roster files in `.claude/TeamDocument/2. Team Roster/`. Change code names, descriptions, and voice styles.

## Add a New Team

1. Create roster file: `.claude/TeamDocument/2. Team Roster/7. Team_YourTeam.md`
2. Add to CLAUDE.md (Roster section + routing table)
3. Create persona skill: `.claude/skills/YourTeam/SKILL.md`
4. Create Team Chat folders with HandOver subfolder

## Remove a Team

Delete or ignore the roster file. Remove references from CLAUDE.md routing table.

## Modify Policies

All 8 policies in `.claude/TeamDocument/1. Policies/` are customizable:

| File | Covers |
|------|--------|
| 01 Logging | Log format, rotation limits |
| 02 Tickets | Ticket format, status values |
| 03 Team Chat | Cross-team communication |
| 04 Development | Folder structure, planning workflow |
| 05 Pre-Existing Codebase | Scan protocol levels |
| 06 Debugging | Debug probe format |
| 07 Parallel Execution | ZCB rules, ticket ownership |
| 08 Skills | Skill catalog, orchestration modes |

## Create a Custom Skill

Create `.claude/skills/my-skill/SKILL.md` with your prompt instructions. Available immediately as `/my-skill`.

## Solo Use

Use only Overseer team. Simplify multi-team policies. Keep planning-first workflow and debugging protocol.

## Keep Customizations Through Updates

1. `/template-check` to see new versions
2. `/template-diff` to compare changes
3. `/template-apply recommended` for non-breaking updates
4. `/template-rollback` if needed

---

*[Open a Discussion](https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo/discussions) if you need help.*
