# Refactoring with passing tests

Look for a decision repeated across callers, details leaking through an interface, or helpers that expose internal steps. Move the decision behind a smaller public operation when that simplifies callers.

Change one thing and rerun the behavior tests. If the expected behavior changes, start a new failing test. Flag unrelated redesign separately.
