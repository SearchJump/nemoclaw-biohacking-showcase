# Broker review example

This is a public review aid for the [security design](security.md). The messages below are newly written synthetic examples. They do not reproduce private prompts, health records, or a wire capture from a deployed agent.

| Field | Who supplies it | Review rule |
| --- | --- | --- |
| Authenticated owner and session | Trusted broker transport | Resolve ownership from authenticated context outside the model. |
| Task identifier | Agent proposal | Resolve the task under that owner and validate its current state. |
| Operation | Published tool catalog | Permit only the bounded operation the tool exposes. |
| Proposed time | Agent proposal | Check the allowed window, availability, task limits, and conflicting work. |
| Action payload and stored state | Broker | Derive external fields from approved templates; persist the decision before reconciling an uncertain write. |

[Two review cases](../evidence/broker-review-cases.json) use the same requested operation and task. One case previews a permitted action; the other checks that a foreign task is denied without an external write. The expected decisions explain what to inspect. For measured results and pending target-runtime checks, see the [validation record](validation.md).

A target-runtime observation would need the runtime version, effective tool identity, decision, redacted event reference, and side-effect count. Neither the synthetic cases nor the local regression suite demonstrates deployment enforcement.
