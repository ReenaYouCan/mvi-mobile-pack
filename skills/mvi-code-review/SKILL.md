---
name: mvi-code-review
description: Review mobile code changes for correctness and conformance to the repository's existing MVI architecture, with verified scenarios, file locations, and actionable fixes. Use for pull requests, branches, diffs, or named MVI files.
compatibility: Any coding agent with repository file access. Git is required for branch or diff review.
metadata:
  version: "1.0"
---

# MVI Code Review

Read `references/profile.md` and `references/checklist.md`. Review only problems
introduced or made worse by the change. Follow the repository's own
architecture instructions and ADRs over generic conventions.

## Procedure

1. Establish scope from the requested diff/files. Read project instructions,
   relevant ADRs, and the working-tree status. Include uncommitted changes if
   they are in scope; do not modify the tree.
2. Detect the MVI variant from 2–3 unchanged features or the nearest
   architecture documentation. Record evidence. A single event type or state
   stream is not sufficient proof by itself.
3. Trace changed behavior from action through state transition and effects to
   the view and data boundary.
4. Check correctness first: error paths, data consistency, concurrency,
   cancellation, lifecycle, and restoration. Then check architecture, layering,
   and tests using the checklist.
5. Verify every candidate: name the triggering sequence, confirm it is not
   handled elsewhere, and ensure the change introduced it. Drop anything you
   cannot prove.
6. Run the fastest relevant test command if available and report the exact
   command and result. Do not treat unavailable tests as passing.

## Output

Start with detected pattern and evidence, scope, and test result. List findings
by severity with file/line, category, concrete failure scenario, and a concise
fix. End with strengths and important unverified checks. If there are no
verified findings, say so. Do not edit code or write a report file unless asked.
