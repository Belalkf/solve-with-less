---
name: solve-with-less
description: Help agents choose and improve algorithms and data structures in code. Use when search, matching, indexing, sorting, graphs, or repeated work affect correctness, speed, or memory. Pick a method that fits the real workload, implement it, and check the result.
---

# Solve With Less

Use this skill when building or reviewing code that needs a clear choice about algorithms, data structures, or repeated work. Start with the project's working code and libraries.

## Pick the guide

- Use the [build guide](references/build.md) to choose and implement a method.
- Use the [measurement guide](references/measure.md) to find and reduce a real cost.
- Use the [choice map](references/choices.md) to compare methods. Open the [reference index](references/foundations.md) when you need to check a term, a bound, or an algorithm in more detail.
- Use the [review log guide](references/review-log.md) when reviewing several sections of a repository. Follow the project’s timing rules and check the log before choosing a section.

## Work on the code

1. Read the current path from input to output. Check order, ties, errors, Stop, and what must stay correct.
2. Look for an existing helper, standard library feature, or tested dependency. Verify its license before copying code or adding a dependency. Follow the [reuse guide](references/reuse.md) when you share the skill or use outside material.
3. Choose the simplest method that meets the limits. Compare setup, updates, searches, output size, and memory when they affect the choice.
4. Check why the method works, then implement it in the normal code path. Keep the existing behavior that callers need.
5. Run focused tests that can catch the wrong result. Measure before claiming an improvement. Report the visible change, the checks that ran, and any limits in plain B1–B2 English when replying in English.

Keep exact and approximate results separate. When exact equality matters, confirm matching hashes against the actual data. Count the cost of producing the result, even if it is streamed. Check the real cost of comparing long values, recursion depth, and text units when they matter.
