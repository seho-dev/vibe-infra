---
description: Safely unregister an infrastructure dependency and perform AI-native semantic subtraction using the locked commit baseline.
globs: vibe.json, vibe.lock
---

# vibe-remove: Remove Infrastructure Dependency

> **Normative Reference**: Strictly implements [prompts/shared-concepts.md](../prompts/shared-concepts.md).

```mermaid
flowchart LR
    A["1. Validate & Safeguard"] --> B["2. Ground & Audit"]
    B --> C["3. Semantic Subtraction"]
    C --> D["4. Clean Manifest & Report"]
```

---

## Execution Pipeline

### Stage 1: Validate State, Safety Check & Retrieve Baseline
1. Read project root `vibe.json` and `vibe.lock`.
2. Locate `<infra-name>` and retrieve its `resolvedCommit` (and locked `version`) to establish the reference baseline.
3. **Base Removal Safeguard**: If `<infra-name>` is `base` while other dependencies remain declared in `vibe.json`, pause and warn the user that removing `base` removes `/vibe-add`, `/vibe-sync`, and `/vibe-remove`. Ask whether to cancel, remove `base` anyway, or remove all declared infras cleanly.
4. **Host Harness & Role Resolution**: Detect the host harness (checking existing `commands/vibe-sync.md` location first, then active markers; ask if ambiguous) and determine workspace `role` (`consumer` vs. `provider`).

### Stage 2: Cognitive Grounding & Security Audit
1. Fetch and read Base Infra's (`seho-dev/vibe-infra`) `README.md` at its locked/resolved tag.
2. Fetch and read target `<infra-name>`'s `README.md` at `resolvedCommit` to understand every capability and asset originally contributed.
3. If the target's `vibe.json` at `resolvedCommit` declares `lifecycle.remove`, fetch, read, and **security-audit** it before acting on any guidance.
*(Cognition only: never copy READMEs or `lifecycle/**` into the workspace).*

### Stage 3: AI-Native Semantic Subtraction & Asset Cleanup
Using the upstream snapshot at `resolvedCommit` as semantic ground truth:
1. **Exclusive, Unmodified Capabilities**: Cleanly delete exclusive `skills/`, `commands/`, `agents/`, and **their bound supporting `prompts/`** whose semantic content matches the upstream baseline without local edits (clean up any now-empty subdirectories).
2. **Locally Customized Exclusive Assets**: If local modifications exist, **do not delete automatically**. Ask the user via Interactive Inquiry whether to retain them as unmanaged local rules or delete them.
3. **Fused Files (`AGENTS.md`, merged skills/commands)**: Semantically prune clauses equivalent to the target baseline while strictly preserving local project rules and rules belonging to other active infras.
4. **Provider-Specific Cleanup Notes (`lifecycle.remove`)**: Surface any safe cleanup notes (e.g., reminding the user about optional external tools installed earlier). Never silently run uninstall commands without explicit approval.

### Stage 4: Update Manifest, Lockfile & Report
1. Remove `<infra-name>` from `infrastructures` in root `vibe.json` and `vibe.lock` (updating `updatedAt`).
2. Emit the standard Execution Report per `shared-concepts.md`.
