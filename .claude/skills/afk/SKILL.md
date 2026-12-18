---
name: afk
description: Run ready tickets sequentially without supervision in an isolated environment.
disable-model-invocation: true
---

# AFK

Use the configured tracker. Select one explicitly unattended, unfinished ticket whose prerequisites are complete. Skip human decisions and blocked work. If no ticket is eligible, report blockers. When the queue is exhausted, return the configured completion signal (default `NO MORE TASKS`).

- Use a bounded run in an isolated checkout and sandbox without production credentials. Test a single iteration before looping.
- Run /build with the ticket and its parent. Reuse agreed interfaces and checks. Pause that ticket for a new decision, unsafe side effect or missing capability.
- Require passing acceptance checks, /verify evidence and both review verdicts before marking complete. Report failures, gaps and the next action. Avoid retrying unchanged failures.
- Recheck the tracker after each iteration. Stop at the run limit or when no work can progress. Leave release decisions to the user.

If the project provides a runner, check its tracker, stopping conditions and verification steps before using it.
