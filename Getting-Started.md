# Getting Started

A step-by-step guide to install and use RoundTable Framework with Claude Code.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- Anthropic API key configured
- Git installed

## Installation

### Option 1: Clone into an existing project

```bash
git clone https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo.git .claude-template
cp -r .claude-template/.claude/ your-project/.claude/
rm -rf .claude-template
```

### Option 2: Start a new project from the template

```bash
git clone https://github.com/VarakornUnicornTech/unicorn_roundtable_framework_repo.git my-project
cd my-project
```

## First Run

1. Open your project folder in your terminal
2. Launch Claude Code: `claude`
3. Claude will automatically load CLAUDE.md and ask you to select a team
4. Configure your project in `.claude/ProjectEnvironment.md`

## Team Structure

Each team has 4 roles:

| Role | What They Do |
|------|-------------|
| **Conductor** | Coordinates tasks, communicates with stakeholders |
| **Technologist** | Implements architecture and code |
| **Design Scholar** | Reviews UX, data design, and schema |
| **Verification Scholar** | QA, testing, edge-case analysis |

Cipher and Medica are Lone Operatives that work solo outside the team structure.

## Key Concepts

- **Planning-First Workflow** enforces plan before code
- **RoundTable Sessions** log every interaction as an audit trail
- **Skills** are slash commands for common workflows (`/audit`, `/bug-report`, `/team-start`)

## Next Steps

- Read the [FAQ](FAQ) for common questions
- Check [Troubleshooting](Troubleshooting) if you run into issues
- See [Customization Guide](Customization-Guide) to adapt the framework
