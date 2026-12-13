# MVI architecture checks

- Trace view -> action -> state holder -> repository/use case -> result -> state.
- Identify the actual MVI variant from multiple existing features and docs.
- Confirm authoritative state ownership, immutable snapshots, and read-only view access.
- Check that transition logic is deterministic and free of I/O and launched work.
- Check explicit cancellation, ordering, stale-result, and error behavior.
- Check effect delivery through view recreation and process restoration.
- Verify tests exercise transitions and effect semantics with controlled dependencies.
- Report evidence and a concrete scenario; do not flag naming or library preference.
