---
'durable-isolates': minor
---

feat(durable-isolates)!: give durable functions a call context with a wait token. Every durable function now gets `call: DurableCallContext` (`{ key, wait }`) before the program's arguments, and `pending` entries and waiting records carry `wait`.
