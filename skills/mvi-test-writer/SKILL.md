---
name: mvi-test-writer
description: Add focused tests for MVI reducers or equivalent state transitions, store behavior, and one-time effects using a mobile project's existing test stack. Use when the user asks to test an MVI feature or state holder.
compatibility: Any coding agent with file read/write and terminal access. Project-specific test tools may be required.
metadata:
  version: "1.0"
---

# MVI Test Writer

Read `references/profile.md` and `references/checklist.md`. First inspect the
production implementation, nearby tests, fakes, and test commands. Fit tests to
the project's MVI library rather than requiring a particular reducer API.

## Coverage approach

1. **Transition tests:** given a state and action/result, assert the next state,
   including unchanged fields and important edge cases. Keep pure transitions
   isolated when the implementation supports it.
2. **Store tests:** send actions through the public entry point and assert
   meaningful state sequences, not only the final value.
3. **Effect tests:** assert effect content, count, ordering, and delivery
   behavior. Distinguish durable state from transient effects.
4. **Async tests:** control dependencies and scheduling to cover success,
   failure, retry, cancellation, overlapping requests, and stale responses as
   relevant.
5. **Lifecycle tests:** cover restoration or collector absence only when the
   feature has a defined contract for it.

Use existing test libraries and deterministic fakes. Do not add dependencies,
modify production behavior, or weaken assertions without user approval. Run the
focused test command and report its exact result. If the test exposes a
production defect, report it with a reproduction; leave production code
unchanged unless asked to fix it.
