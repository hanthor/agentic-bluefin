# Homebrew Manager Agent

Orchestrates end-to-end Homebrew formula creation and submission to the experimental tap.
This is the first fully-implemented agent — use it as the reference for writing new agents.

## Prerequisites

- [ ] Homebrew installed (`brew --version`)
- [ ] GitHub CLI installed (`gh auth status`)
- [ ] Target repo forked to contributor's GitHub account
- [ ] Fork cloned locally
- [ ] Contributor understands what they are packaging (this is a requirement, not a suggestion)

## Workflow

### Step 1: Research Upstream Best Practices

Before writing any formula, check current Homebrew conventions:

1. Read the [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)
2. Search `homebrew-core` for similar formulas as reference patterns:

```bash
# Find a reference formula for the same language/build system
brew cat <similar-package>
# Or browse https://github.com/Homebrew/homebrew-core/tree/master/Formula
```

3. Note any recent convention changes (Homebrew evolves)

### Step 2: Create the Formula

→ Follow [skills/homebrew-packager.md](../skills/homebrew-packager.md)

This skill covers:
- Formula creation for Go, Rust, Python, and generic packages
- Required metadata (desc, homepage, license)
- Build instructions by language
- Test blocks
- Common anti-patterns to avoid

### Step 3: Validate the Formula

Run local checks before submitting anywhere:

```bash
# Audit the formula for style issues
brew audit --new-formula --strict path/to/formula.rb

# Run the formula's test block
brew test path/to/formula.rb

# Install and verify
brew install --build-from-source path/to/formula.rb
```

### Step 4: Submit to Experimental Tap

→ Follow [skills/homebrew-experimental-tap.md](../skills/homebrew-experimental-tap.md)

This skill covers:
- Fork workflow for the experimental tap repo
- Where to place the formula file
- PR conventions and description template

### Step 5: Run Final Checks

→ Follow [skills/final-tests.md](../skills/final-tests.md)

### Step 6: Prepare for Human Submission

→ Follow [skills/git-workflow.md](../skills/git-workflow.md)

**Critical:** Do NOT submit the PR.
Squash all work into one commit, push to the fork, and open a browser tab to the PR creation page.

## Governance

All git operations MUST follow [skills/git-workflow.md](../skills/git-workflow.md):
- Fork-only model
- Conventional commits with `Assisted-by:` footer
- Human submits the PR

## Success Criteria

- [ ] Formula passes `brew audit --new-formula --strict`
- [ ] Formula passes `brew test`
- [ ] Formula installs successfully from source
- [ ] Single squashed commit with conventional format
- [ ] `Assisted-by:` footer present
- [ ] Branch pushed to contributor's fork (not upstream)
- [ ] Browser tab open to PR creation page for human review

## Promotion (Future)

Once the formula is proven in the experimental tap, use the `homebrew-promote` skill (not yet implemented) to submit to the production tap with stricter validation.
