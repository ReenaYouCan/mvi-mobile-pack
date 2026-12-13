# MVI architecture profile

Use this profile as a set of invariants, not as a prescription for a particular
library. First inspect the repository, its architecture documentation, and
several existing features. MVI implementations may call these concepts
Intent/Action/Event, Model/State, Reducer/Update, Store, Middleware, or
Interactor. Preserve the project's established vocabulary and lifecycle model.

## Core flow

```text
User action -> Intent -> state holder / store -> effect handler
                                      ^             |
                                      |             v
View <- immutable state <- reducer <- Result <- async work
                                      |
                                      +-> one-time Effect -> view/platform
```

- **State** is the durable, renderable snapshot for the current feature. It has
  one authoritative owner and is exposed read-only to the view.
- **Intent** is a user or system action entering the feature through its
  established public boundary.
- **Reducer** describes a deterministic state transition. It must not perform
  I/O, launch work, or mutate external services.
- **Effect handler** performs asynchronous work and reports results back through
  the state transition path. Keep effect execution and state mutation
  distinguishable, even when a framework combines their syntax.
- **One-time effects** represent actions such as navigation or transient
  messages. Do not accidentally replay them as durable state or lose them when
  the view is temporarily absent; follow the project's delivery contract.

## Invariants

1. The view renders state and forwards intents; it does not own business state
   or bypass the feature's intent boundary for mutations.
2. State changes have an identifiable, testable transition path. Avoid
   scattered writes from unrelated coroutines.
3. State and nested values are immutable, or treated as immutable snapshots.
4. Async results are associated with the intent/request that produced them.
   Define cancellation, ordering, and stale-result behavior for overlapping
   work (for example search-as-you-type).
5. Errors, loading, empty, and content states are explicit where the UI needs
   to distinguish them. Keep recoverable failures out of success-shaped
   fallbacks.
6. Side effects have explicit lifecycle and delivery semantics. Do not assume a
   fire-and-forget event stream is reliable across view recreation or process
   death.
7. Tests can exercise pure transitions without platform UI, and can exercise
   store/effect behavior with controlled dependencies.

## Adaptation rules

- If the codebase uses a store library, use its idioms and test helpers; do not
  add a second store abstraction.
- A reducer may be represented as a pure function or a framework callback. The
  invariant is deterministic state transition, not a required method name.
- Some MVI variants model results as intents and effects as commands. Preserve
  clear separation of user input, state updates, and side effects without
  imposing new type names.
- State persistence and process restoration are product decisions. Inspect
  existing behavior and requirements before adding persistence.
- If existing architecture is mixed or not MVI, report the evidence and ask
  before converting unrelated code.
