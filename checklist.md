# MVI implementation and review checklist

Use only checks that apply to the project's MVI variant. A concern becomes a
finding when you can identify the code path and a concrete failure or likely
maintenance consequence.

## Boundaries and state

- [ ] Does the view render from the feature's authoritative state?
- [ ] Do user and system actions enter through the established intent boundary?
- [ ] Can any public method, callback, or UI path mutate state outside it?
- [ ] Is state exposed read-only, with nested values safe to treat as snapshots?
- [ ] Are two state holders independently writing the same user-visible value?
- [ ] Are loading, empty, success, and recoverable error states distinguishable?

## Transitions and effects

- [ ] Can each state transition be explained from its input state and action or result?
- [ ] Does transition logic avoid I/O, logging with side effects, and coroutine
  launching?
- [ ] Do async effects return results through the established transition path?
- [ ] Do overlapping requests have an explicit cancellation/order policy?
- [ ] Can a late result overwrite newer state?
- [ ] Do failures remain visible and actionable rather than becoming empty success?
- [ ] Are navigation and transient messages delivered according to the project's
  lifecycle/replay contract?
- [ ] Can view recreation or process death replay an effect or lose required state?

## Lifecycle and dependencies

- [ ] Is work scoped to the intended lifetime (view, feature, or application)?
- [ ] Is cancellation propagated instead of converted into a normal error?
- [ ] Are repositories/use cases the data boundary rather than direct UI data access?
- [ ] Are time, dispatching, and external services controllable in tests?
- [ ] Does the implementation reuse the project's MVI/store library and conventions?

## Tests

- [ ] Are state transitions tested for valid inputs and important edge cases?
- [ ] Do store tests assert meaningful state sequences, not only final fake values?
- [ ] Are emitted effects tested for content, count, ordering, and delivery semantics?
- [ ] Are races, cancellation, retry, and stale responses covered where relevant?
- [ ] Can tests fail if production behavior is broken, rather than only asserting setup?
- [ ] Are platform UI tests reserved for behavior that genuinely requires a platform?

## Review discipline

For each finding, include a file and line, a trigger sequence, impact, and fix.
Drop speculative concerns, framework-style preferences, and pre-existing issues
not made worse by the change. Do not require a single `StateFlow`, sealed type,
or reducer function name unless the project has adopted that convention.
