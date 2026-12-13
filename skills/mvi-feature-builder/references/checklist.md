# MVI implementation checks

- Each requested action has an intent/action path and a tested outcome.
- State is immutable/read-only at the view boundary.
- No state writes are scattered across unrelated async jobs.
- Results from obsolete requests cannot overwrite newer state.
- Cancellation is not swallowed as an ordinary failure.
- Loading/error/empty/retry and one-time effect behavior match requirements.
- Tests cover state transitions and effect count/order where relevant.
- Only approved files and behavior are changed; project verification is reported honestly.
