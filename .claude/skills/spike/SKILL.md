---
name: spike
description: Run a small throwaway experiment to resolve a design question before implementation.
disable-model-invocation: true
---

# Spike

State the question and what observation would change the decision. Choose the cheapest runnable experiment, such as a logic probe or side-by-side UI variants.

Use isolated, disposable state. Mark experimental code clearly and give one way to run it. Show the outcome that distinguishes the options.

Record the observation, its limits and the decision it supports in the spec, ticket or decision log. If a choice remains, identify who needs to make it and return it to /align. Keep experimental code out of the shipped change.
