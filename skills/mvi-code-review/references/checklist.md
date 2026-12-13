# MVI review checklist

- [ ] Evidence supports the identified MVI variant.
- [ ] Changed actions follow the existing intent boundary.
- [ ] Views render owned state and do not bypass the state holder for mutations.
- [ ] State transitions are deterministic and external work stays in effect handling.
- [ ] Async result ordering, cancellation, and stale responses are correct.
- [ ] Error/loading/empty states and retry remain explicit.
- [ ] One-time effects are not lost or replayed contrary to the project contract.
- [ ] Tests cover meaningful transitions and effect behavior.
- [ ] Every reported issue has a file/line and a reproducible scenario.
