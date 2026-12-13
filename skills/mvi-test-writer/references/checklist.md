# MVI test checklist

- Tests exercise production transition/store behavior rather than only fake setup.
- Assertions cover meaningful state fields and preserve unrelated fields.
- Error, retry, empty, and loading paths are covered where applicable.
- Effects are asserted separately from durable state.
- Scheduling is deterministic; tests do not depend on sleeps or real networks.
- Concurrent requests and cancellation are covered when the feature permits them.
- Run the repository's documented focused test command and report the result.
