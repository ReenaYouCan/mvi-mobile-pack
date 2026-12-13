# MVI feature planning reminders

- Use the project's existing intent/action entry point and store conventions.
- State is a renderable snapshot with one authoritative owner.
- Keep deterministic transitions separate from I/O and launched work.
- Send async results back through the established state update path.
- Specify ordering, cancellation, duplicate actions, and stale responses.
- Specify whether navigation/messages are transient effects or consumable state.
- Do not add process persistence unless requirements call for it.
