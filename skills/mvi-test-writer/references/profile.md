# MVI test targets

- Deterministic state transitions from state plus action/result.
- Public action dispatch through the actual store or state holder.
- State sequences, including loading and recovery, rather than implementation
  details.
- Effects as a distinct output with explicit count, order, and lifecycle
  expectations.
- Controlled async behavior for cancellation, retries, concurrent requests,
  and stale-result protection.

Use the project's own library and test utilities. Not every MVI library exposes
a pure reducer function; test the equivalent observable contract.
