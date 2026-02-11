# Agents

Agents are **orchestrator workflows** — each one sequences [skills](../skills/) to accomplish an end-to-end task.

## When to Use an Agent

Use an agent when you have a multi-step workflow that:

- Involves multiple skills in a specific order
- Has decision points (e.g., "if Go app, use this pattern; if Rust, use that")
- Needs governance enforcement (fork-only, commit conventions)
- Benefits from a single entry point for the human

## Agent Format

Every agent follows this structure:

```markdown
# Agent Name

Brief description of what this agent accomplishes.

## Prerequisites

What must be true before this agent runs (tools installed, repos cloned, etc.)

## Workflow

Step-by-step orchestration:

### Step 1: [Name]
What to do. Reference skills with relative paths:
→ Follow [skills/skill-name.md](../skills/skill-name.md)

### Step 2: [Name]
...

## Governance

→ Follow [skills/git-workflow.md](../skills/git-workflow.md) for all git operations.

## Success Criteria

How to know the workflow completed correctly.
```

## Key Principles

1. **Agents invoke skills, not raw commands** — If you find yourself writing shell snippets in an agent, it probably belongs in a skill
2. **One agent per workflow** — Don't combine unrelated workflows
3. **Skills are shared, agents are specific** — The same `homebrew-packager` skill is used by `homebrew-manager`, `wallpaper-management`, and future agents
4. **Governance is always the last step** — Every agent ends with `git-workflow` and `final-tests`

## Available Agents

| Agent | Status | Purpose |
|---|---|---|
| [homebrew-manager.md](homebrew-manager.md) | ✅ Active | Homebrew packaging + tap management |
| [wallpaper-management.md](wallpaper-management.md) | ✅ Active | End-to-end wallpaper shipping |
| iso-creator.md | 🔮 Future | ISO build orchestration |
| local-dev.md | 🔮 Future | Local development environment setup |
| openqa.md | 🔮 Future | OpenQA test management |
| mcp-onboarding.md | 🔮 Future | Automated MCP server setup ([bluespeed#1](https://github.com/castrojo/bluespeed/issues/1)) |
