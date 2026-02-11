# Agentic Bluefin

> Markdown-driven agents and skills for AI-assisted Bluefin development.

## What Is This?

This repo is the central library of **agents** and **skills** that AI coding tools use to contribute to [Bluefin](https://github.com/ublue-os/bluefin). Everything here is a markdown file — no tool-specific configuration. Works with [Goose](https://github.com/block/goose), [OpenCode](https://github.com/opencode-ai/opencode), [Gemini](https://cloud.google.com/gemini), GitHub Copilot, or any agent that can read `.md` files.

## Agents vs. Skills

| | Agent | Skill |
|---|---|---|
| **What** | An orchestrator — a workflow that sequences skills | A reusable building block — a single capability |
| **Example** | `homebrew-manager.md` — end-to-end Homebrew packaging | `homebrew-packager.md` — how to create a formula |
| **Analogy** | A recipe (make this dish) | A technique (how to julienne) |
| **Reusability** | Workflow-specific | Used by any agent that needs the capability |

```
agents/homebrew-manager.md
  ├── invokes → skills/homebrew-packager.md
  ├── invokes → skills/homebrew-experimental-tap.md
  ├── invokes → skills/final-tests.md
  └── invokes → skills/git-workflow.md
```

## Governance Model

> [!IMPORTANT]
> These rules are **non-negotiable** and enforced by `AGENTS.md` in every Bluefin repo.

1. **Fork-only model** — All agent work happens in `~username/repo`, never directly on `ublue-os/*` or `projectbluefin/*`
2. **Human submits the PR** — Agents squash to one clean commit. The agent opens a browser tab. *You* fill in the PR description and click submit
3. **Human reviews skills and agents** — The specs themselves are human-reviewed markdown. The AI is the executor, not the architect
4. **Conventional commits** with `Assisted-by:` footer — Every AI-assisted commit discloses the model and tool
5. **Keep your slop in userspace** — The repos remain clean. Hot takes go in your fork, polished work gets PRed

## Quick Start

### For contributors using AI tools

1. Fork the target repo (e.g., `ublue-os/bluefin`) to your GitHub account
2. Clone your fork locally
3. Point your AI tool at the relevant agent file:
   ```bash
   # Goose example
   goose run -i agents/homebrew-manager.md

   # OpenCode example  
   opencode run -p "Follow agents/homebrew-manager.md to package hello"
   ```
4. Review the agent's output
5. Submit the PR yourself

### For skill/agent authors

See [docs/contributor-guide.md](docs/contributor-guide.md).

## Repo Structure

```
agents/          Orchestrator workflows (one per workflow)
skills/          Reusable capabilities (one per technique)
examples/        Reference implementations (known-good files)
tests/           Smoke tests for agent/skill discovery
docs/            Contributor guide, review process, architecture
```

## Related Repos

| Repo | Purpose |
|---|---|
| [ublue-os/bluefin](https://github.com/ublue-os/bluefin) | Main Bluefin image build |
| [ublue-os/bluefin-lts](https://github.com/ublue-os/bluefin-lts) | Bluefin LTS image build |
| [projectbluefin/common](https://github.com/projectbluefin/common) | Shared configurations and resources |

## License

Apache-2.0 — same as Bluefin.
