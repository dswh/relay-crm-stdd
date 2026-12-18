---
name: write-spec
description: Turn agreed decisions into a testable specification for the configured tracker.
disable-model-invocation: true
---

# Write a spec

Use the alignment notes, project vocabulary and relevant decision records. Reuse settled answers. Surface conflicts instead of guessing.

Write only what a fresh implementer needs.

- **Problem and outcome.** Who is affected, what changes and why?
- **User Stories.** Number the behaviors so tickets can reference them.
- **Decisions and scope.** Record constraints, rationale, explicit exclusions and any relevant spike result.
- **Acceptance examples.** Give concrete inputs, actions and expected outcomes. Include a case where plausible implementations disagree.
- **Verification.** For each important behavior, name the public interface, what a check there catches and what it misses. Identify any remaining runtime or human checks.
- **Open decisions.** Flag missing facts or choices that could change the outcome.

Follow the project's tracker and label instructions. Publish only when requested or already authorized. Mark ready for implementation only when blocking decisions are resolved and the checks are agreed. Otherwise return a draft with the outstanding questions.
