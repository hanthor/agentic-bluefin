# Skills

Skills are **reusable building blocks** — each one teaches an AI agent how to do one specific thing, with concrete examples of correct and incorrect approaches.

## When to Write a Skill

Write a skill when you have knowledge that:

- Gets repeated across multiple workflows
- Has non-obvious gotchas that people (or agents) get wrong
- Benefits from "do this / don't do this" examples
- Is currently spread across Discord, issues, or tribal knowledge

## Skill Format

Every skill follows this structure:

```markdown
# Skill Name

One-line description of what this skill teaches.

## When to Use This Skill

Describe the situations where this skill applies.

## Prerequisites

Tools, repos, or knowledge needed before using this skill.

## Instructions

Step-by-step instructions with code examples.

## Examples of Correctness

Concrete examples of the RIGHT way to do things.
Pull from production repos when possible.

## Anti-Patterns

Concrete examples of the WRONG way — and WHY it's wrong.

## References

Links to upstream docs, production examples, related skills.
```

## Key Principles

1. **Examples are everything** — A skill without concrete examples is just docs. Show real production code and real mistakes
2. **One capability per skill** — `homebrew-packager` doesn't also cover tap management — that's `homebrew-experimental-tap`
3. **Cross-tool compatibility** — No tool-specific instructions. Write for "any AI agent that can read markdown"
4. **Keep it current** — Skills reference upstream docs. When upstream changes, update the skill
5. **Anti-patterns prevent repeat mistakes** — If an agent got something wrong, add it to the anti-patterns section

## Available Skills

| Skill | Status | Purpose |
|---|---|---|
| [homebrew-packager.md](homebrew-packager.md) | ✅ Active | Create Homebrew formulas |
| [homebrew-experimental-tap.md](homebrew-experimental-tap.md) | ✅ Active | Submit to experimental tap |
| [add-system-packages.md](add-system-packages.md) | ✅ Active | Add RPM/COPR/EPEL packages to the image |
| [check-wallpaper.md](check-wallpaper.md) | ✅ Active | Validate wallpaper images |
| [git-workflow.md](git-workflow.md) | ✅ Active | Fork-only, squash, conventional commits |
| [final-tests.md](final-tests.md) | ✅ Active | End-of-workflow validation checklist |
| gnome-wallpaper.md | 🔮 Future | GNOME wallpaper XML packaging |
| kde-wallpaper.md | 🔮 Future | KDE wallpaper packaging |
| gnome-extensions.md | 🔮 Future | GNOME extension submodule management |
| homebrew-promote.md | 🔮 Future | Promote formula to production tap |
