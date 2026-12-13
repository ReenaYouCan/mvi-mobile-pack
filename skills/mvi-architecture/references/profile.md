# MVI profile

The feature has one authoritative owner for renderable state. Views render
read-only snapshots and forward user/system actions through the established
intent boundary. State transitions are explicit and deterministic. Async work
and other side effects run outside pure transition logic, then report results
back through the feature's state-update path.

Keep one-time effects separate from durable state unless the project deliberately
uses consumable state. Define cancellation, request ordering, stale-result, and
lifecycle behavior. Use the existing MVI/store library and terminology; do not
assume a particular language, framework, type name, or number of streams.

See the full profile in the source distribution for the flow diagram and
adaptation rules.
