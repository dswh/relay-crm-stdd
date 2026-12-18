---
name: review
description: Review the full change against the specification and engineering standards with separate verdicts.
---

# Review

Start with the agreed baseline, the ticket and parent spec, the applicable project standards and any verification evidence. Use fresh context where possible.

Identify every commit in scope plus staged, unstaged and relevant untracked files. Exclude pre-existing unrelated work. If the baseline is unclear, resolve it before claiming full coverage. Report missing inputs or an empty diff.

Review the same changes in two independent passes.

- **Spec.** Check each acceptance example, missing or incorrect behavior, unintended scope and gaps in runtime evidence.
- **Engineering.** Check documented conventions, public boundaries, failure paths, test quality and maintainability. Separate rule violations from judgment calls.

Give each pass a verdict of **pass**, **changes needed** or **unverified**. Prioritize findings by impact. Include the location, violated expectation and how to reproduce it. State remaining risks.

If a correction could recur, suggest the smallest lasting improvement to a test, interface, rule or spec. Skip this when there is no recurring issue.
