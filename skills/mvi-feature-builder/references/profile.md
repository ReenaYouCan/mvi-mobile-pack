# MVI implementation invariants

- UI actions enter through the existing feature intent/action boundary.
- The feature has one authoritative owner for renderable state; views do not
  mutate it directly.
- State transitions are deterministic; keep I/O and coroutine launching in
  effect handling or the store's established equivalent.
- Async results return through the normal state transition path.
- Define cancellation, ordering, stale-result, error, and retry behavior.
- Keep one-time effect delivery consistent with the project's lifecycle model.
- Reuse the current MVI library, test utilities, and module boundaries.
