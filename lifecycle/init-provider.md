# Vibe Infra: Provider Repository Initialization Protocol

> **Purpose**: Initialize a repository as a compliant Vibe Infra Provider (`role: "provider"`) that authors and distributes AI engineering capabilities (`skills/`, `commands/`, `agents/`, `prompts/`, `AGENTS.md`).
>
> **Zero-Boilerplate Principle**: Providers own only their domain capabilities, frontmatter descriptions, and `README.md`. Universal Base installation, security auditing, capability selection, README recommendation surfacing, release traversal, and locking are handled automatically by `seho-dev/vibe-infra`. Optional `lifecycle/` prompts are needed only for advanced agent-only procedures that don't belong in `README.md`.

```mermaid
flowchart LR
    A["1. Anchor Base Tag"] --> B["2. Confirm Metadata & Harness"]
    B --> C["3. Install Base in Local Harness"]
    C --> D["4. Scaffold Manifest & Conventions"]
    D --> E["5. Optional Release CI"]
    E --> F["6. Report"]
```

---

## Execution Pipeline

### Stage 1: Anchor to Stable Base Release
1. Resolve the latest released stable Git Tag of Base Infra (`https://github.com/seho-dev/vibe-infra`).
2. Verify Base Infra contains a valid root `vibe.json`.
3. Read Base Infra's `README.md`, `prompts/shared-concepts.md`, and this `lifecycle/init-provider.md` **at that resolved stable tag** into working memory.
   *(Cognition only: NEVER copy Base's `README.md` or `lifecycle/**` into the provider repository).*

### Stage 2: Gather Provider Metadata & Resolve Local Harness
1. Inspect the repository (directory layout, existing README/assets, git remote) to infer sensible defaults, then confirm with the user:
   - **`name`**: Unique provider identifier (`^[a-zA-Z0-9-_]+$`, e.g., `team-go-infra`).
   - **`description`**: Concise summary of what this provider offers.
   - **Exported asset categories**: Which root directories this provider will distribute (e.g., `skills/`, `commands/`, `agents/`, `prompts/`, `AGENTS.md`).
   - **Advanced optional `lifecycle/` hooks**: Default to **none** (a clear `README.md` + asset frontmatter already drives stack-fit recommendations and companion tool checks automatically). Only create `lifecycle/install.md` if the author needs complex agent-only setup steps that do not belong in `README.md`.
2. Detect the author's local host AI programming harness (e.g., `.claude/`, `.opencode/`, `.cursor/`, `.agents/`). If ambiguous or multiple candidates coexist, ask the user to confirm.

### Stage 3: Install Base Tooling into Local Harness (Keep Root Clean!)
1. Run Supply Chain Security Audit on Base Infra's exported assets (`commands/**/*.md`, `prompts/**/*.md`).
2. **Placement Rule**: Install Base Infra's lifecycle kernel (`commands/vibe-add.md`, `commands/vibe-sync.md`, `commands/vibe-remove.md`, `prompts/shared-concepts.md`) into the **local host harness directory** (e.g., `.claude/commands/`, `.claude/prompts/` or `.opencode/commands/`, `.opencode/prompts/`).
   - **Do NOT copy Base's `vibe-*.md` or `shared-concepts.md` into the provider's exported root `commands/` or `prompts/` directories.** Consumers automatically obtain `base` directly from `seho-dev/vibe-infra`, preventing stale copies and command collisions.

### Stage 4: Create Manifest, Lockfile & Authoring Scaffold
1. Create root `vibe.json`:
   ```json
   {
     "$schema": "https://raw.githubusercontent.com/seho-dev/vibe-infra/main/schema.json",
     "role": "provider",
     "name": "<provider-name>",
     "description": "<provider-description>",
     "includes": [
       "skills/**/*.md",
       "commands/**/*.md",
       "agents/**/*.md",
       "prompts/**"
     ],
     "excludes": [
       "README*.md",
       "LICENSE"
     ],
     "infrastructures": {
       "base": {
         "url": "https://github.com/seho-dev/vibe-infra",
         "version": "latest"
       }
     }
   }
   ```
   - Adjust `includes` to match the user's chosen asset categories (use `prompts/**` rather than `prompts/**/*.md` if templates include code files like `.ts`, `.py`, `.json`).
   - Add `"lifecycle": { "install": "lifecycle/install.md" }` only if the author explicitly opted for advanced agent-only setup procedures.
2. Create root `vibe.lock` locking Base Infra's resolved stable Git Tag, `resolvedCommit` SHA, `url`, and ISO-8601 `updatedAt`.
3. If the author opted for `lifecycle/install.md`, scaffold a minimal file containing **only** those advanced agent-specific steps—never duplicating `README.md` or universal Base install steps.
4. Recommend / scaffold concise consumer onboarding instructions in `README.md` (zero boilerplate):
   - Existing `vibe-infra` users: `/vibe-add <provider-repo-url>`
   - Fresh projects:
     ```markdown
     Follow https://github.com/seho-dev/vibe-infra/blob/main/lifecycle/install.md to install <provider-repo-url> into this project.
     ```
5. Remind the author of capability authoring best practices for great downstream UX:
   - **Self-describing frontmatter**: Every `skills/<name>/SKILL.md`, `commands/<name>.md`, and `agents/<name>.md` should include a crisp YAML frontmatter `description` (and `name` for skills) so consumers receive a clear interactive selection menu.
   - **Bound supporting prompts**: Place templates/references exclusive to an agent or command under `prompts/agents/<name>/` or `prompts/commands/<name>/` and reference them via relative links so they are automatically co-selected and co-removed with their parent capability.
   - **README-driven recommendations**: Document stack applicability and any recommended companion tools/MCPs directly in `README.md`—the Agent reads your tagged `README.md` during install and automatically surfaces missing tool checks and a clickable link back to your tagged `README.md` in the consumer's Execution Report.

### Stage 5: Optional Automated GitHub Release CI Workflow
Prompt the user whether to configure the standard GitHub Release CI workflow to automate versioned publishing:
- Explain the rules and why they matter clearly:
  - **Triggers**: Pushes to `main` with a commit message starting with `release` or `Release` (e.g., `release: v1.0.0`), or manual execution via GitHub Actions `workflow_dispatch` (supports `dry_run: true` to preview version and Release Notes without publishing).
  - **Semantic Versioning Rules** (powered by `semantic-release`):
    - Breaking changes (`BREAKING CHANGE` or breaking notes) ➔ **Major** release (`v1.0.0` ➔ `v2.0.0`)
    - Feature additions (`feat:` commits) ➔ **Minor** release (`v1.0.0` ➔ `v1.1.0`)
    - Bug fixes (`fix:`) or other commits ➔ **Patch** release (`v1.0.0` ➔ `v1.0.1`)
  - **Release Artifacts & Downstream Synergy**: Automatically computes the next SemVer version, creates the Git Tag, generates Release Notes from commit history, and publishes a GitHub Release. Clear commit messages and Release Notes directly power downstream `/vibe-sync` upgrades (breaking-change detection, migration guidance, and new capability discovery).
- If confirmed by the user, copy `.github/workflows/release.yml` and `.releaserc.json` from the resolved Base Infra tag into the target repository's `.github/workflows/release.yml` and root `.releaserc.json`.

### Stage 6: Initialization Report
Emit a concise Initialization Report summarizing:
- Created `vibe.json` and `vibe.lock` (Base version locked)
- Local harness Base installation paths
- Exported root asset layout and optional `lifecycle/` setup
- Automated GitHub Release CI status
- Recommended next steps (authoring assets with frontmatter descriptions, publishing the first release tag)
