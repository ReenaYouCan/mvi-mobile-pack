---
name: mvi-feature-planner
description: Plan a feature for an existing MVI mobile application by writing testable behavior, mapping intents, state transitions, results, and effects, and producing ordered implementation tasks. Use when the user asks for an MVI feature plan or design, not implementation.
compatibility: Any coding agent with Agent Skills support. Requires repository file access.
metadata:
  version: "1.0"
---

# MVI Feature Planner

Plan within the application's existing MVI implementation. Read
`references/profile.md` and `references/checklist.md`; inspect the repository
before proposing types or files.

## Workflow

1. Read project instructions, architecture docs, ADRs, nearby features, and
   existing tests. Note the build/test commands from project docs or CI.
2. Summarize current behavior and identify any partial implementation.
3. Write user-visible acceptance criteria, including loading, empty, error,
   retry, cancellation, repeated actions, and restoration when relevant.
4. Map each criterion to the existing pattern:
   - triggering user/system action (intent vocabulary already used by the app)
   - resulting state transitions
   - async work and result path
   - transient effects and their delivery contract
5. Define concurrency semantics: which requests cancel, serialize, conflate, or
   may run concurrently, and how stale results are rejected.
6. List the smallest ordered file-level tasks, with tests and verification
   commands. Trace a similar feature first. Include any migration or platform
   work only when required.
7. Check that every acceptance criterion maps to a task and test.

Present the current behavior, acceptance criteria, design, risks, and tasks.
Pause for approval before implementation. Do not invent a framework, add
unrequested scope, or modify source code.
