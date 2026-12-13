# MVI review invariants

Verify the application's actual variant before applying these rules:

- One authoritative owner for renderable feature state.
- Read-only view boundary and an established action/intent entry point.
- Deterministic state transitions separated from I/O and launched work.
- Async results return through the normal state-update path.
- Explicit policy for cancellation, ordering, stale responses, and errors.
- One-time effects have intentional replay and lifecycle behavior.

These are architectural properties, not mandates for a specific function name,
sealed type, state-flow library, or number of observable streams.
