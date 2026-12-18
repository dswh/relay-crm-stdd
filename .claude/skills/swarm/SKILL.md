---
name: swarm
description: Coordinate parallel implementation and verification of independent, unblocked tickets.
disable-model-invocation: true
---

# Swarm

Read the configured tracker. Select only authorized tickets with settled decisions, clear checks and completed prerequisites. Serialize overlapping changes or shared mutable resources.

Give each worker an isolated checkout and sandbox, a common starting revision, one ticket and its parent spec. Run /build independently. If isolation or parallel execution is unavailable, work sequentially.

Compare each change with its baseline. Require acceptance evidence and both review verdicts. Hold unresolved branches for human review. Integrate only when authorized, one at a time.

Rerun checks on the combined result, including interactions between changes. Stop on conflicts or failures. Unblock dependents only after integration passes. Return remaining blockers and any manual QA.
