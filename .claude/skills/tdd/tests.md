# Choosing a test

Pick the highest public interface that exposes the behavior. Keep inputs small enough to explain which rule the test checks.

For example, if a list must preserve its original order when removing duplicates, use unsorted input. For [3, 1, 3, 2], expect [3, 1, 2]. Sorted input would also pass an implementation that reorders the list.

Check the result seen by the caller. Asserting that a particular helper ran would miss a wrong result and break when the helper is renamed.
