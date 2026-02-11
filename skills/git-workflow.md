# Git Workflow

The governance skill.
Every agent MUST follow this workflow for all git operations.
These rules are **non-negotiable**.

## When to Use This Skill

Use this skill whenever you are making git commits, pushing code, or preparing for PR submission.
This skill is referenced by every agent as the final step.

## Prerequisites

- Git installed and configured
- GitHub CLI installed (`gh auth status`)
- Target repo forked to contributor's GitHub account

## Instructions

### 1. Work in a Fork — ALWAYS

```bash
# CORRECT — clone your fork
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
git remote add upstream https://github.com/ublue-os/<repo>.git

# WRONG — never clone upstream for modifications
git clone https://github.com/ublue-os/<repo>.git  # DO NOT DO THIS
```

### 2. Create a Feature Branch

```bash
# Branch from the latest upstream main
git fetch upstream
git checkout -b feat/<description> upstream/main
```

Branch naming convention:

| Prefix | Use |
|---|---|
| `feat/` | New feature or addition |
| `fix/` | Bug fix |
| `docs/` | Documentation changes |
| `refactor/` | Code restructuring |

### 3. Make Changes and Commit

Commits during development can be messy — they will be squashed.
But each commit message should still be descriptive enough to understand later.

### 4. Squash Before Push

All work MUST be squashed into a **single, clean commit** before pushing:

```bash
# Squash all commits on the branch into one
git rebase -i upstream/main

# In the editor: mark all commits except the first as "squash" or "fixup"
# Write the final commit message following conventional commits format
```

### 5. Write the Commit Message

Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>(<scope>): <description>

<body - what and why, not how>

Assisted-by: <Model Name> via <Tool Name>
```

**Required elements:**

| Element | Example |
|---|---|
| Type | `feat`, `fix`, `docs`, `refactor`, `chore` |
| Scope | `formula`, `skill`, `wallpaper`, `packages` |
| Description | Imperative mood, lowercase, no period |
| Assisted-by footer | `Assisted-by: Gemini 2.5 Pro via Gemini Code Assist` |

**Full example:**

```
feat(formula): add just v1.40.0 to experimental tap

Add Homebrew formula for just, a command runner.
Formula builds from source using Cargo, includes shell
completions and man page installation.

Verified with brew audit --new-formula --strict.
Referenced pattern from homebrew-core/Formula/j/just.rb.

Assisted-by: Claude 4 Sonnet via OpenCode
```

### 6. Push to Your Fork

```bash
# Push to YOUR fork, never upstream
git push origin feat/<description>
```

### 7. Open Browser for PR — STOP HERE

```bash
# Open the PR creation page in the browser
# The HUMAN fills in the description and clicks submit
gh pr create --web --repo ublue-os/<repo>
```

**DO NOT use `gh pr create` without `--web`.**
**DO NOT auto-fill the PR description.**
**DO NOT submit the PR programmatically.**

The human must:
1. Read the diff
2. Understand the changes
3. Write the PR description in their own words
4. Click submit

## Examples of Correctness

### Good: Clean single commit with proper format

```
$ git log --oneline -1
a1b2c3d feat(formula): add my-tool v1.0.0 to experimental tap
```

### Good: Assisted-by footer present

```
$ git log -1 --format="%b"
Add Homebrew formula for my-tool.

Assisted-by: Gemini 2.5 Pro via Goose
```

### Good: Branch on fork, not upstream

```
$ git remote -v
origin    https://github.com/castrojo/bluefin.git (push)  ← YOUR fork
upstream  https://github.com/ublue-os/bluefin.git (fetch) ← read-only
```

## Anti-Patterns

### ❌ WRONG: Multiple commits in the PR

```
$ git log --oneline upstream/main..HEAD
a1b2c3d fix typo
b2c3d4e actually fix the other thing
c3d4e5f add the package
d4e5f6g initial attempt

# BAD — squash this into ONE commit before pushing
```

### ❌ WRONG: Pushing to upstream

```bash
# BAD — never push directly to upstream
git push upstream feat/my-change  # ABSOLUTELY NOT
```

### ❌ WRONG: Auto-submitting the PR

```bash
# BAD — submits without human review
gh pr create --title "feat: add thing" --body "added thing"

# GOOD — opens browser for human to fill in
gh pr create --web --repo ublue-os/<repo>
```

### ❌ WRONG: Missing Assisted-by footer

```
feat(formula): add my-tool

Added formula.
# Missing: Assisted-by footer — REQUIRED for AI-assisted commits
```

### ❌ WRONG: Non-conventional commit format

```
# BAD — not conventional commits
Added the new package and fixed some stuff
Update formula.rb
```

## References

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) — commit message standard
- [Bluefin AGENTS.md — Attribution Requirements](https://github.com/ublue-os/bluefin/blob/main/AGENTS.md) — where the Assisted-by rule comes from
