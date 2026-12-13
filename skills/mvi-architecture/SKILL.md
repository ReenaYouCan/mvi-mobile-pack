---
name: mvi-architecture
description: Identify and explain an application's existing MVI implementation, map its state and effect flow, and give architecture guidance without imposing a framework. Use when setting up MVI rules, onboarding an agent to an MVI codebase, or checking a design decision.
compatibility: Any coding agent with Agent Skills support. Requires repository file access.
metadata:
  version: "1.0"
---

# MVI Architecture Guide

Use this skill before planning or changing architecture in an MVI application.
Read `references/profile.md` for the portable invariants and
`references/checklist.md` for observable implementation and review checks.

## Procedure

1. Read repository instructions, architecture docs, ADRs, and relevant module
   boundaries.
2. Inspect 2–3 existing features, including one not named in the request. Find
   how actions enter, where state lives, how it changes, and how async and
   one-time effects are delivered.
3. Identify the actual framework and vocabulary. Record evidence; do not infer
   MVI merely from a sealed event type or a `StateFlow`.
4. Map the feature as `view -> action boundary -> state holder -> data boundary`
   and show where results and one-time effects return.
5. Compare the observed design with the profile. Separate project decisions
   from defects; do not recommend replacing the framework as a style preference.
6. Explain trade-offs and edge cases, especially concurrent requests,
   cancellation, lifecycle, restoration, and effect delivery.
7. If the codebase is mixed or evidence is insufficient, state that explicitly
   and ask before proposing broad conversion.

## Output

Provide a concise architecture map, evidence for the identified MVI variant,
risks with concrete scenarios, and recommendations ordered by importance. This
skill is advisory; do not modify code unless asked.
