---
name: slice
description: Split a spec into independently verifiable vertical tickets with dependencies and acceptance evidence.
disable-model-invocation: true
---

# Slice

Read the spec and its discussion using the project's tracker instructions. Follow local vocabulary and decisions.

Start with the smallest action that produces a useful result through the necessary layers. Each subsequent ticket should deliver a behavior someone can verify independently once its dependencies are met.

Include these details in each ticket.

- **Parent and scope.** Link the spec and story IDs. State the outcome and any important exclusion.
- **Mode and blockers.** Name prerequisite tickets. Use the project's equivalent of `afk` for settled, safely executable work or `human-in-loop` for decisions and risky operations.
- **Acceptance.** Carry over the relevant examples, including a case that could fail.
- **Verification.** Give the starting state, steps or command, expected result and evidence to return. Identify anything requiring human review.

Check for missing stories, dependency cycles and a first ticket that delivers only infrastructure. Confirm the breakdown before publishing in dependency order. Use the configured tracker and labels. Leave the parent open.
