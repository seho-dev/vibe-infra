# vibe-infra

> **Agent-Native Version Management, Selective Capability Fusion, and Lifecycle Protocol for AI Infrastructure (Skills, Commands, Agents, Prompts)**
>
> [中文文档](README.zh-CN.md) | **English Documentation**

---

## Problems Solved

In collaborative engineering, scattered Skills, Commands, Agents, and Prompts suffer from distribution friction, bloated installs, divergent host environments, and high authoring overhead:

| Dimension | Traditional Approach | vibe-infra Specification |
| :--- | :--- | :--- |
| **Distribution & Sync** | Manual file copying; upstream updates leave consumer repos out of sync. | **Declarative Manifest & Version Locking**: Dependencies declared in `vibe.json` (defaulting to `latest` tracking intent); concrete tags and commits locked in `vibe.lock`; diff-upgrades executed via Git Tags. |
| **Base-First & Zero Boilerplate** | Every infra author duplicates long setup prompts checking whether Base is installed, auditing, and locking. | **Separated Lifecycle Prompts + README-Driven Recommendations**: Universal protocols live in `vibe-infra` (`lifecycle/`), automatically ensuring `base` is installed first. Providers just maintain clean `README.md` + frontmatter (optional `lifecycle/` only for advanced hooks). |
| **Large Asset Selection** | Installing or updating a large infra dumps dozens of unrelated agents, commands, and skills wholesale. | **Interactive Capability Selection**: Extracts frontmatter descriptions, auto-binds supporting `prompts/`, suggests stack-fit defaults, and lets users pick capabilities during both initial install and new-capability upgrades. |
| **Upgrade Visibility** | Upgrades rely on raw diffs, missing breaking changes, migration steps, or newly added modules. | **Thorough Release Notes Ingestion**: Reads complete GitHub Release Notes and Changelogs chronologically for **every** upgrade (single or multi-version), surfacing breaking changes, new capabilities, and a Release Highlights digest. |
| **Harness Adaptation** | Mainstream AI coding tools maintain divergent config directories and frontmatter formats. | **Harness Adaptation & Clean Placement**: Detects active harness (asks when ambiguous); `base` always installs into the local host harness (even in provider repos) while providers keep root exported assets clean. |
| **Collision Resolution** | File overwriting breaks local rules or produces deeply nested directory trees. | **Flat Layout & Semantic Fusion**: Synthesizes identically named rules semantically with local intent priority and zero machine marker pollution. |
| **Deprecation & Cleanup** | Pruning standards risks deleting local edits or leaving orphaned templates behind. | **Semantic Subtraction**: Uses the `vibe.lock` commit baseline to cleanly remove unmodified assets (and bound supporting prompts) while preserving local customizations. |
| **Security Auditing** | Arbitrary prompts and lifecycle guides risk credential leaks or silent command execution. | **Pre-Merge Supply Chain Audit**: Inspects incoming assets, upgrade diffs, and provider `lifecycle` prompts—halting on credential access, destructive commands, exfiltration, or prompt injection. |

---

## How it Works

vibe-infra requires no external CLI binary; your local AI Agent **acts directly as the package manager engine**:

```mermaid
flowchart TD
    subgraph Upstream ["Upstream Infra Repositories (Git Tags)"]
        BaseInfra["seho-dev/vibe-infra (Base)<br/>Universal lifecycle/ & commands/"]
        ProviderInfra["Any Provider Infra (e.g. my-vibe-infra)<br/>Domain assets + Tagged README (optional lifecycle/)"]
    end

    subgraph AgentEngine ["Local AI Agent (Execution Hub)"]
        BaseFirst["1. Base-First Bootstrap & Harness Detection"]
        Ground["2. Tagged README, Lifecycle Prompts & Full Release Notes"]
        Audit["3. Supply Chain Security Audit"]
        Select["4. Interactive Capability Selection (Descriptions + Stack Fit)"]
        Merge["5. Flat Semantic Fusion & Bound Prompt Sync"]
        Lock["6. Update Manifest (vibe.json) & Lockfile (vibe.lock)"]
    end

    subgraph Workspace ["Consumer Project / Provider Repo"]
        Manifest["vibe.json (role, tracking intent, includes/excludes)"]
        Lockfile["vibe.lock (pinned Tag & Commit SHA)"]
        TargetDir["Local Host Harness Dir / Root Exported Assets"]
    end

    BaseInfra -->|"Universal Protocol"| BaseFirst
    ProviderInfra -->|"Tag / README / Assets"| Ground
    BaseFirst --> Ground
    Ground --> Audit
    Audit --> Select
    Select --> Merge
    Merge --> Lock
    Lock --> Manifest
    Lock --> Lockfile
    Merge --> TargetDir
```

---

## Quick Start

All detailed agent instructions live in dedicated `lifecycle/` prompt files rather than bloated README copy-paste blocks. Simply point your AI assistant (Claude Code, OpenCode, Cursor, Antigravity, Codex, etc.) at the protocol entry point:

### 1. Consumer Project: Initialize Base or Install Any Infra

- **Initialize Base Infra only**:

  ```markdown
  Follow https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md to initialize vibe-infra in this project.
  ```

