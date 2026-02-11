# Add System Packages

How to add RPM, COPR, or EPEL packages to the Bluefin image.

## When to Use This Skill

Use this skill when you need to add a package that gets baked into the Bluefin container image (as opposed to Homebrew or Flatpak packages which are user-space).

## Prerequisites

- Fork of [ublue-os/bluefin](https://github.com/ublue-os/bluefin) cloned locally
- Understanding of which package source to use (Fedora repos, COPR, EPEL)

## Instructions

### 1. Determine the Package Source

| Source | When to Use | Example |
|---|---|---|
| Fedora repos | Package is in the default Fedora repositories | `htop`, `neovim` |
| COPR | Package is in a COPR repository | Nightly builds, user-contributed packages |
| EPEL | Package is in Extra Packages for Enterprise Linux | Rarely needed for Bluefin |

### 2. Adding a Fedora Repo Package

Edit `build_files/base/04-packages.sh` in the Bluefin repo.

Find the appropriate package array and add to it:

```bash
# In build_files/base/04-packages.sh
# Find the INCLUDED_PACKAGES array and add your package alphabetically
INCLUDED_PACKAGES=(
    # ... existing packages ...
    my-new-package
    # ... existing packages ...
)
```

### 3. Adding a COPR Package

COPR packages require two steps — enabling the repo and installing the package.

```bash
# Step 1: Enable the COPR repo
# Add to the COPR repo setup section of 04-packages.sh
dnf -y copr enable <username>/<repo>

# Step 2: Add the package to the install list
INCLUDED_PACKAGES=(
    # ... existing packages ...
    copr-package-name
    # ... existing packages ...
)
```

### 4. Verify the Package Exists

Before committing, verify the package is available:

```bash
# For Fedora repo packages
dnf info <package-name>

# For COPR packages
dnf copr search <search-term>
# Or check https://copr.fedorainfracloud.org/
```

### 5. Build and Test

```bash
# Build the image locally to verify
just build bluefin latest main

# Verify the package is installed in the built image
podman run --rm <built-image> rpm -q <package-name>
```

## Examples of Correctness

### Good: Package added alphabetically to the correct array

```bash
INCLUDED_PACKAGES=(
    gnome-tweaks
    htop           # ← added here, alphabetical order
    neofetch
)
```

### Good: COPR repo enabled with proper syntax

```bash
# Enable the terra repo for additional packages
dnf -y copr enable terrapkg/terra
```

### Good: Package verified before committing

```bash
$ dnf info htop
Name         : htop
Version      : 3.3.0
Repository   : fedora
Summary      : Interactive process viewer
```

## Anti-Patterns

### ❌ WRONG: Adding packages to the wrong build stage

```bash
# BAD — adding a base package to the dx build scripts
# File: build_files/dx/packages.sh  ← WRONG for base packages

# GOOD — base packages go in base
# File: build_files/base/04-packages.sh  ← CORRECT
```

**Why:** Base packages are for all Bluefin users.
DX packages are only for the developer experience variant.

### ❌ WRONG: Not sorting alphabetically

```bash
# BAD — breaks the maintainable ordering
INCLUDED_PACKAGES=(
    neofetch
    htop        # ← should be before neofetch
    gnome-tweaks
)
```

### ❌ WRONG: Adding a COPR package without enabling the repo

```bash
# BAD — package install will fail because the repo isn't enabled
INCLUDED_PACKAGES=(
    some-copr-only-package  # ← dnf doesn't know where to find this
)
```

### ❌ WRONG: Copy-pasting COPR enable snippets without checking

Always verify the COPR repo is active and the package name is correct.
Don't trust old Discord messages or issue comments — they may reference defunct repos.

## References

- [Bluefin AGENTS.md — Package Management](https://github.com/ublue-os/bluefin/blob/main/AGENTS.md) — upstream package configuration details
- [Fedora Package Sources](https://packages.fedoraproject.org/) — search for Fedora packages
- [COPR](https://copr.fedorainfracloud.org/) — Fedora community package repos
- [build_files/base/04-packages.sh](https://github.com/ublue-os/bluefin/blob/main/build_files/base/04-packages.sh) — the actual package script
