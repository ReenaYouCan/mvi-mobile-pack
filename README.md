# MVI mobile starter

This is the first architecture profile in the mobile architecture skills
system. It is platform- and language-neutral: agents must inspect the project
and follow its MVI implementation (including any store library) rather than
introducing a new framework.

## Included skills

| Skill | Purpose |
|---|---|
| `mvi-architecture` | Identify the existing MVI variant and preserve its invariants |
| `mvi-feature-planner` | Specify behavior and propose a state/intent/effect design |
| `mvi-feature-builder` | Implement an approved feature in small, verified steps |
| `mvi-test-writer` | Test reducers, state transitions, and effects |
| `mvi-code-review` | Review changes for correctness and MVI conformance |

## Included agents

- **MVI Architect** plans a feature using `mvi-feature-planner`.
- **MVI Implementer** builds an approved plan using `mvi-feature-builder`.
- **MVI Tester** adds focused tests using `mvi-test-writer`.
- **MVI Reviewer** reports verified findings using `mvi-code-review`.

Agents are optional role-specific entry points. Install the skills as well;
agents direct the host to use the corresponding skill rather than duplicating
its full workflow.

## Install

Copy the contents of `skills/` to the host's project skill directory and copy
the agent files for the host:

```text
Claude Code:
  skills/<skill>/       -> .claude/skills/<skill>/
  agents/claude/*.md    -> .claude/agents/

GitHub Copilot:
  skills/<skill>/       -> .github/skills/<skill>/
  agents/copilot/*.agent.md -> .github/agents/
```

Keep each skill folder name unchanged. Skills include their own `references/`
so they can be installed individually. After installation, ask the relevant
agent to plan, implement, test, or review an MVI feature. The agent should read
the repository's own instructions first.