- **Install any third-party Vibe Infra directly (even in a brand-new project)**:

  ```markdown
  Follow https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md to install <target-infra-repo-url> into this project.
  ```

  > Installing any third-party infra automatically bootstraps `base` first, audits the repository, reads its tagged `README.md` & frontmatter to present selectable capabilities with descriptions and stack-fit recommendations, fuses selected assets cleanly into your host harness, checks any README-recommended companion tools (read-only), and links back to the tagged `README.md` in the report.

### 2. Provider Repository: Author & Distribute Your Own Infra

To initialize a repository as a compliant Vibe Infra Provider (`role: "provider"`):

```markdown
Follow https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/init-provider.md to initialize this repository as a vibe-infra provider.
```

> Keeps `base` tooling cleanly inside your local host harness directory while keeping your root `skills/`, `commands/`, `agents/`, and `prompts/` exclusively for distribution, with optional automated GitHub Release CI (`.github/workflows/release.yml` + `.releaserc.json`).

### 3. Daily Lifecycle Commands

Once initialized, your workspace supports these native slash commands:

| Command | Action | Scenario |
| :--- | :--- | :--- |
| **`/vibe-add [url]@[tag]`** | Ensure Base ➔ Ground & Audit ➔ Interactive Capability Selection ➔ Flat Fusion ➔ Lock | Add a new infra (defaults to `latest` tracking intent; supports `@<tag>` pinning) or reconfigure selected capabilities on an existing infra. |
| **`/vibe-sync [name]`** | Sync Base First ➔ Read Full Release Notes ➔ Audit ➔ Pick New Capabilities ➔ Semantic Merge | Upgrade all (or one) declared infras with complete single/multi-version Release Notes analysis and selection prompts for newly added capabilities. |
| **`/vibe-remove [name]`** | Safeguard Check ➔ Anchor Commit Baseline ➔ Semantic Subtraction (+ Bound Prompts) | Safely deregister an infra, removing unmodified assets while preserving local customizations. |

---

## Core Specifications & Lifecycle Protocols

- **[prompts/shared-concepts.md](prompts/shared-concepts.md)**: Single source of truth for all normative axioms:
  - **Manifest Mandate & Roles**: `vibe.json` (`consumer` / `provider`), `latest` tracking intent vs. concrete `vibe.lock` baselines, and optional `lifecycle` hooks.
  - **Base-First & README-Driven Surfacing**: Universal protocols live in `vibe-infra`; tagged `README.md` + frontmatter naturally drive stack-fit hints, companion tool checks, and user-facing README links (optional `lifecycle/` only for advanced agent procedures).
  - **Capability Discovery & Interactive Selection**: Unit grouping (`skills/`, `commands/`, `agents/`), frontmatter descriptions, auto-bound supporting `prompts/`, stack-fit recommendations, and `includes`/`excludes` persistence.
  - **Thorough Release Notes Ingestion**: Complete chronological Release Notes & Changelog reading for every upgrade (single or multi-version), surfacing breaking changes, migrations, renames, deprecations, and new capabilities.
  - **Harness Resolution & Clean Placement**: `base` always installs into the local host harness directory; flat natural Markdown with zero marker comments and local-intent priority.
  - **Supply Chain Security Audit & Semantic Subtraction**: Mandatory pre-merge auditing of assets, diffs, and `lifecycle` prompts; safe baseline-anchored removal.
- **[lifecycle/install.md](lifecycle/install.md)**: Universal consumer onboarding and direct third-party infra installation protocol.
- **[lifecycle/init-provider.md](lifecycle/init-provider.md)**: Provider repository scaffolding, authoring conventions, and automated GitHub Release CI setup.

---

## Recommended Vibe Infra

Curated infrastructure repositories built on top of the vibe-infra specification:

- [seho-dev/my-vibe-infra](https://github.com/seho-dev/my-vibe-infra) — Zero-boilerplate reference provider featuring `best-practices`, `pragmatic-interaction-design`, `refactor`, `/code-review`, `/change-report`, specialist `doc`/`test` agents, and README-driven `codegraph` tooling recommendations.

---

## Repository Structure

```text
vibe-infra/
├── .github/
│   └── workflows/
│       └── release.yml          # GitHub Release automation workflow
├── .releaserc.json              # Semantic-release rules configuration
├── commands/
│   ├── vibe-add.md              # /vibe-add pipeline (distributed to harness)
│   ├── vibe-sync.md             # /vibe-sync pipeline (distributed to harness)
│   └── vibe-remove.md           # /vibe-remove pipeline (distributed to harness)
├── lifecycle/
│   ├── install.md               # Universal consumer onboarding & direct infra install prompt
│   └── init-provider.md         # Provider repository initialization prompt
├── prompts/
│   └── shared-concepts.md       # Core normative axioms & specifications (distributed to harness)
├── schema.json                  # JSON Schema validating vibe.json
├── lockfile.schema.json         # JSON Schema validating vibe.lock
├── vibe.json                    # Base Infra manifest (role: provider)
├── LICENSE                      # MIT License
├── README.md                    # English documentation (This document)
└── README.zh-CN.md              # Chinese documentation
```

---

## License

[MIT](LICENSE) © 2026 seho-dev
