# Wallpaper Management Agent

Orchestrates end-to-end wallpaper shipping for Bluefin — from image validation through GNOME/KDE packaging to Homebrew distribution.

## Prerequisites

- [ ] New wallpaper image file available locally
- [ ] `imagemagick` installed (for validation — `identify --version`)
- [ ] Homebrew installed (`brew --version`)
- [ ] GitHub CLI installed (`gh auth status`)
- [ ] Relevant repos forked: `ublue-os/bluefin`, `ublue-os/artwork`
- [ ] Forks cloned locally

## Workflow

### Step 1: Validate the Wallpaper

→ Follow [skills/check-wallpaper.md](../skills/check-wallpaper.md)

This skill validates:
- No alpha channel (wallpapers must be opaque)
- 16:9 aspect ratio
- Minimum resolution (3840×2160 preferred)
- File format (JPEG or PNG, no WebP for desktop wallpapers)
- File size sanity check

**If validation fails, STOP.** Report issues to the human before proceeding.

### Step 2: Package for GNOME

→ Follow [skills/gnome-wallpaper.md](../skills/gnome-wallpaper.md) *(planned)*

This skill covers:
- Creating the GNOME wallpaper XML descriptor
- Light and dark variant handling
- Naming conventions for Bluefin
- Placement in the correct directory structure

### Step 3: Package for KDE

→ Follow [skills/kde-wallpaper.md](../skills/kde-wallpaper.md) *(planned)*

This skill covers:
- KDE wallpaper metadata format
- Package structure for KDE wallpaper packages

### Step 4: Submit to Artwork Repo

The wallpaper files go to [ublue-os/artwork](https://github.com/ublue-os/artwork):

1. Ensure you are working in the contributor's fork of `ublue-os/artwork`
2. Add the wallpaper image and XML/metadata to the correct directory
3. Follow naming conventions: `bluefin-<name>-<month>-<year>`

### Step 5: Create Homebrew Wallpaper Package

→ Invoke the [Homebrew Manager Agent](homebrew-manager.md) with the wallpaper package as the target

Bluefin-specific instructions:
- The formula should download the wallpaper from `ublue-os/artwork` releases
- Include both GNOME and KDE variants
- Target repo: the experimental tap first

### Step 6: Run Final Checks

→ Follow [skills/final-tests.md](../skills/final-tests.md)

### Step 7: Prepare for Human Submission

→ Follow [skills/git-workflow.md](../skills/git-workflow.md)

**This workflow may produce multiple PRs** (artwork repo + Homebrew tap).
Prepare each one separately. The human submits each PR individually.

## Governance

All git operations MUST follow [skills/git-workflow.md](../skills/git-workflow.md).

## Success Criteria

- [ ] Wallpaper passes all validation checks
- [ ] GNOME XML descriptor created and valid
- [ ] Wallpaper added to artwork repo fork
- [ ] Homebrew formula created and passes `brew audit`
- [ ] All commits squashed with conventional format and `Assisted-by:` footer
- [ ] Browser tabs open for human to submit PRs

## Example Invocation

```
Human: "Let's ship this wallpaper for November 2027"
*attaches bluefin-aurora-november-2027.png*

Agent reads this file → runs check-wallpaper → packages for GNOME →
packages for KDE → creates Homebrew formula → prepares PRs →
opens browser tabs → human reviews and submits
```
