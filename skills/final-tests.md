# Final Tests

Standard validation checklist that every agent runs before presenting work to the human.

## When to Use This Skill

Use this skill as the **last step before** [git-workflow.md](git-workflow.md) in every agent.
It catches common mistakes before the human sees the PR.

## Prerequisites

- All previous workflow steps completed
- Changes staged and ready to review

## Instructions

Run each check.
If any check fails, fix the issue before proceeding to `git-workflow.md`.

### 1. File Verification

```bash
# Verify all expected files exist
ls -la <list of files that should have been created/modified>

# Verify no unexpected files were created
git status --short
# Only expected files should appear
```

### 2. Markdown Lint (if applicable)

```bash
# Check markdown files for formatting issues
markdownlint <changed-files>

# Common fixes:
# - Trailing whitespace
# - Missing blank lines around headers
# - Inconsistent list markers
```

### 3. Syntax Validation

| File Type | Validation Command |
|---|---|
| JSON | `python3 -m json.tool <file>` or `jq . <file>` |
| YAML | `python3 -c "import yaml; yaml.safe_load(open('<file>'))"` |
| Ruby (Homebrew) | `ruby -c <file>` |
| Shell scripts | `shellcheck <file>` or `bash -n <file>` |
| Just recipes | `just --check` |

### 4. Commit Hygiene

```bash
# Verify single commit (should be squashed)
COMMIT_COUNT=$(git rev-list --count upstream/main..HEAD)
if [ "$COMMIT_COUNT" -ne 1 ]; then
    echo "FAIL: Expected 1 commit, found $COMMIT_COUNT. Squash first."
fi

# Verify conventional commit format
COMMIT_MSG=$(git log -1 --format="%s")
echo "$COMMIT_MSG"
# Must match: <type>(<scope>): <description>

# Verify Assisted-by footer
git log -1 --format="%b" | grep -i "Assisted-by:"
# Must be present
```

### 5. No Sensitive Data

```bash
# Check for accidentally committed secrets or tokens
git diff upstream/main..HEAD -- . | grep -iE "(token|secret|password|api_key|private_key)" || true

# Check for large binary files
git diff --stat upstream/main..HEAD | grep -E "\+.*Bin"
```

### 6. Fork Verification

```bash
# Verify you're pushing to a fork, not upstream
PUSH_URL=$(git remote get-url origin)
echo "Push target: $PUSH_URL"

# This should contain your GitHub username, NOT ublue-os or projectbluefin
echo "$PUSH_URL" | grep -v "ublue-os/" | grep -v "projectbluefin/" || {
    echo "FAIL: origin points to upstream, not your fork!"
    exit 1
}
```

## Checklist Summary

- [ ] All expected files exist
- [ ] No unexpected files created
- [ ] Markdown files pass `markdownlint` (if applicable)
- [ ] Syntax validation passes for all changed files
- [ ] Exactly one squashed commit
- [ ] Commit message follows conventional commits
- [ ] `Assisted-by:` footer present
- [ ] No secrets or sensitive data
- [ ] Origin remote points to fork, not upstream

## Anti-Patterns

### ❌ WRONG: Skipping final tests to "save time"

Final tests exist because agents make mistakes.
Skipping them means the human finds the mistakes during PR review.
That wastes more time than running the checks.

### ❌ WRONG: Fixing issues silently

If a check fails and you fix it, **re-run all checks** from the beginning.
Fixes can introduce new issues.

## References

- [git-workflow.md](git-workflow.md) — the next step after final tests
