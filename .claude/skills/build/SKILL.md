---
name: build
description: Implement one ticket or agreed change test-first, then verify and review the complete change.
---

# Build

Given a backlog, choose one unblocked ticket. Prefer the first end-to-end behavior.

1. Resolve the ticket using the project's tracker instructions or the supplied path. Read the parent spec, referenced stories and relevant project decisions when available. Flag missing references. State the ticket title, scope, blockers and expected behavior. If a reference is ambiguous or an essential decision is missing, resolve it before coding.
2. Record the starting revision and existing working changes. Keep unrelated work out of the patch and review. Use a fresh session per ticket when working through a backlog.
3. Use /tdd on the agreed behaviors, one at a time. Keep shared rules behind a small interface. Use /diagnose for a stubborn failure. Run focused tests and relevant type or static checks during implementation. Run the full applicable suite at the end.
4. Use /verify for the affected journeys. Report any uncovered criteria. Fix in-scope failures and rerun the affected checks.
5. Give /review the starting revision, ticket, spec, project standards and evidence. Include all work since the baseline, even across commits. Recheck fixes. Hand off unresolved risks and any required human QA.

Follow the project's commit policy and the user's requested scope. When committing, keep the ticket's changes together and note deviations. Report what changed, how to reproduce the results and anything still blocked. Never mark incomplete checks as passed.
