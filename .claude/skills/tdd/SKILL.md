---
name: tdd
description: Drive implementation with one failing behavior test at a time through a public interface.
---

# Test-driven development

Use the behaviors and interfaces agreed in the ticket or spec. For a new testing boundary, say what it catches and misses. Resolve material changes to the plan with the user. In unattended mode, flag unresolved decisions and stop that ticket.

1. **Red.** Pick one observable outcome. Derive the expected value from an agreed rule, worked example or independent reference. Run the test and confirm the failure is about that behavior. Fix setup failures first.
2. **Green.** Implement just enough to pass. Rerun the same test, then the relevant suite. Repeat for the next behavior.
3. **Refactor.** With tests green, simplify one thing at a time and rerun. Defer broader redesign to review.

Prefer the real path. If a boundary needs a double, check its responses and failures against a contract, fixture or real implementation. Avoid assertions that repeat production logic.

For a critical rule, confirm the test rejects a plausible wrong result. Use the original failure when it proves this, or try a deliberate change in an isolated copy and discard it.

See [test design](tests.md) and [refactoring](refactoring.md) when needed.
