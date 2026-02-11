# Homebrew Experimental Tap

How to submit a formula to the Bluefin experimental Homebrew tap for testing before production promotion.

## When to Use This Skill

Use this skill after creating a formula with [homebrew-packager.md](homebrew-packager.md) when you want to publish it for testing.
The experimental tap is for formulas that are not yet ready for production.

## Prerequisites

- Formula created and passing `brew audit` (via [homebrew-packager.md](homebrew-packager.md))
- GitHub CLI installed (`gh auth status`)
- Experimental tap repo forked to contributor's GitHub account

## Instructions

### 1. Fork the Experimental Tap

```bash
# Fork the experimental tap repo (if not already forked)
gh repo fork ublue-os/homebrew-experimental --clone

# Or if already forked, sync and clone
gh repo sync <username>/homebrew-experimental
git clone https://github.com/<username>/homebrew-experimental.git
cd homebrew-experimental
```

### 2. Add the Formula

Place the formula in the correct directory:

```bash
# Formulas go in the Formula/ directory
cp /path/to/my-tool.rb Formula/my-tool.rb
```

### 3. Test with the Tap

```bash
# Install from the local tap to verify
brew install --build-from-source ./Formula/my-tool.rb

# Run tests
brew test ./Formula/my-tool.rb

# Full audit
brew audit --new-formula --strict ./Formula/my-tool.rb
```

### 4. Prepare the Commit

→ Follow [git-workflow.md](git-workflow.md) for commit conventions.

```bash
git add Formula/my-tool.rb
git commit -m "feat(formula): add my-tool v1.0.0

Add Homebrew formula for my-tool, a useful tool description.

- Builds from source using Go/Rust/etc
- Includes test block
- Verified with brew audit --new-formula --strict

Assisted-by: <Model> via <Tool>"
```

### 5. Push and Prepare PR

```bash
git push origin feat/add-my-tool
```

**STOP.** Open a browser tab to the PR creation page.
The human fills in the description and submits.

## Examples of Correctness

### Good: PR title follows convention

```
feat(formula): add my-tool v1.0.0
```

### Good: PR description includes test results

```markdown
## What

Adds Homebrew formula for `my-tool` v1.0.0 to the experimental tap.

## Testing

- [x] `brew audit --new-formula --strict` passes
- [x] `brew install --build-from-source` succeeds
- [x] `brew test` passes
- [x] Installed binary runs correctly

## Notes

Referenced formula pattern from `homebrew-core/Formula/j/just.rb`.
```

## Anti-Patterns

### ❌ WRONG: Submitting directly to the production tap

The experimental tap exists for a reason.
All new formulas go through experimental first.

### ❌ WRONG: Including multiple formulas in one PR

One formula per PR.
Each formula gets its own review cycle.

### ❌ WRONG: Agent submits the PR automatically

The agent prepares everything.
The **human** submits the PR.

## References

- [homebrew-packager.md](homebrew-packager.md) — how to create the formula first
- [git-workflow.md](git-workflow.md) — commit and PR conventions
- [Homebrew Taps](https://docs.brew.sh/Taps) — how Homebrew taps work
