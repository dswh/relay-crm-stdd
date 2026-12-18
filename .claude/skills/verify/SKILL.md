---
name: verify
description: Exercise a running change through its public interface and report reproducible evidence against acceptance criteria.
---

# Verify

1. Read the requested behavior, ticket or spec. Before running anything, identify the starting state, action and expected outcome for each critical case. Include a case that distinguishes a plausible mistake. Flag conflicting or missing expectations.
2. Use the project's normal entry point in a safe test environment. Exercise the actual UI, API, command or library a consumer uses. Use disposable data. Avoid irreversible effects and live external writes.
3. Compare observed results with each expectation. Inspect the relevant output or state change. A successful command or passing unit suite alone cannot establish a different user journey.
4. Report each case as **pass**, **fail** or **unverified**. Include expected vs observed, steps or command to reproduce, and concise evidence. For visual behavior, include a screenshot when useful. Redact secrets and personal data.
5. If access, tooling or a decision is missing, state the gap and what would resolve it. Keep failures reproducible. Leave fixes to the implementation step and rerun affected cases after changes.
