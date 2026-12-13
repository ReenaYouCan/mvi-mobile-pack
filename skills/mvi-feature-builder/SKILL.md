---
name: mvi-feature-builder
description: Implement an approved feature in an existing MVI mobile application while preserving its intent, state, transition, and effect conventions; add focused tests and run project verification. Use when the user asks to build or change an MVI feature.
compatibility: Any coding agent with file read/write and terminal access. Project-specific SDKs and build tools may be required.
metadata:
  version: "1.0"
---

# MVI Feature Builder

Implement only the approved scope. Read `references/profile.md` and
`references/checklist.md`, project instructions, and an adjacent feature before
editing. Follow the repository's existing MVI library and naming.

## Workflow

1. Confirm the approved acceptance criteria and design. If absent, ask whether
   the user wants a plan first or proceed with a short design summary.
2. Inspect the working tree and record the baseline. Do not overwrite or discard
   pre-existing user changes.
3. Trace an analogous feature. Resolve focused build and test commands from the
   repository's docs or CI.
4. Implement one small task at a time:
   - route actions through the established intent boundary;
   - keep renderable state owned and exposed as the project expects;
   - isolate I/O and asynchronous work from deterministic state transitions;
   - return results through the feature's normal state-update path;
   - make cancellation, ordering, stale results, and errors explicit;
   - preserve one-time effect delivery semantics and platform boundaries.
5. Add focused tests for state transitions, effects, and important edge cases.
   Reuse existing fakes and test helpers. Never weaken a test to make it pass.
6. Run targeted tests and the smallest relevant build after each coherent task.
   On failure, identify the cause and fix it; do not claim unrun checks passed.
7. Review the diff against the criteria and checklist. Remove unrelated changes.

Report files changed, behavior and tests added, exact verification commands and
results, and any unverified platform or lifecycle cases. Never commit, push, or
discard user changes.
