# Agent Instructions for agentic-bluefin

This document governs AI agent behavior when contributing to **this repository** (the agent/skill library itself). For instructions on contributing to the Bluefin image build repo, see the `AGENTS.md` in [ublue-os/bluefin](https://github.com/ublue-os/bluefin).

## Rules

### Fork-Only Model

**MANDATORY.** You MUST work in the contributor's personal fork, never directly on `projectbluefin/*` or `ublue-os/*` repos.

```bash
# CORRECT — work in the user's fork
git clone https://github.com/castrojo/agentic-bluefin.git
cd agentic-bluefin
git checkout -b feat/new-homebrew-skill

# WRONG — never clone the upstream directly for modifications
git clone https://github.com/projectbluefin/agentic-bluefin.git  # DO NOT DO THIS
```

### No Automatic PR Submission

**MANDATORY.** You MUST NOT automatically create or submit pull requests. Your job is to:

1. Make all changes in the fork
2. Squash everything into a single, clean commit
3. Push the branch to the fork
4. Open a browser tab to the PR creation page on GitHub
5. **Stop.** The human fills in the PR description and submits it

The human must understand what they are submitting. This is non-negotiable.

### Commit Conventions

Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
feat(skill): add homebrew-packager skill for Go applications

- Add formula template with correct Go build patterns
- Include examples from homebrew-core production formulas
- Add common anti-patterns section

Assisted-by: Gemini 2.5 Pro via Gemini Code Assist
```

**Required elements:**
- Conventional commit prefix (`feat`, `fix`, `docs`, `refactor`, etc.)
- Scope in parentheses (usually `skill`, `agent`, `docs`, or `tests`)
- `Assisted-by:` footer disclosing model name and tool name

### File Format Requirements

- All `.md` files must pass `markdownlint`
- Use ATX-style headers (`#`, not underlines)
- One sentence per line in prose sections (for better diffs)
- Code blocks must have language identifiers
- Skills must include `## Examples of Correctness` and `## Anti-Patterns` sections

### What You Can Do

- Create and modify markdown files in `agents/`, `skills/`, `docs/`, `tests/`
- Create example files in `examples/`
- Run `markdownlint` and fix formatting issues
- Run smoke tests via `tests/run-smoke-tests.sh`

### What You MUST NOT Do

- Push to upstream repos directly
- Create or submit pull requests
- Modify `.github/` workflow files without explicit human instruction
- Delete existing agents or skills without explicit human instruction
- Change governance rules in this file or `skills/git-workflow.md`
